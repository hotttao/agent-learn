# 005 ServerSDK与会话中继：media_agent 实施方案

本文是建议实施设计，未修改或部署media_agent业务代码。下方新增接口、数据结构与辅助函数均为伪代码，不表示当前仓库已经实现。

先读[对应原理](../原理/005_ServerSDK与会话中继.md)，理解平台实际行为后再实施。

## 1. 目标：用一组固定会话接口服务媒体聊天页面

前端只应该访问自己的业务后端。后端认证用户，选择允许的Agent，固定workspace，再调用平台。第一阶段实现历史、chat、重连、中断；之后加pending和问答，避免一开始暴露全部平台API。

## 2. 选择实现方式并固定契约

TypeScript BFF可以直接复用createSessionRelay；Go后端需要等价适配。建议先以SDK路由作为兼容基准写清API契约，再根据现有部署架构选择实现。不要因为SDK有request方法就开放任意path代理。

```typescript
// 采用TypeScript BFF时的设计示例
const relay = createSessionRelay({
  basePath: '/api/media/nap',
  async resolve(ctx, agentKey) {
    const user = ctx.authenticatedUser
    const agentName = await allowedAgentKey(user, agentKey)
    return resolveMediaAgent(user, agentName)
  },
  checkMessage(raw) { return validateMessagePolicy(raw) },
  maxBodyBytes: configuredMessageLimit
})
```

allowedAgentKey只接受明确注册的Agent key，不接受真实workspace ID或任意URL。validateMessagePolicy是应用新增策略；SDK提供钩子，但不替应用决定图片数量和业务限制。

## 3. Go实现时需要保留什么语义

```go
// 设计流程，RouteSpec是白名单配置，不是任意URL模板。
func HandleSession(req, authenticatedUser) Response {
    route := MatchAllowedSessionRoute(req.Method, req.Path)
    if route == nil { return NotFound() }
    binding := ResolveAllowedAgent(authenticatedUser, route.AgentKey)
    token := UserToken(authenticatedUser.ID)
    upstream := BuildFixedPlatformPath(route, binding.WorkspaceID)
    return ForwardWithRouteSpecificBodyAndStreamingRules(req, upstream, token)
}
```

历史消息里的存储图片地址要重写为本服务地址。SSE不能全量缓冲，客户端取消应传播到上游读连接。消息体大小、错误状态、图片Content-Type处理需与期望UI契约一致。

```mermaid
flowchart TD
    R[会话请求] --> AUTH[已有业务认证]
    AUTH --> ROUTE[匹配固定路由]
    ROUTE --> B[根据用户和Agent key解析workspace]
    B --> F[补用户Bearer并转发]
    F --> TYPE{响应类型}
    TYPE -->|历史JSON| IMG[重写图片地址]
    TYPE -->|SSE| STREAM[立即流式转发]
    TYPE -->|错误| ERR[保留可解释错误状态]
```

## 4. 回调钩子不能承担可靠业务记录

如果使用onTurn保存聊天索引，它的失败只会记录日志。需要可靠关联的业务任务应在工具提交事务中保存workspace/session。不要把“观察到session.started”当成任务已创建，更不要把它当成Turn结束。

## 5. 验收矩阵

测试用户A替换workspace key、伪造其他session、超过消息限额、SSE中断、图片读取和未知路由。测试刷新时只重连不重复发chat。检查平台401/403/409能否让UI区分登录失效、无权与会话忙碌。

仅在这些契约通过后开放Composer额外功能。回滚BFF新路由时保留业务任务查询，避免把聊天入口故障扩散到媒体任务页面。

## 改造定位与证据

- [平台源码](/home/tao/code/github/agent-platform/packages/server-sdk/src/session-relay.ts)
- [reviewdeck 对照](/home/tao/code/github/reviewdeck/src/service/routes/nap-relay.ts)
- [media_agent 对照](/home/tao/code/github/media_agent/media_workflow/biz/shared/client/control.go)


- [relay固定路由](/home/tao/code/github/agent-platform/packages/server-sdk/src/session-relay.ts)
