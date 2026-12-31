# o-harness · 完整契约参考 · v1.4

[项目介绍](../README.zh-CN.md) · [交互指南](index.html?lang=zh) · [English](spec.md)

本文规定 v1.4 运行时的实现要求。交互指南离线演示这些规则，项目介绍中的命令记录为模拟示例。

1. [不变量与依赖规则](#section-1)
2. [七个端口与共享契约](#section-2)
3. [运行生命周期与验收](#section-3)
4. [工具调用与外部动作](#section-4)
5. [存储、回收与迁移](#section-5)
6. [账本结构](#section-6)
7. [控制与接入协议](#section-7)
8. [角色与数据可见范围](#section-8)
9. [错误响应](#section-9)

<a id="section-1"></a>

## 1. 不变量与依赖规则

`Task` 描述要完成的变更。每次执行称为一次 `Run`，受 `Mandate` 指定的路径、能力、预算和协作模式约束。以下规则适用于 `local`、`hybrid-edge` 和 `cloud`。

### INV-1 · 内核可确定性重放

宿主读取快照，把事件、外部动作摘要以及 `nowMs` 或时钟事件传给 `L0` 纯内核。内核只能导入 `packages/contracts`。内核不得读取系统时钟、启动定时器或进程、查询存储、引入云或模型开发包，也不得解析特定渠道的字段。

### INV-2 · 隔离执行环境

云沙箱不得直连内网服务或 PostgreSQL，也不得持有 Git、对象存储或模型的长期凭证。`oh-sidecar` 通过双向认证的 TLS（mTLS）向控制面上报状态并转发 `RunCodeBatch` 调用。单个对象使用 60 秒有效的预签名地址。出站请求由 `oh-egress-proxy` 核验 `OH_RUN_LEASE`，只在代理内存里代填 Git 或模型凭证。

在 `local` 和 `hybrid-edge` 中，`clean_proc` 必须独占进程组，并清除名称匹配 `KEY/TOKEN/SECRET/PASSWORD/AUTH/CREDENTIAL/COOKIE` 的环境变量。macOS 使用 `sandbox-exec`，Linux 使用 `bwrap` 和 Landlock 来隔离文件与网络。

仅放行当前工作树与明确授权的路径。禁止读取 `~/.oh/state`、`~/.oh/artifacts`、`~/.oh/node-policy.yaml`、`~/.ssh`、`~/.claude` 等宿主私有路径。操作系统沙箱缺失或自检失败时，`clean_proc` 返回 `403 SANDBOX_TIER_UNAVAILABLE`，只保留不能发起宿主系统调用的 `monty` 解释器和两条 `oh cap` 命令。

### INV-3 · 核验当前代次并预留预算

模型开始输出或工具子调用开始执行之前，负责该路径的宿主组件（`oh-egress-proxy`、`CapabilityGateway` 或 `RunnerPort`）必须同步查询 `StorePort`，核对 `active_fencing_token` 并原子预留预算。普通 `turn_start` 钩子无权代为放行。代次过期返回 `409 FENCING_STALE`，权威账本失联返回 `503 FENCE_AUTHORITY_UNAVAILABLE`，预算不足返回 `402 BUDGET_EXHAUSTED`。

本地移交任务或变更策略前，先用 `SIGKILL` 终止旧工人和 `CodeMode` 子进程组。沙箱模式、协作模式或栅栏代次变化时，必须先清空 `PolicyProcesses` 才能接收新工作。

### INV-4 · 独立验收

写手自测不能决定任务完成。验收在隔离工作树或离线容器中进行。微小改动跑 V1，常规开发跑 V1 和 V3，核心契约、安全或状态机改动跑全部三关。任一必选关卡失败或存在未关闭的 P0 异议都阻止进入 `COMPLETED`。

- **V1** 由宿主检查路径权限、扫描密钥、去掉假跑参数，并执行仓库原生全量检查，全程不调用模型。
- **V2** 只把公开需求和接口交给 `SpecTester` 编写测试，再在候选版本上执行。读取补丁、私有日志、`impl_private` 媒体或句柄载荷、`swarm_board` 均返回 `403 VISIBILITY_WALL_REDACTED`。
- **V3** 排除写手所属模型家族。审查员读取变更差异与验收证据，将每项分歧的位置、证据与等级写入 `DissentRecord`。

### INV-5 · 任务单卡与一次性签批

同一任务在每个渠道只维护一张主卡，状态变化时原地刷新。`SurfacePort` 核验签批人和下列签名字段。`confirm_forward_replan` 必须绑定 `barrier_digest`，普通 `rewind` 签名无权批准该操作。`nonce` 只在业务事务提交时消费一次，重放返回 `409 NONCE_ALREADY_CONSUMED`，拒绝与回滚不消费。

```text
approver_principal_id + mandate_id + tree_hash + action_kind + barrier_digest? + card_rev + nonce + exp
```

进入 `AWAITING_DECISION` 时，在同一事务中先写 `cursors` 再写 `state_handles`，提交后立即销毁沙箱。等待期间不占用工人算力或模型词元，超时释放预留预算。`PARKED` 表示 Swarm 席位正等待被提及。

### INV-6 · 稳定的提示词前缀

`ContextCompiler` 按以下顺序拼装四区。运行期间 Z1 和 Z2 必须逐字节保持不变，禁止插入时间戳或按回合重排。仅 Z2 按 `memory_id` 排序。

| 分区 | 内容 |
|---|---|
| Z1 | 规章、角色定义和最多六个极简原语，不放完整工具模式。 |
| Z2 | 启动时冻结的仓库事实与已验证的锚定记忆。 |
| Z3 | 对话历史与有界工具回执，对旧输出做确定性掩码处理。 |
| Z4 | 当前增量、标旧通知、分桶遥测，以及每轮最多四张活动图像变体。 |

`wall_s` 只写入 `host_trace`。`MediaRef` 移出活动窗口或使用结束后只保留 URI 和 `summary_alt`。需要细节时按需调用 `media.crop`。

### INV-7 · 记忆出处、插件状态与可信判分

隔离工作会话（M0）、任务草稿（M1）、源码锚定的工程事实（M2）和锁定的确定性检查（M3）。持久事实必须附带 `AnchorProvenance`，记录文件路径、行区间或语法块哈希，以及原文引句。只有通过 V1–V3 验证的事实才可进入默认 Z2。

合入后检查变更涉及的锚点，启动时按 `base_sha` 再次核对。失配项标为 `STALE_NEEDS_REVERIFY`，从新运行的前缀中排除，并通过 Z4 通知正在执行的任务。同类返工出现两次后可提出可复现的检查。经验从笔记、技能升为门禁前，必须经过可信只读判分和人工批准。

插件只获得 `PluginStatePort`，通过自身的 `plugin_state_records` 命名空间管理跨任务静态配置和可重建缓存。随步骤改变的状态写入 `state_handles`，共享外部写入走 `outbox_effects`。禁止获取原始连接、执行核心表 DDL 或修改 `oh-evals`。

### INV-8 · 子调用、不可逆动作与急停

每次 `oh.call` 都经过宿主共享的 `CapabilityGateway`，包括 `code.batch` 中的每个子调用。用 `batch_id` 和 `subcall_id` 关联双向消息。按顺序执行四关，并在 `events` 记录 `parent_call_id`。

双撤回至第 `k` 步时，将锁定的 `step > k` 外部动作交给 `planDualRewind`。只要存在 `SENT` 的 Class C 或任意类别的 `IN_FLIGHT`、`INDETERMINATE`，撤回就返回 `409 REWIND_BARRIER_CROSSED` 且不写入任何状态。仅当没有在途动作且另行签批 `confirm_forward_replan` 时，才可创建带不可删 `IrreversibleEffectNotice` 的向前分支。

所有获准路径都必须与并发认领互斥，原子取消与 `expectedPendingIds` 完全相同的待发集合。无硬屏障时，仅对已确认 `SENT` 的 Class B 动作按倒序排入幂等补偿。Class A 只需恢复快照。

所有效应器操作必须且只能归为 `OBSERVE` 或 `ACTUATE`。默认禁用致动，致动和释放都要校验租约代次。带外急停绕过模型和所有插件。第一阶段在同一事务写入墓碑、递增双栅栏并置为 `ESTOP_INTERRUPTED`。第二阶段直调 `emergencyStop`。仅 `stop_confirmed === true` 表示物理停稳，否则保持锁定、返回 `504 ESTOP_UNCONFIRMED` 并持续告警。

### 依赖规则

设计采用 `dependency-cruiser` 检查 TypeScript 依赖，采用 `depguard` 检查 Go 依赖。未注明的路径都相对 `oh-core`，包名省略 `packages/`。

| 模块 | 允许依赖 | 强制边界 |
|---|---|---|
| `contracts` | 无运行时依赖 | 禁止其他包、Node 输入输出模块、存储、云或渠道开发包。 |
| `kernel` | `contracts` | 禁止输入输出、`Date.now`、`setInterval` 和渠道专有字段。 |
| `context-compiler` | `contracts` | 禁止导入内核、存储、网络或界面组件。 |
| `builtin-kit` | `contracts` | 运行期注入 `StorePort`、纯检查函数与编译器回调，禁止依赖适配器与驱动。 |
| `adapters-local` | `contracts` | 禁止依赖云端适配器、编译器和内核内部实现。 |
| `adapters-cloud` | `contracts` | 禁止依赖本地适配器和内核内部实现。 |
| `adapters-*/src/<port-a>/` | 同一适配器内的公共工具 | 禁止访问另一端口的内部文件。 |
| `surface-protocol` | `contracts` | 禁止界面框架、聊天开发包和内核内部实现。 |
| `plugin-host` 与 `oh-plugin-*` | `contracts` | 加载前核验锁文件，插件仅获受限状态接口，禁止裸 SQL、DDL 与判分器写入。 |
| `apps/daemon/src/estop-fastpath.ts` | `StorePort`、`SandboxPort`、`EffectorPort` | 禁止导入 `RunnerPort`、模型客户端和 `plugin-host`。 |
| `apps/cli` 与外部界面 | 命令行依赖 `contracts`，界面依赖 `surface-protocol` | 经 `oh.sock` 或 OH Surface API v1 通信，禁止导入守护进程、内核或适配器。 |
| `apps/daemon` | 全部包 | 唯一组装入口，迁移判断、回退分类和栅栏判定归 L0。 |
| `oh-sandbox-plane/cmd/oh-sidecar` | `internal/ptyhost`、`internal/codebatch`、`internal/workspace`、`internal/protocol` | 禁止导入 `internal/proxy`、`database/sql`、`lib/pq` 和云开发包。仅 `oh-egress-proxy` 挂载 ExternalSecrets。 |

<a id="section-2"></a>

## 2. 七个端口与共享契约

`oh-core/packages/contracts` 定义端口类型，`apps/daemon` 在启动时选择适配器。端口用于替换底层设施。协议桥在设置超时的独立进程中转换外部协议。插件通过锁定的清单扩展业务行为。

以下 TypeScript 片段规定方法签名和关键数据结构。引用的领域类型由相关契约定义，片段本身不能独立运行。

### 2.1 共享数据类型

`BoundedReceipt` 默认上限为 4096 字节。确定性去噪后把大输出转存到 `artifact://`，预算允许时保留首尾各十行和报错。超限时先缩短 `excerpt`，再依次删减辅助数据和 `hints`，保留 `spill_ref`。可用 `oh artifact read` 配合 `--lines`、`--tail` 或 `--grep` 回读详情。

`StateHandle.rev` 单调递增，大载荷封存为不可变产物。对 `MediaRef` 按文件魔数核验 MIME 类型，计算 SHA-256 并以 `0440` 权限封存。`artifacts` 中记录 `kind=media`。禁止在 `events` 或 JSONL 中存放原始字节或 Base64。

```ts
export type ReversibilityClass = 'SNAPSHOT_REVERSIBLE' | 'COMPENSATABLE' | 'IRREVERSIBLE_BARRIER';

export type HandleFreshness = 'FRESH' | 'STALE' | 'UNVERIFIED' | 'REVOKED';

export interface BoundedReceipt {
  ok: boolean;
  code: string;
  summary: string;
  excerpt?: string;
  handles?: StateHandleRef[];
  stale_handles?: string[];
  spill_ref?: string;
  hints?: string[];
}

export interface StateHandle {
  handle_id: string;
  run_id: string;
  step: number;
  rev: number;
  kind: string;
  source_anchor: { ref_type: 'git_sha' | 'etag' | 'sensor_epoch' | 'artifact_sha256'; ref_value: string };
  freshness: HandleFreshness;
  summary: string;
  artifact_uri?: string;
  visibility_scope: VisibilityScope;
}

export interface MediaRef {
  artifact_uri: string;
  kind: 'image' | 'audio' | 'video' | 'arec_timeline';
  media_type: string;
  sha256: string;
  bytes: number;
  visibility_scope: VisibilityScope;
  summary_alt: string;
}
```

### 2.2 StorePort

`SqliteWalStore` 与 `PostgresObjectStore` 遵循相同的 16 表账本契约。同一事务先写游标，再写暂存句柄和失效记录。发件箱认领与撤回必须互斥。`PluginStatePort` 是该端口的受限投影，不额外计入主端口。

```ts
export interface StorePort {
  commitTransition(cmd: TransitionCmd, expectedVersion: number, outbox: OutboxDraft[]): Promise<CommitResult>;

  claimOutboxBatch(limit: number): Promise<OutboxEffect[]>;
  bumpFencingToken(runId: string, reason: string): Promise<number>;
  reserveBudget(runId: string, holdUsd: number, idempotencyKey: string): Promise<BudgetHold>;

  commitStepCursorAndHandles(cursor: CursorRecord, handles: StateHandle[], invalidatedHandleIds: string[]): Promise<void>;

  executeRewindTransaction(
    runId: string,
    toStep: number,
    decide: (runState: RunState, lockedEffectsAfterStep: OutboxEffectSummary[]) => RewindPlan
  ): Promise<RewindCommitResult>;
  listHandlesAtStep(runId: string, maxStep: number): Promise<StateHandle[]>;
  invalidateHandlesAtStep(runId: string, predicate: HandleInvalidateFilter, invalidatedByStep: number): Promise<string[]>;
  issuePresignedPut(runId: string, objectKey: string, ttlSec: 60): Promise<PresignedUrl>;
  issuePresignedGet(artifactUri: string, callerRole: RoleId, ttlSec: 60): Promise<PresignedUrl>;
  resolveArtifactSlice(
    artifactUri: string,
    callerRole: RoleId,
    query: { lines?: [number, number]; tail?: number; grep?: string }
  ): Promise<ArtifactSlice>;
  verifyAndRunMigrations(scope: 'core' | `plugin:${string}`, migrations: ForwardMigration[]): Promise<MigrationReceipt>;
  projectPluginStatePort(pluginId: string, pluginLockSha256: string): PluginStatePort;
  sweepExpiredStaging(nowMs: number): Promise<SweepReport>;
}

export interface PluginStatePort {

  getRecord(domainName: string, recordKey: string): Promise<PluginStateRecord | null>;
  putRecord(domainName: string, recordKey: string, schemaVer: number, payloadJson: string, expectedRev?: number): Promise<number>;
  deleteRecord(domainName: string, recordKey: string): Promise<void>;
  listDomainRecords(domainName: string): Promise<PluginStateRecord[]>;
}
```

### 2.3 SandboxPort

`LocalWorktreePtyAdapter` 管理隔离工作树和终端，`CloudSandboxAdapter` 委托 `oh-sidecar` 执行。两者都负责保存和恢复代码树快照、在授权环境执行批处理并清理子进程。本文用 `onStatusFrame` 和 `StatusFrame` 表示终端状态回调与事件。每帧包含 `state`（`busy`、`idle` 或 `awaiting`）、`step` 和 `run_id`。

```ts
export interface SandboxPort {
  allocate(runId: string, repo: string, baseSha: string, leaseEnvelope: string): Promise<SandboxHandle>;
  execStream(handle: SandboxHandle, cmd: string[], onStatusFrame: (evt: StatusFrame) => void): Promise<ExecExit>;

  runCodeBatch(
    handle: SandboxHandle,
    slotTier: 'monty' | 'clean_proc' | 'sidecar',
    req: CodeBatchRequest,
    onSubcall: (subReq: SubcallRequestFrame) => Promise<BoundedReceipt>
  ): Promise<CodeBatchExit>;
  drainPolicyProcesses(sandboxId: string, reason: string): Promise<{ killedPids: number }>;
  snapshotTree(runId: string, step: number): Promise<{ shadowTreeSha: string; packBytes: number }>;
  hydrateShadowTree(shadowTreeSha: string, targetWorktree: string): Promise<void>;
  rewindTree(shadowTreeSha: string): Promise<void>;
  destroy(sandboxId: string): Promise<void>;
}
```

### 2.4 RunnerPort

`CliHarnessAdapter` 提供 `oh cap search <q>` 和 `oh cap call <cap_id> --json <args>`。`HeadlessApiAdapter` 最多提供六个原语，包括 `cap.search` 与 `code.batch`。两者都选择配额槽、回报结果、分发生命周期钩子、经同一网关执行回合并管理对话记录。

```ts
export interface RunnerPort {
  selectQuotaSlot(req: QuotaSelectReq): Promise<QuotaSlotGrant>;
  reportQuotaOutcome(res: QuotaOutcomeReport): Promise<void>;
  startTurn(frame: ContextFrame, role: RoleId, gateway: CapabilityGateway): Promise<TurnResult>;
  dispatchHook(event: LifecycleHookEvent, payload: HookPayload): Promise<HookVerdict>;
  interrupt(runId: string, reason: string): Promise<void>;
  cutOrForkTranscript(runId: string, toLine: number, fork: boolean): Promise<{ transcriptRef: string }>;
}
```

### 2.5 ContextMemoryPort

`LocalAnchorFts` 使用本地 FTS5 检索，`OpenVikingAnchorStore` 使用共享索引。两者都隔离候选记忆与已验锚点，并按源码变更区间标旧受影响的事实。

```ts
export interface ContextMemoryPort {
  queryVerifiedAnchors(repo: string, baseSha: string, scope: string): Promise<MemoryAnchor[]>;
  recordCandidate(anchor: MemoryAnchorDraft, createdByRun: string): Promise<string>;
  reverifyAtBaseSha(anchors: MemoryAnchor[], baseSha: string): Promise<{ valid: MemoryAnchor[]; staleIds: string[] }>;
  invalidateByDiff(changedRanges: FileLineRange[]): Promise<string[]>;
}
```

### 2.6 VerifierPort

`LocalCleanroomRunner` 和 `EphemeralVerifyPod` 按要求执行独立验收。可信控制面固定 `frozen_manifest.sha256`。在可信宿主或离线容器上以只读方式（`:ro`）挂载 `oh-evals`，运行 `python3 -I locked_grader.py --suite <id> --manifest-sha <pinned>`。清单失配或回归得分下降均拒绝通过。

```ts
export interface VerifierPort {
  runMechanicalGates(shadowTreeSha: string, mandate: Mandate): Promise<GateReceipt>;
  runPatchBlindSpecTest(publicSpecOnly: PublicSpecBundle): Promise<SpecTestSuiteReceipt>;
  runCrossFamilyReview(diffRef: string, excludeFamilies: string[]): Promise<{ verdict: 'PASS' | 'BLOCK'; dissents: DissentDraft[] }>;
  submitGateCandidate(scriptRef: string): Promise<{ candidateId: string }>;
  verifyLockedEval(suiteId: string, pinnedManifestSha256: string): Promise<EvalReceipt>;
}
```

### 2.7 SurfacePort

`WebLedgerHub` 服务网页与终端，ChatOps 适配器原地更新一张交互卡片。独立的 `oh-ui-web`、`oh-ui-tui` 与 `oh-ui-chatops` 客户端使用 `surface:read` 或 `surface:operate` 权限，通过 HTTP、服务器推送事件或 WebSocket 访问 OH Surface API v1。网关核验操作签名，并按 `since_seq` 补发遗漏事件。

```ts
export interface SurfacePort {
  normalizeInbound(rawEvent: unknown): Promise<CanonicalRequest>;
  pushLedgerDelta(runId: string, sinceSeq: number): AsyncIterable<EventEnvelope>;
  updateCardInPlace(cardId: string, revision: number, descriptor: DecisionDescriptor): Promise<void>;

  verifyCardActionSig(actionPayload: ActionEnvelope, nowMs: number): Promise<VerifiedActionSig>;
  triggerOutOfBandEstop(effectorId: string, verifiedSig: VerifiedActionSig, reason: string): Promise<EStopReceipt>;
}
```

### 2.8 EffectorPort

纯软件使用 `NoopEffectorAdapter`，本机工位使用 `LocalDeviceEffectorAdapter`，远程独占目标使用 `RemoteLeasedEffectorAdapter`。探针状态为 `UNVERIFIED` 或 `FAULT` 时禁止致动。获取租约时递增设备代次，执行时核对双代次、持有者、有效期和安全状态。收紧约束立即生效，放宽需要重新授权。超时进入本地 `safe_hold`。

释放时仅在 `effector_id`、`holder_run_id`、`fencing_token` 全部匹配后设置 `expires_at_ms=0` 和 `actuate_enabled=false`，保留原行。旧代次迟到的释放请求返回 `released=false`，新租约继续有效。

```ts
export interface ConstraintEnvelope {
  effectorFencingToken: number;
  runFencingToken: number;
  constraintVer: number;
  ttlMs: number;
  previewReceiptSha?: string;
}

export interface EffectorPort {

  registerManifest(effectorId: string, ops: Record<string, 'OBSERVE' | 'ACTUATE'>): void;
  runCapabilityProbes(effectorId: string): Promise<'VERIFIED' | 'UNVERIFIED' | 'FAULT'>;
  acquireLease(effectorId: string, runId: string, ttlMs: number, nowMs: number): Promise<{ effectorFencingToken: number; expiresAtMs: number }>;

  releaseLeaseWithoutDelete(effectorId: string, runId: string, effectorFencingToken: number): Promise<{ released: boolean }>;
  executeOp(effectorId: string, runId: string, op: string, args: unknown, constraint: ConstraintEnvelope): Promise<BoundedReceipt>;
  emergencyStop(effectorId: string, reason: string): Promise<{ stop_confirmed: boolean; stop_elapsed_s: number; port_error?: string }>;
}
```

### 2.9 共享网关 CapabilityGateway 与纯决策函数

`apps/daemon` 向本地与云端执行器注入 `builtin-kit` 中的共享网关。每次直接调用和批内子调用都必须依次通过以下检查。

1. 核对 `Exposure` 和不可变的 `Mandate`。`cli_direct` 允许 `DIRECT_ONLY`、`AUTO` 和 `COMMAND_ONLY`，`code_batch` 只允许 `AUTO` 和 `CODE_ONLY`。批内调用受限能力返回 `403 EXPOSURE_CODE_BATCH_DENIED`，路径或能力越界返回 `403 SCOPE_DENIED`。
2. 执行 `pre_tool_use_cage`。拒绝或解析失败均以 `exit 2` 中止。
3. 执行 INV-3。将 `StepStagingBuffer` 叠加在 `state_handles` 上，确保同一步的后续调用可见最新修订。变更操作要求当前版本的 `FRESH` 句柄，失配时返回 `409 PRECONDITION_HANDLE_STALE` 并附 `stale_handles`。
4. 执行 `40/4/8` 熔断上限，分别为子调用总数 `max_subcalls=40`、相同调用失败数 `max_same_call_fails=4`、连续错误数 `max_consecutive_errors=8`。拒绝码原样返回。

```ts
export interface CapabilityGateway {
  searchCapabilities(query: string, callerRole: RoleId): Promise<CapabilitySummary[]>;

  invokeSubcall(req: {
    batchId?: string;
    subcallId: string;
    parentCallId?: string;
    source: 'cli_direct' | 'code_batch';
    runId: string;
    runFencingToken: number;
    callerRole: RoleId;
    capId: string;
    args: unknown;
  }): Promise<BoundedReceipt>;
}
```

内核提供两个纯函数，分别决定协作模式切换和回退方案。仅人类或 Lead 可以切换模式，其他角色返回 `403 FORBIDDEN_ROLE`。目标模式不在 `allowed_gears` 内时返回 `403 GEAR_NOT_ALLOWED`。宿主提供已锁定的外部动作、签名与时间。

```ts
export function switchTopologyGear(
  state: RunState,
  req: { toGear: TopologyGear; reason: string; receiptSummary: string; actorRole: RoleId; nowMs: number }
): SwitchResult;

export function planDualRewind(
  state: RunState,
  req: {
    toStep: number;
    fork: boolean;
    effectsAfterStep: OutboxEffectSummary[];
    verifiedActionSig: VerifiedActionSig;
    nowMs: number;
  }
): RewindPlan;
```

### 2.10 SidecarService 流协议

Go 边车通过 mTLS 提供六个远程调用。控制面重启后凭 `last_offset` 从环形缓冲区续收终端输出。只有旧进程组清理完毕才能接收新工作。

```text
ExecStream(ExecRequest) -> stream ExecChunk
RunCodeBatch(stream CodeBatchControlFrame) -> stream CodeBatchSidecarFrame
DrainPolicyProcesses(DrainRequest) -> DrainAck
PackThinShadowTree(PackRequest) -> PackReceipt
HydrateShadowTree(HydrateRequest) -> HydrateAck
SignalProcessGroup(SignalRequest) -> SignalAck
```

控制面以 `CodeBatchStart(batch_id)` 开启双向流。每次 `oh.call(cap_id, args)` 通过使用 4B 大端长度前缀的本地 `JsonChannel` 发起调用并阻塞等待。边车上送 `SubcallRequestFrame(batch_id, subcall_id, parent_call_id, cap_id, args_json)`。控制面沿同一条流返回 `SubcallReplyFrame(batch_id, subcall_id, bounded_receipt_json)`。单帧超过 `maxMessageBytes` 时立即断流。

基于只读裸仓运行 `git pack-objects --thin --revs` 生成增量包，使用 60 秒预签名 `PUT` 上传。下载后以 `git index-pack` 和 `git read-tree -u --reset` 恢复。交接前向旧工人进程组发送 `SIGKILL`。策略变化、模式切换和急停也必须调用 `DrainPolicyProcesses`。

### 2.11 插件清单与锁文件

每个 `oh-plugin-*` 包必须提供 `plugin.json`，声明 `id`、`version`、`oh_core_range`、`permissions` 和包含 `skills`、`roles`、`hooks`、`gates` 的 `entrypoints`。有状态插件可声明 `state_domains` 和前向 `migrations`。插件不得关闭内置检查。

`PluginHost` 核对锁定的提交和清单摘要后才可只读挂载插件。将 `schema_migrations.plugin_lock_sha256` 绑定到 `oh-plugins.lock`。单个插件迁移失败时将该插件隔离为 `DEGRADED_MIGRATION_FAILED`，并卸载其钩子和能力。以下示例用符号表示来源与摘要。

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
      "allowed_scopes": ["skills", "roles", "hooks", "gates", "plugin_state"],
      "forbidden_scopes": ["oh-evals", "core_tables_ddl", "store_raw_conn", "egress_keys"]
    }
  ]
}
```

<a id="section-3"></a>

## 3. 运行生命周期与验收

### 3.1 任务准入与运行模式

`SurfacePort` 去除渠道私有字段，将 `CanonicalRequest` 交给宿主。宿主在一次比较并交换（CAS）事务中写入不可变的 `Mandate`、冻结预算押金、追加首条事件并登记待发送动作。授权令限定项目、签发人、有效期、风险、分支、路径白名单与禁区、模型、能力、动作类别、预算、回合数、协作模式和并发席位上限。

宿主编译上下文，基于 `base_sha` 分配工作区。Ed25519 签名的短期 `OH_RUN_LEASE` 绑定授权令、任务、运行、沙箱、栅栏号、允许的模型和主机、Git 引用、剩余预算、到期时间与唯一 `jti`。租约不含上游凭证，签名无效或已过期时返回 `401 LEASE_INVALID`。

| `OH_PROFILE` | 账本与执行位置 | 恢复方式 |
|---|---|---|
| `local` | macOS 或 Linux 上运行单个 `oh daemon`。SQLite 以预写日志（WAL）模式使用 `~/.oh/state/ledger.db`。命令行会话各用独立 Git 工作树。Unix 套接字 `~/.oh/run/oh.sock` 权限为 `0600`，本地服务端口为 `18780`。 | 复用工作树前先杀停旧进程组，递增栅栏号、签发新租约并恢复配对游标。 |
| `hybrid-edge` | `oh node join` 主动向 `EdgeTunnelHub` 建立认证 WebSocket 长连接，云端 PostgreSQL 16 保存账本。命令行登录态、文件、设备与隔离的 V1–V3 验收均留在配对机器。 | 开启 `code_stay_local=true` 后离线等待原节点。重连先查取消状态和本地策略，再从 `last_offset` 续传。已撤权的运行须在本地终止，禁止自动转云执行。 |
| `cloud` | 无状态控制面使用 PostgreSQL 16 和对象存储。一次性沙箱内运行 `oh-sidecar`，在只读 Git 镜像上叠加独立的 OverlayFS 可写层。 | 控制面滚动更新时，边车保留终端、缓冲输出，通过双向认证 TLS（mTLS）上报结构化状态。休眠后凭新租约和新栅栏号在新沙箱恢复。 |

**节点策略。** 将 Ed25519 公钥与 `owner_principal`、`private` 或 `team_shared` 可见范围绑定。控制面仅向 `runs.target_node_id` 发送类型化的 `NodeTaskEnvelope`，不能修改 `~/.oh/node-policy.yaml`（`0600`）或下发任意 Shell 命令。本机用 `realpath` 解析 `allowed_workspace_roots`，排除 `~/.ssh`、`~/.claude`、`~/.gemini` 等私有路径，并在本地复验敏感操作签名。

本机复核候选锚点并编译上下文。控制面接收对话事件、回执、异议、失效记忆 ID、`z1z2_prefix_hash` 和附 SHA-256 的 `edge://` 引用。源码、命令行私有历史、增量包和原始日志留在本机。获准查看的日志片段仅经内存转发。审批后由节点创建本地分支或直推获准的远端，回传分支名或审查链接。

**云端隔离。** GitOps 管理 `oh-system`，动态沙箱所在的 `oh-sandboxes` 标记 `Prune=false`。禁止直连公网、云元数据和数据库。仅开放控制面 mTLS、单对象短期传输及 `oh-egress-proxy:8443`。只有代理可在内存中代填模型凭证或受限 Git 令牌。

每次发起模型流或受控子调用前，宿主执行器、网关或代理直接向权威 `StorePort` 核对 `active_fencing_token`，原子调用 `reserveBudget` 预扣。反向节点经长连接完成同一检查。旧栅栏返回 `409 FENCING_STALE`，权威账本失联返回 `503 FENCE_AUTHORITY_UNAVAILABLE`，余额不足返回 `402 BUDGET_EXHAUSTED`。流结束后按实际用量结算。上游限流 429 或执行进程失联时，冷却账号并从已封存游标接替。本地须先终止旧执行进程和脚本进程组，再递增栅栏号。

### 3.2 运行状态迁移

| 起点 | 终点 | 条件与结果 |
|---|---|---|
| `CREATED` | `LEASED` | 校验授权令、预留预算并签发租约。 |
| `LEASED` | `RUNNING` | 认证工作区就绪消息并启动会话。 |
| `CREATED` 或 `RUNNING` | `WAIT_LOCAL_NODE`，可返回 | 绑定节点离线时排队，返回原状态前检查取消请求。 |
| `RUNNING` | `PARKED`，可返回 | 空闲的 Swarm 席位零词元等待明确点名。180 秒无进展时，由注入的时钟事件触发巡检并点名负责人。 |
| `RUNNING` | `DRAINING_GEAR` → `RUNNING` | 按 §3.3 在步边界切换协作模式。 |
| `RUNNING` | `AWAITING_DECISION` | 依次提交游标与句柄，销毁沙箱，原地更新任务卡。等待期间零实例、零词元。 |
| `AWAITING_DECISION` | `RUNNING` | 凭有效的一次性签批恢复获批快照，不能凭签批直接结项。 |
| `RUNNING` | `VERIFYING` | 冻结完整的交接回执并送独立验收。 |
| `VERIFYING` | `RUNNING` | 必需检查失败或仍有未关闭的 P0 异议，附证据退回修正。 |
| `VERIFYING` | `COMPLETED` | 风险等级要求的检查全部通过且未留 P0 异议，晋升证据并释放押金。 |
| 任意非终态 | `REWINDING` | 按 §4.3 在锁内执行计划。拒绝时保持原状态。 |
| 任意活跃运行 | `ESTOP_INTERRUPTED` | 带外急停第一阶段立即终止运行，无需等待驱动确认。 |
| 活跃运行或待批 | `CANCELLED` | 中止或审批到期时撤权、退押，无需重启实例。 |
| 活跃运行 | `BUDGET_ABORTED` | 预算或回合用尽，停止消耗。 |

### 3.3 协作与交接

准入时按任务切片数、路径重叠和风险确定初始模式。独立工作用 `Board` 并行排队，跨模块修改由 `Lead` 协调，限时只读会诊用 `Swarm`。授权令固定 `initial_gear`、`allowed_gears` 和 `max_parallel_seats`。每次运行维护 `active_gear` 和从 1 起算的 `gear_epoch`。

1. 仅主控或签批通过验证的人可发起切换。角色越权返回 `403 FORBIDDEN_ROLE`，目标模式未获授权返回 `403 GEAR_NOT_ALLOWED`。路径冲突或连续两次验收失败时，看板调度器只能发出 `GearEscalationSuggested`。
2. 以 CAS 进入 `DRAINING_GEAR`，停止接收新步骤，完成当前步并封存游标。超时则杀停旧执行进程或销毁旧沙箱，按 §4.1 排空脚本进程组。
3. `GearSwitchReceipt` 仅保留摘要、代码树和产物指针、退役席位与下一套策略。将其追加到 Z4，不回放会诊全文。
4. 同步递增 `gear_epoch` 与 `active_fencing_token`，撤销旧席位租约，更换工具策略后恢复。主控模式下仅获派任务的写手可在授权范围内写入。原地更新同一张卡片。

### 3.4 上下文与记忆

- **Z1** 保存规则、角色和最多六个原语的声明。按需读取技能详情，不加入时间戳、随机 ID 或完整工具定义。
- **Z2** 在运行启动时按 `memory_id` 排序并冻结仓库事实和已验真记忆。冻结前根据 `base_sha` 同步复核锚点。Z1 与 Z2 须跨回合保持字节一致，以 SHA-256 校验前缀。
- **Z3** 保存历史、摘录与批处理回执。用确定性占位符替换过长的旧观测，保留可回读的引用。
- **Z4** 接收本轮指令、点名、失效通知、交接与恢复提示、活动媒体变体和分桶遥测。

隔离 M0 会话记忆、M1 任务草稿、M2 源码锚定事实和 M3 确定性检查。默认 Z2 不接收 `CANDIDATE`，只接收经 V1–V3 验真、附 `AnchorProvenance` 的事实。锚点记录路径、行区间、语法树摘要和引文。合入后根据 `git diff` 核对受影响锚点，将失配项标为 `STALE_NEEDS_REVERIFY`，排除出新快照，通过 Z4 通知现有运行。

同类返工累计至少两次后，可将观察笔记整理为可复用技能，提出确定性检查。可信宿主或隔离容器只读挂载 `evals/`，核对控制面固定的 `frozen_manifest.sha256`，以 `python -I` 运行 `locked_grader.py`（`0444`）。指纹变化或分数下降均拒绝合入。指标改善并经人工确认后才可升为正式检查。

### 3.5 生命周期钩子与独立验收

钩子桥位于 `RunnerPort` 和 `PluginHost` 之间。先执行不可关闭的内置钩子，再执行已核验的 `hooks/hooks.json` 订阅项。`oh hook run <event>` 从标准输入接收 JSON。命令行原生回调可调用此入口，缺失的启动、退出与交接检查由包装器补齐。只读角色缺少原生前置钩子时，须只读挂载或撤销写权限。无头执行器同步调用同一套函数。

| 事件 | 必做动作 | 失败处理 |
|---|---|---|
| `session_start` | 启动或唤醒时核对锚点，加载 Z2、角色和授权摘要。 | 复核出错则阻止启动。 |
| `turn_start` | 宿主完成栅栏校验和预扣后注入 Z4。 | 仅提示注入失败可继续。 |
| `pre_tool_use` | 每次工具调用前执行宿主策略。 | 违规、解析失败或异常均以退出码 2 拒绝。 |
| `post_tool_use` | 脱敏并转存超长输出，保留摘录。 | 告警并保留原摘要。 |
| `pre_compact` | 截断前保存关键结论与报错行。 | 告警后继续。 |
| `subagent_stop` | 校验并记录含代码树和产物引用的六字段 `HandoffReceipt`。 | 缺项须补齐才能交接。 |
| `stop` | 检查未完成的验收项与后台任务。 | 未通过则阻止正常结束。 |
| `session_end` | 终止、席位退役或休眠前核对末步游标、句柄和对话分片，写入摘要并释放配额锁。 | 待批休眠前须确认快照持久化才可销毁工作区。 |

三道检查分别覆盖开发、执行和交卷。依赖违规时持续集成以退出码 1 失败。执行前 `pre_tool_use_cage.mjs` 核对角色、模式、允许与禁止路径、工具名和参数。拦截主控写入、会诊席位越权写入、越界路径、改动 `oh-evals/` 或受信锁定数据、绕过测试的参数。退出码 0 允许执行，退出码 2 将拒绝原因写入标准错误。

交卷后，宿主在独立只读工作树或断网容器中验收封存的代码树。微小修改仅需 V1，常规开发需 V1 + V3，核心契约、安全或状态机变更需 V1 + V2 + V3。完整流程的词元开销估算为 1.3–1.5 倍。

1. **V1** 对照授权路径与受保护文件检查 `base_sha..shadow_tree_sha`，扫描变更行中的密钥，剔除 `--dry-run`、`--skip-tests`、`--no-verify`，运行原生构建、全量测试和锁定的插件检查。输出零词元的 `GateReceipt` 和证据。失败立即退回。
2. **V2** 仅向 `SpecTester` 提供需求和公开契约以编写测试，屏蔽补丁、私有日志、私有媒体、私有句柄及会诊白板。独立在候选代码树上执行这些测试。
3. **V3** 排除写手所属模型家族。审查员在指定范围内核对补丁和已有回执，将各项异议的位置、证据与级别写入 `DissentRecord`。仅在所需检查通过且无未关闭 P0 异议时签发 `VerifiedReceipt`。

<a id="section-4"></a>

## 4. 工具调用与外部动作

### 4.1 CodeMode 与共享网关

| 来源 | 入口 | 允许的 `Exposure` |
|---|---|---|
| `cli_direct` | `oh cap search <q>`, `oh cap call <cap_id> --json <args>` | `DIRECT_ONLY`, `AUTO`, `COMMAND_ONLY` |
| `code_batch` | 四个无头原语外仅增加 `cap.search` 与 `code.batch`。脚本只能通过 `oh.call(cap_id, args)` 调用宿主能力。 | `AUTO`, `CODE_ONLY` |

**执行槽。** 纯计算用 `monty`，不发起宿主系统调用。本地与反向节点的 `clean_proc` 脚本使用独立进程组，清除名称命中 `KEY/TOKEN/SECRET/PASSWORD/AUTH/CREDENTIAL/COOKIE` 的环境变量。文件与网络隔离由 macOS 的 `sandbox-exec` 或 Linux 的 `bwrap` 加 Landlock 强制执行。仅开放当前工作树及授权路径，屏蔽私有状态、原始产物、守护进程套接字、节点策略和凭证目录。隔离能力缺失或自检失败则禁用此槽，返回 `403 SANDBOX_TIER_UNAVAILABLE`，保留两条命令和 `monty`。

云端脚本由 `oh-sidecar` 托管。本地 `JsonChannel` 帧采用 4 字节大端长度前缀。双向 mTLS 流 `RunCodeBatch` 用 `batch_id` 与 `subcall_id` 匹配请求和应答。脚本收到回执或原始拒绝码后再计算下一次调用。`SandboxMode`、`active_gear` 或栅栏号变化时，`PolicyProcesses` 调用 `killpg(SIGKILL)`，旧进程组排空前阻止新任务进入。

守护进程统一注入共享的 `CapabilityGateway`。每次 `oh.call` 依次通过四项检查。成功与拒绝均以 `parent_call_id` 记入 `events`。被拒绝的能力不得执行。

1. 校验暴露范围与不可变授权令。批内请求 `DIRECT_ONLY` 或 `COMMAND_ONLY` 返回 `403 EXPOSURE_CODE_BATCH_DENIED`，越权返回 `403 SCOPE_DENIED`。
2. 执行 §3.5 中异常即拒绝的 `pre_tool_use` 策略。
3. 核验权威栅栏与最新句柄版本，在发起请求前预扣预算。
4. 每批执行 40/4/8 限制。达到 `max_subcalls=40`、`max_same_call_fails=4` 或 `max_consecutive_errors=8` 中任一上限即终止该槽，返回 `429 SUBCALL_CIRCUIT_BROKEN`。

### 4.2 回执、句柄与媒体

**BoundedReceipt。** 模型可见的整份回执默认最多 4096 字节。`wall_s` 仅写入审计用 `host_trace`。先用确定性规则去噪，再依次缩短 `excerpt`、移除辅助数据和 `hints`，保留 `spill_ref`。超过 4 KB 的输出转存后，选取首尾各十行和报错上下文，仍受总字节上限约束。

**StateHandle。** 每个版本记录运行、步骤、句柄、来源锚点与可见范围。大载荷以不可变产物保存。读取时将本步的 `StepStagingBuffer` 叠加在持久化的 `state_handles` 上，让同批次下一次调用看见最新版本。仅当前 `FRESH` 版本可以变更状态。旧版本或 `STALE`、`UNVERIFIED`、`REVOKED` 状态均返回 `409 PRECONDITION_HANDLE_STALE`，附 `stale_handles`。

步结束时先核对不可变对象。以一次 `commitStepCursorAndHandles` 事务先写 `cursors(run_id, step)`，再写暂存句柄并更新 `invalidated_by_step`。游标将 `shadow_tree_sha` 与 `transcript_ref`、`transcript_line` 配对。进程替换或休眠后从这份持久化状态恢复。

**MediaRef。** 用文件魔数验证 MIME 类型，拒绝伪装内容，按 SHA-256 将字节封存为 `artifacts.kind='media'`。原始字节与 Base64 均不得进入 `events` 或 JSONL。按 `requestImageVariantId` 缓存各模型路由的确定性变体。活动 Z4 每回合最多投射四张图，任务结清或图片离开窗口后仅留 URI 和 `summary_alt`。变体与 `media.crop` 沿用原可见性策略。连续遥测先离散分桶，只写入 Z4。

### 4.3 Dual Rewind 与并发发送

目标步为 `k` 时，检查同一运行内全部 `step > k` 的动作。Class A（`SNAPSHOT_REVERSIBLE`）须证明恢复快照即可还原。Class B（`COMPENSATABLE`）须在 `compensate_op_json` 登记幂等补偿。未声明类别时按 Class C（`IRREVERSIBLE_BARRIER`）处理。尚未发出的 Class C 仍可取消。

**先加锁再读。** `StorePort.executeRewindTransaction` 从读取快照到提交或回滚只用一个写事务。PostgreSQL 16 以 `SELECT ... FROM outbox_effects WHERE run_id=$1 AND step>$2 FOR UPDATE` 锁住匹配行。并发的 `claimOutboxBatch` 使用 `FOR UPDATE SKIP LOCKED` 跳过这些行。SQLite WAL 先执行 `BEGIN IMMEDIATE` 取得写锁，再读快照。将同一行从 `PENDING` 认领为 `IN_FLIGHT` 与取消该行互斥。

**按优先级判定。** 将锁内快照、运行状态、目标步、分叉意向、已验签操作和注入时间交给纯函数 `L0 planDualRewind`。内核不查库。对整份快照按下表从上到下匹配，首条命中即决定结果。每种获准计划均携带 `expectedPendingIds`，即该快照中全部待取消动作的 ID 集合。

| 优先级 | 条件 | 结果 |
|---|---|---|
| 1 | 存在 `SENT` 的 Class C，或任意类别的 `IN_FLIGHT`、`INDETERMINATE` | 拒绝普通回退。仅在无在途动作且另获专用签批时允许 `ForwardOnlyReplanFork`。该路径不得安排补偿。 |
| 2 | 无更高优先级屏障，且至少一项 Class B 确认为 `SENT` | `CompensatableFork`。仅对已确认 `SENT` 的 Class B 按逆序入队幂等 `COMPENSATE`。将 `CompensatedEffectsSummary` 写入 Z4。 |
| 3 | 其余纯快照情形，包括空集合、`PENDING` 项和 `SENT` 的 Class A | `SnapshotRewind`。恢复配对快照或从该处建立分叉，无需补偿。 |

**硬屏障。** 拒绝时立即 `ROLLBACK`，释放锁，不写数据库、不消费 nonce。返回 `409 REWIND_BARRIER_CROSSED`，附事实清单与 `barrier_digest`。`rewind` 签名不得代替 `confirm_forward_replan`。后者须绑定审批主体、授权令、代码树、动作类型、当前屏障摘要、卡片版本、新的一次性 nonce 和到期时间。

再次提交时新开写事务，加锁重读并按当前屏障复核签批。即使签名有效，只要仍有 `IN_FLIGHT` 就必须整笔回滚并返回 409。获准向前重规划的子分支必须在 Z4 保留不可删除的 `IrreversibleEffectNotice`，继承外部动作的事实。

**全部获准路径的提交协议。** 同时存在 `SENT` 和 `PENDING` 的 Class C 时，获准的向前分叉也须执行以下步骤。

1. 在同一事务内执行 `UPDATE outbox_effects SET state='CANCELLED_BY_REWIND' WHERE run_id=$1 AND step>$2 AND state='PENDING' RETURNING effect_id`。
2. 返回的 ID 集合与行数**均须**和 `expectedPendingIds` 完全一致，空集也须核对。任何差异均整笔回滚，不消费 nonce、不建子分支、不入队补偿。重新加锁、读取并判定。抢先认领的动作此时可能触发第一优先级屏障。
3. 仅在完全匹配后才在本事务内消费 nonce，恢复或创建运行，先写目标运行在 `k` 的游标，再按游标外键约束物化截至 `step <= k` 的有效句柄快照。父分支保留后续版本。仅第二优先级在此事务内入队补偿。全部变更一并提交。
4. 还原文件前先停止旧执行进程。恢复 `shadow_tree_sha` 并把对话副本截断到配对行。引擎不支持逐行截断时，用已还原的代码树与账本摘要重启会话。保留只追加的历史证据。

### 4.4 独占租约与带外 E-Stop

每个公开操作必须且只能归为 `OBSERVE` 或 `ACTUATE`。默认 `actuate_enabled=false`。未授权致动、探针为 `UNVERIFIED` 或 `FAULT`、处于任一急停状态时，拒绝致动及新执行租约，返回 `423 EFFECTOR_ACTUATE_LOCKED`。仅探测成功不授予权限。

获取租约时递增并返回 `effectorFencingToken`。每次致动核验 `(effectorId, runId, effectorFencingToken, runFencingToken)`、有效期与安全状态。代次过旧或租约过期返回 `409 FENCING_STALE`。带版本的 `ConstraintEnvelope` 收紧约束立即生效，放宽约束须重新授权。超时进入本地 `safe_hold`（`SAFE_HOLD`），保留安全限幅。

释放必须匹配 `WHERE effector_id=? AND holder_run_id=? AND fencing_token=?`，同时设置 `expires_at_ms=0`、`actuate_enabled=false`（SQLite 为 `0`）。始终保留该行。同一运行已重新取得更高代次租约时，旧释放请求返回 `released=false`。

`oh estop <target>` 和 `POST /v1/surface/effectors/{effector_id}/estop` 绕过模型、执行器及所有插件，无需等待普通租约。

1. **立即撤权。** 单事务写入不可覆盖的 `ESTOP_TOMBSTONE`，同步递增 `effector_leases.fencing_token` 和 `runs.active_fencing_token`，清零有效期与致动开关，立即设置 `runs.state='ESTOP_INTERRUPTED'`。代理与设备同时拒绝旧请求，杀停本地和边车进程组，无需等待驱动返回。
2. **独立确认停稳。** 直接调用驱动可重入的 `emergencyStop(effectorId, reason)`。将每次结果、耗时及驱动错误写入 `estop_attempts_json`。仅当 `stop_confirmed === true` 才置 `ESTOP_CONFIRMED` 并返回 200。否则返回 `504 ESTOP_UNCONFIRMED`，保留墓碑并持续高亮卡片告警。操作员可再次急停。

确认停稳后，原运行仍为终态，致动仍锁定。恢复时禁止重放中断的物理动作或预演。契约未定义自动复位。

<a id="section-5"></a>

## 5. 存储、回收与迁移

### 5.1 快照与产物存储

**代码树。** 在 `~/.oh/shadow/<repo-hash>/` 通过 `objects/info/alternates` 只读借用对象。每次运行用独立的 `GIT_INDEX_FILE` 执行 `git write-tree`，设置 `gc.auto=0`，以 `refs/oh-shadow/<task>/<run>/step-<n>` 固定快照。不触碰开发者的暂存区或分支。在隔离工作树内通过 `git read-tree -u --reset <shadow_tree_sha>` 恢复。

云端边车以只读镜像为基线执行 `git pack-objects --thin --revs`，将增量包上传到 `staging/trees/<task>/<run>/<shadow_tree_sha>.pack`。目标节点用 `git index-pack` 和 `read-tree` 恢复。本地与跨节点恢复的设计目标分别为低于 20 毫秒和 300 毫秒，尚待实测。

**产物。** `tool-out`、`report`、`transcript`、`verify-log` 和 `media` 统一用 `artifact://<run>/<kind>/<name>?sha256=<digest>` 引用。本机在 `~/.oh/artifacts/<task>/<run>/<kind>/` 原子重命名并以 `0440` 封存。云端存入 `staging/artifacts/<task>/<run>/<kind>/`。使用有效期 60 秒的单对象预签名 PUT 或 GET。禁止共享可写文件系统和沙箱互传。

通过 CAS 提交元数据或游标前，先核验不可变对象的 SHA-256 和字节数。登记元数据后才能签发 URI。每次读取均检查角色与 `visibility_scope`（`public_spec`、`impl_private`、`verify_receipt`、`admin_audit`）。越权读取私有内容返回 `403 VISIBILITY_WALL_REDACTED`。获准后返回带摘要的片段，禁止暴露其他沙箱路径或凭证。

```text
oh artifact read <uri> [--lines L1..L2 | --tail N | --grep <pattern>]
oh media crop <uri> --bbox x,y,w,h
```

### 5.2 保留期

| 层级 | 保留期 | 处理 |
|---|---|---|
| `ephemeral_hot` | 任务活跃期间，包括等待、排空和验收 | 固定全部代码树和已封存产物，供回退与唤醒使用。 |
| `ephemeral_warm` | 终态后本地 7 天，云端 14 天 | 删除影子引用，清理影子库与本地文件，或使云端暂存对象过期。保留摘要和字节数，标记 `storage_state=EXPIRED`。 |
| `promoted_durable` | 显式晋升后永久保留 | 将验收回执、异议证据、采纳的报告、M2 引文或 M3 检查转入长期存储，取消到期时间并标记 `PROMOTED`。 |

上传后若在 CAS 提交前崩溃，24 小时后清理无引用的孤儿对象。保留已有有效引用的对象。

### 5.3 仅前向的结构迁移

`schema_migrations` 以 `(scope, version)` 为主键。版本用 `YYYYMMDDHHMMSS` 格式的递增正整数，模式为 `auto` 或 `manual`。作用域条件区分大小写，须满足 `scope = 'core' OR (substr(scope, 1, 7) = 'plugin:' AND length(scope) > 7)`。核心行的 `plugin_lock_sha256` 必须为空，插件行必须绑定 `oh-plugins.lock` 的摘要。

**SQLite WAL。** 先用 `lstat` 拒绝指向数据库或锁文件的符号链接。在 `~/.oh/state/.ledger.migrate.lock` 上获得排他 `flock`，再执行 `BEGIN IMMEDIATE`。持有文件锁直至校验并提交或回滚完毕。

**PostgreSQL 16。** 使用独立迁移连接池，在同一条固定连接上完成加锁、扫描、提交或回滚以及显式解锁。设置 `lock_timeout = '30s'`，超时则拒绝启动，由 Kubernetes 重试。控制面的幂等初始化容器仅运行 `--core`。释放咨询锁后再归还连接。

```text
SELECT pg_advisory_lock(hashtext('oh_migrate:' || scope))
SELECT pg_advisory_unlock(hashtext('oh_migrate:' || scope))
```

**启动顺序与故障处理**

1. 先锁定 `core`。启动时对每个已加锁作用域中的**全部** `APPLIED` 版本重算 `checksum_sha256`。失配时记录审计事件并返回 `500 MIGRATION_CHECKSUM_MISMATCH`。禁止更新、重插历史行或将其改为失败。再次启动必须仍能检测出失配。
2. 历史一致时只执行尚未应用的版本。每个版本的变更与 `APPLIED` 记录原子提交。出错先回滚该版本，仅从未应用的新版本可随后写入或更新为 `FAILED`。修正后重试成功可转为 `APPLIED`。释放锁。核心失败时拒绝启动，`/readyz=503`。
3. 核心成功后，逐个核验插件锁定的提交与 `manifest_sha256`。获取对应 `plugin:<id>` 作用域锁，重复历史校验和迁移流程。失配或执行失败时仅将该插件的内存状态置为 `DEGRADED_MIGRATION_FAILED`，卸载其钩子与能力并释放锁。核心、内置钩子与其他健康插件保持可用，`/readyz=200`。

插件仅通过 `PluginStatePort` 读写 `plugin_state_records` 中跨任务的静态配置和可重建缓存，按插件、域和记录键隔离。不得取得原始连接或操作核心表结构。随步变化的领域状态写入 `state_handles`，共享外部写入走 `outbox_effects`。

滚动升级采用先扩展、后收缩的方式。新列必须允许空值或提供默认值，保证 N−1 与 N 两个版本可共存。仅在后续大版本确认无引用后才可清理旧列。禁止自动执行破坏性降级。

```text
oh migrate status [--core | --plugin <id>] [--json]
oh migrate run [--core | --plugin <id>] [--version <V>] [--dry-run]
```

<a id="section-6"></a>

## 6. 账本结构

SQLite 采用预写日志（WAL）模式，与 PostgreSQL 16 共用以下 16 张表。每个 SQLite 连接都要启用 `PRAGMA foreign_keys = ON`。SQLite 用 `0` 和 `1` 表示布尔值，PostgreSQL 用 `FALSE` 和 `TRUE`。

主键各列都显式声明非空。句柄通过 `(run_id, step)` 引用游标，必须在同一事务中先写游标。迁移作用域只能是 `core` 或区分大小写的 `plugin:` 加非空标识符。插件必须提供 `plugin_lock_sha256`，核心迁移则必须留空。

```sql
CREATE TABLE tasks (
  task_id TEXT NOT NULL PRIMARY KEY,
  project_id TEXT NOT NULL,
  card_id TEXT NOT NULL UNIQUE,
  status TEXT NOT NULL,
  created_at BIGINT NOT NULL
);

CREATE TABLE mandates (
  mandate_id TEXT NOT NULL PRIMARY KEY,
  task_id TEXT NOT NULL REFERENCES tasks(task_id),
  initial_gear TEXT NOT NULL,
  allowed_gears_json TEXT NOT NULL,
  max_parallel_seats INT NOT NULL,
  allowed_paths_json TEXT NOT NULL,
  forbidden_paths_json TEXT NOT NULL,
  allowed_capabilities_json TEXT NOT NULL DEFAULT '[]',
  budget_cap_usd NUMERIC(12,4) NOT NULL,
  max_turns INT NOT NULL,
  issued_by TEXT NOT NULL,
  expires_at BIGINT NOT NULL
);

CREATE TABLE edge_nodes (
  node_id TEXT NOT NULL PRIMARY KEY,
  owner_principal TEXT NOT NULL,
  display_name TEXT NOT NULL,
  visibility TEXT NOT NULL,
  pubkey_ed25519 TEXT NOT NULL,
  code_stay_local BOOLEAN NOT NULL DEFAULT TRUE,
  capabilities_json TEXT NOT NULL,
  status TEXT NOT NULL,
  last_heartbeat_at BIGINT NOT NULL
);
CREATE INDEX idx_edge_nodes_owner_status ON edge_nodes(owner_principal, status);

CREATE TABLE runs (
  run_id TEXT NOT NULL PRIMARY KEY,
  task_id TEXT NOT NULL REFERENCES tasks(task_id),
  parent_run_id TEXT REFERENCES runs(run_id),
  rewind_from_step INT,
  target_node_id TEXT REFERENCES edge_nodes(node_id),
  state TEXT NOT NULL,
  active_gear TEXT NOT NULL,
  gear_epoch INT NOT NULL DEFAULT 1,
  active_fencing_token BIGINT NOT NULL DEFAULT 1,
  version BIGINT NOT NULL DEFAULT 1,
  approval_ttl_at BIGINT
);

CREATE TABLE events (
  run_id TEXT NOT NULL REFERENCES runs(run_id),
  seq BIGINT NOT NULL,
  event_type TEXT NOT NULL,
  parent_call_id TEXT,
  payload_json TEXT NOT NULL,
  created_at BIGINT NOT NULL,
  PRIMARY KEY (run_id, seq)
);

CREATE TABLE outbox_effects (
  effect_id TEXT NOT NULL PRIMARY KEY,
  run_id TEXT NOT NULL REFERENCES runs(run_id),
  step INT NOT NULL,
  idempotency_key TEXT NOT NULL UNIQUE,
  effect_type TEXT NOT NULL,
  reversibility_class TEXT NOT NULL CHECK (
    reversibility_class IN ('SNAPSHOT_REVERSIBLE', 'COMPENSATABLE', 'IRREVERSIBLE_BARRIER')
  ),
  compensate_op_json TEXT,
  payload_json TEXT NOT NULL,
  state TEXT NOT NULL CHECK (
    state IN ('PENDING', 'IN_FLIGHT', 'SENT', 'INDETERMINATE', 'CANCELLED_BY_REWIND', 'COMPENSATED')
  ),
  next_retry_at BIGINT
);
CREATE INDEX idx_outbox_run_step_state ON outbox_effects(run_id, step, state);

CREATE TABLE leases (
  lease_jti TEXT NOT NULL PRIMARY KEY,
  run_id TEXT NOT NULL REFERENCES runs(run_id),
  fencing_token BIGINT NOT NULL,
  sandbox_id TEXT NOT NULL,
  expires_at BIGINT NOT NULL,
  last_heartbeat_at BIGINT NOT NULL
);

CREATE TABLE budget_ledger (
  run_id TEXT NOT NULL REFERENCES runs(run_id),
  entry_seq BIGINT NOT NULL,
  entry_kind TEXT NOT NULL,
  amount_usd NUMERIC(12,4) NOT NULL,
  ref_key TEXT NOT NULL UNIQUE,
  created_at BIGINT NOT NULL,
  PRIMARY KEY (run_id, entry_seq)
);

CREATE TABLE cursors (
  run_id TEXT NOT NULL REFERENCES runs(run_id),
  step INT NOT NULL,
  shadow_tree_sha TEXT NOT NULL,
  transcript_ref TEXT,
  transcript_line INT,
  verified_digest TEXT NOT NULL,
  PRIMARY KEY (run_id, step)
);

CREATE TABLE artifacts (
  artifact_uri TEXT NOT NULL PRIMARY KEY,
  task_id TEXT NOT NULL REFERENCES tasks(task_id),
  run_id TEXT NOT NULL REFERENCES runs(run_id),
  step INT NOT NULL,
  kind TEXT NOT NULL CHECK (kind IN ('tool-out', 'report', 'transcript', 'verify-log', 'media')),
  media_type TEXT,
  summary_alt TEXT,
  backing_locator TEXT NOT NULL,
  sha256 TEXT NOT NULL,
  byte_size BIGINT NOT NULL,
  producer_role TEXT NOT NULL,
  visibility_scope TEXT NOT NULL,
  retention_tier TEXT NOT NULL,
  storage_state TEXT NOT NULL,
  expires_at BIGINT
);

CREATE TABLE memory_anchors (
  memory_id TEXT NOT NULL PRIMARY KEY,
  version INT NOT NULL,
  supersedes_id TEXT,
  created_by_run TEXT NOT NULL REFERENCES runs(run_id),
  verified_status TEXT NOT NULL,
  file_path TEXT NOT NULL,
  line_start INT NOT NULL,
  line_end INT NOT NULL,
  ast_sha256 TEXT NOT NULL,
  quote TEXT NOT NULL
);

CREATE TABLE dissent_records (
  dissent_id TEXT NOT NULL PRIMARY KEY,
  run_id TEXT NOT NULL REFERENCES runs(run_id),
  reviewer_family TEXT NOT NULL,
  severity TEXT NOT NULL,
  status TEXT NOT NULL,
  evidence_uri TEXT REFERENCES artifacts(artifact_uri),
  resolution_note TEXT
);

CREATE TABLE state_handles (
  run_id TEXT NOT NULL,
  step INT NOT NULL,
  handle_id TEXT NOT NULL,
  rev INT NOT NULL CHECK (rev >= 1),
  kind TEXT NOT NULL,
  anchor_ref_type TEXT NOT NULL CHECK (
    anchor_ref_type IN ('git_sha', 'etag', 'sensor_epoch', 'artifact_sha256')
  ),
  anchor_ref_value TEXT NOT NULL,
  freshness TEXT NOT NULL CHECK (freshness IN ('FRESH', 'STALE', 'UNVERIFIED', 'REVOKED')),
  summary TEXT NOT NULL,
  artifact_uri TEXT REFERENCES artifacts(artifact_uri),
  visibility_scope TEXT NOT NULL,
  invalidated_by_step INT,
  created_at BIGINT NOT NULL,
  PRIMARY KEY (run_id, handle_id, rev),
  FOREIGN KEY (run_id, step) REFERENCES cursors(run_id, step)
);
CREATE INDEX idx_state_handles_run_step ON state_handles(run_id, step);

CREATE TABLE effector_leases (
  effector_id TEXT NOT NULL PRIMARY KEY,
  effector_kind TEXT NOT NULL,
  holder_run_id TEXT REFERENCES runs(run_id),
  fencing_token BIGINT NOT NULL DEFAULT 0 CHECK (fencing_token >= 0),
  expires_at_ms BIGINT NOT NULL DEFAULT 0,
  actuate_enabled BOOLEAN NOT NULL DEFAULT FALSE,
  probe_status TEXT NOT NULL DEFAULT 'UNVERIFIED' CHECK (
    probe_status IN ('UNVERIFIED', 'VERIFIED', 'FAULT')
  ),
  constraint_ver BIGINT NOT NULL DEFAULT 0,
  constraint_envelope_json TEXT NOT NULL DEFAULT '{}',
  safe_state TEXT NOT NULL DEFAULT 'SAFE_IDLE' CHECK (
    safe_state IN ('SAFE_IDLE', 'ACTUATING', 'SAFE_HOLD', 'ESTOP_TOMBSTONE', 'ESTOP_CONFIRMED')
  ),
  stop_confirmed BOOLEAN NOT NULL DEFAULT FALSE,
  estop_reason TEXT,
  estop_attempts_json TEXT NOT NULL DEFAULT '[]',
  updated_at_ms BIGINT NOT NULL
);

CREATE TABLE schema_migrations (
  scope TEXT NOT NULL,
  version BIGINT NOT NULL CHECK (version > 0),
  name TEXT NOT NULL,
  checksum_sha256 TEXT NOT NULL,
  plugin_lock_sha256 TEXT,
  mode TEXT NOT NULL CHECK (mode IN ('auto', 'manual')),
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

CREATE TABLE plugin_state_records (
  plugin_id TEXT NOT NULL,
  domain_name TEXT NOT NULL,
  record_key TEXT NOT NULL,
  schema_version INT NOT NULL CHECK (schema_version >= 1),
  plugin_lock_sha256 TEXT NOT NULL,
  payload_json TEXT NOT NULL,
  rev BIGINT NOT NULL DEFAULT 1 CHECK (rev >= 1),
  updated_at BIGINT NOT NULL,
  PRIMARY KEY (plugin_id, domain_name, record_key),
  CHECK (length(plugin_id) > 0 AND length(domain_name) > 0 AND length(record_key) > 0)
);
```

<a id="section-7"></a>

## 7. 控制与接入协议

### 7.1 OH Surface API v1

o-harness 定义了以下 7 个端点。网页、终端和 ChatOps 客户端转换各自的事件，渲染同一份 `DecisionDescriptor`。编辑器接入、富组件与卡片模板由外部 `oh-ui-*` 桥接进程处理。

| 方法 | 路径 | 权限范围 | 行为 |
| --- | --- | --- | --- |
| `POST` | `/v1/surface/tasks` | `surface:operate` | 创建任务，签发含 `initial_gear` 和 `allowed_gears` 的授权令，预留预算。 |
| `GET` | `/v1/surface/runs/{run_id}/stream?since_seq=N` | `surface:read` | 通过服务器发送事件（SSE）或 WebSocket 按 `seq` 递增补发 `N` 之后的事件。断线后从最后收到的序号续传。 |
| `POST` | `/v1/surface/cards/{card_id}/actions` | `surface:operate` | 核验当前卡片上的签名操作，包括开启 `actuate_enabled` 和批准跨屏障向前重规划。 |
| `POST` | `/v1/surface/runs/{run_id}/rewind` | `surface:operate` | 在单个写事务内锁定 `step > k` 的副作用，回退或分叉。取消结果须与 `expectedPendingIds` 完全相同，否则回滚重判。屏障规则见第 4 节。 |
| `POST` | `/v1/surface/runs/{run_id}/topo-switch` | `surface:operate` | 按授权范围接受人工切档。进入 `DRAINING_GEAR`，强制结束残留的 `PolicyProcesses`，再递增 `gear_epoch` 和运行栅栏号。 |
| `POST` | `/v1/surface/runs/{run_id}/abort` | `surface:operate` | 递增运行栅栏号并切断代理流量，中止任务。此操作无法确认设备已停稳。 |
| `POST` | `/v1/surface/effectors/{effector_id}/estop` | `surface:operate` | 绕过模型与插件。在同一事务内锁定设备、递增双栅栏号并置 `ESTOP_INTERRUPTED`。提交后再调用可重入的 `emergencyStop`。仅当 `stop_confirmed === true` 才返回 `200`，否则返回 `504`。 |

### 7.2 操作签名与防重放

同一任务只更新原卡片。`SurfacePort.verifyCardActionSig` 根据审批人、当前决策和传入时间核验签名。签名绑定以下字段。

```text
approver_principal_id + mandate_id + tree_hash + action_kind + barrier_digest? + card_rev + nonce + exp
```

1. 核对审批人、授权令、待批准的代码树、操作类型和当前卡片版本。校验有效期 `exp`。若 `nonce` 已用，返回 `409 NONCE_ALREADY_CONSUMED`。
2. 普通 `action_kind=rewind` 签名不能授权越过屏障。拒绝时返回 `409 REWIND_BARRIER_CROSSED`、事实清单及其摘要。必须另签 `confirm_forward_replan`，绑定该 `barrier_digest` 和新的 `nonce`。只要仍有 `IN_FLIGHT` 副作用，即便重新签批也禁止分叉。
3. 仅在业务写事务提交时一次性消费 `nonce`。只完成验签、拒绝请求或回滚事务都不会消耗它。

### 7.3 命令行

以下命令描述设计中的 `oh` 接口。入门示例用 `oh run` 简写带路径和预算的建单操作，撤回示例用 `<run>` 明示当前选中的运行。

| 命令 | 调用者与行为 |
| --- | --- |
| `oh task create` | 指定目标、仓库、协作档位和预算。宿主签发授权令。 |
| `oh cap search <q>` / `oh cap call <id> --json <args>` | 按需查找能力。每次调用都经过宿主 `CapabilityGateway` 的四项检查，返回不超过 4,096 字节的 `BoundedReceipt`。 |
| `oh topo switch --to <gear> --reason <txt>` | 只有操作员或 Lead 能在步骤边界切换到授权范围内的档位。 |
| `oh artifact read <uri> [--lines L1..L2 \| --tail N \| --grep <pat>]` / `oh media crop <uri> --bbox x,y,w,h` | 通过双向认证的 TLS（mTLS）请求切片或裁剪。控制面先核验 `visibility_scope`。 |
| `oh rewind --to <step> [--fork] [--replan-after-barrier]` | 分叉前检查加锁的副作用记录。请求重规划仍须单独签批。 |
| `oh estop <effector_id\|run_id> --reason <txt>` | 操作员可经 `oh.sock` 直达 `estop-fastpath.ts`。 |
| `oh migrate status [--core \| --plugin <id>] [--json]` / `oh migrate run [--core \| --plugin <id>] [--version <V>] [--dry-run]` | 宿主管理员查询状态，或在指定作用域持锁校验并执行前向迁移。 |
| `oh swarm post` / `oh swarm park --since <seq>` | Swarm 席位发帖或休眠，只有被明确点名才唤醒。等待期间不消耗词元。 |
| `oh node join <wss_url> --pair-code <code>` / `oh node status` / `oh node leave` | 设备持有人按本地策略配对、查看或移除反向连接的节点。 |

### 7.4 hybrid-edge 反向连接

1. 节点主动向 `EdgeTunnelHub` 建立安全 WebSocket 连接，用 Ed25519 验签。`edge_nodes` 绑定设备公钥、`owner_principal` 和 `private` 或 `team_shared` 可见范围。
2. 手机或浏览器向控制面提交任务。控制面持久化对话事件，将 `runs.target_node_id` 绑定到选定机器。后续对话始终发往原机器。
3. 核验归属及 `code_stay_local=true`。长时间离线则进入 `WAIT_LOCAL_NODE` 排队，禁止转入云沙箱。重连后若任务已取消，按栅栏号识别过期进程组并以 `SIGKILL` 结束。
4. 下发类型化的 `NodeTaskEnvelope` 和候选锚点元数据，拒绝任意 Shell 指令。仅设备端能修改 `~/.oh/node-policy.yaml`（`0600`）。用真实路径核对 `allowed_workspace_roots`，排除 `~/.ssh`、`~/.claude`、`~/.gemini`。高风险操作在本地再次验签。
5. 在本地 `base_sha` 上复核 `ast_sha256`，编译上下文，在本机启动命令行和所需的 V1–V3 验收。每轮及每次子调用前，宿主必须向云端权威账本核验 `active_fencing_token`，并调用 `reserveBudget` 预扣。失联时返回 `503`，不启动调用。
6. 回传对话、回执、`DissentRecord`、`z1z2_prefix_hash` 和失效记忆编号。短暂断线后从本地环形缓冲区的 `last_offset` 续传。账本记录 `edge://<node_id>/...` 引用及 SHA-256。源码、命令行凭据、私有会话文件和原始日志留在本地。按需查看的日志行仅在内存中传输，不落云盘。获批后由节点建分支或直推目标 Git 服务，回传分支名或审查链接。

### 7.5 OH Quota Bridge API v1

宿主通过 `packages/contracts/src/quota-provider.ts` 的 `QuotaProvider` 选择账号。在 `~/.oh/config.yaml` 设置 `quota_provider.driver`。模型提示词和技能文件不得包含账号路由逻辑。

| 驱动 | 行为 |
| --- | --- |
| `passthrough` | 默认使用命令行已有登录态或环境变量中的单个 API 密钥。 |
| `static-rr` | 按静态权重在本机轮换，在内存或 SQLite 中记录限流冷却时间。 |
| `external-http` | 用 `endpoint` 指定实现下列三条路由的独立服务。 |
| `external-stdio` | 用 `command` 指定子进程，经标准输入输出逐行交换 JSON 消息。 |

| 方法 | HTTP | 契约 |
| --- | --- | --- |
| `selectSlot` | `POST /v1/quota/select` | 按角色及模型家族排除条件选号。返回供应方、模型、账号指纹及建议租期。 |
| `reportOutcome` | `POST /v1/quota/report` | 上报用量或受限账号及其冷却时长。 |
| `getPoolSnapshot` | `GET /v1/quota/snapshot` | 读取脱敏的配额余量和冷却状态。 |

以下依次展示选号请求、选号响应和限流回报。

```json
{ "role": "reviewer", "exclude_families": ["claude"], "client_request_id": "req_07_r1" }
```

```json
{ "provider": "codex", "model": "gpt-5-codex", "account_fp8": "e72c44d1", "lease_hint_sec": 1800 }
```

```json
{ "account_fp8": "e72c44d1", "model": "gpt-5-codex", "status": "rate_limited", "cooldown_minutes": 30 }
```

配额桥只能用 `account_fp8` 标识账号，禁止传输密钥、Cookie 或邮箱。hybrid-edge 遇上游 `429` 时，先结束旧进程组，再上报指纹让受限账号冷却，选择替代账号并请求控制面递增运行栅栏号。

配额、界面、执行引擎和记忆索引桥均在独立进程中运行。桥接进程不能直接访问内核状态或账本，也不能扩大授权范围或修改 `oh-evals`。桥接超时（`timeout_ms`，如 `1500`）时，按配置采用 `passthrough` 或 `fail_closed`。栅栏校验失败时仍须拒绝请求。

<a id="section-8"></a>

## 8. 角色与数据可见范围

签发读取授权或返回切片、裁剪结果前，先核验角色和 `visibility_scope`。产物有 `public_spec`、`impl_private`、`verify_receipt` 和 `admin_audit` 四种范围。表中“禁写”只限制写入，“禁读写”表示读写均拒绝（`403`）。

| 角色 | `public_spec` | `impl_private` | `media` (`MediaRef`) | `state_handles` | `shadow_tree_sha` | `swarm_board` | `verify_receipt` | `oh-evals` / 核心表 DDL |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Lead | 读写 | 只读摘要与回执 | 只读公开规格或摘要 | 只读元数据 | 只读指针 | 读写 | 只读 | 禁写 |
| Worker | 只读 | 本人范围内读写 | 本人范围内读写与裁剪 | 仅读写本人处于 `FRESH` 状态的句柄 | 写本人工作树 | 仅限点名 | 退回时读失败项 | `403` 禁读写 |
| Board Scheduler | 只读 | 禁读正文 | 禁读字节 | 只读时效状态 | 仅限调度引用 | — | 只读状态 | 禁写 |
| Swarm Seat | 只读 | 会诊期间禁改 | 只读非私密媒体 | 只读快照句柄 | 只读快照 | 读写 | 只读 | 禁写 |
| V1 Gate | 只读 | 只读扫描 | 只核验魔数与哈希 | 只读核验 | `:ro` | 禁读 | 写入 | 仅调用固定脚本 |
| V2 SpecTester | 只读 | `403` | `403` (`impl_private`) | `403` (`impl_private`) | 仅读规格，禁读补丁 | `403` | 写入测试集 | 禁写 |
| V3 Reviewer | 只读 | 只读待审差异 | 只读证据媒体 | 只读全部句柄与锚点 | `:ro` | 禁读辩护稿 | 写入 `DissentRecord` | `:ro` |

<a id="section-9"></a>

## 9. 错误响应

以下 17 个错误码列出失败的检查及处理方式。上游服务的限流与批处理熔断是两种不同的情况。

| HTTP | 错误码 | 组件 | 触发条件与处理 |
| --- | --- | --- | --- |
| `401` | `LEASE_INVALID` | `oh-egress-proxy` | Ed25519 签名无效或已过 `exp`。拒绝出向请求并写安全审计事件。 |
| `402` | `BUDGET_EXHAUSTED` | `oh-egress-proxy` / `CapabilityGateway` | 流式请求或子调用开始前原子预扣时余额不足。拒绝调用并发出 `BUDGET_ABORTED`。 |
| `403` | `FORBIDDEN_ROLE` | `switchTopologyGear` | Worker、SpecTester 或 Reviewer 请求切档，立即拒绝。 |
| `403` | `GEAR_NOT_ALLOWED` | `switchTopologyGear` | 目标档位不在 `Mandate.allowed_gears` 内，拒绝切换。 |
| `403` | `SCOPE_DENIED` | `oh-egress-proxy` / `CapabilityGateway` | 拦截未经授权的模型、域名、路径、能力、Git 引用或强制推送。 |
| `403` | `EXPOSURE_CODE_BATCH_DENIED` | `CapabilityGateway` | 在 `code.batch` 内调用 `DIRECT_ONLY` 或 `COMMAND_ONLY` 能力。拒绝该子调用并将错误返回脚本。 |
| `403` | `SANDBOX_TIER_UNAVAILABLE` | `code-batch-local.ts` | 本机或边缘节点的文件沙箱不可用或自检失败。拒绝 `clean_proc`，仅保留 `monty` 与直接能力命令。 |
| `403` | `VISIBILITY_WALL_REDACTED` | `StorePort.resolveArtifactSlice` | V2 请求 `impl_private` 补丁、日志、媒体或句柄。拒绝读取，不返回私有内容。 |
| `409` | `FENCING_STALE` | `oh-egress-proxy` / `CapabilityGateway` / `EffectorPort` | 若 `runFencingToken < active_fencing_token`、`effectorFencingToken != effector_leases.fencing_token` 或设备租约过期，立即断流。 |
| `409` | `NONCE_ALREADY_CONSUMED` | `SurfacePort.verifyCardActionSig` | 卡片操作或向前重规划复用了已消费的 `nonce`。拒绝重放，不重复执行副作用。 |
| `409` | `PRECONDITION_HANDLE_STALE` | `CapabilityGateway` | 写操作引用了旧版 `rev` 或状态为 `STALE`、`UNVERIFIED`、`REVOKED` 的句柄。拒绝写入，回执附 `stale_handles`。 |
| `409` | `REWIND_BARRIER_CROSSED` | `planDualRewind` / `StorePort` | 锁定目标步骤之后的副作用。只要有 `IN_FLIGHT`，即使签批也禁止分叉。已 `SENT` 的 C 类或任意 `INDETERMINATE` 副作用须有有效的 `confirm_forward_replan` 签批。拒绝时回滚，零写入且不消耗随机数。 |
| `423` | `EFFECTOR_ACTUATE_LOCKED` | `EffectorPort` | 若 `actuate_enabled=false`、探针状态为 `UNVERIFIED` 或 `FAULT`，或安全状态为 `ESTOP_TOMBSTONE` 或 `ESTOP_CONFIRMED`，拒绝 `ACTUATE` 或新租约。 |
| `429` | `SUBCALL_CIRCUIT_BROKEN` | `CapabilityGateway` | 单次批处理触达 `max_subcalls=40`、`max_same_call_fails=4` 或 `max_consecutive_errors=8` 任一上限时，终止执行槽并返回短回执。 |
| `500` | `MIGRATION_CHECKSUM_MISMATCH` | `MigrationRunner` | 已 `APPLIED` 条目的校验和失配。保留原行。核心失配则拒绝启动并返回 `/readyz=503`，插件失配仅将该插件隔离为 `DEGRADED_MIGRATION_FAILED`。 |
| `503` | `FENCE_AUTHORITY_UNAVAILABLE` | `oh-egress-proxy` / `CapabilityGateway` / `oh node` | 无法联系权威 `StorePort`。拒绝出向请求和新子调用，禁止凭缓存放行。 |
| `504` | `ESTOP_UNCONFIRMED` | `estop-fastpath.ts` | 阶段 1 已提交，驱动超时或未返回 `stop_confirmed === true`。保留急停锁定标记、双栅栏与 `ESTOP_INTERRUPTED`。卡片持续告警，允许再次请求停机。 |
