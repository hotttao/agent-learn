# 006 UI SDK 如何让页面在刷新、切换和异步回调后保持正确

## 1. 聊天界面最难的不是画消息气泡

小明发出消息后刷新页面，Agent 可能还在后台运行。小明切到另一段聊天，旧请求可能晚一点才返回。用户提交审阅后，新的 Turn 由后端启动，当前页面并没有点击发送。只用一个 `messages` 数组加 `loading` 布尔值，很容易显示旧内容或漏掉新结果。

UI SDK提供会话状态管理和渲染组件；reviewdeck负责业务列表、输入草稿和页面布局。本篇先看状态如何恢复，再看组件怎么接。

## 2. 先分清状态属于谁

| 状态 | 权威来源 | 页面如何使用 |
| --- | --- | --- |
| 会话历史和运行状态 | 平台 | SDK通过API加载，再订阅运行流 |
| 排队消息和待回答问题 | 平台会话/运行端 | SDK恢复并供组件展示 |
| 当前选择的会话 | reviewdeck页面 | 传给store切换 |
| 输入框里的文字 | reviewdeck页面/草稿适配器 | 传给Composer |
| 审阅任务是否提交 | reviewdeck业务数据库 | 页面读取review列表 |
| 当前文本流显示进度 | SDK本地状态 | 按事件增量更新Transcript |

“权威来源”指发生冲突时以哪里为准。比如页面里loading=false不代表平台没有运行任务；刷新后必须重新查询平台状态。

## 3. 用户选择一个历史会话时发生什么

```mermaid
flowchart TD
    S[切换到chat-1] --> SAME{是否已加载同一会话?}
    SAME -->|是| KEEP[保留现有状态]
    SAME -->|否| AB[断开旧显示流，清理旧内容]
    AB --> LOAD[并行获取历史/待回答问题/会话详情]
    LOAD --> CHECK{返回时仍选择chat-1?}
    CHECK -->|否| DROP[忽略过时结果]
    CHECK -->|是| HIST{历史加载成功?}
    HIST -->|否| ERR[显示加载错误]
    HIST -->|是| SET[转换消息并恢复排队和问题状态]
    SET --> RUN{新取得chat_status是否为agent?}
    RUN -->|是| RE[连接正在运行的Turn]
    RUN -->|否| READY[展示历史，允许输入]
```

断开旧显示流不是删除后台会话，也不等于发送了interrupt。读连接和运行任务是两个生命周期。要停止Agent，需要调用明确的中断API。

```typescript
// 概括SDK switchSession，省略部分UI字段
async function switchSession(id) {
  if (id === state.loadedSessionId) return
  abortCurrentDisplayStream()
  state.activeSessionId = id
  state.messages = []
  const results = await allSettled([
    api.getWorkspaceMessages(workspaceId, id),
    api.getPendingQuestion(workspaceId, id),
    api.getSession(workspaceId, id)
  ])
  if (state.activeSessionId !== id) return
  if (results.history.failed) return showLoadError()
  state.messages = results.history.value.map(toChatMessage)
  state.loadedSessionId = id
  restoreOptionalQuestionAndPending(results)
  if (results.session.value?.chat_status === 'agent') startReconnect()
}
```

关键是最后读取刚查询到的运行状态，而不是侧边栏之前缓存的状态。否则切回来时，页面可能显示“空闲”，实际Agent还在运行。

## 4. 一次发送如何连接输入、状态机和组件

Composer负责收集输入并触发回调；它不自己决定API和业务成功。reviewdeck的send函数判断当前是否运行：运行中更新pending message，空闲时调用sendMessage。

```mermaid
sequenceDiagram
    participant C as Composer
    participant Page as reviewdeck页面
    participant Store as SDK Store
    participant API as BFF及平台
    C->>Page: onSubmit(text)
    alt 当前正在运行
      Page->>Store: updatePendingMessage(text)
      Store->>API: 保存排队消息
    else 当前空闲
      Page->>Store: sendMessage(text)
      Store->>API: 发起chat流
      API-->>Store: 新会话/文本/工具等事件
      Store-->>C: 页面订阅状态，刷新UI
    end
```

上图最后一步表示页面订阅后重新渲染组件，不是Store直接调用Composer。Transcript显示消息，Composer显示输入和运行状态，问题面板显示待回答问题。

## 5. 后端发起的新Turn如何被页面发现

reviewdeck提交审阅后会向平台发送async chat，浏览器不知道这次请求的响应流。SDK因此提供 `syncRemoteTurn`：先查会话详情，比较运行状态和last_active_at，再刷新历史，必要时接入运行流。

```typescript
// 概括当前syncRemoteTurn；用版本号避免切换时旧结果污染新会话
async function syncRemoteTurn() {
  if (!activeSessionId || isBusy || isSwitching) return
  const version = switchVersion
  const detail = await api.getSession(workspaceId, activeSessionId)
  if (version !== switchVersion || isBusy) return
  const running = detail.chat_status === 'agent'
  const changed = noPreviousMark || detail.last_active_at !== previousMark
  if (!running && !changed) return
  await reloadHistoryIfStillSameSession()
  if (running) startReconnect()
}
```

`useRemoteTurnSync` 每5秒检查一次，页面不可见时跳过。reviewdeck只在当前会话有待人工审阅或提交后10分钟窗口内启用。这个轮询是发现“别人发起的运行”，不是每5秒让模型重新执行任务。

## 6. 为什么需要api、sse、effects三组依赖

api回答“从哪里读取和修改会话”；sse负责“怎样消费实时运行”；effects回答“会话变化后，这个产品界面还要刷新什么”。把它们分开，SDK就不必了解reviewdeck的review列表。

reviewdeck在onSessionCreated时更新选中会话并刷新列表，在onTurnComplete时刷新聊天和review列表。这里的完成回调是前端状态层的事件，也不应该被当作可靠业务事务提交点。

## 7. media_agent不能从聊天文本推导任务状态

助手说“任务完成”只是文本。媒体任务是否完成、产物在哪里，应由业务API提供。UI可以在Turn完成时触发一次Job列表刷新，但不能把文本匹配成Job状态更新。

集成时先做能恢复历史和运行状态的独立聊天面板，再接工具、问答和业务关联。视觉样式还需要Tailwind扫描、主题变量、i18n和React依赖兼容；这些是组件运行条件，不是状态管理本身。

下面给出reviewdeck实际依赖注入和组件接线的伪代码。

## 平台接口：UI 是组件 + 注入依赖的状态机

```typescript
// 接口形状概括，完整字段以 SDK 类型为准
interface SessionDependencies {
  api: {
    getWorkspaceMessages(ws, sid)
    getSession(ws, sid)
    setPendingMessage(ws, sid, message)
    clearPendingMessage(ws, sid)
    getPendingQuestion(ws, sid)
    respondToQuestion(ws, sid, requestId, answers)
    interruptSession(ws, sid)
    deleteSession(ws, sid)
  }
  sse: {createAgentChat, createCPReconnectStream}
  effects: {onSessionCreated, onTurnComplete, invalidateSessions, invalidateWorkspaces}
  drafts?: {get, clear, migrate}
}
const store = createAgentSessionStore(workspaceKey, dependencies)
// reviewdeck 使用的状态/操作：
store.getState().messages
store.getState().isLoading
store.getState().pendingQuestion
store.getState().switchSession(sessionId)
store.getState().sendMessage(text)
store.getState().updatePendingMessage(text)
store.getState().syncRemoteTurn()
store.getState().destroy()
```

SDK 不会凭空知道应用用户，也不会自动读 reviewdeck 数据库。reviewdeck 注入 HTTP adapter，使这些操作访问自己的 BFF；注入 effects，使会话变化刷新业务界面。

```typescript
configureSessionEndpoints({
  apiUrl: '/api/app/nap', proxyUrl: '/api/app/nap/_proxy',
  credentials: 'same-origin'
})
const store = createAgentSessionStore('me', {
  api: reviewdeckSessionApi, // 自己实现的路径适配；deleteSession主动抛“不支持”
  sse: {createAgentChat, createCPReconnectStream}, // SDK实现
  effects: {
    onSessionCreated(id) { setCurrent(id); reloadChatList() },
    onTurnComplete() { reloadChatList(); reloadReviews() },
    invalidateSessions() {}, invalidateWorkspaces() {}
  },
  drafts: {get: () => inputText, clear: () => setInputText(''), migrate() {}}
})
function send(text) { // reviewdeck负责交互策略
  if (!text.trim()) return
  if (store.getState().isLoading) store.getState().updatePendingMessage(text)
  else { store.getState().sendMessage(text); setInputText('') }
}
render(Composer({value: inputText, onChange: setInputText, onSubmit: send}))
render(Transcript({messages: store.getState().messages, /* 其余props省略 */}))
```

reviewdeck 还用 `useNapComposer` 接 commands/skills，并关闭 files、agents、voice、create-skill；自定义 `/with-rewrites` 只是带 `{{pr_url}}` 的提示词模板。页面在等待人工审阅或提交后10分钟窗口内启用 `useRemoteTurnSync`，因为下一次 Turn 来自后端，不一定来自当前浏览器的发送按钮。

## 源码定位与阅读方法

- [平台源码](/home/tao/code/github/agent-platform/internal/ui-sdk/README.md)
- [reviewdeck 对照](/home/tao/code/github/reviewdeck/src/web/app/session.ts)
- [media_agent 对照](/home/tao/code/github/media_agent/ui_workflow/package.json)
- [平台进一步阅读：internal/ui-sdk/src/session/agent-session-store.ts](/home/tao/code/github/agent-platform/internal/ui-sdk/src/session/agent-session-store.ts)
- [平台进一步阅读：internal/ui-sdk/src/session/use-remote-turn-sync.ts](/home/tao/code/github/agent-platform/internal/ui-sdk/src/session/use-remote-turn-sync.ts)

先沿本文场景定位入口函数，再看被调用的身份、存储与状态处理；伪代码中解释性辅助函数不是SDK新增接口。本文为静态分析，未运行跨服务集成测试。

[对应media_agent实施方案](../实现/006_UISDK与会话状态.md)
