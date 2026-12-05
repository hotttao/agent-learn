# Workspace 的身份、共享与调用

理解 Workspace 权限，先看请求从哪里进来。**用户打开 Workspace** 时，平台查所有权和团队共享。**Agent 用 `call_agent` 委派任务**时，平台以调用方 Workspace 的所有者为身份，按目标的 `slug` 和 `visibility` 查找。**Application 代表用户接入平台**时，先用应用凭证管理用户与实例，再用用户凭证访问 Workspace。[用户访问][access] · [Agent 目标解析][slug] · [应用身份][app-auth]

[查看数据关系图和三条请求时序](./0001_workspace.html)

## 1. 核心概念

| 概念 | 含义 | 对应数据 |
| --- | --- | --- |
| 用户 | 平台识别的账号。用户请求认证后的 `sub` 对应用户 ID | `users.id` |
| Workspace | Agent 的运行空间，包含运行配置，承载多条会话。每个普通 Workspace 有一个所有者 | `workspaces.user_id`；会话通过 `sessions.workspace_id` 归属 |
| Team | 平台用户的长期分组。成员资格可以用于多项资源授权。Teamwork 的任务参与者在另一套数据模型中，作用域是单个任务 | `teams`、`team_members(team_id, user_id, role)` |
| Workspace 共享 | 所有者把**已有的 Workspace**授权给一个 Team 的成员使用和管理。多名成员访问的是同一个实例 | `workspace_team_shares(workspace_id, team_id, created_by)` |
| Agent 可见性 | 通过 `call_agent` 按名称查找目标时的规则。名称用 `slug` 表示，同一所有者下唯一 | `workspaces.slug`、`workspaces.visibility` |
| Application | 注册到平台的业务应用。应用后端可以创建自己管理的用户，并按用户创建 Agent 实例 | `oauth_clients`、`user_identities`、`app_agents`、`app_workspaces` |

[Workspace 与会话][workspace] · [会话外键][session] · [Team 边界][team] · [共享表][share] · [slug 唯一索引][slug-index] · [应用用户][managed] · [应用实例][instances]

**认证**确定请求方是谁。用户 API 可以从登录 Cookie 或平台签发的用户 Bearer JWT 识别用户，也支持按创建者身份识别 Service Token。`/mcp` 用 Workspace token 识别运行中的调用方。`/apps/v1/*` 用应用的 ID 和密钥识别应用。**授权**再根据入口，判断该身份能否访问目标。Workspace ID、用户名和 slug 用来指明目标。[用户认证][user-auth] · [Workspace 认证][mcp] · [应用认证][app-auth]

## 2. 用户访问 Workspace：所有权与团队共享

先看两条关系：

- **用户属于 Team。** `team_members` 把 `user_id` 连到 `team_id`。其中的 `role` 用于团队成员管理。
- **Workspace 共享给 Team。** `workspace_team_shares` 把 `workspace_id` 连到 `team_id`。联合主键是这两个 ID，一条记录代表该 Team 获得此 Workspace 的协作权限。访问查询只看成员关系是否存在，团队管理员和普通成员获得相同的共享访问权限。[成员管理][team-admin] · [共享表][share] · [授权查询][join]

以 Alice 拥有 Workspace `W`、Bob 属于 Team `T` 为例：

1. **授予权限。** Alice 调用 `PUT /api/workspaces/W/team-shares/T`。服务端验证 Alice 拥有 `W` 且加入了 `T`，然后写入共享记录 `(W,T)`。
2. **使用权限。** Bob 登录后请求 `POST /api/workspaces/W/chat`。平台取得 Bob 的用户 ID，再调用 `canAccessWorkspace`。所有者可直接通过。Bob 则依靠两条可连接的记录通过，即共享 `(W,T)` 和成员关系 `(T,Bob)`。
3. **执行聊天。** 用户消息记录 Bob 为作者，Agent 按 Workspace 所有者 Alice 解析凭证、模型供应商和用量。
4. **撤销权限。** 移除共享或 Bob 的成员关系后，后续请求失去这条授权。若 Bob 另有匹配的 Team 授权，他仍可访问。所有者退出 Team 时，平台也会撤销其 Workspace 对该 Team 的共享。[共享入口][grant] · [访问判断][access] · [聊天入口][chat] · [消息作者][message] · [撤销共享][revoke] · [成员移除][leave]

共享成员可聊天、读已有会话和文件、改配置及启停 Workspace。删除、转移、修改可见性、另存为模板以及管理共享属于所有者权限。共享接口只有目标 Team，没有单独的仅聊天档位。系统 Workspace 有平台管理员特例。[权限定义][access] · [共享接口][grant]

## 3. Agent 调用 Agent：Workspace 身份与可见性

`call_agent` 处理的是运行中的 Workspace 发出的工具请求。控制面验证 Bearer Workspace token，并要求 token 绑定的 Workspace 与 `X-Workspace-ID` 一致。工具读取调用方的 `workspaces.user_id`，再解析目标。比如 Bob 在 Alice 共享的 Workspace 里聊天，该 Workspace 发起委派时仍以 Alice 为所有者。[凭证查询][token] · [MCP 认证][mcp] · [调用方身份][handler]

| 目标的 `visibility` | 裸名 `slug` | 全名 `username/slug` |
| --- | --- | --- |
| `private`（普通创建默认值） | 无法解析 | 无法解析 |
| `user` | 可以解析到同一所有者的目标 | 无法解析 |
| `public` | 可以解析到同一所有者的目标 | 可以解析到指定用户名下的目标，范围是当前平台实例 |

裸名总是在调用方所有者名下查找。全名总是要求 `public`，即使写的是调用方自己的用户名。聊天里的 `@agent/` 是引用前缀，工具收到的是后面的地址。找到目标后，工具还检查目标在运行且与调用方不同。[数据库默认值][workspace] · [目标查询与补全][slug] · [工具参数][mention] · [执行条件][handler]

例如 `W` 是 Alice 的私有 Workspace，slug 为 `writer`，同时共享给 Bob 所在的 Team。Bob 可以直接打开 `W`。Bob 自己名下的 Agent 调 `call_agent("alice/writer")` 时，查询要求 `W` 为 `public`，所以找不到目标。反过来，公开的 Workspace 可被另一个 Agent 调用，用户要打开该 Workspace 或读它的会话，仍需通过所有权或共享检查。[目标查询][slug] · [会话读取][read] · [直接访问][access]

## 4. 应用接入：用应用身份开户，用用户身份访问

Application 用来接入业务后端，Team 用来组织用户和授予资源权限。注册 Application 时，平台创建一个关联的默认 Team。应用管理的用户会加入该 Team。应用还可管理自己的分组。应用用户和普通 NAP 账号分别识别，业务侧的员工号等外部 ID 通过 `user_identities` 映射到应用托管的 `user_id`。同一个人使用两个应用时，可以对应不同的平台账号。[应用及默认 Team][app-team] · [应用分组][groups] · [托管身份][managed]

一次从业务页面发起的聊天可按以下方式进行：

1. **应用识别用户。** 人登录业务应用。业务后端识别当前用户，决定其业务访问权限。后端用应用凭证调用 `PUT /apps/v1/users/{external_id}`，创建或更新这个用户在平台上的身份。
2. **平台定位实例。** 后端调用 `PUT /apps/v1/users/{external_id}/agents/{agent}`。平台按「应用、用户、Agent 名称」查找实例。第一次从 Agent 的模板创建 Workspace，后续请求复用它。Workspace 的所有者是这个应用用户。
3. **切换凭证。** 后端向 `/apps/v1/users/{external_id}/token` 领取短期用户 Bearer token，再代表该用户调用 `POST /api/workspaces/{id}/chat`。聊天入口回到第 2 节的所有权与共享规则。每人领取自己的实例时，通常由所有权直接放行。[用户开户][upsert] · [实例接口][ensure] · [实例归属][instances] · [用户 token][issue] · [聊天入口][chat]

同一 Application 的用户可以使用同一份 Agent 定义，每人拥有各自的 Workspace。加入默认 Team 只建立成员关系，共享 Workspace 仍须建立独立的授权记录。应用规格里的 `calls` 会让目标实例获得 slug 和 `user` 可见性，随后按第 3 节查找，只在同一所有者名下解析裸名。[实例创建与可见性][runtime] · [应用规格 calls][calls] · [共享查询][join]

[access]: https://github.com/neutree-ai/agent-platform/blob/3d1aee8213698ba5cbae47de581f00ca0f42d761/control-plane/src/lib/workspace-access.ts#L1-L37
[workspace]: https://github.com/neutree-ai/agent-platform/blob/3d1aee8213698ba5cbae47de581f00ca0f42d761/control-plane/migrations/001_init.sql#L113-L126
[session]: https://github.com/neutree-ai/agent-platform/blob/3d1aee8213698ba5cbae47de581f00ca0f42d761/control-plane/migrations/001_init.sql#L2683-L2687
[team]: https://github.com/neutree-ai/agent-platform/blob/3d1aee8213698ba5cbae47de581f00ca0f42d761/control-plane/migrations/001_init.sql#L844-L864
[team-admin]: https://github.com/neutree-ai/agent-platform/blob/3d1aee8213698ba5cbae47de581f00ca0f42d761/control-plane/src/routes/teams.ts#L278-L296
[share]: https://github.com/neutree-ai/agent-platform/blob/3d1aee8213698ba5cbae47de581f00ca0f42d761/control-plane/migrations/146_workspace_team_shares.sql#L1-L26
[slug-index]: https://github.com/neutree-ai/agent-platform/blob/3d1aee8213698ba5cbae47de581f00ca0f42d761/control-plane/migrations/001_init.sql#L2153-L2156
[user-auth]: https://github.com/neutree-ai/agent-platform/blob/3d1aee8213698ba5cbae47de581f00ca0f42d761/control-plane/src/app.ts#L226-L279
[grant]: https://github.com/neutree-ai/agent-platform/blob/3d1aee8213698ba5cbae47de581f00ca0f42d761/control-plane/src/routes/workspaces/team-shares.ts#L87-L101
[join]: https://github.com/neutree-ai/agent-platform/blob/3d1aee8213698ba5cbae47de581f00ca0f42d761/control-plane/src/services/db/workspace-shares.ts#L61-L75
[chat]: https://github.com/neutree-ai/agent-platform/blob/3d1aee8213698ba5cbae47de581f00ca0f42d761/control-plane/src/routes/workspaces/chat.ts#L147-L164
[read]: https://github.com/neutree-ai/agent-platform/blob/3d1aee8213698ba5cbae47de581f00ca0f42d761/control-plane/src/routes/workspaces/read.ts#L219-L227
[message]: https://github.com/neutree-ai/agent-platform/blob/3d1aee8213698ba5cbae47de581f00ca0f42d761/control-plane/src/services/chat/executeChat.ts#L212-L223
[revoke]: https://github.com/neutree-ai/agent-platform/blob/3d1aee8213698ba5cbae47de581f00ca0f42d761/control-plane/src/routes/workspaces/team-shares.ts#L104-L133
[leave]: https://github.com/neutree-ai/agent-platform/blob/3d1aee8213698ba5cbae47de581f00ca0f42d761/control-plane/src/services/db/teams.ts#L189-L199
[token]: https://github.com/neutree-ai/agent-platform/blob/3d1aee8213698ba5cbae47de581f00ca0f42d761/control-plane/src/services/db/workspace-tokens.ts#L59-L70
[mcp]: https://github.com/neutree-ai/agent-platform/blob/3d1aee8213698ba5cbae47de581f00ca0f42d761/control-plane/src/mcp/server.ts#L32-L53
[slug]: https://github.com/neutree-ai/agent-platform/blob/3d1aee8213698ba5cbae47de581f00ca0f42d761/control-plane/src/services/db/workspaces.ts#L230-L271
[handler]: https://github.com/neutree-ai/agent-platform/blob/3d1aee8213698ba5cbae47de581f00ca0f42d761/control-plane/src/mcp/tools/agent.ts#L661-L688
[mention]: https://github.com/neutree-ai/agent-platform/blob/3d1aee8213698ba5cbae47de581f00ca0f42d761/control-plane/src/mcp/tools/agent.ts#L615-L625
[app-auth]: https://github.com/neutree-ai/agent-platform/blob/3d1aee8213698ba5cbae47de581f00ca0f42d761/control-plane/src/middleware/app-auth.ts#L1-L33
[managed]: https://github.com/neutree-ai/agent-platform/blob/3d1aee8213698ba5cbae47de581f00ca0f42d761/control-plane/migrations/149_app_managed_users.sql#L1-L15
[app-team]: https://github.com/neutree-ai/agent-platform/blob/3d1aee8213698ba5cbae47de581f00ca0f42d761/control-plane/src/services/db/app-users.ts#L72-L112
[groups]: https://github.com/neutree-ai/agent-platform/blob/3d1aee8213698ba5cbae47de581f00ca0f42d761/control-plane/src/routes/apps.ts#L215-L225
[instances]: https://github.com/neutree-ai/agent-platform/blob/3d1aee8213698ba5cbae47de581f00ca0f42d761/control-plane/migrations/155_app_workspaces.sql#L1-L19
[upsert]: https://github.com/neutree-ai/agent-platform/blob/3d1aee8213698ba5cbae47de581f00ca0f42d761/control-plane/src/routes/apps.ts#L88-L137
[ensure]: https://github.com/neutree-ai/agent-platform/blob/3d1aee8213698ba5cbae47de581f00ca0f42d761/control-plane/src/routes/apps.ts#L927-L967
[issue]: https://github.com/neutree-ai/agent-platform/blob/3d1aee8213698ba5cbae47de581f00ca0f42d761/control-plane/src/routes/apps.ts#L178-L213
[runtime]: https://github.com/neutree-ai/agent-platform/blob/3d1aee8213698ba5cbae47de581f00ca0f42d761/control-plane/src/services/app-spec/workspaces.ts#L111-L162
[calls]: https://github.com/neutree-ai/agent-platform/blob/3d1aee8213698ba5cbae47de581f00ca0f42d761/packages/server-sdk/README.md#L54-L77
