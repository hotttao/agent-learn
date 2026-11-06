# 005 浏览器聊天请求怎样通过 Server SDK 到达平台

## 1. 为什么浏览器前面还需要应用后端

小明在 reviewdeck 页面发送消息。UI SDK 知道怎样发送会话请求，但它不应持有 reviewdeck 的平台应用 secret，也不应自行决定访问哪个人的工作区。否则一个前端参数就可能改变访问对象。

应用后端在这条链路上做两件事：先验证浏览器是小明，再将请求绑定到小明的工作区。平台凭证只由后端添加。`SessionRelay` 将重复的会话路由转发封装起来，而用户和工作区绑定规则由应用提供。

## 2. 用一条具体 URL 理解 resolve

浏览器发出的路径是 `/api/app/nap/workspaces/me/chat`。`me` 只是应用自己定义的占位符，不是平台的真实工作区ID。

```mermaid
sequenceDiagram
    participant B as 浏览器
    participant R as reviewdeck登录中间件
    participant L as SessionRelay
    participant A as NapPlatform.agentOf
    participant P as 平台
    B->>R: POST /api/app/nap/workspaces/me/chat + Cookie
    R->>R: 验证Cookie得到本地User
    R->>L: handle(request,user)
    L->>A: resolve(user,me)
    A-->>L: 用户NapClient和真实ws-8
    L->>P: POST /api/workspaces/ws-8/chat + 用户Bearer
    P-->>L: SSE响应
    L-->>B: 持续转发事件
```

`resolve` 的输入是已认证用户上下文和浏览器工作区key，输出是客户端加真实工作区。reviewdeck 根本不使用这个key，只根据用户取自己的 reviewer，所以把 `me` 改成别的字符串也不会换成其他人的工作区。

`resolve` 不是平台登录函数；到它执行时，应用应已完成浏览器认证。它也不是完整资源授权替代品，具体 session 仍由平台检查。

## 3. SDK里的三个对象如何协作

AppClient 管应用协议：创建用户、配置和代用户 token。NapClient 管用户态请求：加 Bearer、发 REST 或返回原始 Response。SessionRelay 管面向UI的固定路由集合：解析路径、绑定workspace、转发。

```typescript
// 用一条请求串起三者，教学伪代码
const apps = new AppClient(applicationConfig)
const relay = createSessionRelay({
  basePath: '/api/app/nap',
  async resolve(user) {
    const agent = await apps.ensureAgent(user.id, 'reviewer')
    return {workspaceId: agent.workspace_id, client: apps.as(user.id)}
  }
})
// 此简化省略reviewdeck的provision与缓存；真实逻辑由agentOf承担
```

为什么不只提供一个 `platform.chat(userId,text)`？因为页面还需要历史、排队、图片、重连、问题和中断。统一的relay保证这些操作使用同一套身份绑定，避免发送消息安全、读取图片却忘记检查身份的分散实现。

## 4. SDK如何处理新会话与流

第一次发消息还没有 session_id。如果配置了 `onTurn`，relay 无法在发送前就通知应用“会话ID是什么”，它需要从平台返回的 `session.started` 事件里得到ID。

```mermaid
flowchart TD
    Q[转发chat请求成功] --> H{是否配置onTurn?}
    H -->|否| P[直接转发响应流]
    H -->|是| S{请求已有session_id?}
    S -->|是| N[通知已有会话的onTurn]
    N --> P
    S -->|否| T[复制响应流为两支]
    T --> UI[一支持续返回页面]
    T --> W[另一支观察session.started]
    W --> ID[获得session_id后通知onTurn]
```

`onTurn` 不是“模型已完成工作”的钩子。它是“请求送出且会话确定”的通知，异常只记日志。业务不能用它作为生成任务成功依据。reviewdeck 当前的 relay 没配置这个钩子，而是通过 MCP工具记录创建review时的可信会话关联。

## 5. relay 不只是原样代理

历史消息里的图片 URL 原本指向平台 `/api/workspaces/.../image`。浏览器没有平台 token，不能直接使用这个 URL。relay 会把历史中的存储图片地址重写到自己的路由，再由后端读取图片并返回安全的图片类型。

chat和pending请求有消息体大小检查；SSE响应设置不缓冲标志。固定路由集合以外的请求返回404，避免它变成任意平台API的开放转发器。

这里也要精确：它不是透明复制所有响应头。实现保留必要的状态、内容类型和body，对图片/SSE做专门处理。其消息体限制也不能笼统解释成所有路由都有同样限额。

## 6. reviewdeck另外自己写了哪些API

会话列表不是由relay提供：reviewdeck用 `NapClient.listSessions` 读取后过滤 `caller_agent`，再返回自己的列表结构。Composer需要的commands/skills，也是reviewdeck额外提供的窄代理。

因此使用SDK不是“挂一个通配路由就整个产品完成”。应用仍选择哪些平台能力呈现给用户，并补齐相应API。

## 7. 对 media 的接入选择

server-sdk是TypeScript库。Go服务不能直接import它。可以增加受控TypeScript BFF复用SDK，或者在Go写同等协议适配器。选择要看部署成本和现有会话入口，而不能假装语言差异不存在。

无论采用哪种方式，都应保证身份来自登录上下文、工作区在后端固定、代理路由有边界、流可取消。具体实现方案在对应实施篇中展开。

下面用接口签名与路由表检查每一步输入输出。

## 平台接口：SessionRelay 的扩展点

```typescript
interface SessionRelayOptions<Context> {
  basePath: string
  resolve(ctx: Context, browserWorkspaceKey: string): Promise<
    {client: NapClient, workspaceId: string} | Response
  >
  checkMessage?(rawBody: string): string | undefined
  maxBodyBytes?: number // 默认20 MiB，作用于chat和pending消息读取
  onTurn?(ctx, event: {sessionId, message, isNew}): void | Promise<void>
}
interface SessionRelay<Context> {
  handle(request: Request, ctx: Context): Promise<Response>
}

// reviewdeck 实际只提供 basePath 和 resolve
const relay = createSessionRelay<User>({
  basePath: '/api/app/nap',
  resolve: user => nap.agentOf(user) // 不使用浏览器传来的workspace key
})
app.all('*', ctx => relay.handle(ctx.request, ctx.user))
```

SDK 的 `onTurn` 是“请求已送出/新会话已识别”通知，不是 Turn 完成事件。新会话通过复制 SSE 流、观察 `session.started` 得到 ID；该钩子异常仅记录日志。reviewdeck 此处未使用它，不能把它描述成可靠任务回调机制。

```typescript
// relay 内部流程（伪代码）
async function handle(req, ctx) {
  const route = matchKnownMethodAndPath(req)
  if (!route) return HTTP_404
  const target = await options.resolve(ctx, route.workspaceKey)
  if (target instanceof Response) return target
  // 路由固定生成平台path，不是直接拼接任意用户URL
  const platformPath = route.toPlatformPath(target.workspaceId)
  const response = await target.client.forward(req.method, platformPath, {
    body: route.checkedBody(req), signal: route.streaming ? req.signal : undefined
  })
  return relayStatusContentTypeAndBody(response)
}
```

| 浏览器接口后缀 | 中继后的作用 |
| --- | --- |
| `workspaces/me/chat` | 绑定真实 workspace，启动并流式读取 Turn |
| `workspaces/me/messages?session_id=...` | 读取历史并重写图片地址到中继 |
| `sessions/:sid/pending` | 保存/删除排队消息 |
| `sessions/:sid/interrupt` | 中断会话 |
| `_proxy/agent/me/cp-reconnect` | 重新接入正在运行的 Turn |
| `pending-question` / `respond` | 获取问题和提交回答 |

relay 不提供任意平台 API；reviewdeck 额外实现 commands/skills 两个 GET 代理。聊天列表则通过自己的 `/api/app/chats` 实现。SDK 的 `NapClient.deleteSession` 存在，不等于 relay 支持 DELETE session；当前 relay 没有这条路由，reviewdeck UI 也禁用删除。

## 源码定位与阅读方法

- [平台源码](/home/tao/code/github/agent-platform/packages/server-sdk/src/session-relay.ts)
- [reviewdeck 对照](/home/tao/code/github/reviewdeck/src/service/routes/nap-relay.ts)
- [media_agent 对照](/home/tao/code/github/media_agent/media_workflow/biz/shared/client/control.go)
- [平台进一步阅读：packages/server-sdk/src/session-relay.ts](/home/tao/code/github/agent-platform/packages/server-sdk/src/session-relay.ts)

先沿本文场景定位入口函数，再看被调用的身份、存储与状态处理；伪代码中解释性辅助函数不是SDK新增接口。本文为静态分析，未运行跨服务集成测试。

[对应media_agent实施方案](../实现/005_ServerSDK与会话中继.md)
