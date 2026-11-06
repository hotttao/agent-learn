# 006 UISDK与会话状态：media_agent 实施方案

本文是建议实施设计，未修改或部署media_agent业务代码。下方新增接口、数据结构与辅助函数均为伪代码，不表示当前仓库已经实现。

先读[对应原理](../原理/006_UISDK与会话状态.md)，理解平台实际行为后再实施。

## 1. 目标：媒体页面同时看聊天和业务任务，但状态来源清楚

用户发出“抓取某话题”，助手提交Job并回复job_id。聊天区域展示对话，任务区域读取业务API显示真实进度。两块界面可以关联，但不共享一个混杂状态对象。

本文为组件接入设计，不修改当前Shell、导航或跨页面架构。实际调整这些结构时还需遵循项目UI设计约定。

## 2. 页面、SDK和后端分别负责什么

```mermaid
flowchart LR
    C[受控输入Composer] --> SEND[页面send策略]
    SEND --> ST[SDK会话Store]
    ST --> BFF[固定会话BFF]
    BFF --> NAP[平台]
    ST --> TR[Transcript和问题面板]
    ST --> EF[onTurnComplete刷新信号]
    EF --> JOB[业务Job查询Store]
    JOB --> PANEL[任务与产物面板]
```

刷新信号只是提醒查询，不是任务状态本身。即使onTurnComplete丢失，用户仍应能够通过任务面板刷新得到结果。

## 3. 用适配器而不是重写会话状态机

```typescript
// 设计伪代码
const conversation = createAgentSessionStore(agentKey, {
  api: mediaSessionApi, // 映射到上一章的固定BFF路由
  sse: {createAgentChat, createCPReconnectStream},
  effects: {
    onSessionCreated(id) { selectChat(id); refreshChatList() },
    onTurnComplete() { refreshChatList(); refreshRelatedJobs() },
    invalidateSessions() { refreshChatList() },
    invalidateWorkspaces() { refreshAgentBindings() }
  },
  drafts: mediaDraftAdapter
})
function send(text, attachments) {
  if (conversation.getState().isLoading)
    queueUsingSupportedStoreContract(text, attachments)
  else
    conversation.getState().sendMessage(text, attachments)
}
```

queueUsingSupportedStoreContract为说明性函数，真正落地时按所用SDK版本的pending方法签名实现，不能假设它与sendMessage接受相同参数。草稿清空时机也应按提交结果和SDK约定处理，防止请求被拒绝后丢输入。

## 4. 刷新和切用户应有不同处理

页面刷新：按选中会话加载历史和会话详情，运行中重连。切换会话：忽略旧异步结果。退出登录或切用户：销毁旧store和订阅，清除当前用户缓存；不能仅改顶层用户名让旧消息残留。

后端任务通知产生新Turn时启用remote sync，但条件应基于业务等待状态及合理窗口，避免所有隐藏页面永久轮询。

## 5. 功能开关跟随后端能力

只实现commands/skills代理时，关闭文件、其他Agent和语音。用户点击一个UI能力却发现后端没有路由，会被误认为平台不稳定。接入前核对React peers、Tailwind内容扫描、主题变量、Radix单例和语言配置。

## 6. 用操作场景验收

发送后立即刷新，仍看到同一次运行；在历史加载中快速切会话，不出现串消息；中断尚未注册的运行，页面保留可解释状态；后端完成Job触发新Turn，页面能发现；平台不可用时任务面板仍可读业务状态。

这些测试关注状态错误，不必为每一个组件prop写镜像测试。灰度时保持旧聊天入口可切换，但同一会话不要同时由两套前端状态管理器自动发消息。

## 改造定位与证据

- [平台源码](/home/tao/code/github/agent-platform/internal/ui-sdk/README.md)
- [reviewdeck 对照](/home/tao/code/github/reviewdeck/src/web/app/session.ts)
- [media_agent 对照](/home/tao/code/github/media_agent/ui_workflow/package.json)


- [会话状态机](/home/tao/code/github/agent-platform/internal/ui-sdk/src/session/agent-session-store.ts)
- [reviewdeck页面接线](/home/tao/code/github/reviewdeck/src/web/app/ChatPanel.tsx)
