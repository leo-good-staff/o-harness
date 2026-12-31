# o-harness · 完整契约参考

[项目介绍](../README.zh-CN.md) · [交互指南](index.html?lang=zh) · [English](spec.md)

这是架构预览，以下规则供实现时参考。离线模拟器演示运行过程，命令示例不代表已有可用的运行时。

1. [执行规则与模块命名](#section-1)
2. [接口与共享类型](#section-2)
3. [任务如何运行和验收](#section-3)
4. [工具调用与外部动作](#section-4)
5. [保存、清理与迁移数据](#section-5)
6. [数据库结构](#section-6)
7. [命令与网络协议](#section-7)
8. [各角色的数据权限](#section-8)
9. [错误与处理](#section-9)

<a id="section-1"></a>

## 1. 执行规则与模块命名

任务说明要改什么，一次运行是一次尝试。`local`、`hybrid` 和 `cloud` 都遵守以下八条规则。

### Rule 1 · 让决定可以重现

输入相同，核心就应作出相同的决定。

- 宿主提供快照、事件、外部动作和当前时间。
- 核心返回下一状态和待执行的动作。
- 读取时钟、启动进程和访问存储都由宿主负责。

### Rule 2 · 隔离工作区

每位开发者都有自己的工作区，只能访问获准的文件。

- 长期凭证留在云沙箱外。
- 出口代理只给获准的请求填入凭证。
- 本机无法隔离脚本时，停用依赖这种隔离的执行方式。

### Rule 3 · 调用前先核对权限和余额

每次请求模型或调用工具，都必须有有效授权和足够预算。

- 开始前，向存储服务核对运行编号并预扣费用。
- 核对失败就不发出请求。
- 换人接手前，先结束旧脚本和它启动的子进程。

### Rule 4 · 独立验收提交的改动

候选版本通过全部必要检查后，运行才有可能成功。

- 每次都在新副本上构建和测试。普通和高风险改动还需独立审查。
- 高风险改动还要请另一位助手只看需求编写测试。
- 只要还有未解决的 P0 问题，就不能交付。

### Rule 5 · 每次批准只针对一个操作

一次签名只批准当前版本任务卡上的指定操作。

- 等待审批时先保存进度，再释放工作区。
- 在同一事务中记录决定并用掉一次性编号。
- 批准后继续运行。拒绝或超时会取消本次运行。

### Rule 6 · 保持重复输入的内容和顺序

每回合开头都放相同的规则和已核实的资料。

- 运行开始时固定这两段内容。
- 随后依次放入历史对话和本轮输入。
- 本轮新增的更正放在末尾，长输出另存为文件。

### Rule 7 · 让验收证据可以复核

复核结果时，应能查看原始资料和未被改动的测试集。

- 来源变化后，先停用相关记忆，再逐条复核。
- 插件只能访问自己的记录。
- 固定题集和评分脚本只读。新增检查需经人工批准。

### Rule 8 · 分开处理文件改动和外部动作

恢复文件无法撤销扣款，也不能让设备停机。

- 即使在脚本中，也要逐次检查工具调用。
- 回退前逐项核对哪些外部动作已经生效。
- 急停时先撤销权限，再等驱动确认设备停稳。

### 模块后缀约定

| 后缀 | 职责 | 示例 |
| --- | --- | --- |
| `*Port` | 在 `contracts/src/ports/` 声明后端接口 | `DriverPort`、`PluginStatePort` |
| `*Store` | 读写持久化数据 | `SqliteStore`、`PostgresStore`、`OssArtifactStore`、`LocalMemoryStore`、`SharedMemoryStore` |
| `*Adapter` | 接入工作区、消息渠道或独占资源 | `WorktreeAdapter`、`SandboxAdapter`、`WebChannelAdapter`、`ChatChannelAdapter`、`NoopResourceAdapter`、`LocalResourceAdapter`、`RemoteResourceAdapter` |
| `*Runner` | 启动一次操作，等待完成并返回结果 | `ToolRunner`、`CliRunner`、`ApiRunner`、`LocalReviewRunner`、`SandboxReviewRunner`、`MigrationRunner` |
| `*Scorer` | 用固定的只读题集给候选结果评分 | `oh-evals/graders/scorer.py` |
| `*Bridge` | 转换进程之间的协议或事件 | `HookBridge`、`QuotaBridge` |
| `*Proxy` | 转发网络请求并代填凭证 | 仅 `oh-egress-proxy` |
| `*Guard` | 只根据输入判断是否放行 | `script-guard.ts`、`resource-lease-guard.ts`、`generation-guard.ts`、`prefix-guard.ts` |
| `*Client` | 向远端服务或配套进程发请求 | `opensandbox-client.ts`、`sidecar-client.ts`、`quota-client.ts`、`event-client.ts`、`stream-client.ts`、`device/client.ts` |

### 谁来检查工具调用？

`ToolService` 定义 `searchTools` 和 `callTool`。守护进程给两种驱动提供同一套 `ToolRunner` 实现。查到工具并不代表有权使用。

1. `oh tool call` 和 `run_script` 内每次 `oh.call` 都交给 `ToolRunner`。`pre_tool_use` 钩子先检查参数和路径。外部编程工具自带的文件和终端命令也挂载同一钩子。
2. 核对 `TaskPolicy`、`run_generation` 和对象版本。预扣费用并检查脚本调用上限后，才能执行工具。
3. 执行后，`post_tool_use` 把过长的输出存成文件，返回摘要和链接。整个 `ToolResult` 最多 4,096 字节。

提交后，验收检查（`Checks`）才在独立环境里构建候选版本并执行必要测试。`ReviewPort` 还负责组织独立审查。单次工具调用成功不能代表改动已通过验收。

### 工作区与权限检查

云沙箱不能直连内部服务或 PostgreSQL。`oh-sidecar` 通过双向认证的加密连接（mTLS）上报状态，转发 `RunScript` 请求。每个签名链接只对应一个对象，有效期 60 秒。

仅 `oh-egress-proxy` 校验 `OH_RUN_LEASE`，在内存中填入 Git 或模型凭证。沙箱内不得保存 Git、模型或对象存储的长期凭证。

在 `local` 和 `hybrid` 下，禁止 `clean_proc` 访问私有文件和网络。隔离失败时，停用这种脚本执行方式。受限路径和仍可使用的工具见第 4.1 节。

接管工作或更改策略前，用 `SIGKILL` 结束旧执行者和脚本的进程组。切换环境、协作方式或运行编号前都须完成清理。`turn_start` 钩子不能替代通过 `StoragePort` 同步核对权限和原子预扣费用。

### 依赖规则

持续集成用 `dependency-cruiser` 检查 TypeScript 依赖，用 `depguard` 检查 Go 依赖。下表的包名相对于 `oh-core/packages/`。

| 模块 | 可以依赖 | 限制 |
| --- | --- | --- |
| `contracts` | 无运行时依赖 | 禁止读写外部数据或引入厂商库。 |
| `core` | `contracts` | 传入 `nowMs` 或时钟事件。禁止外部读写、读时钟、创建定时器或依赖渠道字段。 |
| `context-compiler` | `contracts` | 禁止引入核心、存储、网络或界面代码。 |
| `builtins` | `contracts` | 运行时传入 `StoragePort`、检查函数和编译回调。禁止引入驱动或适配器。 |
| `local` | `contracts` | 禁止引入云端、编译器或核心内部代码。 |
| `cloud` | `contracts` | 禁止引入本机或核心内部代码。 |
| `local/src/`、`cloud/src/` | 包内公共工具 | 禁止跨接口访问私有实现。 |
| `channels` | `contracts` | 禁止引入界面框架、聊天应用开发包或核心内部代码。 |
| `plugins`、`oh-plugin-*` | `contracts` | 加载前核对锁文件。只开放 `PluginStatePort`，禁止直接执行 SQL、改表或写入 `oh-evals`。 |
| `apps/daemon/src/emergency-stop.ts` | `StoragePort`、`WorkspacePort`、`ResourcePort` | 禁止引入 `DriverPort`、模型客户端或插件。 |
| `apps/cli`、外部客户端 | 命令行用 `contracts`，客户端用 `channels` | 通过 `oh.sock` 或 OH Channel API v1 访问。禁止引入守护进程、核心或适配器。 |
| `apps/daemon` | 所有包 | 只有守护进程能组装全部模块。状态变化、回退判断和编号检查留在 `core`。 |
| `oh-sandbox/cmd/oh-sidecar` | `internal/terminal`、`internal/script`、`internal/workspace`、`internal/protocol` | 禁止引入 `internal/proxy`、`database/sql`、`lib/pq` 或云端开发包。只有 `oh-egress-proxy` 能挂载 ExternalSecrets。 |

<a id="section-2"></a>

## 2. 接口与共享类型

`oh-core/packages/contracts/src/ports/` 定义了 7 个后端接口，共 48 个方法。`apps/daemon` 在启动时为每个接口选择实现。

插件通过 `PluginStatePort` 读写自己的记录，共 4 个方法。驱动通过 `ToolService` 查找和调用工具，共 2 个方法。下面的 TypeScript 片段列出签名和关键结构，其他类型见同一包内的定义。

### 2.1 任务权限、工具结果和附件

`TaskPolicy` 规定一项任务能做什么。宿主先解析 `task_policies` 中的 JSON 列表，再把结果交给核心。每次运行单独记录当前协作方式。

```ts
export type TeamMode = 'queue' | 'lead' | 'team'
export type UndoPolicy = 'RESTORE_SNAPSHOT' | 'COMPENSATE' | 'IRREVERSIBLE'
export type StateStatus = 'CURRENT' | 'STALE' | 'UNVERIFIED' | 'REVOKED'
export type VisibilityScope =
  | 'public_spec' | 'private_changes' | 'review_result' | 'admin_audit'

export interface TaskPolicy {
  readonly policy_id: string
  readonly task_id: string
  readonly allowed_paths: readonly string[]
  readonly allowed_tools: readonly string[]
  readonly allowed_models: readonly string[]
  readonly excluded_families: readonly string[]
  readonly initial_mode: TeamMode
  readonly allowed_modes: readonly TeamMode[]
  readonly max_workers: number
  readonly risk_tier: 'low' | 'standard' | 'high'
  readonly budget_cap_usd: number
  readonly max_turns: number
  readonly created_at: number
}

export interface ToolResult {
  ok: boolean
  code: string
  summary: string
  excerpt?: string
  state_refs?: StateRef[]
  stale_ids?: string[]
  output_uri?: string
  hints?: string[]
}

export interface StateRef {
  run_id: string
  object_id: string
  version: number
  step: number
  source: {
    source_type: 'git_blob' | 'db_row' | 'external_etag'
    source_value: string
  }
  status: StateStatus
  artifact_uri: string
  visibility_scope: VisibilityScope
  summary: string
  kind: string
}

export interface Attachment {
  artifact_uri: string
  kind: 'image' | 'audio' | 'video' | 'arec_timeline'
  media_type: string
  sha256: string
  byte_size: number
  visibility_scope: VisibilityScope
  description: string
}
```

发给模型的整份 `ToolResult` 最多 4,096 字节，含 `output_uri`。长输出另存全文，摘要保留报错和首尾各最多十行。空间不足时先缩短 `excerpt`，再删减辅助信息，最后删减 `hints`。

保留 `artifact://` 链接，读者可用 `oh artifact read` 配合 `--lines`、`--tail` 或 `--grep` 查看原文。`StateRef` 指向本次运行中某个对象的一个版本。每次修改都会增加版本号，已保存的内容保持不变。

先核对文件头和声明的媒体类型，再计算 SHA-256，以只读权限 `0440` 保存文件。各种媒体在数据库中都记为 `artifacts.kind='attachment'`。事件和对话日志中不得写入原始字节或 Base64。

### 2.2 StoragePort 与 PluginStatePort

`storage-port.ts` 为 `SqliteStore` 和 `PostgresStore` 定义同一组操作。两者都使用第 6 章的 16 张表。云端由 `OssArtifactStore` 保存文件，PostgreSQL 保存文件信息。

`saveCheckpoint` 在同一事务内先写恢复点，再保存新版本、标记失效版本。`commitRewind` 先锁住目标步骤之后的动作，再调用决策函数。`claimExternalActions` 必须跳过锁定行，避免发送方抢走正要取消的动作。

```ts
export interface StoragePort {
  commitTransition(
    request: TransitionRequest, expectedVersion: number, actions: ActionDraft[]
  ): Promise<CommitResult>
  nextGeneration(runId: string, reason: string): Promise<number>
  claimExternalActions(limit: number): Promise<ExternalAction[]>
  reserveBudget(
    runId: string, holdUsd: number, idempotencyKey: string
  ): Promise<BudgetHold>
  saveCheckpoint(
    checkpoint: Checkpoint, stateRefs: StateRef[], invalidatedIds: string[]
  ): Promise<void>
  commitRewind(
    runId: string,
    toStep: number,
    decide: (state: RunState, lockedActionsAfterStep: ActionSummary[]) => RewindPlan
  ): Promise<RewindCommitResult>
  listStateAtStep(runId: string, maxStep: number): Promise<StateRef[]>
  invalidateStateAtStep(
    runId: string, predicate: StateFilter, step: number
  ): Promise<string[]>
  createUploadUrl(
    runId: string, storageKey: string, ttlSec: 60
  ): Promise<PresignedUrl>
  createDownloadUrl(
    artifactUri: string, callerRole: RoleId, ttlSec: 60
  ): Promise<PresignedUrl>
  readArtifact(
    artifactUri: string,
    callerRole: RoleId,
    query: { lines?: [number, number], tail?: number, grep?: string }
  ): Promise<ArtifactSlice>
  applyMigrations(
    scope: 'core' | `plugin:${string}`, migrations: Migration[]
  ): Promise<MigrationResult>
  forPlugin(pluginId: string, pluginLockSha256: string): PluginStatePort
  deleteExpiredArtifacts(nowMs: number): Promise<CleanupResult>
}
```

`forPlugin` 返回 `plugin-state-port.ts` 中定义的受限接口。插件只能访问 `plugin_records` 中自己的配置和可重建的缓存。宿主不会向插件提供数据库连接。

```ts
export interface PluginStatePort {
  getRecord(namespace: string, recordKey: string): Promise<PluginRecord | null>
  putRecord(
    namespace: string, recordKey: string, schemaVersion: number,
    payloadJson: string, expectedVersion?: number
  ): Promise<number>
  deleteRecord(namespace: string, recordKey: string): Promise<void>
  listRecords(namespace: string): Promise<PluginRecord[]>
}
```

### 2.3 WorkspacePort

`workspace-port.ts` 定义工作区操作。本地的 `WorktreeAdapter` 管理 Git 工作树，云端的 `SandboxAdapter` 调用 `oh-sidecar`。切换工作区前先结束原脚本和它启动的子进程。

`loadFiles` 把文件载入新工作区，`restoreFiles` 还原当前目录。`runCommand` 通过 `onStatusFrame` 持续发送 `StatusFrame`，包含 `run_id`、`step` 和 `state`。终端状态有 `busy`、`idle` 和 `awaiting`，最后一个表示等待输入。

```ts
export interface WorkspacePort {
  create(
    runId: string, repo: string, baseSha: string, lease: string
  ): Promise<WorkspaceRef>
  runCommand(
    workspace: WorkspaceRef, cmd: string[], onStatusFrame: (event: StatusFrame) => void
  ): Promise<ExecExit>
  runScript(
    workspace: WorkspaceRef,
    runtime: 'monty' | 'clean_proc' | 'sidecar',
    request: ScriptRequest,
    onToolCall: (call: ToolCall) => Promise<ToolResult>
  ): Promise<ScriptResult>
  stopScriptProcesses(workspaceId: string, reason: string): Promise<{ killedPids: number }>
  saveFiles(runId: string, step: number): Promise<{ treeSha: string, packBytes: number }>
  loadFiles(treeSha: string, targetWorktree: string): Promise<void>
  restoreFiles(treeSha: string): Promise<void>
  destroy(workspaceId: string): Promise<void>
}
```

### 2.4 DriverPort

`driver-port.ts` 规定两种驱动如何选择账号、上报用量或错误、启动一轮对话。`CliRunner` 提供 `oh tool search <query>` 和 `oh tool call <tool_id> --json <args>`。`ApiRunner` 最多提供六个基础工具，包括 `find_tools` 和 `run_script`。

两种驱动共用 `ToolService`。从恢复点继续时，先结束旧进程，再将对话恢复到 `toLine` 指定的行。启用 `fork` 可将这部分对话复制给新运行。

```ts
export interface DriverPort {
  selectAccount(request: AccountRequest): Promise<AccountGrant>
  reportUsage(report: UsageReport): Promise<void>
  startTurn(context: ContextPack, role: RoleId, tools: ToolService): Promise<TurnResult>
  runHook(event: HookEvent, payload: HookPayload): Promise<HookDecision>
  rewindSession(
    runId: string, toLine: number, fork: boolean
  ): Promise<{ transcriptRef: string }>
  interrupt(runId: string, reason: string): Promise<void>
}
```

### 2.5 MemoryPort

`memory-port.ts` 支持两种检索方式。`LocalMemoryStore` 用 SQLite 做全文检索，`SharedMemoryStore` 查询共享索引。检索已核实资料时，两者都排除候选内容和过期记录。

每条 `MemoryEntry` 都有对应的 `MemorySource`，包含文件、行号范围、基准版本、语法树摘要和引文。使用前要在 `baseSha` 对应的版本核对原文。代码变动后，`markStaleByDiff` 按文件和行号找出受影响的记录。

```ts
export interface MemoryPort {
  searchVerifiedMemory(repo: string, baseSha: string, scope: string): Promise<MemoryEntry[]>
  addCandidate(entry: MemoryDraft, createdByRun: string): Promise<string>
  checkSources(
    entries: MemoryEntry[], baseSha: string
  ): Promise<{ valid: MemoryEntry[], staleIds: string[] }>
  markStaleByDiff(changedRanges: FileLineRange[]): Promise<string[]>
}
```

### 2.6 ReviewPort

`review-port.ts` 定义提交后的验收检查。`LocalReviewRunner` 和 `SandboxReviewRunner` 在独立环境中执行规定的检查。V2 测试编写者只能看到 `TestSpec`，V3 审查员须来自不同于开发者的模型家族。

控制端指定 `frozen_manifest.sha256`，可信宿主或断网容器只读挂载 `oh-evals`。进入该目录执行 `python3 -I graders/scorer.py --suite <id> --manifest-sha <pinned>`。清单不符或分数下降都不能通过。

```ts
export interface ReviewPort {
  runChecks(treeSha: string, policy: TaskPolicy): Promise<CheckResult>
  runSpecTests(publicSpecOnly: TestSpec): Promise<TestResult>
  reviewChanges(
    diffRef: string, excludeFamilies: string[]
  ): Promise<{ verdict: 'PASS' | 'BLOCK', comments: ReviewCommentDraft[] }>
  proposeCheck(scriptRef: string): Promise<{ candidateId: string }>
  runFixedEval(suiteId: string, pinnedManifestSha256: string): Promise<EvalResult>
}
```

### 2.7 ChannelPort

`WebChannelAdapter` 和 `ChatChannelAdapter` 都实现 `channel-port.ts` 中的接口。两者都接收请求、补发 `since_seq` 之后的事件并更新原任务卡。宿主先用 `verifyActionSignature` 验签，实际停稳仍须资源驱动确认。

`oh-ui-web`、`oh-ui-chat` 和 `oh-ui-tui` 通过 HTTP、服务器发送事件或 WebSocket 接入 OH Channel API v1。查看进度需要 `channels:read`，提交操作需要 `channels:operate`。

```ts
export interface ChannelPort {
  parseRequest(rawEvent: unknown): Promise<ChannelRequest>
  streamEvents(runId: string, sinceSeq: number): AsyncIterable<Event>
  updateCard(cardId: string, cardRev: number, request: ApprovalRequest): Promise<void>
  verifyActionSignature(action: CardAction, nowMs: number): Promise<VerifiedSignature>
  requestEmergencyStop(
    resourceId: string, signature: VerifiedSignature, reason: string
  ): Promise<EmergencyStopResult>
}
```

### 2.8 ResourcePort

`resource-port.ts` 覆盖三种情况。纯软件任务用 `NoopResourceAdapter`，本机设备用 `LocalResourceAdapter`，远程资源用 `RemoteResourceAdapter`。每个操作只分一类，查看状态用 `READ`，改变状态用 `CONTROL`。

默认禁止控制资源。检查通过并取得明确授权后，运行才可控制资源。每次获取新租约时，`resource_generation` 都会增加。

每次控制前都要核对持有者、运行编号、资源编号、有效期和安全状态。收紧限制立即生效，放宽限制必须重新获批。控制请求超时后，本地进入 `SAFE_HOLD`，继续执行安全限制。

`releaseLease` 要同时核对 `resource_id`、`holder_run_id` 和 `resource_generation`。匹配时保留记录，同时设置 `expires_at_ms=0` 和 `control_enabled=0`。旧请求迟到时返回 `released=false`，新租约继续有效。

急停先在一个事务中撤销控制权并中止运行，再由宿主直接调用 `emergencyStop`。只有驱动返回 `stop_confirmed === true` 才表示停稳。未确认时保持锁定并返回 `504 STOP_UNCONFIRMED`。

```ts
export interface ResourceLimits {
  resourceGeneration: number
  runGeneration: number
  limitsVersion: number
  ttlMs: number
  previewSha?: string
}

export interface EmergencyStopResult {
  stop_confirmed: boolean
  stop_elapsed_s: number
  port_error?: string
}

export interface ResourcePort {
  registerOperations(resourceId: string, ops: Record<string, 'READ' | 'CONTROL'>): void
  checkResource(resourceId: string): Promise<'UNCHECKED' | 'PASSED' | 'FAILED'>
  acquireLease(
    resourceId: string, runId: string, ttlMs: number, nowMs: number
  ): Promise<{ resourceGeneration: number, expiresAtMs: number }>
  releaseLease(
    resourceId: string, runId: string, resourceGeneration: number
  ): Promise<{ released: boolean }>
  execute(
    resourceId: string, runId: string, op: string, args: unknown, limits: ResourceLimits
  ): Promise<ToolResult>
  emergencyStop(resourceId: string, reason: string): Promise<EmergencyStopResult>
}
```

### 2.9 ToolService、ToolRunner 与核心决策

`contracts/src/tools.ts` 定义 `ToolService`。守护进程把 `builtins/src/tool-runner.ts` 中的 `ToolRunner` 交给本地和云端驱动使用。`searchTools` 只返回工具说明，调用权限要另行检查。

```ts
export type ToolAccess = 'DIRECT_ONLY' | 'BOTH' | 'COMMAND_ONLY' | 'SCRIPT_ONLY'

export interface ToolInvocation {
  batchId?: string
  subcallId: string
  parentCallId?: string
  source: 'direct' | 'script'
  runId: string
  runGeneration: number
  callerRole: RoleId
  toolId: string
  args: unknown
}

export interface ToolService {
  searchTools(query: string, callerRole: RoleId): Promise<ToolSummary[]>
  callTool(request: ToolInvocation): Promise<ToolResult>
}
```

`oh tool call` 和 `run_script` 里的每次 `oh.call(tool_id, args)` 都交给 `callTool`。`ToolRunner` 按以下顺序处理每次请求。

1. 先用 `pre_tool_use` 检查路径和参数。钩子拒绝、抛出异常或解析失败时，以退出码 2 阻止调用。外部编程工具也要为自带的文件和终端命令挂接同一个钩子。
2. 核对 `ToolAccess`、`TaskPolicy`、当前 `run_generation` 和最新对象版本。执行前预扣预算，并按第 4.1 节检查脚本调用上限。
3. 只执行获准的调用。成功和拒绝都写入 `events`，用 `parent_call_id` 关联原请求。被拒绝时返回原始错误码。
4. 用 `post_tool_use` 去除敏感信息并保存超长输出。返回的 `ToolResult` 必须符合第 2.1 节的字节上限。

直接调用允许 `DIRECT_ONLY`、`BOTH` 和 `COMMAND_ONLY`。脚本只允许 `BOTH` 和 `SCRIPT_ONLY`。脚本调用受限工具返回 `403 TOOL_NOT_ALLOWED_IN_SCRIPT`，超出任务范围返回 `403 SCOPE_DENIED`。

先查 `pendingState`，再查 `state_versions`，让后续调用看到同一步内的新版本。写入必须使用最新的 `CURRENT` 版本，否则返回 `409 STALE_STATE` 和 `stale_ids`。提交后，`ReviewPort` 另行组织构建、测试和所需的独立审查。

核心提供两个纯函数。只有负责人或通过签名验证的人能切换协作方式，其他角色收到 `403 ROLE_DENIED`。目标不在 `allowed_modes` 中时返回 `403 MODE_NOT_ALLOWED`。

回退时，宿主传入锁定的动作、已核验的签名和当前时间。`planRewind` 检查目标步骤之后的所有动作。宿主按第 4.3 节执行回退计划。

```ts
export function switchMode(
  state: RunState,
  request: {
    toMode: TeamMode
    reason: string
    handoffSummary: string
    actorRole: RoleId
    nowMs: number
  }
): ModeChangeResult

export function planRewind(
  state: RunState,
  request: {
    toStep: number
    fork: boolean
    actionsAfterStep: ActionSummary[]
    signature: VerifiedSignature
    nowMs: number
  }
): RewindPlan
```

### 2.10 SidecarService 流协议

Go 进程 `oh-sidecar` 通过双向认证的 TLS（mTLS）提供六个远程调用。控制端重启后，可从环形缓冲区的 `last_offset` 位置继续接收终端输出。

```text
ExecStream(ExecRequest) -> stream ExecChunk
RunScript(stream ScriptControl) -> stream ScriptEvent
StopScriptProcesses(StopProcessesRequest) -> StopProcessesAck
PackCheckpoint(PackRequest) -> PackResult
LoadCheckpoint(LoadRequest) -> LoadAck
SignalProcessGroup(SignalRequest) -> SignalAck
```

控制端用 `ScriptStart(batch_id)` 开启双向流。每次 `oh.call(tool_id, args)` 都在本地 `script.Channel` 等待结果。每条消息前用 4 字节大端整数标明长度。

伴随进程发送 `ToolCall(batch_id, subcall_id, parent_call_id, tool_id, args_json)`。控制端在同一条流上回复 `ToolResult(batch_id, subcall_id, tool_result_json)`。脚本确认两个编号都匹配后才继续。

回复中包含序列化后的工具结果或原始拒绝码。单帧超过 `maxMessageBytes` 时关闭这条流。

以只读 Git 镜像为基准，用 `git pack-objects --thin --revs` 打包文件变化。用有效期 60 秒的签名 `PUT` 上传。下载后用 `git index-pack` 和 `git read-tree -u --reset` 恢复文件。

交接前向原执行进程组发送 `SIGKILL`。变更策略、切换模式或急停时都要调用 `StopScriptProcesses`。原进程组全部退出后才能接收新任务。

### 2.11 插件清单与锁文件

每个 `oh-plugin-*` 包都要提供 `plugin.json`。清单列出 `id`、`version`、`oh_core_range`、`permissions` 和 `entrypoints`。入口包括 `skills`、`roles`、`hooks` 和 `checks`，加载器也识别现有清单的 `gates` 字段。

需要保存状态的插件可以声明 `state_domains` 和只向前升级的 `migrations`。插件无权关闭内置检查。`PluginHost` 核对指定的提交和清单摘要后，以只读方式挂载插件。

`schema_migrations.plugin_lock_sha256` 保存 `oh-plugins.lock` 的摘要。迁移失败时，将该插件标为 `DISABLED_BY_MIGRATION_FAILURE`，只卸载它的钩子和工具。下例用占位符表示仓库地址和摘要。

```json
{
  "lock_version": 2,
  "oh_core_compat": ">=1.4.0 <2.0.0",
  "plugins": [
    {
      "id": "device-checks",
      "source": "<repository>",
      "commit_sha": "<pinned-commit>",
      "manifest_sha256": "<manifest-sha256>",
      "mount_mode": "ro",
      "allowed_scopes": ["skills", "roles", "hooks", "checks", "plugin_state"],
      "forbidden_scopes": ["oh-evals", "core_tables_ddl", "store_raw_conn", "egress_keys"]
    }
  ]
}
```

<a id="section-3"></a>

## 3. 任务如何运行和验收

### 3.1 启动任务与选择运行环境

`ChannelPort.parseRequest` 去掉渠道专有字段，把 `ChannelRequest` 交给宿主。宿主用一次比较并交换（CAS）事务保存不可变的 `TaskPolicy`、预留预算、记录首条事件并登记待发送的外部动作。

任务策略限定风险等级、允许的路径、工具、模型、协作方式，以及并发人数、预算和回合上限。宿主还要核对项目、签发人、有效期、分支限制、禁止访问的路径和允许的外部动作类别。

宿主准备模型输入，并以 `base_sha` 对应的版本创建工作区。短期租约 `OH_RUN_LEASE` 由 Ed25519 签名，将策略、任务、运行和工作区绑定到当前 `run_generation`。租约列出获准使用的模型、主机和 Git 引用，以及剩余预算、到期时间和唯一的 `jti`。

租约不含上游服务的凭证。签名无效或租约过期时，返回 `401 LEASE_INVALID`。

| `OH_PROFILE` | 在哪里执行和保存进度 | 如何恢复 |
|---|---|---|
| `local` | macOS 或 Linux 上运行一个 `oh daemon`。每个命令行会话使用独立的 Git 工作树。SQLite 在 `~/.oh/state/ledger.db` 启用预写日志（WAL）。 | 复用工作树前先终止旧进程组。递增运行编号，签发新租约，再从恢复点恢复。 |
| `hybrid` | `oh device pair` 主动向 `DeviceServer` 建立经过认证的 WebSocket 连接。云端用 PostgreSQL 16 记录运行进度。命令行登录信息、文件、设备和隔离的 V1–V3 检查都留在配对电脑上。 | `local_only=1` 时只等原电脑上线。重连后先检查取消请求和本机策略，再从 `last_offset` 续传。运行被撤权后须在本机终止进程，禁止自动转到云端执行。 |
| `cloud` | 无状态控制器使用 PostgreSQL 16 和对象存储。每个临时沙箱运行 `oh-sidecar`，在只读 Git 镜像上叠加独立的 OverlayFS 可写层。 | 控制器重启时，伴随进程保持终端会话，缓存输出并通过双向认证的 TLS（mTLS）上报状态。审批通过后，在新沙箱中用新的运行编号和租约恢复。 |

本地服务监听 `18780` 端口。Unix 套接字 `~/.oh/run/oh.sock` 的文件权限为 `0600`。

**配对电脑**将 Ed25519 公钥绑定到 `owner_principal`，并选择 `private` 或 `team_shared` 可见范围。控制器只能向 `runs.device_id` 指定的电脑发送符合 `DeviceTask` 格式的任务。禁止下发任意 Shell 命令或修改 `~/.oh/node-policy.yaml`（权限为 `0600`）。

电脑用 `realpath` 解析 `allowed_workspace_roots`，排除 `~/.ssh`、`~/.claude`、`~/.gemini` 等私有路径。电脑在本地复验敏感操作的签名，核对记忆来源并准备模型输入。

控制器接收对话事件、结果、审查意见、失效记录的编号、`prefix_hash`，以及带 SHA-256 摘要的 `edge://` 链接。源码、命令行私有历史、Git 增量包和原始日志留在电脑上。获准查阅的日志片段只经内存转发。

获批后，由电脑创建本地分支，或直接推送到获准的远端。电脑随后回传分支名或审查链接。

**云端**通过 GitOps 管理 `oh-system`。在 `oh-sandboxes` 中为动态创建的沙箱设置 `Prune=false`。禁止沙箱直连公网、云元数据服务和数据库。

沙箱只允许连接经过 mTLS 认证的控制器、凭短期授权传输单个对象，或访问 `oh-egress-proxy:8443`。只有代理能在内存中给请求填入模型凭证或受限的 Git 令牌。

**每次启动模型流或调用工具前**，执行器或代理通过 `StoragePort` 同步核对 `runs.run_generation`。随后调用 `reserveBudget` 原子预扣费用。配对电脑也通过已建立的连接完成检查，不得仅凭缓存发起新请求。

- 运行编号过旧，返回 `409 STALE_LEASE`。
- 无法向存储端核实租约，返回 `503 LEASE_CHECK_UNAVAILABLE`。
- 余额不足以支付本次调用，返回 `402 BUDGET_EXHAUSTED`。

流结束后按实际用量结算。上游返回 `429` 或执行进程失联时，暂停使用该账号，切换账号后从最近的恢复点继续。本地交接时先用 `SIGKILL` 终止旧执行进程和脚本进程组，再递增运行编号。

### 3.2 运行状态

只有 `VERIFYING → SUCCEEDED` 才能让运行成功结束。审批通过后仍要继续执行和验收。

| 起始状态 | 目标状态 | 触发条件与处理 |
|---|---|---|
| `CREATED` | `LEASE_GRANTED` | 核对任务策略，预留预算并签发租约。 |
| `LEASE_GRANTED` | `RUNNING` | 核实工作区发来的就绪信号，启动会话。 |
| `CREATED` 或 `RUNNING` | `WAITING_FOR_DEVICE` | 等待指定电脑上线。回到原状态之前先检查任务是否已取消。 |
| `RUNNING` | `WAITING_FOR_MENTION` | 讨论成员等待点名，期间不消耗模型词元。被点名后恢复运行。连续 180 秒没有进展时，由时钟事件提醒负责人。 |
| `RUNNING` | `SWITCHING_MODE` → `RUNNING` | 在当前步骤结束时按 §3.3 切换协作方式。 |
| `RUNNING` | `AWAITING_APPROVAL` | 依次保存恢复点和对象版本，再释放工作区、更新原任务卡。等待期间不占用执行容器，不消耗模型词元。 |
| `AWAITING_APPROVAL` | `RUNNING` | 核实一次性审批签名，恢复获批的快照。 |
| `AWAITING_APPROVAL` | `CANCELLED` | 拒绝或超时后，撤销权限并退还预留金额，无需重启工作区。 |
| `RUNNING` | `VERIFYING` | 保存完整交接记录，启动独立验收。 |
| `VERIFYING` | `RUNNING` | 必做检查失败或仍有未解决的 P0 问题时，附上证据，退回修改。 |
| `VERIFYING` | `SUCCEEDED` | 当前风险等级要求的检查全部通过，且没有未解决的 P0 问题。长期保存证据并释放预留金额。 |
| 任意非终态 | `REWINDING` | 按 §4.3 加锁执行回退。若拒绝请求，原状态保持不变。 |
| 任意活跃运行 | `ABORTED_BY_EMERGENCY_STOP` | §4.4 的急停第一步一经提交，立即中止运行。驱动另行确认是否停稳。 |
| 任意活跃运行 | `CANCELLED` | 取消运行，撤销租约并退还预留金额。 |
| 任意活跃运行 | `BUDGET_EXHAUSTED` | 金额或回合数达到上限，停止发起新调用。 |

### 3.3 切换协作方式与交接

宿主根据子任务数量、路径重叠程度和风险选择协作方式。独立任务用 `queue` 排队，需要负责人分工时用 `lead`，限时只读讨论用 `team`。

`TaskPolicy` 固定 `initial_mode`、`allowed_modes` 和 `max_workers`。每次运行单独记录当前 `team_mode` 和从 1 开始的 `mode_version`。

1. 只有 `Lead` 或签名通过验证的操作员能申请切换。`switchMode` 对越权角色返回 `403 ROLE_DENIED`，对未经许可的模式返回 `403 MODE_NOT_ALLOWED`。路径冲突或连续两次验收失败时，`Queue Scheduler` 只能发出 `ModeChangeSuggested` 建议。
2. 用 CAS 进入 `SWITCHING_MODE`，暂停接收新步骤。完成当前步骤并保存恢复点。超时则终止执行进程或销毁沙箱。

   无论是否超时，都要按 §4.1 结束旧脚本的全部进程组后再切换。
3. 在 `current_input` 中加入 `ModeChange`。记录原模式、新模式、切换原因、交接摘要、代码树、产物链接、退出的成员和下一套策略。无需重发讨论全文。
4. 更新 `team_mode`，同时递增 `mode_version` 和 `run_generation`。撤销旧租约、更换工具策略并更新原任务卡，然后再继续。在 `lead` 模式下，只有获派任务的开发者可以在各自的授权范围内修改文件。

### 3.4 准备模型输入与核对记忆来源

`ContextCompiler` 按以下顺序生成 `ContextPack`。

| 分段 | 内容 |
|---|---|
| `rules` | 规则、角色和至多六个基础工具的简短声明。技能详情按需读取。省略时间戳、随机编号和完整工具定义。 |
| `sources` | 仓库事实和已核实的记忆。启动时先调用 `checkSources`，对照 `base_sha` 核实来源，再固定内容。只有这一段按 `memory_id` 排序。 |
| `history` | 对话摘要、摘录和脚本结果。按固定规则缩短过长的历史输出，保留原文链接。 |
| `current_input` | 本轮指令、点名、失效通知、交接与恢复信息、图片预览和按区间汇总的测量值。 |

同一次运行中，`rules` 和 `sources` 在各轮的内容须逐字节一致。用合并后的 SHA-256 摘要 `prefix_hash` 校验。

会话笔记、任务草稿、核实过的事实和自动检查分别保存。`addCandidate` 将新记录标为 `CANDIDATE`。只有状态为 `VERIFIED`、具备 V1–V3 证据并附有 `MemorySource` 的事实才默认进入 `sources`。

`MemorySource` 记录提交版本、文件、行号范围、语法树摘要和原文引句。合并后用 `git diff` 和 `markStaleByDiff` 核对受影响的来源。将失配项标为 `STALE`，后续快照不再收录，通过 `current_input` 提醒正在执行的任务。

同类返工出现至少两次后，可把笔记整理成可复用的技能，用 `proposeCheck` 提议新增自动检查。执行 `runFixedEval` 时，可信宿主或隔离容器只读挂载 `oh-evals`，核对控制器锁定的 `frozen_manifest.sha256`。用 `python3 -I oh-evals/graders/scorer.py` 评分，脚本权限为 `0444`。

摘要变化或分数下降时，拒绝采用该检查。只有分数提高且经人工确认后才能启用。

### 3.5 何时运行钩子，由谁验收

`HookBridge` 在 `DriverPort` 和 `PluginHost` 之间转换事件。先执行必需的内置钩子，再执行经过核验的 `hooks/hooks.json` 中登记的脚本。命令行客户端可通过标准输入把 JSON 交给 `oh hook run <event>`。

客户端缺少启动、退出或交接回调时，由外层程序补齐。只读角色所用客户端若无法在工具调用前执行钩子，必须只读挂载文件或撤销写权限。`ApiRunner` 同步调用同一套函数。

| 事件 | 操作 | 失败时 |
|---|---|---|
| `session_start` | 启动或恢复时复核来源，加载角色、策略和 `sources`。 | 阻止启动。 |
| `turn_start` | 宿主核实租约并预扣费用后加入 `current_input`。 | 只有加入提示词失败时才可继续。 |
| `pre_tool_use` | 每次调用前检查工具、参数和路径。 | 拒绝调用，退出码为 2。解析失败或异常时同样拒绝。 |
| `post_tool_use` | 隐去敏感信息，保存长输出并保留摘录。 | 发出警告，保留原摘要。 |
| `pre_compact` | 缩短历史记录前保存关键结论和报错行。 | 发出警告后继续。 |
| `subagent_stop` | 核对并保存 `Handoff` 的六项内容。 | 补齐缺项后才接受交接。 |
| `stop` | 检查未完成的验收项和后台任务。 | 阻止正常退出。 |
| `session_end` | 退出、成员离开或暂停等审批时，核对最后的恢复点、对象版本和对话。保存摘要并释放配额锁。 | 暂停前须确认快照已保存，才能销毁工作区。 |

交接记录要写明结论、文件快照、产物、验证结果、风险和范围。代码依赖违规时，持续集成以退出码 1 失败。

**调用前**，`pre-tool-use.mjs` 检查角色、模式、允许与禁止的路径、工具名和参数。它会拦截负责人或只读成员写文件、越界修改、改动 `oh-evals/` 或受保护的锁文件，以及跳过测试的尝试。退出码 0 允许宿主继续检查，退出码 2 会把拒绝原因写到标准错误。

**提交后**，宿主在独立的只读工作树或断网容器中验收已保存的代码树。小改动（`low`）做 V1，常规开发（`standard`）做 V1 和 V3，涉及核心契约、安全或状态机的高风险修改（`high`）做全部三项。完整流程的模型词元消耗估计为原来的 1.3 至 1.5 倍。

1. **V1 Checks** 核对 `base_sha..tree_sha` 涉及的授权路径和受保护文件，扫描变更行中是否有密钥。去掉 `--dry-run`、`--skip-tests`、`--no-verify`，运行项目原生构建、全量测试和锁定的插件检查。全程不调用模型，记录 `CheckResult` 和证据，失败即退回。
2. **V2 Test Author** 只根据需求和公开契约写测试。读取补丁、私有日志、私有附件、私有对象版本或 `team_messages` 时返回 `403 ACCESS_DENIED`。另由独立进程在候选版本上执行这些测试。
3. **V3 Reviewer** 必须来自与开发者不同的模型家族。审查员在指定范围内核对补丁和现有证据，将每项问题的位置、证据和级别写入 `ReviewComment`。只有必做检查全部通过且没有未解决的 P0 问题时，`ReviewResult` 才能标为通过。

<a id="section-4"></a>

## 4. 工具调用与外部动作

### 4.1 直接调用工具或通过脚本调用

`ToolService` 定义两个方法。`searchTools` 列出调用者可见的工具，`callTool` 检查并执行一次 `ToolInvocation` 请求。找到工具后仍须核实调用权限。

| 来源 | 入口 | 允许的 `ToolAccess` |
|---|---|---|
| `direct` | `oh tool search <query>` 和 `oh tool call <tool_id> --json <args>` | `DIRECT_ONLY`、`BOTH`、`COMMAND_ONLY` |
| `script` | 无界面模型在四个基础工具之外只增加 `find_tools` 和 `run_script`。脚本只能用 `oh.call(tool_id, args)` 调用宿主工具。 | `BOTH`、`SCRIPT_ONLY` |

守护进程向两种驱动提供同一个 `ToolRunner` 实现。直接调用和脚本中的每一次 `oh.call` 都按以下步骤执行。

1. 运行 `pre_tool_use` 检查参数和路径。外部编程客户端也给自带的文件和终端工具挂载同一钩子。
2. 核对 `ToolAccess` 和 `TaskPolicy`。检查运行编号和对象版本，按 §3.1 预扣预算，再核对下表中的脚本上限。
3. 所有检查都通过才执行工具。将放行和拒绝两种结果都写入 `events`，通过 `parent_call_id` 关联外层调用。
4. 运行 `post_tool_use`，隐去敏感信息并保存长输出。按 §4.2 的字节上限返回 `ToolResult`，失败时保留原错误码。

脚本请求 `DIRECT_ONLY` 或 `COMMAND_ONLY` 工具时，返回 `403 TOOL_NOT_ALLOWED_IN_SCRIPT`。超出任务授权范围时，返回 `403 SCOPE_DENIED`。达到以下任一上限，终止本批脚本并返回 `429 SCRIPT_LIMIT_REACHED`。

| 每批上限 | 统计对象 |
|---|---|
| `max_subcalls=40` | 工具调用总次数 |
| `max_same_call_fails=4` | 同一调用的失败次数 |
| `max_consecutive_errors=8` | 连续报错次数 |

**本机脚本**

用 `monty` 做纯计算，禁止发起宿主系统调用。本机和配对电脑上的 `clean_proc` 脚本都须使用独立进程组。移除名称命中 `KEY/TOKEN/SECRET/PASSWORD/AUTH/CREDENTIAL/COOKIE` 的环境变量。

macOS 用 `sandbox-exec`，Linux 用 `bwrap` 和 Landlock 隔离文件和网络。只允许访问当前工作树和明确授权的路径。禁止访问 `~/.oh/state`、`~/.oh/artifacts`、`~/.oh/run/oh.sock` 和 `~/.oh/node-policy.yaml`。

同样禁止读取 `~/.ssh`、`~/.claude`、`~/.gemini` 等私有目录。隔离功能不可用或自检失败时，禁用 `clean_proc` 并返回 `403 SANDBOX_UNAVAILABLE`。保留 `monty` 和两条直接调用工具的命令。

**云端脚本**

由 `oh-sidecar` 执行。本地 `script.Channel` 每帧以 4 字节大端长度值开头。双向 `RunScript` 数据流使用 mTLS，以 `batch_id` 和 `subcall_id` 配对请求与应答。

脚本收到结果或拒绝码后才能计算下一次调用。除 §4.4 的紧急撤权外，变更执行环境、`team_mode` 或 `run_generation` 前先调用 `stopScriptProcesses`。用 `killpg(SIGKILL)` 终止旧进程组，确认组内所有进程都已退出后再接收新工作。

### 4.2 返回结果、保存状态与展示附件

**`ToolResult`** 返回给模型的全部内容默认最多 4096 字节，链接也计入上限。超过 4 KB 的原文另存为产物。在剩余空间内选取首尾各十行和报错上下文。

耗时 `wall_s` 只写入审计日志 `host_trace`。按固定规则去除无关内容，再依次缩短 `excerpt`、删除辅助数据、精简 `hints`。原文另存时始终保留 `output_uri`。

**`StateRef`** 标明某次运行、某个步骤中的对象版本、来源和可见范围。较大的数据保存为不可变产物。读取时优先查本步暂存的 `pendingState`，再查 `state_versions`，让同一步中的下一次调用看到最新值。

只有 `status=CURRENT` 的最新版本允许写入。旧版本或状态为 `STALE`、`UNVERIFIED`、`REVOKED` 的记录均返回 `409 STALE_STATE`。在 `stale_ids` 中列出受影响的对象编号。

每步结束时先核实不可变对象。用一次 `saveCheckpoint` 事务先写 `checkpoints(run_id, step)`，再写暂存版本并将旧版标为失效。恢复点将 `tree_sha` 与 `transcript_ref`、`transcript_line` 配对，供进程重启或暂停后恢复。

**`Attachment`** 按 SHA-256 摘要保存文件，记录 `artifacts.kind='attachment'`。用文件头核对声明的 MIME 类型，拒绝类型不符的文件。禁止将原始字节或 Base64 写入 `events` 和 JSONL 对话记录。

用 `requestImageVariantId` 缓存按各模型要求生成的可复现预览。每轮在 `current_input` 中最多加入四张图。使用完毕或移出窗口后只保留 URI 和 `description`。

预览和 `oh media crop` 裁剪结果沿用原件权限。连续测量值先按区间汇总，再写入 `current_input`，其他段不接收这些数据。

### 4.3 发送外部动作时如何回退

执行 `oh rewind <run_id> --to <step> [--fork] [--replan]` 时，设目标步骤为 `k`。检查同一运行中所有 `step > k` 的外部动作。`undo_policy` 说明动作生效后如何处理。

| 策略 | 要求 |
|---|---|
| `RESTORE_SNAPSHOT` | 须能证明恢复文件和状态就能撤销全部变更。 |
| `COMPENSATE` | 在 `compensation_json` 中登记补偿操作。重复执行也只能生效一次。 |
| `IRREVERSIBLE` | 未声明策略时使用此项。若仍待发送，依然可以取消。 |

**先锁定记录**

`StoragePort.commitRewind` 从首次读取到提交或回滚只用一个写事务。PostgreSQL 16 用下列查询锁定相关记录。并发的 `claimExternalActions` 用 `FOR UPDATE SKIP LOCKED` 跳过这些记录。

`SELECT * FROM external_actions WHERE run_id=$1 AND step>$2 FOR UPDATE`

使用 WAL 的 SQLite 在读取前执行 `BEGIN IMMEDIATE` 取得写锁。同一条 `PENDING` 记录不能在取消的同时被改为 `SENDING`。

**为整组动作选择一个方案**

把锁定的记录、运行状态、目标步骤、是否另开运行、已验签操作和当前时间交给 `planRewind`。这个纯函数不访问数据库。按下表顺序采用第一条命中的规则。

| 优先级 | 条件 | 处理 |
|---|---|---|
| 1 | 任一动作处于 `SENDING` | 拒绝回退和另开运行。即使已批准重新规划也必须等发送结束。 |
| 2 | 任一动作处于 `UNKNOWN_OUTCOME`，或有 `SENT` 且为 `IRREVERSIBLE` 的动作 | 拒绝普通回退。只有另经批准的 `forkAndReplan` 才能继续，不安排补偿。 |
| 3 | 至少一项 `SENT` 动作的策略为 `COMPENSATE` | 使用 `forkAndCompensate`。只对这些已确认发出的动作按倒序安排幂等补偿。在 `current_input` 中说明进度，完成后才标为 `COMPENSATED`。 |
| 4 | 其他情况，包括没有动作、只有 `PENDING`，或已 `SENT` 的动作都可用 `RESTORE_SNAPSHOT` 还原 | 用 `restoreCheckpoint` 在原运行中恢复或另开运行，无需补偿。 |

**无法回退时**，立即 `ROLLBACK` 并释放锁，不改数据库，也不消耗 `nonce`。返回 `409 REWIND_BLOCKED`，列出阻止回退的动作及其 `action_digest`。

`--replan` 用来申请重新规划。须另签 `confirm_forward_replan`，普通 `rewind` 签名无效。

签名绑定 `approver_principal_id`、`policy_id`、`tree_sha` 和 `action_kind`。还须绑定当前 `action_digest`、`card_rev`、新的 `nonce` 和 `exp`。

再次提交时，新开写事务，加锁重读并按当前事实核对签名。仍有 `SENDING` 动作时，回滚并返回 `409 REWIND_BLOCKED`。获准另开的运行必须在 `current_input` 保留不可删除的提示，列明已经发生和结果未明的动作。

**所有获准方案都要核对待取消的动作**

`expectedPendingIds` 包含锁定快照中所有 `PENDING` 动作的编号。比如一条消息已经发出且无法撤回，另一条仍待发送。即使获批重新规划，也必须取消第 `k` 步之后仍待发送的消息。

1. 在同一事务中取消待发动作并收集返回的编号。

   ```text
   UPDATE external_actions
   SET state='CANCELLED_BY_REWIND'
   WHERE run_id=$1 AND step>$2 AND state='PENDING'
   RETURNING action_id
   ```

2. 返回的编号集合和行数都必须与 `expectedPendingIds` 完全一致，空集也要核对。任何差异都须整笔回滚，不消耗一次性随机数、不创建子运行、不安排补偿。重新加锁、读取和规划，因为另一进程可能已开始发送。
3. 完全匹配后才能消耗一次性随机数，恢复或创建运行，先写入目标运行在 `k` 的恢复点。再按恢复点外键复制截至 `step <= k` 时有效的对象版本，后续版本留在原运行。仅 `forkAndCompensate` 需要在此事务安排补偿，所有变更一并提交。
4. 还原文件前先停止旧执行进程。恢复 `tree_sha`，再用 `rewindSession` 将对话副本截到配对的行。引擎不支持按行恢复时，用该代码树和事件摘要重启会话，完整保留只追加的历史记录。

### 4.4 独占资源与急停

每个操作只能登记为 `READ` 或 `CONTROL` 之一。凡是会改变外部状态的操作都属于 `CONTROL`。默认关闭控制权限（`control_enabled=0`），检查结果为 `PASSED` 也不能自动开启。

控制权限关闭、`check_status` 为 `UNCHECKED` 或 `FAILED` 时，拒绝控制操作和新执行租约。`safety_status` 为 `STOP_PENDING` 或 `STOP_CONFIRMED` 时也一样。以上情况均返回 `423 RESOURCE_LOCKED`。

`acquireLease` 递增并返回 `resourceGeneration`。每次控制请求都要核对 `(resourceId, runId, resourceGeneration, runGeneration)`、租约有效期和当前安全状态。编号过旧或租约已过期时返回 `409 STALE_LEASE`。

新版 `ResourceLimits` 收紧限制时立即生效，放宽限制时须重新授权。控制超时后，本地驱动进入 `SAFE_HOLD` 并继续执行安全限制。此时仍不能确认资源已经停稳。

`releaseLease` 的更新条件为 `WHERE resource_id=? AND holder_run_id=? AND resource_generation=?`。同时设置 `expires_at_ms=0` 和 `control_enabled=0`，**保留该行**。即使是同一次运行，重新取得租约后，迟到的旧释放请求也要返回 `released=false`，不得影响新租约。

**急停**可通过命令 `oh emergency-stop <target> --reason <text>` 发起。客户端也可调用 `POST /v1/channels/resources/{resource_id}/emergency-stop`。请求绕过模型、模型执行器和所有插件，无需等待普通租约。

1. **先撤销权限并中止运行。**

   在同一事务中设为 `STOP_PENDING`，清零租约有效期和控制开关。递增 `resource_leases.resource_generation` 和 `runs.run_generation`。同时设置 `runs.state='ABORTED_BY_EMERGENCY_STOP'`。

   提交后代理和设备立即拒绝旧请求，宿主终止本地和伴随进程组，无需等待驱动答复。
2. **再向驱动确认是否停稳。** 直接调用可重试的 `emergencyStop(resourceId, reason)`，将每次结果、耗时和驱动报告的错误追加到 `stop_attempts_json`。只有 `EmergencyStopResult` 明确返回 `stop_confirmed === true`，才能设置 `STOP_CONFIRMED` 并返回 `200`。

超时、报错或收到其他答复时，保留 `STOP_PENDING`，返回 `504 STOP_UNCONFIRMED`。任务卡持续突出显示警告，操作员可以再次发起急停。

即使驱动已确认停稳，原运行也已结束，控制权限仍锁定。不得自动复位，恢复时禁止重放被中断的实际操作或预演。

<a id="section-5"></a>

## 5. 保存、清理与迁移数据

### 5.1 保存恢复点和产物

**本机快照**

在 `~/.oh/shadow/<repo-hash>/` 下通过 `objects/info/alternates` 只读访问已有 Git 对象。每次运行使用独立的 `GIT_INDEX_FILE`，设置 `gc.auto=0` 并执行 `git write-tree`。用 `refs/oh-shadow/<task>/<run>/step-<n>` 保留该代码树。

恢复时在隔离工作树内执行 `git read-tree -u --reset <tree_sha>`。不得修改开发者的暂存区或分支。

**云端快照**

由伴随进程基于只读镜像执行 `git pack-objects --thin --revs`。将结果上传到 `staging/trees/<task>/<run>/<tree_sha>.pack`。目标机器用 `git index-pack` 和 `git read-tree` 恢复。

设计目标是本机恢复少于 20 毫秒、跨机恢复少于 300 毫秒，尚待实测。

**产物链接**使用 `artifact://<run>/<kind>/<name>?sha256=<digest>`。允许的类型为 `log`、`diff`、`report`、`attachment` 和 `state`。工具输出、对话记录和测试日志可以归入 `log`。

- 本机文件通过原子重命名保存到 `~/.oh/artifacts/<task>/<run>/<kind>/`，权限设为 `0440`。
- 云端对象保存在 `staging/artifacts/<task>/<run>/<kind>/`。每次签发的 `PUT` 或 `GET` 授权只适用于一个对象，有效期为 60 秒。禁止共享可写文件系统和沙箱之间直接传输文件。

用 CAS 提交元数据或恢复点之前，先核对不可变对象的 SHA-256 和字节数。登记元数据后才能签发 URI。

每次读取都须按 §8 核对调用者角色和 `visibility_scope`。四种可见范围为 `public_spec`、`private_changes`、`review_result` 和 `admin_audit`。无权读取私有内容时返回 `403 ACCESS_DENIED`。

只返回获准查看的片段和摘要，不泄露其他沙箱的路径或凭证。

```text
oh artifact read <uri> [--lines L1..L2 | --tail N | --grep <pattern>]
oh media crop <uri> --bbox x,y,w,h
```

### 5.2 文件保留期

| `retention_tier` | 保留期 | 处理方式 |
|---|---|---|
| `ephemeral` | 工作期间的临时文件 | 只有恢复点和已保存结果都不再引用时，才能清理临时副本。 |
| `run_scoped` | 整个运行期间，结束后本机再保留 7 天，云端再保留 14 天 | 等待、切换模式和验收期间保留代码树及产物。到期后删除快照引用，清理本机对象和文件，或让云端对象过期。保留摘要和字节数。 |
| `durable` | 明确指定后永久保留 | 用 `oh artifact promote` 将验收结果、问题证据、采纳的报告、已核实的引文或检查移入长期存储，清除到期时间。 |

任务活跃期间保留所有已保存的代码树和产物，供回退或恢复使用。上传后若在提交引用前崩溃，满 24 小时后清理无引用的对象。这项清理不能删除仍有有效引用的对象。

### 5.3 升级数据库并保留历史记录

`schema_migrations` 的主键是 `(scope, version)`。每个范围内的版本号使用递增的正整数 `INT`。`YYYYMMDDHHMMSS` 格式的时间戳放在迁移名称中，因为 14 位数字超出 PostgreSQL 的 `INT` 范围。

执行器支持 `auto` 和 `manual` 两种方式。以下作用域检查区分大小写。

`scope = 'core' OR (substr(scope, 1, 7) = 'plugin:' AND length(scope) > 7)`

`core` 迁移的 `plugin_lock_sha256` 必须为空，插件迁移必须填入 `oh-plugins.lock` 的摘要。

**SQLite WAL**

用 `lstat` 检查数据库和锁文件，拒绝符号链接。先在 `~/.oh/state/.ledger.migrate.lock` 上取得排他 `flock`，再执行 `BEGIN IMMEDIATE`。校验及提交或回滚全部完成后才能释放文件锁。

**PostgreSQL 16** 使用专门的迁移连接池。加锁、扫描、提交或回滚以及显式解锁都使用同一连接。释放咨询锁后才能归还连接。

设置 `lock_timeout = '30s'`。超时则中止启动，由 Kubernetes 重试。控制器的初始化容器只执行 `--core`，重复运行不会重复应用同一版本。

```text
SELECT pg_advisory_lock(hashtext('oh_migrate:' || scope))
SELECT pg_advisory_unlock(hashtext('oh_migrate:' || scope))
```

**启动顺序与失败处理**

1. 先锁定 `core`。每次启动时，`MigrationRunner` 都要为已锁定范围内的**每个** `APPLIED` 版本重算 `checksum_sha256`。发现失配就写入审计事件，返回 `500 MIGRATION_CHECKSUM_MISMATCH`。
2. 原有 `APPLIED` 记录保持不变。禁止覆盖、重新插入或改为 `FAILED`。原文件恢复之前，每次重启都须能再次检出失配。
3. 历史校验通过后，只执行尚未应用的版本。每个版本的变更和 `APPLIED` 记录一起提交。执行出错时先回滚该版本，再记录失败。
4. 只有从未应用的版本才能新增或更新为 `FAILED`。修正后重试成功时可以改为 `APPLIED`。释放锁，若核心迁移失败则阻止启动，`/readyz=503`。
5. 核心迁移成功后，逐个核对插件锁定的提交和 `manifest_sha256`。取得对应的 `plugin:<id>` 锁，重复校验和迁移步骤。无论成败都须释放锁。
6. 插件校验失配或执行失败时，只把该插件的内存状态设为 `DISABLED_BY_MIGRATION_FAILURE`。卸载该插件的钩子和工具。核心、内置钩子和其他正常插件仍可用，`/readyz=200`。

插件只能通过 `PluginStatePort` 访问跨任务配置和可重建的缓存。`plugin_records` 按 `plugin_id`、`namespace` 和 `record_key` 隔离数据。插件不能获取原始数据库连接，也不能修改核心表结构。

随步骤变化的状态写入 `state_versions`。需要写入共享外部系统时，通过 `external_actions` 登记动作。

滚动升级时，新列必须允许空值或有默认值，使 N−1 和 N 两个版本能够同时运行。只有后续大版本确认没有引用后，才能删除旧列。禁止自动执行会破坏数据的降级操作。

```text
oh migrate status [--core | --plugin <id>] [--json]
oh migrate run [--core | --plugin <id>] [--version <V>] [--dry-run]
```

<a id="section-6"></a>

## 6. 数据库结构

SQLite 使用预写日志（WAL）模式，与 PostgreSQL 16 共用以下 16 张表。每个 SQLite 连接都要执行 `PRAGMA foreign_keys = ON`。两种数据库的整型开关都用 `0` 和 `1`。

在同一事务里先写恢复点，再写引用它的对象版本。两者通过外键 `(run_id, step)` 关联。迁移范围只能是 `core`，或区分大小写的 `plugin:` 加非空插件编号。

```sql
CREATE TABLE tasks (
  task_id TEXT NOT NULL PRIMARY KEY,
  title TEXT NOT NULL,
  requester_id TEXT NOT NULL,
  channel_type TEXT NOT NULL,
  card_id TEXT NOT NULL UNIQUE,
  card_rev BIGINT NOT NULL DEFAULT 1 CHECK (card_rev >= 1),
  status TEXT NOT NULL CHECK (status IN ('OPEN', 'IN_PROGRESS', 'SUCCEEDED', 'CANCELLED')),
  created_at BIGINT NOT NULL
);

CREATE TABLE task_policies (
  policy_id TEXT NOT NULL PRIMARY KEY,
  task_id TEXT NOT NULL REFERENCES tasks(task_id) ON DELETE CASCADE,
  allowed_paths_json TEXT NOT NULL,
  allowed_tools_json TEXT NOT NULL DEFAULT '[]',
  allowed_models_json TEXT NOT NULL,
  excluded_families_json TEXT NOT NULL DEFAULT '[]',
  initial_mode TEXT NOT NULL CHECK (initial_mode IN ('queue', 'lead', 'team')),
  allowed_modes_json TEXT NOT NULL,
  max_workers INT NOT NULL DEFAULT 1 CHECK (max_workers >= 1),
  risk_tier TEXT NOT NULL CHECK (risk_tier IN ('low', 'standard', 'high')),
  budget_cap_usd NUMERIC(12,4) NOT NULL CHECK (budget_cap_usd > 0),
  max_turns INT NOT NULL CHECK (max_turns >= 1),
  created_at BIGINT NOT NULL
);

CREATE TABLE devices (
  device_id TEXT NOT NULL PRIMARY KEY,
  owner_principal TEXT NOT NULL,
  display_name TEXT NOT NULL,
  pubkey_ed25519 TEXT NOT NULL UNIQUE,
  local_only INT NOT NULL DEFAULT 1 CHECK (local_only IN (0, 1)),
  features_json TEXT NOT NULL DEFAULT '[]',
  status TEXT NOT NULL CHECK (status IN ('ONLINE', 'OFFLINE', 'REVOKED')),
  last_heartbeat_at BIGINT NOT NULL,
  paired_at BIGINT NOT NULL
);

CREATE TABLE runs (
  run_id TEXT NOT NULL PRIMARY KEY,
  task_id TEXT NOT NULL REFERENCES tasks(task_id) ON DELETE CASCADE,
  policy_id TEXT NOT NULL REFERENCES task_policies(policy_id),
  parent_run_id TEXT REFERENCES runs(run_id),
  fork_from_step INT,
  device_id TEXT REFERENCES devices(device_id),
  state TEXT NOT NULL CHECK (state IN (
    'CREATED', 'LEASE_GRANTED', 'RUNNING', 'WAITING_FOR_DEVICE',
    'WAITING_FOR_MENTION', 'SWITCHING_MODE', 'AWAITING_APPROVAL',
    'VERIFYING', 'SUCCEEDED', 'REWINDING',
    'ABORTED_BY_EMERGENCY_STOP', 'CANCELLED', 'BUDGET_EXHAUSTED'
  )),
  team_mode TEXT NOT NULL CHECK (team_mode IN ('queue', 'lead', 'team')),
  mode_version BIGINT NOT NULL DEFAULT 1 CHECK (mode_version >= 1),
  run_generation BIGINT NOT NULL DEFAULT 1 CHECK (run_generation >= 1),
  account_fp8 TEXT,
  approval_expires_at BIGINT,
  version BIGINT NOT NULL DEFAULT 1 CHECK (version >= 1),
  created_at BIGINT NOT NULL,
  updated_at BIGINT NOT NULL
);

CREATE TABLE events (
  run_id TEXT NOT NULL REFERENCES runs(run_id) ON DELETE CASCADE,
  seq BIGINT NOT NULL CHECK (seq >= 1),
  step INT NOT NULL CHECK (step >= 0),
  event_type TEXT NOT NULL,
  actor_role TEXT NOT NULL,
  parent_call_id TEXT,
  payload_json TEXT NOT NULL,
  created_at BIGINT NOT NULL,
  PRIMARY KEY (run_id, seq)
);

CREATE TABLE external_actions (
  action_id TEXT NOT NULL PRIMARY KEY,
  run_id TEXT NOT NULL REFERENCES runs(run_id) ON DELETE CASCADE,
  step INT NOT NULL CHECK (step >= 0),
  action_type TEXT NOT NULL,
  target_ref TEXT NOT NULL,
  undo_policy TEXT NOT NULL DEFAULT 'IRREVERSIBLE' CHECK (
    undo_policy IN ('RESTORE_SNAPSHOT', 'COMPENSATE', 'IRREVERSIBLE')
  ),
  state TEXT NOT NULL CHECK (state IN (
    'PENDING', 'SENDING', 'SENT', 'UNKNOWN_OUTCOME',
    'CANCELLED_BY_REWIND', 'COMPENSATED'
  )),
  payload_json TEXT NOT NULL,
  compensation_json TEXT,
  idempotency_key TEXT NOT NULL UNIQUE,
  created_at BIGINT NOT NULL,
  updated_at BIGINT NOT NULL,
  CHECK (undo_policy <> 'COMPENSATE' OR compensation_json IS NOT NULL)
);

CREATE TABLE run_leases (
  lease_jti TEXT NOT NULL PRIMARY KEY,
  run_id TEXT NOT NULL REFERENCES runs(run_id) ON DELETE CASCADE,
  worker_id TEXT NOT NULL,
  run_generation BIGINT NOT NULL CHECK (run_generation >= 1),
  issued_at_ms BIGINT NOT NULL,
  expires_at_ms BIGINT NOT NULL,
  last_heartbeat_ms BIGINT NOT NULL,
  CHECK (expires_at_ms >= issued_at_ms)
);

CREATE TABLE budget_entries (
  run_id TEXT NOT NULL REFERENCES runs(run_id) ON DELETE CASCADE,
  entry_seq BIGINT NOT NULL CHECK (entry_seq >= 1),
  entry_kind TEXT NOT NULL CHECK (entry_kind IN ('HOLD', 'RESERVE', 'SETTLE', 'REFUND')),
  amount_usd NUMERIC(12,4) NOT NULL,
  ref_key TEXT NOT NULL UNIQUE,
  created_at BIGINT NOT NULL,
  PRIMARY KEY (run_id, entry_seq)
);

CREATE TABLE checkpoints (
  run_id TEXT NOT NULL REFERENCES runs(run_id) ON DELETE CASCADE,
  step INT NOT NULL CHECK (step >= 0),
  tree_sha TEXT NOT NULL,
  transcript_ref TEXT NOT NULL,
  transcript_line INT NOT NULL CHECK (transcript_line >= 0),
  created_at BIGINT NOT NULL,
  PRIMARY KEY (run_id, step)
);

CREATE TABLE artifacts (
  artifact_uri TEXT NOT NULL PRIMARY KEY,
  run_id TEXT NOT NULL REFERENCES runs(run_id) ON DELETE CASCADE,
  kind TEXT NOT NULL CHECK (kind IN ('log', 'diff', 'report', 'attachment', 'state')),
  visibility_scope TEXT NOT NULL CHECK (
    visibility_scope IN ('public_spec', 'private_changes', 'review_result', 'admin_audit')
  ),
  retention_tier TEXT NOT NULL CHECK (retention_tier IN ('ephemeral', 'run_scoped', 'durable')),
  storage_key TEXT NOT NULL,
  sha256 TEXT NOT NULL,
  byte_size BIGINT NOT NULL CHECK (byte_size >= 0),
  media_type TEXT,
  description TEXT,
  expires_at BIGINT,
  created_at BIGINT NOT NULL,
  CHECK (kind <> 'attachment' OR (media_type IS NOT NULL AND description IS NOT NULL))
);

CREATE TABLE memory_sources (
  memory_id TEXT NOT NULL PRIMARY KEY,
  created_by_run TEXT NOT NULL REFERENCES runs(run_id),
  verification_status TEXT NOT NULL CHECK (
    verification_status IN ('CANDIDATE', 'VERIFIED', 'STALE')
  ),
  summary TEXT NOT NULL,
  file_path TEXT NOT NULL,
  start_line INT NOT NULL CHECK (start_line >= 1),
  end_line INT NOT NULL CHECK (end_line >= start_line),
  base_sha TEXT NOT NULL,
  ast_sha256 TEXT NOT NULL,
  quote TEXT NOT NULL,
  supersedes_id TEXT REFERENCES memory_sources(memory_id),
  version BIGINT NOT NULL DEFAULT 1 CHECK (version >= 1),
  updated_at BIGINT NOT NULL
);

CREATE TABLE review_comments (
  comment_id TEXT NOT NULL PRIMARY KEY,
  run_id TEXT NOT NULL REFERENCES runs(run_id) ON DELETE CASCADE,
  reviewer_family TEXT NOT NULL,
  severity TEXT NOT NULL CHECK (severity IN ('P0', 'P1', 'P2')),
  status TEXT NOT NULL CHECK (status IN ('OPEN', 'RESOLVED', 'OVERRULED_WITH_NOTE')),
  location TEXT NOT NULL,
  summary TEXT NOT NULL,
  evidence_uri TEXT NOT NULL REFERENCES artifacts(artifact_uri),
  resolution_note TEXT,
  created_at BIGINT NOT NULL,
  CHECK (status = 'OPEN' OR (resolution_note IS NOT NULL AND length(resolution_note) > 0))
);

CREATE TABLE state_versions (
  run_id TEXT NOT NULL,
  object_id TEXT NOT NULL,
  version BIGINT NOT NULL CHECK (version >= 1),
  step INT NOT NULL CHECK (step >= 0),
  artifact_uri TEXT NOT NULL REFERENCES artifacts(artifact_uri),
  source_type TEXT NOT NULL CHECK (source_type IN ('git_blob', 'db_row', 'external_etag')),
  source_value TEXT NOT NULL,
  status TEXT NOT NULL CHECK (status IN ('CURRENT', 'STALE', 'UNVERIFIED', 'REVOKED')),
  created_at BIGINT NOT NULL,
  PRIMARY KEY (run_id, object_id, version),
  FOREIGN KEY (run_id, step) REFERENCES checkpoints(run_id, step) ON DELETE CASCADE
);

CREATE TABLE resource_leases (
  resource_id TEXT NOT NULL PRIMARY KEY,
  resource_kind TEXT NOT NULL,
  holder_run_id TEXT REFERENCES runs(run_id),
  resource_generation BIGINT NOT NULL DEFAULT 0 CHECK (resource_generation >= 0),
  expires_at_ms BIGINT NOT NULL DEFAULT 0 CHECK (expires_at_ms >= 0),
  control_enabled INT NOT NULL DEFAULT 0 CHECK (control_enabled IN (0, 1)),
  check_status TEXT NOT NULL DEFAULT 'UNCHECKED' CHECK (
    check_status IN ('UNCHECKED', 'PASSED', 'FAILED')
  ),
  limits_json TEXT NOT NULL DEFAULT '{}',
  safety_status TEXT NOT NULL DEFAULT 'SAFE_IDLE' CHECK (
    safety_status IN ('SAFE_IDLE', 'ACTIVE', 'SAFE_HOLD', 'STOP_PENDING', 'STOP_CONFIRMED')
  ),
  stop_confirmed INT NOT NULL DEFAULT 0 CHECK (stop_confirmed IN (0, 1)),
  stop_attempts_json TEXT NOT NULL DEFAULT '[]',
  updated_at BIGINT NOT NULL,
  CHECK (control_enabled = 0 OR (check_status = 'PASSED' AND expires_at_ms > 0))
);

CREATE TABLE schema_migrations (
  scope TEXT NOT NULL,
  version INT NOT NULL CHECK (version > 0),
  name TEXT NOT NULL,
  checksum_sha256 TEXT NOT NULL,
  plugin_lock_sha256 TEXT,
  status TEXT NOT NULL CHECK (status IN ('APPLIED', 'FAILED')),
  applied_by TEXT NOT NULL,
  applied_at BIGINT NOT NULL,
  PRIMARY KEY (scope, version),
  CHECK (
    (scope = 'core' AND plugin_lock_sha256 IS NULL)
    OR (
      substr(scope, 1, 7) = 'plugin:'
      AND length(scope) > 7
      AND plugin_lock_sha256 IS NOT NULL
    )
  )
);

CREATE TABLE plugin_records (
  plugin_id TEXT NOT NULL,
  namespace TEXT NOT NULL,
  record_key TEXT NOT NULL,
  schema_version INT NOT NULL CHECK (schema_version >= 1),
  plugin_lock_sha256 TEXT NOT NULL,
  payload_json TEXT NOT NULL,
  version BIGINT NOT NULL DEFAULT 1 CHECK (version >= 1),
  updated_at BIGINT NOT NULL,
  PRIMARY KEY (plugin_id, namespace, record_key),
  CHECK (length(plugin_id) > 0 AND length(namespace) > 0 AND length(record_key) > 0)
);

CREATE INDEX idx_runs_task_state ON runs(task_id, state);
CREATE INDEX idx_external_actions_run_step ON external_actions(run_id, step, state);
CREATE INDEX idx_state_versions_lookup ON state_versions(run_id, object_id, version DESC);
```

<a id="section-7"></a>

## 7. 命令与网络协议

### 7.1 OH Channel API v1

Web / ChatOps / TUI 客户端展示同一份 `ApprovalRequest`。布局和按钮分别放在 `oh-ui-web`、`oh-ui-chat` 和 `oh-ui-tui` 中。控制器逐次检查请求权限。

| 方法 | 路径 | 权限 | 行为 |
| --- | --- | --- | --- |
| `POST` | `/v1/channels/tasks` | `channels:operate` | 创建任务，在 `TaskPolicy` 中指定初始和可选模式，预留预算。 |
| `GET` | `/v1/channels/runs/{run_id}/events?since_seq=N` | `channels:read` | 通过服务器发送事件或 WebSocket 按顺序发送 `N` 之后的事件。重连时从上次收到的序号继续。 |
| `POST` | `/v1/channels/cards/{card_id}/actions` | `channels:operate` | 核验当前任务卡上的签名操作，包括启用资源控制和批准重新规划。 |
| `POST` | `/v1/channels/runs/{run_id}/rewind` | `channels:operate` | 锁定第 `k` 步之后的动作。按第 4.3 节核对全部待取消编号后，恢复进度或另开运行。 |
| `POST` | `/v1/channels/runs/{run_id}/mode` | `channels:operate` | 获准后进入 `SWITCHING_MODE`。先结束旧脚本，再递增 `mode_version` 和 `run_generation`。 |
| `POST` | `/v1/channels/runs/{run_id}/cancel` | `channels:operate` | 更新运行编号，停止代理转发。取消运行无法证明设备已停稳。 |
| `POST` | `/v1/channels/resources/{resource_id}/emergency-stop` | `channels:operate` | 先撤销权限、中止运行，再直连驱动。只有 `stop_confirmed === true` 才返回 `200`，否则返回 `504`。 |

### 7.2 签名与重复请求

每个渠道都在原任务卡上更新进度。`ChannelPort.verifyActionSignature` 按以下签名字段核对审批人、当前请求和有效期。

```text
approver_principal_id + policy_id + tree_sha + action_kind + action_digest? + card_rev + nonce + exp
```

1. 核对审批人、任务权限、文件快照、操作和卡片版本。签名过期就拒绝。`nonce` 已用过时返回 `409 ACTION_ALREADY_USED`。
2. `rewind` 的签名不能批准新计划。返回 `409 REWIND_BLOCKED` 时列出阻止回退的动作和摘要。另签 `confirm_forward_replan` 时必须带上对应的 `action_digest` 和新 `nonce`。
3. 只要还有动作处于 `SENDING`，签过名也不能另开运行。只在提交实际变更的事务中用掉 `nonce`。单独验签、拒绝和回滚都不消耗它。

### 7.3 命令行

以下是拟议的 `oh` 命令，权限与客户端一致。尖括号表示需填入的参数。

| 命令 | 行为 |
| --- | --- |
| `oh run "<goal>" [--paths ...] [--budget ...]` | 创建任务并立即启动。 |
| `oh task create` / `oh task list` / `oh task status` / `oh task pause` / `oh task cancel` | 创建任务时指定范围、模式和预算。还可列出任务、查看进度、暂停或取消。单独创建不会启动任务。 |
| `oh tool search <query>` / `oh tool call <tool_id> --json <args>` | 查找工具或通过 ToolRunner 调用。脚本中的 oh.call(tool_id, args) 接受同样的检查。 |
| `oh mode switch --to <queue\|lead\|team> --reason <text>` | 只有负责人或获授权的操作员可以申请在步骤结束后切换模式。 |
| `oh team tasks` / `oh team post` / `oh team wait --since <seq>` | 查看分工、发消息或等待点名。等待期间不消耗词元。 |
| `oh artifact read <uri> [--lines L1..L2\|--tail N\|--grep <pat>]` / `oh artifact promote` / `oh artifact cleanup` | 核对可见范围后，通过 mTLS 读取指定行。也可以长期保留证据或清理过期文件。 |
| `oh media crop <uri> --bbox x,y,w,h` | 核对权限后，通过 mTLS 读取指定区域。保留原图。 |
| `oh rewind <run_id> --to <step> [--fork] [--replan]` | 恢复到指定步骤或另开运行。重新规划需要单独批准。 |
| `oh emergency-stop <target> --reason <text>` | 通过 oh.sock 直达 emergency-stop.ts，目标可以是资源或运行。 |
| `oh device pair <wss_url> --pair-code <code>` / `oh device status` / `oh device clear-pairing` | 所有者配对电脑、查看状态或解除配对。 |
| `oh memory search` / `oh memory add` / `oh memory recheck` | 搜索已核实的记忆、添加候选记录或复核已失效的来源。 |
| `oh review run` / `oh review comment` / `oh review approve` | 执行验收、记录问题或提交审批。问题要写明位置、级别和证据。 |
| `oh plugin add` / `oh plugin lock` / `oh plugin validate` | 安装插件、锁定版本或检查完整性。 |
| `oh migrate status [--core\|--plugin <id>] [--json]` / `oh migrate run [--core\|--plugin <id>] [--version <V>] [--dry-run]` | 管理员可以查看、预演或执行指定范围的升级。 |
| `oh quota status` / `oh quota cooldown` / `oh quota rotate` | 查看余额、暂停账号或切换账号。 |
| `oh hook run <event>` | 运行指定事件的钩子，例如 pre_tool_use。 |

### 7.4 在 hybrid 模式下配对电脑

1. 电脑主动通过加密 WebSocket 连接 `DeviceServer`，使用 Ed25519 验证身份。在 `devices` 中绑定公钥和 `owner_principal`。按设备策略限定仅本人使用（`private`）或团队共享（`team_shared`）。
2. 手机或浏览器提交任务时，控制器保存对话事件并设置 `runs.device_id`。后续操作仍发给同一台电脑。
3. 核对所有者并执行 `local_only=1` 的限制。长时间断线后进入 `WAITING_FOR_DEVICE`，代码仍留在本机。重连时用 `SIGKILL` 清理已取消运行遗留的进程组。
4. 发送结构化的 `DeviceTask` 和来源信息，拒绝任意终端命令。只有本机能修改 `~/.oh/node-policy.yaml`，文件权限为 `0600`。
5. 解析真实路径后核对 `allowed_workspace_roots`，排除 `~/.ssh`、`~/.claude` 和 `~/.gemini`。高风险操作还要在本机复核签名。
6. 在本机 `base_sha` 上核对 `ast_sha256`，准备模型输入，运行命令行和必要检查。每回合与每次工具调用前，都向云端核对 `run_generation` 并调用 `reserveBudget`。无法核对时先返回 `503`，不执行请求。
7. 传送消息、结果、`ReviewComment`、`prefix_hash` 和已失效的编号。短暂断线后，从本机缓冲区的 `last_offset` 续传。用 `edge://<device_id>/...` 链接和 SHA-256 摘要标识文件。
8. 源码、凭证、私有对话和完整日志留在本机。按需传送的日志片段不在云端保存。获批后由本机建分支或直接推送到目标 Git 服务器，再返回分支名或审查链接。

### 7.5 OH Quota API v1

通过 `packages/contracts/src/quota.ts` 的 `QuotaService` 选择账号。在 `~/.oh/config.yaml` 配置 `quota_provider.driver`。账号选择规则不写进模型输入或技能文件。

| 驱动 | 如何选择账号 |
| --- | --- |
| `passthrough` | 默认使用当前登录账号或环境中的单个密钥。 |
| `static-rr` | 按权重轮换账号，在内存或 SQLite 中记录限流结束时间。 |
| `external-http` | 将 `endpoint` 指向实现下列接口的服务。 |
| `external-stdio` | 运行 `command`，通过标准输入输出逐行交换 JSON 消息。 |

| 方法 | HTTP | 结果 |
| --- | --- | --- |
| `selectAccount` | `POST /v1/quota/select` | 按角色和排除的模型家族筛选，返回服务方、模型、账号指纹和建议租期。 |
| `reportUsage` | `POST /v1/quota/report` | 报告用量、失败或限流和恢复时间。 |
| `getQuota` | `GET /v1/quota/status` | 隐去账号详情，返回剩余额度和恢复时间。 |

下面依次是选择账号的请求、响应和限流报告。

```json
{ "role": "reviewer", "exclude_families": ["claude"], "client_request_id": "req_07_r1" }
```

```json
{ "provider": "codex", "model": "gpt-5-codex", "account_fp8": "e72c44d1", "lease_hint_sec": 1800 }
```

```json
{ "account_fp8": "e72c44d1", "model": "gpt-5-codex", "status": "rate_limited", "cooldown_minutes": 30 }
```

`QuotaBridge` 只用 `account_fp8` 标识账号。禁止传输密钥、Cookie 或邮箱。`hybrid` 模式遇到服务方返回 `429` 时，先结束旧进程组，上报限流期限，再换账号并申请更大的运行编号。

外部客户端、配额服务、模型驱动和记忆索引不能直接改核心状态、访问数据库、扩大权限或修改 `oh-evals`。达到 `timeout_ms`（例如 1500 毫秒）后，按配置执行 `passthrough` 或 `fail_closed`。两者都不能跳过失败的租约检查。

<a id="section-8"></a>

## 8. 各角色的数据权限

签发链接、读取片段或裁剪图片前，都要检查角色和 `visibility_scope`。文件可见范围为 `public_spec`、`private_changes`、`review_result` 或 `admin_audit`。下表的 `403` 表示返回 `403 ACCESS_DENIED`，响应中不能包含私有内容。

| 角色 | `public_spec` | `private_changes` | `attachments` | `state_versions` | `checkpoint_tree` | `team_messages` | `review_result` | `oh-evals` / core DDL |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Lead | 读写 | 摘要和结果 | 公开资料或摘要 | 元数据 | 引用 | 读写 | 只读 | 禁写 |
| Worker | 只读 | 读写本人范围 | 本人范围内读写和裁剪 | 读写本人的 `CURRENT` 版本 | 写本人快照 | 仅点名消息 | 退回的失败原因 | `403` |
| Queue Scheduler | 只读 | 无正文 | 无原文 | 仅版本状态 | 调度引用 | 无 | 状态 | 禁写 |
| Team Member | 只读 | 讨论时禁改 | 仅非私有附件 | 读快照 | 只读 | 读写 | 只读 | 禁写 |
| V1 Checks | 只读 | 只读扫描 | 核对文件头和摘要 | 只读校验 | 只读 | 无 | 写入 | 仅运行固定脚本 |
| V2 Test Author | 只读 | `403` | 私有附件 `403` | 私有版本 `403` | 只看需求，无补丁 | `403` | 写测试 | 禁写 |
| V3 Reviewer | 只读 | 候选差异 | 证据附件 | 读取全部版本和来源 | 只读 | 不看答辩草稿 | 写 `ReviewComment` | 只读 |

<a id="section-9"></a>

## 9. 错误与处理

服务方限流会影响账号选择。脚本达到上限时，只停止这批脚本。

| HTTP | 错误码 | 组件 | 原因和处理 |
| --- | --- | --- | --- |
| `401` | `LEASE_INVALID` | `oh-egress-proxy` | 签名无效或租约过期。拒绝请求并写入审计日志。 |
| `402` | `BUDGET_EXHAUSTED` | `ToolRunner` / `oh-egress-proxy` | 预扣金额超过余额。停止运行，不发送本次请求。 |
| `403` | `ROLE_DENIED` | `switchMode` | 只有负责人或获授权的操作员可以切换模式。 |
| `403` | `MODE_NOT_ALLOWED` | `switchMode` | 请选择 `TaskPolicy.allowed_modes` 允许的模式。 |
| `403` | `SCOPE_DENIED` | `ToolRunner` / `oh-egress-proxy` | 所选模型、主机、路径、工具、Git 引用或强制推送超出权限，拒绝执行。 |
| `403` | `TOOL_NOT_ALLOWED_IN_SCRIPT` | `ToolRunner` | 脚本不能使用 `DIRECT_ONLY` 或 `COMMAND_ONLY` 工具。将拒绝原因返回给脚本。 |
| `403` | `SANDBOX_UNAVAILABLE` | `run-script.ts` | 本机隔离不可用或自检失败。停用 `clean_proc`，仅保留 `monty` 和直接调用。 |
| `403` | `ACCESS_DENIED` | `StoragePort.readArtifact` | 当前角色无权读取。不要向独立测试编写者返回私有改动、日志、附件或对象状态。 |
| `409` | `STALE_LEASE` | `ResourcePort` / `ToolRunner` / `oh-egress-proxy` | 运行编号过旧、资源编号不匹配或资源租约过期。停止请求，禁止自动重发。 |
| `409` | `ACTION_ALREADY_USED` | `ChannelPort.verifyActionSignature` | 该 `nonce` 已使用。刷新任务卡，不能重复执行操作。 |
| `409` | `STALE_STATE` | `ToolRunner` | 引用的版本过旧或状态并非 `CURRENT`。拒绝写入，返回 `stale_ids` 供调用方刷新。 |
| `409` | `REWIND_BLOCKED` | `planRewind` / `StoragePort` | 仍有 `SENDING` 动作时必须等待。不可逆动作已发出或结果为 `UNKNOWN_OUTCOME` 时，重新规划须单独签名。拒绝时回滚，保留一次性编号。 |
| `423` | `RESOURCE_LOCKED` | `ResourcePort` | 未授权或资源检查未通过时拒绝操作。`STOP_PENDING` 和 `STOP_CONFIRMED` 都会阻止新租约。 |
| `429` | `SCRIPT_LIMIT_REACHED` | `ToolRunner` | 达到 40 次调用、同一调用失败 4 次或连续出错 8 次时，停止脚本并返回摘要。 |
| `500` | `MIGRATION_CHECKSUM_MISMATCH` | `MigrationRunner` | 校验和与 `APPLIED` 记录不符。保留原记录，核心升级失败时阻止启动（`/readyz=503`），插件升级失败时只停用该插件。 |
| `503` | `LEASE_CHECK_UNAVAILABLE` | `StoragePort` / `ToolRunner` / `oh-egress-proxy` | 存储服务无法核实权限。拦截外发请求和新调用，不能凭缓存放行。 |
| `504` | `STOP_UNCONFIRMED` | `emergency-stop.ts` | 权限已撤销，运行已中止。驱动尚未确认停稳。继续锁定控制权限并告警，允许再次请求急停。 |
