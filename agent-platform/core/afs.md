# AFS：从创建共享目录到 child agent 读取文件

假设同一个用户在同一个 AFS 环境里运行两个 Workspace。父 Agent `planner` 要把需求文件交给子 Agent `reviewer`。两者可以在不同 Kubernetes 节点上，但 sidecar 要能访问同一份后端存储。

```text
planner   share_folder(name="requirements")
planner   写入 /mnt/afs/requirements/spec.md
planner   grant_access(name="requirements", slug="reviewer")  # 默认只读
planner   call_agent(slug="reviewer", prompt="阅读 /mnt/afs/requirements/spec.md 并给出评审意见")
reviewer  cat /mnt/afs/requirements/spec.md
```

Agent 看到的是本地路径。控制面用 `afs_shares` 保存平台分享 ID、所有者、名称、AFS 目录 ID 和目录凭据，用 `afs_share_members` 保存每个 Workspace 的挂载名和读写权限。AFS controller 维护目录、存储后端和挂载会话的元数据，Linux 内核把已挂载目录的文件操作交给当前 Pod 的 `afs-fuse`。下文用 `S1`、`D1`、`K1` 分别代指平台分享 ID、AFS 目录 ID、`access_key`，均为示例值。

## 1. `access_key` 在创建目录时生成

`share_folder("requirements")` 先通过平台 MCP 鉴权。平台用 Bearer Workspace token 验证调用者，并核对 `X-Workspace-ID`。首次创建时，`ensureShare` 注册或复用名为 `shared` 的文件系统，然后调用 `CreateDir(fs_name="shared")`。AFS controller 返回 `{id: D1, access_key: K1, permission: READ_WRITE}`。目录名称 `requirements` 由平台维护，`CreateDir` 请求只传文件系统名。Rust controller 两次调用 `generate_hex_id()`，分别为目录 ID 和 key 取 16 个随机字节并编码成 32 位十六进制字符串。它把两者连同文件系统名、`READ_WRITE` 和 `active` 状态写入 SQLite 的 `dirs` 表。首次挂载时，sidecar 才按需创建实际存储目录。 [MCP 鉴权](https://github.com/neutree-ai/agent-platform/blob/3d1aee8213698ba5cbae47de581f00ca0f42d761/control-plane/src/mcp/server.ts#L32-L53) · [ensureShare](https://github.com/neutree-ai/agent-platform/blob/3d1aee8213698ba5cbae47de581f00ca0f42d761/control-plane/src/services/afs-shares.ts#L119-L149) · [Rust 目录记录](https://github.com/neutree-ai/afs/blob/633b74dea4dd58134dbd667f78e29baf1d7d9ccf/afs-controller/src/db.rs#L166-L196) · [随机值生成](https://github.com/neutree-ai/afs/blob/633b74dea4dd58134dbd667f78e29baf1d7d9ccf/afs-controller/src/db.rs#L416-L421) · [CreateDir RPC](https://github.com/neutree-ai/afs/blob/633b74dea4dd58134dbd667f78e29baf1d7d9ccf/afs-controller/src/service.rs#L153-L172)

```mermaid
sequenceDiagram
    participant A as planner
    participant CP as 平台控制面
    participant PG as 平台 PostgreSQL
    participant C as afs-controller
    participant F as planner 的 afs-fuse
    A->>CP: share_folder("requirements") + Workspace token
    CP->>PG: 按 owner_workspace_id 和 name 查找分享
    CP->>C: RegisterFs(shared, local, base_path=/data/afs)
    CP->>C: CreateDir(fs_name=shared)
    Note over C: 生成目录 ID D1 和 access_key K1，保存目录元数据
    C-->>CP: D1, K1, READ_WRITE
    CP->>PG: 写入 afs_shares(S1, planner, requirements, D1, K1)
    CP->>F: Mount(D1, K1, /mnt/afs/requirements, readonly=false)
    F->>C: ValidateToken(D1, K1)
    C-->>F: valid, permission, fs_type, fs_config
    F->>F: 按需创建后端目录并挂载 FUSE
    F-->>CP: 返回挂载路径
    CP->>PG: 写入 owner 的 read_write 成员记录
    CP-->>A: {"path":"/mnt/afs/requirements"}
```

- **凭据归属目录。** 控制面把 `K1` 存在 `afs_shares.access_key`，后续给 `reviewer` 挂载时复用 `D1 + K1`，从成员权限生成这次 `Mount` 的 `readonly`。父子 Agent 的 MCP 调用和结果只需要名称、目标 slug、路径及权限等业务信息。 [分享持久化](https://github.com/neutree-ai/agent-platform/blob/3d1aee8213698ba5cbae47de581f00ca0f42d761/control-plane/src/services/db/afs-shares.ts#L48-L60) · [挂载 RPC](https://github.com/neutree-ai/agent-platform/blob/3d1aee8213698ba5cbae47de581f00ca0f42d761/control-plane/src/services/afs.ts#L111-L152) · [MCP 工具](https://github.com/neutree-ai/agent-platform/blob/3d1aee8213698ba5cbae47de581f00ca0f42d761/control-plane/src/mcp/tools/afs.ts#L41-L96)
- **Workspace token 和目录 key 各负责一层。** Workspace token 让控制面识别调用工具或拉取启动清单的 Workspace。目录 key 随 `Mount` 到达 sidecar，再由 sidecar 提交给 controller。校验要求 ID 和 key 都匹配且目录状态为 `active`，成功后返回后端类型和配置。文件读取发生在挂载之后，`cat` 只提供路径。 [Workspace 鉴权](https://github.com/neutree-ai/agent-platform/blob/3d1aee8213698ba5cbae47de581f00ca0f42d761/control-plane/src/middleware/workspace-auth.ts) · [启动清单](https://github.com/neutree-ai/agent-platform/blob/3d1aee8213698ba5cbae47de581f00ca0f42d761/control-plane/src/routes/workspace/afs.ts#L7-L32) · [SQLite 凭据校验](https://github.com/neutree-ai/afs/blob/633b74dea4dd58134dbd667f78e29baf1d7d9ccf/afs-controller/src/db.rs#L208-L235) · [校验响应](https://github.com/neutree-ai/afs/blob/633b74dea4dd58134dbd667f78e29baf1d7d9ccf/afs-controller/src/service.rs#L199-L227)
- **重试复用同一组凭据。** 同一所有者和名称已创建且所有者已登记为读写成员时，`ensureShare` 直接返回已有分享。如果上一轮已入库但所有者挂载或成员写入未完成，重试使用已有记录继续挂载。 [ensureShare](https://github.com/neutree-ai/agent-platform/blob/3d1aee8213698ba5cbae47de581f00ca0f42d761/control-plane/src/services/afs-shares.ts#L119-L149)

## 2. Pod 启动时挂载哪些目录

下面画的是已经收到过授权的 `reviewer` 在 Pod 重建后恢复挂载的样子。初次启动且尚未获得任何分享时，`/mnt/afs` 只有挂载根目录。 [Pod spec](https://github.com/neutree-ai/agent-platform/blob/3d1aee8213698ba5cbae47de581f00ca0f42d761/internal/k8s-provider/workspace-spec.ts#L105-L133) · [sidecar 和 volumes](https://github.com/neutree-ai/agent-platform/blob/3d1aee8213698ba5cbae47de581f00ca0f42d761/internal/k8s-provider/workspace-spec.ts#L179-L259)

```text
reviewer Workspace Pod（AFS_ENABLED=true）
├── agent 容器
│   ├── /workspace                         该 Workspace 自己的 PVC
│   └── /mnt/afs                            afs-mnt: emptyDir，HostToContainer
│       └── requirements/                   sidecar 传播过来的 FUSE 子挂载，只读
│           └── spec.md
└── afs-fuse 容器（privileged，gRPC :9101）
    ├── /mnt/afs                            同一 Pod 的 afs-mnt，Bidirectional
    │   └── requirements/                   FUSE 在这个容器内创建子挂载
    ├── /data/afs                           afs-storage: 环境共享的 RWX PVC
    │   └── 90/ef/<完整目录 ID>/spec.md      示例 ID 以 ef90 结尾
    ├── /etc/afs/fuse-server.toml             afs-fuse-config ConfigMap
    └── /dev/fuse                           节点的 FUSE 设备，hostPath
```

`afs-mnt` 是每个 Pod 独立的 `emptyDir`。sidecar 在它下面创建 FUSE 子挂载，`Bidirectional` 让挂载事件传播到宿主机，Agent 容器的 `HostToContainer` 再接收该事件。父子 Pod 分别建立自己的 FUSE 挂载，sidecar 在 `/data/afs` 访问同一 RWX PVC 上同一个目录的数据。平台默认向 AFS 注册的是 `local` 后端，这里的 `local` 指 sidecar 可直接访问的文件系统路径。若 RWX PVC 由 NFS CSI 提供，NFS 位于 Kubernetes 存储层，AFS 的 `fs_type` 仍为 `local`。AFS 自带的 `nfs` 后端则把一个已经挂好的 NFS 路径用作 `mount_path`，NFS 挂载由外部完成。两种后端均以目录 ID 的最后两位、倒数第三和第四位作为两级分片。例如，ID 以 `ef90` 结尾时，文件落在 `/data/afs/90/ef/<完整目录 ID>/spec.md`。controller 的 `/var/lib/afs/controller.db` 挂在另一块 PVC 上。 [Pod spec](https://github.com/neutree-ai/agent-platform/blob/3d1aee8213698ba5cbae47de581f00ca0f42d761/internal/k8s-provider/workspace-spec.ts#L179-L259) · [默认后端注册](https://github.com/neutree-ai/agent-platform/blob/3d1aee8213698ba5cbae47de581f00ca0f42d761/control-plane/src/services/afs.ts#L171-L186) · [Helm AFS 部署](https://github.com/neutree-ai/agent-platform/blob/3d1aee8213698ba5cbae47de581f00ca0f42d761/charts/env-runner-k8s/templates/afs.yaml) · [NFS 后端](https://github.com/neutree-ai/afs/blob/633b74dea4dd58134dbd667f78e29baf1d7d9ccf/afs-storage/src/nfs.rs#L8-L27) · [分片路径](https://github.com/neutree-ai/afs/blob/633b74dea4dd58134dbd667f78e29baf1d7d9ccf/afs-storage/src/lib.rs#L61-L81)

```mermaid
sequenceDiagram
    participant K as Kubernetes
    participant F as reviewer 的 afs-fuse
    participant CP as 平台控制面
    participant PG as 平台 PostgreSQL
    participant C as afs-controller
    participant A as reviewer 的 agent 容器
    K->>A: 启动 Agent，挂载 /workspace 和 /mnt/afs
    K->>F: 启动 sidecar，挂载 emptyDir、RWX 和 /dev/fuse
    F->>CP: GET /workspace/v1/workspaces/{id}/afs-mounts<br/>Authorization Bearer Workspace token
    CP->>CP: 校验 token 并绑定 URL 中的 Workspace ID
    CP->>PG: 按 reviewer 查成员记录并关联 afs_shares
    PG-->>CP: 已授权目录的 ID、key、挂载名、权限
    CP-->>F: mounts 列表，含 D1、K1、路径、readonly=true
    loop 每条挂载配置
        F->>F: 直接调用进程内的 Mount handler
        F->>C: ValidateToken(D1, K1)
        C-->>F: 返回权限和后端配置
        F->>A: 内核将 FUSE 子挂载传播到 /mnt/afs/requirements
    end
```

Provider 注入 `AFS_BOOTSTRAP_URL`，并将 Workspace Secret 中的 token 以 `AFS_BOOTSTRAP_TOKEN` 提供给 sidecar。Rust 进程异步拉取一次，对每条记录直接调用自己的 `Mount` handler，使用 TOML 中配置的 controller 地址。挂载点已存在时跳过，其他条目失败时记录日志后继续。清单来自数据库中的预期挂载状态。Pod 重建会重新创建 `emptyDir` 和 FUSE 挂载，share 与成员记录仍在平台数据库，文件仍在共享 PVC。已运行的 sidecar 在收到即时 grant 时走下一节的 push 路径。 [启动参数](https://github.com/neutree-ai/agent-platform/blob/3d1aee8213698ba5cbae47de581f00ca0f42d761/internal/k8s-provider/workspace-spec.ts#L179-L208) · [清单路由](https://github.com/neutree-ai/agent-platform/blob/3d1aee8213698ba5cbae47de581f00ca0f42d761/control-plane/src/routes/workspace/afs.ts#L7-L32) · [清单查询](https://github.com/neutree-ai/agent-platform/blob/3d1aee8213698ba5cbae47de581f00ca0f42d761/control-plane/src/services/db/afs-shares.ts#L219-L236) · [Rust 启动任务](https://github.com/neutree-ai/afs/blob/633b74dea4dd58134dbd667f78e29baf1d7d9ccf/afs-fuse/src/main.rs#L33-L62) · [boot_pull](https://github.com/neutree-ai/afs/blob/633b74dea4dd58134dbd667f78e29baf1d7d9ccf/afs-fuse/src/main.rs#L193-L234)

## 3. 从 `grant_access` 到 child agent 读文件

父 Agent 先写好 `spec.md`，再调用 `grant_access(name="requirements", slug="reviewer")`。工具在调用者所属用户的范围里解析目标 slug，按父 Workspace 和名称查分享，`grantShare` 再核对双方的 AFS 环境。默认 `readonly=true`，控制面用该值设置 reviewer 的挂载参数，并以 `read_only` 写入成员记录。 [grant_access](https://github.com/neutree-ai/agent-platform/blob/3d1aee8213698ba5cbae47de581f00ca0f42d761/control-plane/src/mcp/tools/afs.ts#L57-L96) · [grantShare 和环境检查](https://github.com/neutree-ai/agent-platform/blob/3d1aee8213698ba5cbae47de581f00ca0f42d761/control-plane/src/services/afs-shares.ts#L95-L175)

```mermaid
sequenceDiagram
    participant P as planner
    participant CP as 平台控制面
    participant PG as 平台 PostgreSQL
    participant F as reviewer 的 afs-fuse
    participant C as afs-controller
    participant R as reviewer
    participant K as reviewer 节点的内核
    participant V as 共享 RWX PVC
    P->>CP: grant_access("requirements", "reviewer")
    CP->>PG: 查目标 Workspace、分享 D1 + K1、现有成员
    CP->>F: Mount(D1, K1, /mnt/afs/requirements, readonly=true)
    F->>C: ValidateToken(D1, K1)
    C-->>F: valid=true，目录权限与后端配置
    F->>F: spawn_mount2，建立只读 FUSE 挂载
    F->>C: RegisterSession(D1, mountpoint, stream_id)，尽力登记
    F-->>CP: Mount 成功
    CP->>PG: upsert 成员 reviewer, read_only
    CP-->>P: 返回路径、目标 slug、readonly=true
    P->>CP: call_agent("reviewer", "阅读 /mnt/afs/requirements/spec.md")
    CP->>R: 派发任务
    R->>K: cat /mnt/afs/requirements/spec.md
    K->>F: LOOKUP(spec.md)
    F->>V: stat(D1, spec.md)
    V-->>F: 文件属性
    F-->>K: 返回 inode 和属性
    K->>F: READ(inode, offset, size)
    F->>V: read_file(D1, spec.md)
    V-->>F: 文件字节
    F-->>K: 返回请求范围内的字节
    K-->>R: 将文件字节交给 cat
```

- **在线授权的返回时机。** `grant_access` 传入 `mountNow: true`。已有成员先尝试卸载，再按所请求的权限挂载。控制面等待 `Mount` RPC 成功才写成员记录，两步都成功后工具才返回路径。目标 sidecar 不可达或挂载失败时，工具返回错误，这次调用也就走不到成员写入。 [grantShare](https://github.com/neutree-ai/agent-platform/blob/3d1aee8213698ba5cbae47de581f00ca0f42d761/control-plane/src/services/afs-shares.ts#L72-L104) · [在线挂载顺序](https://github.com/neutree-ai/agent-platform/blob/3d1aee8213698ba5cbae47de581f00ca0f42d761/control-plane/src/services/afs-shares.ts#L153-L175) · [MCP 结果](https://github.com/neutree-ai/agent-platform/blob/3d1aee8213698ba5cbae47de581f00ca0f42d761/control-plane/src/mcp/tools/afs.ts#L76-L96)
- **只读由 sidecar 执行。** 有效只读条件是 `Mount.readonly || controller.permission == READ_ONLY`。本例 controller 返回目录的 `READ_WRITE`，sidecar 仍会将 reviewer 的 FUSE 实例设为只读。修改操作在 FUSE 回调中检查权限，例如 `write` 对只读挂载返回 `EACCES`。每次挂载还会尝试以目录 ID、挂载路径和 `stream_id` 登记会话，并在长连接上用心跳报告当前挂载。 [Mount handler](https://github.com/neutree-ai/afs/blob/633b74dea4dd58134dbd667f78e29baf1d7d9ccf/afs-fuse/src/service.rs#L219-L280) · [写权限检查](https://github.com/neutree-ai/afs/blob/633b74dea4dd58134dbd667f78e29baf1d7d9ccf/afs-fuse/src/filesystem.rs#L322-L337) · [会话长连接](https://github.com/neutree-ai/afs/blob/633b74dea4dd58134dbd667f78e29baf1d7d9ccf/afs-fuse/src/main.rs#L113-L175)
- **任务派发和文件 I/O。** `call_agent` 传递任务文本，文件字节由目标 Pod 的内核、FUSE sidecar 和后端存储处理。发生实际 FUSE 请求时，`lookup` 根据父 inode 和文件名找到相对路径并 `stat`，`read` 再按 inode 找回路径，调用 `read_file(D1, "spec.md")`。当前 `local` 后端用 `tokio::fs::read` 读整个文件，FUSE 回调按内核请求的 offset 和 size 截出这一段。浏览器网盘访问同一个挂载根目录时，平台将 `/agent/afs-files` 等端点代理到 Agent Pod 中服务 `/mnt/afs` 的 dufs。 [call_agent](https://github.com/neutree-ai/agent-platform/blob/3d1aee8213698ba5cbae47de581f00ca0f42d761/control-plane/src/mcp/tools/agent.ts#L615-L669) · [文件代理](https://github.com/neutree-ai/agent-platform/blob/3d1aee8213698ba5cbae47de581f00ca0f42d761/control-plane/src/routes/workspaces/agent.ts#L648-L665) · [dufs 的挂载根](https://github.com/neutree-ai/agent-platform/blob/3d1aee8213698ba5cbae47de581f00ca0f42d761/agents/codex/src/index.ts#L185-L193) · [FUSE lookup](https://github.com/neutree-ai/afs/blob/633b74dea4dd58134dbd667f78e29baf1d7d9ccf/afs-fuse/src/filesystem.rs#L147-L174) · [FUSE read](https://github.com/neutree-ai/afs/blob/633b74dea4dd58134dbd667f78e29baf1d7d9ccf/afs-fuse/src/filesystem.rs#L282-L320) · [local 后端读取](https://github.com/neutree-ai/afs/blob/633b74dea4dd58134dbd667f78e29baf1d7d9ccf/afs-storage/src/local.rs#L52-L57)
- **内置和远程环境。** 内置环境由控制面直连 controller 的 `:9100` 和目标 `tos-<workspaceId>.<namespace>.svc:9101`。远程环境由控制面经 `afsctl` 隧道把操作交给该环境的 runner，runner 在本集群调用 gRPC，文件字节仍走该环境的存储。 [控制面客户端](https://github.com/neutree-ai/agent-platform/blob/3d1aee8213698ba5cbae47de581f00ca0f42d761/control-plane/src/services/afs.ts) · [远程 runner](https://github.com/neutree-ai/agent-platform/blob/3d1aee8213698ba5cbae47de581f00ca0f42d761/env-runner-k8s/src/afs-control.ts#L71-L116)
- **团队授权走显式挂载。** 若 `reviewer` 属于另一个用户，目录所有者可用 `PUT /api/workspaces/:id/afs/shares/:shareId/grants/:teamId` 给自己的团队设权限上限。目标用户再调用 `POST /api/workspaces/:id/afs/mounts` 挂到自己的 Workspace，可选 `mount_name`。运行中的 Workspace 即时挂载，停止的 Workspace 保存成员记录并在下次启动时拉取。 [团队授权路由](https://github.com/neutree-ai/agent-platform/blob/3d1aee8213698ba5cbae47de581f00ca0f42d761/control-plane/src/routes/workspaces/afs-shares.ts#L513-L551) · [团队挂载](https://github.com/neutree-ai/agent-platform/blob/3d1aee8213698ba5cbae47de581f00ca0f42d761/control-plane/src/services/afs-shares.ts#L244-L280)
- **撤销有两个粒度。** 移除单个成员会删除其挂载记录，并尝试对目标 sidecar 调用 `Unmount`。撤销整个分享时，平台持 `D1 + K1` 调用 `RevokeDir`，再尝试逐个卸载成员并删除分享记录。Rust controller 通过已连接的 `SessionStream` 下发 `ForceUnmount`，发送成功计入 `sessions_revoked`，响应里没有 sidecar 完成卸载的确认。目录记录仍为 `active`，`K1` 仍可通过底层校验，共享 PVC 里的文件也会保留。Rust 另有 `DeleteDir` 把目录标为 `deleted`，平台这条撤销链路调用的是 `RevokeDir`。 [平台撤销逻辑](https://github.com/neutree-ai/agent-platform/blob/3d1aee8213698ba5cbae47de581f00ca0f42d761/control-plane/src/services/afs-shares.ts#L177-L202) · [发送 ForceUnmount](https://github.com/neutree-ai/afs/blob/633b74dea4dd58134dbd667f78e29baf1d7d9ccf/afs-controller/src/service.rs#L30-L81) · [RevokeDir](https://github.com/neutree-ai/afs/blob/633b74dea4dd58134dbd667f78e29baf1d7d9ccf/afs-controller/src/service.rs#L309-L339) · [撤销后仍为 active 的测试](https://github.com/neutree-ai/afs/blob/633b74dea4dd58134dbd667f78e29baf1d7d9ccf/afs-controller/tests/integration_test.rs#L407-L453) · [DeleteDir 持久化](https://github.com/neutree-ai/afs/blob/633b74dea4dd58134dbd667f78e29baf1d7d9ccf/afs-controller/src/db.rs#L199-L215)
