# 004 Agent调用身份与业务鉴权：media_agent 实施方案

本文是建议实施设计，未修改或部署media_agent业务代码。下方新增接口、数据结构与辅助函数均为伪代码，不表示当前仓库已经实现。

先读[对应原理](../原理/004_Agent调用身份与业务鉴权.md)，理解平台实际行为后再实施。

## 1. 目标：把NAP来源证明转换成media已经理解的有限授权

现有mcpdelegation并不是重复的JWT封装。它表达Actor、组织、凭证、操作、参数摘要和可信呈递方等事实。NAP Caller只带用户与调用位置，两者不能直接替换。

本方案新增身份桥接，继续使用现有业务授权路径。具体存储和服务边界尚需在业务仓库实施时设计，本文不声称已有桥接服务。

## 2. 一次jobs_submit如何通过三层检查

```mermaid
sequenceDiagram
    participant P as 平台代理
    participant G as media接入层
    participant A as 身份与授权服务
    participant W as media_workflow
    P->>G: Caller + jobs_submit参数
    G->>G: 校验签名/aud/exp
    G->>A: externalId和workspace查有效主体
    G->>A: 检查操作及业务资源授权
    A-->>G: 允许的有限委托事实
    G->>W: 已有内部委托 + 固定路由请求
    W->>W: 校验委托、operation映射及资源策略
    W-->>G: job_id
```

第一层证明来源；第二层确定当前权限；第三层让真正持有资源的服务再次执行其策略。将第二层省略并拼接一个默认Actor，会破坏现有权限模型。

## 3. 设计一个显式转换接口

```go
// 设计伪代码：不是已存在API，返回值使用本地权威事实填充。
func AdmitNapCall(ctx, verifiedCaller, operation, arguments) (Grant, error) {
    user := identities.RequireActiveUser(verifiedCaller.ExternalID)
    binding := agents.RequireWorkspaceBinding(verifiedCaller.WorkspaceID, user.ID)
    principal := authority.ResolveCurrentPrincipal(user, binding)
    authority.RequireOperation(principal, operation, arguments)
    return delegation.Issue(principal, {
        Operation: operation,
        ArgumentsDigest: CanonicalArgumentsDigest(arguments),
        CallID: NewCallID(),
        Audience: FixedTargetFor(operation),
        Presenter: ThisTrustedAdapter,
    })
}
```

伪代码中的Issue必须遵循现有Grant完整字段和有效期约束，不能仅按示例省略字段落地。ArgumentsDigest要采用已有一致的规范化算法，避免两个服务序列化不同造成误拒绝或绕过。

## 4. 禁止用字符串猜测Actor

平台workspaceId不能直接变成 `Agent:<workspaceId>` 并获得本地Agent权限，除非已存在可信注册关系。CredentialID同样不能用任意随机值填补；它需要可审计、可撤销的真实授权来源。

现有Principal对kind、ActorID和WorkspaceID有结构约束。认证入口还应把已验证上下文放进request context，业务handler不要反复读取可伪造的原始头。

## 5. 用反例验证，而非只跑成功请求

有效Caller + 不属于用户的工作流：资源策略拒绝。有效Caller + 修改operation对应的HTTP路径：routes.Allowed拒绝。正确操作 + 参数被中途改动：摘要绑定校验拒绝。授权服务失联：返回不可用，不转成普通用户继续执行。

记录审计时包含业务用户、Actor、组织、workspace/session、operation、call_id和业务job_id；不记录原始token。回滚禁用NAP桥接入口，不削弱现有委托验证逻辑。

## 改造定位与证据

- [平台源码](/home/tao/code/github/agent-platform/control-plane/src/services/caller-assertion.ts)
- [reviewdeck 对照](/home/tao/code/github/reviewdeck/src/service/auth/middleware.ts)
- [media_agent 对照](/home/tao/code/github/media_agent/media_workflow/biz/policy/mcp_access/routes.go)


- [media委托契约](/home/tao/code/github/media_agent/hertz_infra/authn/mcpdelegation/delegation.go)
- [操作到路由映射](/home/tao/code/github/media_agent/media_workflow/biz/policy/mcp_access/routes.go)
