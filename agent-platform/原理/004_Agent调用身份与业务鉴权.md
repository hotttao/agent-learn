# 004 Agent 的身份被证明之后，业务服务为何还必须鉴权

## 1. 一个会出错的直觉

小明的 Agent 请求“提交视频生成任务”。平台证明这个调用确实来自小明的工作区，于是业务服务立刻执行。听起来合理，但还缺少关键问题：它提交的素材属于谁？工作流是否允许执行？它是否有使用该账号的权限？

签名证明来源，不能替业务系统回答这些问题。002 解释用户如何一路映射回来；本篇从业务服务收到请求开始，解释怎样将可信来源转成有限的业务权限。

## 2. 先分清四个不同事实

| 事实 | 本例 | 谁知道 |
| --- | --- | --- |
| 业务用户 | 小明 | 业务用户数据库及平台externalId映射 |
| 执行动作的Agent | 小明的媒体助手 | 应用维护的Agent与workspace关联 |
| 发起位置 | ws-8 / session-3 | 平台签名Caller |
| 允许的操作 | 对素材m-5提交workflow-w-2 | 业务授权系统 |

Caller 提供第三项并关联第一项，但没有直接提供完整第二、第四项。特别是 media 的 ActorID、OrganizationID、CredentialID，不能因为平台 JWT 没有这些字段就随便补成管理员或默认组织。

## 3. reviewdeck 实际怎么接收两类调用者

reviewdeck 既可以被自己托管在平台上的 Agent 调用，也可以被外部 OAuth MCP 客户端调用。因此认证入口分两条路径。

```mermaid
flowchart TD
    R[收到/mcp请求] --> C{已配置CallerVerifier且存在Caller头?}
    C -->|是| V[用平台公钥验证Caller]
    V --> E{验证成功且externalId存在?}
    E -->|否| U[401，不回退OAuth]
    E -->|是| P[设置userId和可信caller上下文]
    C -->|否| O[验证reviewdeck OAuth Bearer]
    O --> OQ{验证成功?}
    OQ -->|否| U
    OQ -->|是| OP[设置OAuth用户上下文]
    P --> T[建立MCP工具请求上下文]
    OP --> T
```

有平台声明却验证失败时不回退，是为了防止错误声明被另一套凭证掩盖。只有确实选择旧 OAuth 分支时，才使用旧客户端身份逻辑。

## 4. 为什么验证 JWT 需要多个条件

签名正确只说明有人持有对应私钥，还需要确认这张证明是给本服务的、没有过期、包含可解释的字段。

验证器先看 token 的算法与 key ID，再取配置平台的公钥。它不会信任 token 自己提供的任意公钥地址。未知 key ID 时会有限速地刷新公钥集合，以适应平台换 key，同时避免每个伪造请求都触发下载。

之后检查 audience 是否等于当前应用 ID。假设 token 的 aud 是另一个应用，即使签名由同一平台生成，reviewdeck 也拒绝。最后检查 exp 和必要字段，再把字段映射为 Caller 对象。

```mermaid
flowchart TD
    T[JWT字符串] --> F{格式/alg/kid符合预期?}
    F -->|否| N[拒绝]
    F -->|是| K[从固定平台JWKS缓存取公钥]
    K --> S{签名正确?}
    S -->|否| N
    S -->|是| A{aud等于本应用?}
    A -->|否| N
    A -->|是| X{exp和字段类型通过?}
    X -->|否| N
    X -->|是| C[返回Caller，不自动返回业务权限]
```

当前实现没有承诺 JWT 只能用一次。五分钟内的有效声明不应被理解为“单次操作授权票据”。对于产生昂贵任务的接口，还需要业务幂等和适当的委托限制。

## 5. reviewdeck 怎样把身份传到数据层

MCP transport 从认证上下文取 userId 和 caller，把它们交给 `registerTools`。创建审阅时，工具把 userId 和可信会话位置保存进 review记录。以后用户提交时，服务知道回调到哪里。

```typescript
// reviewdeck数据流的教学伪代码
const requestIdentity = authenticateMcp(request)
const toolContext = {
  userId: requestIdentity.userId,
  agentWorkspaceId: requestIdentity.caller?.workspaceId,
  agentSessionId: requestIdentity.caller
      ? requestIdentity.caller.sessionId : request.header('x-session-id')
}
const review = buildReviewRecord(args, toolContext)
await storage.saveSession(review)
```

这里的三元条件不能改成 `caller.sessionId ?? 普通请求头`：平台 Caller 存在但 sessionId 缺失时，不能把未签名的头补成平台可信会话。真实代码区分了这两种来源。

这段代码只是展示身份如何流入业务记录，并不证明每个工具的对象级权限都完整。不能因为上游有验签就跳过对具体工具的数据归属审查。

## 6. media 的现有委托机制为什么比Caller信息更多

media 的 `mcpdelegation` 已定义 Principal 和 Grant。Principal 包含 UserID、ActorID、CredentialID、OrganizationID、WorkspaceID；Grant 还包含 Audience、Operation、Method、ArgumentsDigest、Presenter、CallID 等字段。

这些字段是为另一个问题设计的：不仅知道谁来了，还要约束“某个可信适配器，为这次调用，可以执行哪种操作”。`ArgumentsDigest` 表达参数绑定，`Operation` 可映射到允许的HTTP路径。声明的准确校验以现有实现为准，不能仅复制类型就认为完成了安全设计。

```mermaid
flowchart LR
    N[NAP Caller] --> V[验证平台来源]
    V --> M[查本地用户和Agent绑定]
    M --> A[查询当前业务授权]
    A --> G[按现有协议生成有限委托]
    G --> API[业务API再次验证委托和资源权限]
```

这个图是 media 接入建议，不是 reviewdeck 已有实现。重要的是保留层次：Caller 是外部来源证明；media Grant 是内部操作委托；资源策略负责数据权限。

## 7. 用具体越权请求检验设计

若小明传了小红的素材 ID，Caller 仍然可能完全有效。正确处理不是“验签失败”，而是找到小明主体后，资源策略判断他不能使用这份素材。

若把 `jobs_get` 的调用转换为 `POST /jobs`，身份可能有效，但操作映射必须拒绝。media_workflow 的 `mcp_access/routes.go` 正是在做这种封闭映射，不应在迁移时删除。

若授权服务不可用，不能把“查不到”解释成允许。已有 middleware 对委托授权不可用区分为服务错误，是需要保留的语义。

下面给出 CallerVerifier 契约及 reviewdeck 的真实分支，便于逐项对照。

## 平台接口：CallerVerifier 的实际契约

```typescript
interface Caller {
  userId: string       // 平台用户ID：JWT sub
  externalId?: string  // 应用用户ID：JWT ext
  workspaceId: string
  sessionId?: string
}
interface CallerVerifier {
  verify(requestOrHeaders): Promise<Caller | null>
}
// 简化自 SDK；网络/解析中的部分异常仍可能抛出，由调用方捕获
async function verify(req) {
  const token = req.headers['X-Platform-Caller']
  if (!token) return null
  const {header, payload, signature, signedBytes} = parseJwt(token)
  if (header.alg !== 'ES256' || typeof header.kid !== 'string') return null
  const key = await cachedJwksKey(header.kid)
  if (!key || !verifyECDSA(key, signedBytes, signature)) return null
  if (payload.aud !== configuredClientId) return null
  if (typeof payload.exp !== 'number' || payload.exp + 30 < nowSeconds()) return null
  if (typeof payload.sub !== 'string' || typeof payload.workspace_id !== 'string')
    return null
  return mapClaims(payload)
}
```

公钥从配置的 baseUrl 获取，未知 kid 最多约每分钟触发一次刷新。这里描述的是当前代码，不把 `iss/nbf/iat` 检查虚构为 SDK 已有能力。签名端生成五分钟有效期；验证端实际检查的是 exp 并容忍30秒时钟偏差。

```typescript
// reviewdeck /mcp 中间件的分支顺序
async function authenticateMcp(ctx, next) {
  if (!callers || !ctx.request.header('X-Platform-Caller'))
    return authenticateLegacyOAuth(ctx, next)

  const caller = await callers.verify(ctx.request).catch(() => null)
  if (!caller?.externalId) return HTTP_401
  ctx.userId = caller.externalId
  ctx.caller = caller
  return next()
}
```

有验证器且声明存在时，验签失败不会退回 OAuth。没有配置验证器时，代码走旧 OAuth 路径。这比笼统地说“任何坏声明都不降级”更准确。

身份验证后仍要做业务授权。`CallerVerifier` 没有 `canReadReview/canSubmitJob`，也没有 media 的工具 operation scopes；这些不能从有效签名推导出来。

## 源码定位与阅读方法

- [平台源码](/home/tao/code/github/agent-platform/control-plane/src/services/caller-assertion.ts)
- [reviewdeck 对照](/home/tao/code/github/reviewdeck/src/service/auth/middleware.ts)
- [media_agent 对照](/home/tao/code/github/media_agent/media_workflow/biz/policy/mcp_access/routes.go)
- [平台进一步阅读：packages/server-sdk/src/caller.ts](/home/tao/code/github/agent-platform/packages/server-sdk/src/caller.ts)

先沿本文场景定位入口函数，再看被调用的身份、存储与状态处理；伪代码中解释性辅助函数不是SDK新增接口。本文为静态分析，未运行跨服务集成测试。

[对应media_agent实施方案](../实现/004_Agent调用身份与业务鉴权.md)
