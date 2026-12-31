# o-harness · Runtime specification

[Overview](../README.md) · [Interactive guide](index.html?lang=en) · [简体中文](spec.zh-CN.md)

This architecture preview describes the proposed runtime. The offline simulator illustrates its behavior. The command examples are simulated.

1. [Execution rules and module names](#section-1)
2. [Interfaces and shared types](#section-2)
3. [Running and checking a task](#section-3)
4. [Tool calls and external actions](#section-4)
5. [Storage, retention and migrations](#section-5)
6. [Database schema](#section-6)
7. [Commands and network protocols](#section-7)
8. [Access by role](#section-8)
9. [Error responses](#section-9)

<a id="section-1"></a>

## 1. Execution rules and module names

A task describes a change. A run is one attempt to make it. The same eight rules apply in `local`, `hybrid` and `cloud`.

### Rule 1 · Keep decisions repeatable

The same inputs must always produce the same decision.

- The host supplies the snapshot, events, external actions and time.
- The core returns the next state and planned actions.
- Only the host reads the clock, starts processes or talks to storage.

### Rule 2 · Isolate the workspace

Give each worker a workspace with access to just the files it needs.

- Keep long-lived credentials outside cloud sandboxes.
- Let the outbound proxy add credentials only to authorized requests.
- If local isolation fails, disable scripts that need it.

### Rule 3 · Check permission before spending

Every model request and tool call needs current permission and enough budget.

- Check the run generation against storage and reserve the cost before starting.
- If the check fails, leave the request unsent.
- Stop old scripts and their children before handing work to another worker.

### Rule 4 · Check the submitted change independently

Only a candidate that passes all required checks can succeed.

- Always build and test a fresh copy. Add an independent review for standard and high risks.
- For high risk, another agent also writes tests without seeing the patch.
- Any open P0 issue blocks delivery.

### Rule 5 · Approve one action at a time

A signed approval applies to one action on the current version of the task card.

- Save progress and release the workspace while waiting.
- Record the decision and use its one-time code in the same transaction.
- Approval resumes work. Rejection or expiry cancels the run.

### Rule 6 · Keep recurring input stable

Start every turn with the same rules and verified sources.

- Freeze those two sections when the run starts.
- Follow them with the conversation history and the new input.
- Put corrections in the new input and save long outputs as files.

### Rule 7 · Keep evidence independent

Anyone checking a result needs the original source and an unchanged test suite.

- Recheck each saved fact when its source changes.
- Give each plugin access only to its own records.
- Keep test cases and the scoring script read-only. Require human approval for new checks.

### Rule 8 · Separate file changes from external actions

Restoring files cannot undo a payment or stop a device.

- Check every tool call, even inside a script.
- Before rewinding, check which actions reached their destinations.
- For an emergency stop, revoke access first and wait for confirmation from the driver.

### Module suffixes

| Suffix | What the code does | Examples |
| --- | --- | --- |
| `*Port` | Declares a backend interface in `contracts/src/ports/` | `DriverPort`, `PluginStatePort` |
| `*Store` | Reads and writes persistent data | `SqliteStore`, `PostgresStore`, `OssArtifactStore`, `LocalMemoryStore`, `SharedMemoryStore` |
| `*Adapter` | Connects a workspace, channel or exclusive resource | `WorktreeAdapter`, `SandboxAdapter`, `WebChannelAdapter`, `ChatChannelAdapter`, `NoopResourceAdapter`, `LocalResourceAdapter`, `RemoteResourceAdapter` |
| `*Runner` | Starts an operation, waits for it and returns the result | `ToolRunner`, `CliRunner`, `ApiRunner`, `LocalReviewRunner`, `SandboxReviewRunner`, `MigrationRunner` |
| `*Scorer` | Scores a candidate against fixed, read-only cases | `oh-evals/graders/scorer.py` |
| `*Bridge` | Translates events or protocols across processes | `HookBridge`, `QuotaBridge` |
| `*Proxy` | Forwards network requests and adds credentials | `oh-egress-proxy` only |
| `*Guard` | Makes a stateless allow or deny decision | `script-guard.ts`, `resource-lease-guard.ts`, `generation-guard.ts`, `prefix-guard.ts` |
| `*Client` | Sends requests to a service or sidecar | `opensandbox-client.ts`, `sidecar-client.ts`, `quota-client.ts`, `event-client.ts`, `stream-client.ts`, `device/client.ts` |

### Who checks a tool call?

`ToolService` defines `searchTools` and `callTool`. The daemon supplies one `ToolRunner` implementation to both drivers. Finding a tool grants no permission to run it.

1. Both `oh tool call` and each `oh.call` in `run_script` enter `ToolRunner`. The `pre_tool_use` hook checks arguments and paths. External coding tools install the same hook for their own file and shell commands.
2. Check `TaskPolicy`, `run_generation` and the object version. Reserve the cost and enforce script limits before running the tool.
3. After execution, `post_tool_use` saves oversized output and returns a summary with a link. The entire `ToolResult` must fit in 4,096 bytes.

After submission, `Checks` build the candidate and run the required tests in isolation. `ReviewPort` also coordinates the independent review. A successful tool call cannot approve a change.

### Workspace and permission checks

The cloud sandbox cannot contact internal services or PostgreSQL directly. `oh-sidecar` reports status and relays `RunScript` calls over mutually authenticated TLS (mTLS). It gets a signed URL for one object at a time, valid for 60 seconds.

Only `oh-egress-proxy` validates `OH_RUN_LEASE` and adds Git or model credentials in memory. Keep long-lived Git, model and object storage credentials out of the sandbox.

For `local` and `hybrid`, isolate `clean_proc` from private files and the network. If isolation fails, disable it. Section 4.1 lists the blocked paths and the tools that remain available.

Before takeover or a policy change, terminate the previous worker and script process groups with `SIGKILL`. Finish this cleanup before changing the environment, team mode or generation. A `turn_start` hook cannot replace a synchronous `StoragePort` check or an atomic budget reservation.

### Dependency rules

Continuous integration checks TypeScript imports with `dependency-cruiser` and Go imports with `depguard`. Package names below are relative to `oh-core/packages/`.

| Module | Allowed dependencies | Boundary |
| --- | --- | --- |
| `contracts` | None at runtime | Keep I/O and vendor libraries out. |
| `core` | `contracts` | Pass in `nowMs` or a tick. No I/O, clocks, timers or channel fields. |
| `context-compiler` | `contracts` | No core, storage, network or UI imports. |
| `builtins` | `contracts` | Inject `StoragePort`, checks and compiler callbacks. Keep drivers and adapters out. |
| `local` | `contracts` | No cloud, compiler or core internals. |
| `cloud` | `contracts` | No local or core internals. |
| `local/src/`, `cloud/src/` | Shared utilities in that package | Keep each interface implementation private. |
| `channels` | `contracts` | Keep UI frameworks, chat libraries and core internals out. |
| `plugins`, `oh-plugin-*` | `contracts` | Verify the lock before loading. Grant only `PluginStatePort`, never raw SQL, schema changes or writes to `oh-evals`. |
| `apps/daemon/src/emergency-stop.ts` | `StoragePort`, `WorkspacePort`, `ResourcePort` | No `DriverPort`, model clients or plugins. |
| `apps/cli`, external clients | `contracts` for the CLI, `channels` for clients | Use `oh.sock` or OH Channel API v1. No daemon, core or adapter imports. |
| `apps/daemon` | All packages | Only the daemon wires up all packages. Keep transitions, rewind decisions and generation checks in `core`. |
| `oh-sandbox/cmd/oh-sidecar` | `internal/terminal`, `internal/script`, `internal/workspace`, `internal/protocol` | No `internal/proxy`, `database/sql`, `lib/pq` or cloud SDKs. Only `oh-egress-proxy` mounts ExternalSecrets. |

<a id="section-2"></a>

## 2. Interfaces and shared types

The seven backend interfaces in `oh-core/packages/contracts/src/ports/` have 48 methods. The daemon in `apps/daemon` picks an implementation for each at startup.

Plugins get four methods through `PluginStatePort`. Drivers get two methods through `ToolService`. These TypeScript excerpts show the signatures and key data types, with related types defined in the same package.

### 2.1 Task settings, tool results and attachments

`TaskPolicy` fixes the limits for a task. The host decodes the JSON lists in `task_policies` before passing them to the core. Each run tracks its current mode separately.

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

The entire `ToolResult` sent to the model must fit in 4,096 bytes, including `output_uri`. For long output, save the full text and keep errors plus up to ten lines from each end. Trim `excerpt` first, then optional details and finally `hints`.

Keep the `artifact://` link so readers can fetch details with `oh artifact read` and `--lines`, `--tail` or `--grep`. Each `StateRef` identifies one version of an object in a run. Versions increase with each change, and the saved contents are immutable.

Check the declared media type against the file signature, compute SHA-256 and save the file read-only (`0440`). Record `artifacts.kind='attachment'` for every media format. Keep raw bytes and Base64 out of events and conversation logs.

### 2.2 StoragePort and PluginStatePort

`storage-port.ts` defines the same operations for `SqliteStore` and `PostgresStore`. Both use the 16 tables in section 6. In the cloud, `OssArtifactStore` stores the files and PostgreSQL stores their metadata.

`saveCheckpoint` writes the checkpoint first, then saves new object versions and marks invalid ones in the same transaction. `commitRewind` locks later actions before the callback runs. `claimExternalActions` must skip locked rows so a sender cannot claim an action during cancellation.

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

`forPlugin` returns a restricted view defined in `plugin-state-port.ts`. A plugin can access only its own settings and rebuildable caches in `plugin_records`. It never receives a database connection.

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

`workspace-port.ts` covers local worktrees (`WorktreeAdapter`) and cloud workspaces (`SandboxAdapter` via `oh-sidecar`). Use `loadFiles` to populate a new workspace and `restoreFiles` to reset the current one. Stop the old script and its child processes before switching workspaces.

`runCommand` streams terminal status through `onStatusFrame`. Each `StatusFrame` carries `run_id`, `step` and `state` (`busy`, `idle` or `awaiting`). The last value means the terminal is waiting for input.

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

In `driver-port.ts`, `CliRunner` and `ApiRunner` share one way to select an account, report usage or errors and start a turn. `CliRunner` exposes `oh tool search <query>` and `oh tool call <tool_id> --json <args>`. `ApiRunner` offers at most six basic tools, including `find_tools` and `run_script`.

Both drivers receive the same `ToolService`. To resume from a checkpoint, stop the old process and restore the conversation through `toLine`. Set `fork` to copy that portion into a new run.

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

`memory-port.ts` supports SQLite full-text search in `LocalMemoryStore` and a shared index in `SharedMemoryStore`. Each `MemoryEntry` links to a `MemorySource` with the file, line range, base revision, syntax tree hash and quotation. Both stores keep candidates and stale entries out of verified search results.

Recheck the source at `baseSha` before using an entry. When code changes, `markStaleByDiff` identifies the affected entries by file and line range.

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

`review-port.ts` defines the checks that run after submission. `LocalReviewRunner` and `SandboxReviewRunner` run the required checks in isolation. The V2 test author sees only `TestSpec`, and the V3 reviewer must come from a different model family than the author.

For fixed evaluations, the controller pins `frozen_manifest.sha256`. Mount `oh-evals` read-only on the trusted host or offline container and run `python3 -I graders/scorer.py --suite <id> --manifest-sha <pinned>` from that directory. Reject any manifest mismatch or drop in score.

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

`channel-port.ts` defines how `WebChannelAdapter` and `ChatChannelAdapter` receive requests, replay events after `since_seq` and update the same task card. `verifyActionSignature` verifies the signed request before the host acts. Only the resource driver can confirm a stop.

`oh-ui-web`, `oh-ui-chat` and `oh-ui-tui` use the OH Channel API v1 over HTTP, server-sent events or WebSocket. Clients need `channels:read` to follow progress and `channels:operate` to submit actions.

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

`resource-port.ts` covers three cases. Use `NoopResourceAdapter` when the task needs no external resource, `LocalResourceAdapter` for local equipment and `RemoteResourceAdapter` for a remote target. Each operation either reads state (`READ`) or changes it (`CONTROL`).

Control starts disabled. A resource must pass its checks and receive explicit approval before a run can control it. Each new lease increments `resource_generation`.

Before each control request, verify the holder, both generations, expiry and safety status. Apply stricter limits immediately and require fresh approval for any relaxation. If a control request times out, keep the limits in force and enter `SAFE_HOLD` locally.

`releaseLease` must match `resource_id`, `holder_run_id` and `resource_generation`. Keep the row and set `expires_at_ms=0` and `control_enabled=0` together. A late request for an older generation returns `released=false` and leaves the newer lease untouched.

Emergency stop first revokes control and ends the run in one transaction. Then the host calls `emergencyStop` directly. Until the driver returns `stop_confirmed === true`, keep control locked and report `504 STOP_UNCONFIRMED`.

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

### 2.9 ToolService, ToolRunner and core decisions

`contracts/src/tools.ts` defines `ToolService`. The daemon passes the same `ToolRunner` implementation from `builtins/src/tool-runner.ts` to local and cloud drivers. Finding a tool with `searchTools` gives the caller its description, without permission to run it.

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

Every `oh tool call` and every `oh.call(tool_id, args)` inside `run_script` goes through `callTool`. For each request, `ToolRunner` follows the same sequence.

1. Run `pre_tool_use` to check paths and arguments. A refusal, exception or parse failure stops the call with exit code 2. External coding tools attach the same hook to their built-in file and terminal commands.
2. Check `ToolAccess`, `TaskPolicy`, the current `run_generation` and the latest object versions. Reserve the budget before execution and enforce the script limits in section 4.1.
3. Execute only approved calls. Record successful and denied calls in `events` with `parent_call_id`. Return the original error code on denial.
4. Run `post_tool_use` to redact secrets and save oversized output. Return a `ToolResult` within the byte limit in section 2.1.

Direct requests allow `DIRECT_ONLY`, `BOTH` and `COMMAND_ONLY`. Scripts allow only `BOTH` and `SCRIPT_ONLY`. Deny a prohibited script call with `403 TOOL_NOT_ALLOWED_IN_SCRIPT` and a request outside the task scope with `403 SCOPE_DENIED`.

Read `pendingState` before `state_versions` so the next call sees changes from the same step. A write needs the latest `CURRENT` version or it fails with `409 STALE_STATE` and `stale_ids`. After submission, `ReviewPort` runs the build, tests and required independent review separately from these hooks.

The core exposes two pure functions. Only the Lead or a person with a verified action may switch modes (`403 ROLE_DENIED`), and the target must be in `allowed_modes` (`403 MODE_NOT_ALLOWED`). For a rewind, the host supplies the locked actions, verified signature and current time.

`planRewind` evaluates all actions after the target step. Section 4.3 describes how the host applies the plan.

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

### 2.10 SidecarService streams

The Go process `oh-sidecar` exposes six remote calls over mutually authenticated TLS (mTLS). If the controller restarts, it can resume terminal output at `last_offset` in the ring buffer.

```text
ExecStream(ExecRequest) -> stream ExecChunk
RunScript(stream ScriptControl) -> stream ScriptEvent
StopScriptProcesses(StopProcessesRequest) -> StopProcessesAck
PackCheckpoint(PackRequest) -> PackResult
LoadCheckpoint(LoadRequest) -> LoadAck
SignalProcessGroup(SignalRequest) -> SignalAck
```

The controller opens a two-way stream with `ScriptStart(batch_id)`. Each `oh.call(tool_id, args)` waits on the local `script.Channel`, which prefixes each message with its length as a four-byte big-endian integer.

The sidecar sends `ToolCall(batch_id, subcall_id, parent_call_id, tool_id, args_json)`. The controller returns `ToolResult(batch_id, subcall_id, tool_result_json)` on the same stream. The script waits for both IDs to match before continuing.

The reply carries the serialized tool result or its original refusal code. Close the stream if a frame exceeds `maxMessageBytes`.

Pack file changes against the read-only Git mirror with `git pack-objects --thin --revs`. Upload the pack with a signed `PUT` valid for 60 seconds. After downloading, restore it with `git index-pack` and `git read-tree -u --reset`.

Send `SIGKILL` to the old worker group before handoff. Call `StopScriptProcesses` on policy changes, mode switches and emergency stops. Wait for all old process groups to exit before accepting new work.

### 2.11 Plugin manifest and lock file

Each `oh-plugin-*` package supplies a `plugin.json` with `id`, `version`, `oh_core_range`, `permissions` and `entrypoints`. Entry points include `skills`, `roles`, `hooks` and `checks`. The loader also recognizes `gates` in existing manifests.

Stateful plugins may declare `state_domains` and forward-only `migrations`. Plugins cannot disable built-in checks. `PluginHost` verifies the pinned commit and manifest digest before mounting a plugin read-only.

Bind `schema_migrations.plugin_lock_sha256` to the digest of `oh-plugins.lock`. If a plugin migration fails, mark that plugin `DISABLED_BY_MIGRATION_FAILURE` and unload only its hooks and tools. This lock file example uses placeholders for the repository and digests.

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

## 3. Running and checking a task

### 3.1 Starting a run and choosing where it runs

`ChannelPort.parseRequest` removes channel-specific fields and passes a `ChannelRequest` to the host. The host uses one compare-and-swap (CAS) transaction to save the immutable `TaskPolicy`, hold the initial budget, append the first event and queue external actions.

The policy sets the risk level, allowed paths, tools, models, team modes, worker limit, spending cap and turn limit. The host also enforces the project, issuer, expiration, branch restrictions, excluded paths and allowed kinds of external action.

The host prepares the model input and creates a workspace at `base_sha`. A short-lived `OH_RUN_LEASE` signed with Ed25519 ties the policy, task, run and workspace to the current `run_generation`. It lists allowed models, hosts and Git refs, the remaining budget, expiry and a unique `jti`.

The lease carries no provider credentials. Reject an invalid signature or expired lease with `401 LEASE_INVALID`.

| `OH_PROFILE` | Execution and storage | Recovery |
|---|---|---|
| `local` | One `oh daemon` runs on macOS or Linux. Each command-line session gets its own Git worktree. SQLite uses write-ahead logging (WAL) at `~/.oh/state/ledger.db`. | Kill the old process group before reusing the worktree. Increase the run generation, issue a new lease and restore the checkpoint. |
| `hybrid` | `oh device pair` opens an authenticated outbound WebSocket to `DeviceServer`. PostgreSQL 16 stores run records in the cloud. The paired computer keeps the CLI login, files, devices and isolated V1–V3 checks local. | With `local_only=1`, wait for that computer. Check cancellation and local policy before resuming from `last_offset`. Kill revoked processes locally and never move the work to the cloud. |
| `cloud` | Stateless controllers use PostgreSQL 16 and object storage. Each disposable sandbox runs `oh-sidecar` with its own writable OverlayFS layer over a read-only Git mirror. | While the controller restarts, the sidecar keeps the terminal open, buffers output and reports status over mutually authenticated TLS (mTLS). After a pause for approval, restore in a fresh sandbox with a new generation and lease. |

The local service listens on port `18780`. The Unix socket `~/.oh/run/oh.sock` has mode `0600`.

**On a paired computer**, bind the Ed25519 public key to `owner_principal` and choose `private` or `team_shared` visibility. The controller sends only typed `DeviceTask` messages to `runs.device_id`. It cannot send arbitrary shell commands or edit `~/.oh/node-policy.yaml` (`0600`).

The computer resolves `allowed_workspace_roots` with `realpath` and excludes private paths such as `~/.ssh`, `~/.claude` and `~/.gemini`. It verifies sensitive actions again, checks memory sources and builds the model input locally.

The controller receives conversation events, results, review comments, stale IDs, `prefix_hash` and `edge://` links with SHA-256 digests. Source code, private CLI history, Git packs and raw logs stay on the computer. Authorized log excerpts pass through memory only.

After approval, the computer creates a local branch or pushes directly to the approved remote. It reports the branch name or review link.

**In the cloud**, GitOps manages `oh-system`. Set `Prune=false` for dynamic workloads in `oh-sandboxes`. Block direct access to the Internet, cloud metadata and databases.

Allow only controller mTLS, short-lived access to individual objects and `oh-egress-proxy:8443`. Only the proxy can add model credentials or scoped Git tokens to a request, in memory.

**Before each model stream or tool call**, the responsible runner or proxy checks `runs.run_generation` synchronously through `StoragePort` and calls `reserveBudget` atomically. A paired computer uses the same checks over its outbound connection. Never authorize a new request from cached data.

- Reject an old generation with `409 STALE_LEASE`.
- If the store cannot confirm the lease, return `503 LEASE_CHECK_UNAVAILABLE`.
- If the balance cannot cover the request, return `402 BUDGET_EXHAUSTED`.

Settle actual usage when the stream ends. On an upstream `429` or a lost worker, put the account on cooldown and resume from the last saved checkpoint with a replacement. Before a local handoff, kill the previous worker and script process groups with `SIGKILL`, then advance the generation.

### 3.2 Run states

Only `VERIFYING → SUCCEEDED` completes a run successfully. Approval lets work resume.

| From | To | What happens |
|---|---|---|
| `CREATED` | `LEASE_GRANTED` | Check the policy, hold the budget and issue a lease. |
| `LEASE_GRANTED` | `RUNNING` | Authenticate the workspace’s ready signal and start the session. |
| `CREATED` or `RUNNING` | `WAITING_FOR_DEVICE` | Wait for the assigned computer to reconnect. Check for cancellation before returning to the previous state. |
| `RUNNING` | `WAITING_FOR_MENTION` | A team member spends no tokens while waiting. A direct mention resumes work. After 180 seconds without progress, a clock event prompts the person responsible. |
| `RUNNING` | `SWITCHING_MODE` → `RUNNING` | Change team mode at the end of a step under §3.3. |
| `RUNNING` | `AWAITING_APPROVAL` | Save the checkpoint and object versions in order. Release the workspace and update the same card. Waiting uses no worker pods or model tokens. |
| `AWAITING_APPROVAL` | `RUNNING` | Verify the one-time approval and restore the approved snapshot. |
| `AWAITING_APPROVAL` | `CANCELLED` | On rejection or expiry, revoke access and refund the hold without restarting the workspace. |
| `RUNNING` | `VERIFYING` | Save the complete handoff and start independent checks. |
| `VERIFYING` | `RUNNING` | Return the evidence for rework if a required check fails or a P0 issue remains open. |
| `VERIFYING` | `SUCCEEDED` | All required checks passed and no P0 issue remains open. Preserve the evidence and release the hold. |
| Any nonterminal state | `REWINDING` | Apply the plan in §4.3 under lock. A rejected request leaves the original state intact. |
| Any active run | `ABORTED_BY_EMERGENCY_STOP` | End the run as soon as step 1 of §4.4 commits. Driver confirmation is separate. |
| Any active run | `CANCELLED` | Cancel the run, revoke its lease and refund the hold. |
| Any active run | `BUDGET_EXHAUSTED` | Stop spending when the budget or turn limit runs out. |

### 3.3 Changing how the team works

The host picks a team mode based on the number of subtasks, overlapping paths and risk. Use `queue` for independent work, `lead` when a lead assigns changes and `team` for time-limited, read-only discussion.

`TaskPolicy` fixes `initial_mode`, `allowed_modes` and `max_workers`. Each run tracks its current `team_mode` and a `mode_version` starting at 1.

1. Only a `Lead` or a person with a verified signature can request a change. `switchMode` rejects other roles with `403 ROLE_DENIED` and unlisted modes with `403 MODE_NOT_ALLOWED`. On a path conflict or two consecutive failed reviews, the `Queue Scheduler` can only suggest a change via `ModeChangeSuggested`.
2. Use CAS to enter `SWITCHING_MODE` and stop accepting new steps. Finish the current step and save its checkpoint. If the step times out, kill the worker or destroy the sandbox.

   In all cases, stop the old script groups under §4.1 before switching.
3. Add a `ModeChange` to `current_input`. Record the old and new modes, reason, handoff summary, tree, artifact links, departing members and next policy. Omit the full discussion.
4. Update `team_mode` and increase `mode_version` and `run_generation` together. Revoke old leases, replace the tool policy and update the same card before resuming. In `lead` mode, only assigned workers can edit files within their scope.

### 3.4 Preparing model input and checking memory

`ContextCompiler` builds a `ContextPack` in this order.

| Section | Contents |
|---|---|
| `rules` | Rules, roles and short declarations for at most six basic tools. Load skill details on demand. Omit timestamps, random IDs and full tool definitions. |
| `sources` | Repository facts and verified memory. At startup, call `checkSources` against `base_sha` before freezing the list. Only this section sorts by `memory_id`. |
| `history` | Conversation summaries, excerpts and script results. Use repeatable rules to shorten long, older output and keep links to the originals. |
| `current_input` | This turn’s instructions, mentions, stale notices, handoffs, recovery updates, image previews and measurements grouped into ranges. |

Keep `rules` and `sources` byte-for-byte identical across turns in one run. Check their combined SHA-256 digest, `prefix_hash`.

Keep session notes, task drafts, verified facts and automated checks separate. `addCandidate` records a `CANDIDATE`. To include a fact in `sources` by default, require `VERIFIED` status, V1–V3 evidence and a `MemorySource`.

The `MemorySource` lists the commit, file, line range, syntax tree digest and quotation. After a merge, use `git diff` and `markStaleByDiff` to check affected sources. Mark mismatches `STALE`, omit them from future snapshots and warn active runs in `current_input`.

After the same rework occurs at least twice, turn the note into a reusable skill and use `proposeCheck` to suggest a repeatable test. For `runFixedEval`, a trusted host or isolated pod mounts `oh-evals` read-only and verifies the controller’s pinned `frozen_manifest.sha256`. It runs `python3 -I oh-evals/graders/scorer.py` with the script set to `0444`.

Reject a changed digest or a lower score. Adopt the check only after the score improves and a person approves it.

### 3.5 When hooks run and who verifies the result

`HookBridge` translates events between `DriverPort` and `PluginHost`. Run mandatory built-in hooks first, then subscribers from the verified `hooks/hooks.json`. A command-line client can pass JSON to `oh hook run <event>` on standard input.

If a client lacks start, exit or handoff callbacks, its wrapper supplies them. For read-only roles without a native pre-call hook, mount files read-only or revoke write access. `ApiRunner` calls the same functions synchronously.

| Event | Action | On failure |
|---|---|---|
| `session_start` | At startup or resume, check sources and load the role, policy and `sources`. | Block startup. |
| `turn_start` | Add `current_input` after the host checks the lease and reserves funds. | Continue only if adding the prompt failed. |
| `pre_tool_use` | Check the proposed tool, arguments and paths before every call. | Deny with exit code 2, including parse errors and exceptions. |
| `post_tool_use` | Redact sensitive values, save long output and keep excerpts. | Warn and keep the original summary. |
| `pre_compact` | Save key conclusions and error lines before shortening history. | Warn and continue. |
| `subagent_stop` | Check and save all six `Handoff` fields. | Require missing fields before accepting the handoff. |
| `stop` | Check unfinished acceptance items and background jobs. | Block normal exit. |
| `session_end` | On exit, reassignment or a pause for approval, check the final checkpoint, object versions and transcript. Save a summary and release quota locks. | Before pausing, keep the workspace until the snapshot is safely stored. |

A handoff records the conclusion, file snapshot, artifacts, verification results, risks and scope. Dependency violations fail continuous integration with exit code 1.

**Before a call**, `pre-tool-use.mjs` checks the role, mode, allowed and excluded paths, tool name and arguments. It blocks writes by the lead or read-only participants, edits outside scope, changes to `oh-evals/` or trusted lock data, and attempts to skip tests. Exit code 0 lets the host continue its checks, while exit code 2 sends a reason to standard error.

**After submission**, the host checks the saved tree in an independent read-only worktree or offline pod. A `low` risk edit needs V1, `standard` work needs V1 and V3, and `high` risk changes to core contracts, security or state machines need all three. The full process is estimated to cost 1.3–1.5 times as many model tokens.

1. **V1 Checks** compare `base_sha..tree_sha` against allowed paths and protected files, then scan changed lines for secrets. Remove `--dry-run`, `--skip-tests` and `--no-verify` before running the native build, full test suite and pinned plugin checks. Record a `CheckResult` and evidence without calling a model, and stop on failure.
2. **V2 Test Author** writes tests using only the requirements and public contracts. Access to the patch, private logs, private attachments, private object versions or `team_messages` returns `403 ACCESS_DENIED`. A separate process runs the tests against the candidate.
3. **V3 Reviewer** uses a different model family from the author. Within the assigned scope, the reviewer checks the patch and available evidence, then records each issue’s location, evidence and severity in a `ReviewComment`. Issue a passing `ReviewResult` only when all required checks pass and no P0 issue remains open.

<a id="section-4"></a>

## 4. Tool calls and external actions

### 4.1 Calling tools directly or from a script

`ToolService` defines two methods. `searchTools` lists the tools a caller can discover, and `callTool` checks and executes one `ToolInvocation`. Finding a tool grants no permission to run it.

| Source | Entry points | Allowed `ToolAccess` |
|---|---|---|
| `direct` | `oh tool search <query>` and `oh tool call <tool_id> --json <args>` | `DIRECT_ONLY`, `BOTH`, `COMMAND_ONLY` |
| `script` | A headless model gets `find_tools` and `run_script` alongside four basic tools. Scripts can call host tools only via `oh.call(tool_id, args)`. | `BOTH`, `SCRIPT_ONLY` |

The daemon supplies the same `ToolRunner` implementation to both drivers. Every direct call and every `oh.call` follows these steps.

1. Run `pre_tool_use` to check arguments and paths. External coding clients attach the same hook to their built-in file and terminal tools.
2. Check `ToolAccess` and `TaskPolicy`. Verify the run generation and object versions, reserve the budget under §3.1 and enforce the script limits below.
3. Execute the tool only if every check passes. Record both approvals and denials in `events` and link nested calls to their parent with `parent_call_id`.
4. Run `post_tool_use` to redact and save long output. Return a `ToolResult` within the byte limit in §4.2, preserving the original error code on failure.

A script requesting `DIRECT_ONLY` or `COMMAND_ONLY` gets `403 TOOL_NOT_ALLOWED_IN_SCRIPT`. Requests outside the task’s scope get `403 SCOPE_DENIED`. Reaching any limit below ends the script batch with `429 SCRIPT_LIMIT_REACHED`.

| Limit per batch | What counts |
|---|---|
| `max_subcalls=40` | Total tool calls |
| `max_same_call_fails=4` | Failures of the same call |
| `max_consecutive_errors=8` | Errors in a row |

**Local scripts**

Use `monty` for pure computation without host system calls. On local and paired computers, run `clean_proc` in a separate process group. Remove environment variables whose names match `KEY/TOKEN/SECRET/PASSWORD/AUTH/CREDENTIAL/COOKIE`.

Isolate files and network access with `sandbox-exec` on macOS or `bwrap` plus Landlock on Linux. Allow only the current worktree and explicitly approved paths. Block `~/.oh/state`, `~/.oh/artifacts`, `~/.oh/run/oh.sock`, `~/.oh/node-policy.yaml` and private directories such as `~/.ssh`, `~/.claude` and `~/.gemini`.

If isolation is unavailable or fails its self-test, disable `clean_proc` and return `403 SANDBOX_UNAVAILABLE`. Keep `monty` and the two direct tool commands available.

**Cloud scripts**

`oh-sidecar` runs the script. Local `script.Channel` frames start with a 4-byte big-endian length. The bidirectional `RunScript` stream uses mTLS and pairs requests with replies by `batch_id` and `subcall_id`.

The script waits for each result or denial code before computing its next call. Call `stopScriptProcesses` before changing the execution environment, `team_mode` or `run_generation`, except during immediate revocation under §4.4. Send `killpg(SIGKILL)` and wait for every old process group to exit before accepting new work.

### 4.2 Returning results, saving state and showing attachments

**`ToolResult`** has a default limit of 4096 bytes for the entire model-facing response, including links. Save output over 4 KB as an artifact. Select the first and last ten lines and nearby errors as space permits.

Keep elapsed time `wall_s` in the audit log `host_trace` only. Remove noise using fixed rules, then shorten `excerpt`, remove auxiliary data and trim `hints` in that order. Always preserve `output_uri` when the full result is stored separately.

**`StateRef`** identifies a version of an object in one run and step, including its source and visibility. Store large values as immutable artifacts. Read `pendingState` before `state_versions` so the next call in the same step sees the newest value.

Only the latest version with `status=CURRENT` permits a write. Reject older versions and `STALE`, `UNVERIFIED` or `REVOKED` entries with `409 STALE_STATE`. Include the affected object IDs in `stale_ids`.

At step end, verify the immutable objects. In one `saveCheckpoint` transaction, write `checkpoints(run_id, step)` before inserting staged versions and invalidating old ones. The checkpoint pairs `tree_sha` with `transcript_ref` and `transcript_line` for recovery after a restart or pause.

**`Attachment`** stores a file by its SHA-256 digest with `artifacts.kind='attachment'`. Check the declared MIME type against the file signature and reject mismatches. Keep both raw bytes and Base64 out of `events` and JSONL transcripts.

Use `requestImageVariantId` to cache reproducible previews for each model. Include at most four images per turn in `current_input`. After use or eviction, keep only the URI and `description`.

Previews and `oh media crop` inherit the original access rules. Group continuous measurements into ranges and send them only in `current_input`.

### 4.3 Rewinding while another process sends actions

For `oh rewind <run_id> --to <step> [--fork] [--replan]`, let `k` be the target step. Inspect **every** action in the same run with `step > k`. The action’s `undo_policy` describes what to do if it has already taken effect.

| Policy | Requirement |
|---|---|
| `RESTORE_SNAPSHOT` | Show that restoring files and state fully reverses the change. |
| `COMPENSATE` | Register an inverse operation in `compensation_json`. Repeating it must have no further effect. |
| `IRREVERSIBLE` | Use this default if no policy is supplied. A pending action can still be cancelled. |

**Lock the rows first**

`StoragePort.commitRewind` uses one write transaction from the first read to commit or rollback. PostgreSQL 16 locks the rows with the query below. Concurrent `claimExternalActions` calls use `FOR UPDATE SKIP LOCKED` to skip those rows.

`SELECT * FROM external_actions WHERE run_id=$1 AND step>$2 FOR UPDATE`

SQLite in WAL mode takes the write lock with `BEGIN IMMEDIATE` before reading. An action cannot move from `PENDING` to `SENDING` while the same row is being cancelled.

**Choose one plan for the whole set**

Pass the locked rows, run state, target step, fork preference, verified action and current time to `planRewind`. This pure function never reads the database. Apply the first matching row below.

| Priority | Condition | Result |
|---|---|---|
| 1 | Any `SENDING` action | Reject all rewind and fork requests, even a signed replan. |
| 2 | Any `UNKNOWN_OUTCOME` or any `SENT` action with `IRREVERSIBLE` | Reject ordinary rewind. Only a separately approved `forkAndReplan` may proceed, without compensation. |
| 3 | At least one `SENT` action with `COMPENSATE` | Use `forkAndCompensate`. Queue idempotent compensation only for those confirmed actions, in reverse order. Report progress in `current_input` and mark `COMPENSATED` only after completion. |
| 4 | All other cases, including no actions, only `PENDING` actions or `SENT` actions with `RESTORE_SNAPSHOT` | Use `restoreCheckpoint` to restore or fork the checkpoint without compensation. |

**When blocked**, immediately `ROLLBACK`, release the locks and leave the database and `nonce` untouched. Return `409 REWIND_BLOCKED` with the blocking actions and their `action_digest`.

`--replan` requests a new plan. It requires a separate `confirm_forward_replan` signature covering `approver_principal_id`, `policy_id`, `tree_sha`, `action_kind`, the current `action_digest`, `card_rev`, a fresh `nonce` and `exp`. A `rewind` signature cannot authorize it.

On resubmission, start a new write transaction, lock and reread the rows and verify the signature against the current facts. If any action is still `SENDING`, roll back and return `409 REWIND_BLOCKED`. An approved child run must keep a permanent notice in `current_input` of what already happened or remains uncertain.

**Commit every allowed plan the same way**

Each plan carries `expectedPendingIds`, the complete set of `PENDING` action IDs in the locked snapshot. Even if one irreversible message was already sent, a signed replan must still cancel every other message waiting to go out after step `k`.

1. Cancel pending actions in the same transaction and collect their IDs.

   ```text
   UPDATE external_actions
   SET state='CANCELLED_BY_REWIND'
   WHERE run_id=$1 AND step>$2 AND state='PENDING'
   RETURNING action_id
   ```

2. Compare both the returned ID set and the row count with `expectedPendingIds`, even if empty. On any difference, roll back the entire transaction without consuming the nonce, creating a child or queuing compensation. Lock and read again, then replan because another process may have started sending an action.
3. Only after an exact match, consume the nonce, restore or create the run and save its checkpoint at `k` first. Copy the effective object versions through `step <= k` to the destination under valid checkpoint foreign keys, leaving later versions on the parent. Queue compensation only for `forkAndCompensate` and commit all changes together.
4. Stop the previous worker before restoring files. Restore `tree_sha` and use `rewindSession` to cut a copy of the transcript at the matching line. If the engine lacks line-level recovery, restart with that tree and an event summary, preserving the full append-only history.

### 4.4 Exclusive resource access and emergency stops

Register each operation as either `READ` or `CONTROL`. Any operation that changes external state belongs to `CONTROL`. Control starts disabled (`control_enabled=0`), and a `PASSED` check alone grants no permission.

Reject control calls and new execution leases with `423 RESOURCE_LOCKED` when control is disabled, `check_status` is `UNCHECKED` or `FAILED`, or `safety_status` is `STOP_PENDING` or `STOP_CONFIRMED`.

`acquireLease` increases and returns `resourceGeneration`. For each control request, check `(resourceId, runId, resourceGeneration, runGeneration)`, the expiry and the current safety state. Return `409 STALE_LEASE` for an old generation or expired lease.

Apply tighter `ResourceLimits` immediately. Looser limits require fresh authorization. On a control timeout the local driver enters `SAFE_HOLD` with safety limits still active, without claiming the resource has stopped.

`releaseLease` updates the row only when `WHERE resource_id=? AND holder_run_id=? AND resource_generation=?` matches. Set `expires_at_ms=0` and `control_enabled=0` together and **keep the row**. If the same run already acquired a newer lease, return `released=false` and leave it intact.

**Emergency stop** requests come from `oh emergency-stop <target> --reason <text>` or `POST /v1/channels/resources/{resource_id}/emergency-stop`. They bypass the model, model runner and plugins, without waiting for an ordinary lease.

1. **Revoke access and end the run.** In one transaction, set `STOP_PENDING`, increase `resource_leases.resource_generation` and `runs.run_generation`, zero the lease expiry and control flag, and set `runs.state='ABORTED_BY_EMERGENCY_STOP'`. After commit, the proxy and device reject old requests and the host kills local and sidecar process groups without waiting for the driver.
2. **Ask the driver to confirm the stop.** Call the driver’s retryable `emergencyStop(resourceId, reason)` directly and append every result, elapsed time and available driver error to `stop_attempts_json`. Set `STOP_CONFIRMED` and return `200` only when `EmergencyStopResult` reports `stop_confirmed === true`.

On timeout, error or any other reply, keep `STOP_PENDING` and return `504 STOP_UNCONFIRMED`. Keep the card alert visible and let the operator retry the stop.

Even after confirmation, the run remains terminal and control stays locked. Never reset automatically or replay an interrupted physical operation or preview during recovery.

<a id="section-5"></a>

## 5. Storage, retention and migrations

### 5.1 Storing checkpoints and artifacts

**Local snapshots**

In `~/.oh/shadow/<repo-hash>/`, use `objects/info/alternates` to read existing Git objects without changing them. Give each run its own `GIT_INDEX_FILE`, set `gc.auto=0` and run `git write-tree`. Pin the tree at `refs/oh-shadow/<task>/<run>/step-<n>`.

Restore with `git read-tree -u --reset <tree_sha>` inside the isolated worktree. Leave the developer’s index and branches untouched.

**Cloud snapshots**

The sidecar runs `git pack-objects --thin --revs` against the read-only mirror and uploads the result to `staging/trees/<task>/<run>/<tree_sha>.pack`. The destination restores the pack with `git index-pack` and `git read-tree`. Restore times below 20 ms locally and 300 ms across machines are design targets awaiting measurement.

**Artifact links** use `artifact://<run>/<kind>/<name>?sha256=<digest>`. The allowed kinds are `log`, `diff`, `report`, `attachment` and `state`. Tool output, transcripts and test logs can use `log`.

- Locally, rename each file atomically under `~/.oh/artifacts/<task>/<run>/<kind>/` and set mode `0440`.
- In the cloud, store objects under `staging/artifacts/<task>/<run>/<kind>/`. Sign `PUT` or `GET` requests for one object at a time, valid for 60 seconds. Never share writable filesystems or transfer files directly between sandboxes.

Verify each immutable object’s SHA-256 and byte count before committing metadata or checkpoints with CAS. Issue the URI only after recording the metadata.

On each read, check the caller’s role and `visibility_scope` against §8. The four scopes are `public_spec`, `private_changes`, `review_result` and `admin_audit`. Return `403 ACCESS_DENIED` for unauthorized private reads.

Return the approved excerpt and digest without exposing another sandbox’s paths or credentials.

```text
oh artifact read <uri> [--lines L1..L2 | --tail N | --grep <pattern>]
oh media crop <uri> --bbox x,y,w,h
```

### 5.2 How long to keep files

| `retention_tier` | Lifetime | Handling |
|---|---|---|
| `ephemeral` | Temporary files while work is active | Clean up temporary copies only when no checkpoint or saved result needs them. |
| `run_scoped` | Throughout the run, then 7 days locally or 14 days in the cloud | Keep the trees and artifacts while waiting, switching modes and checking work. At expiry, drop snapshot refs and clean local objects and files or expire cloud objects. Retain the digest and byte count. |
| `durable` | Permanent after explicit promotion | Use `oh artifact promote` for review results, issue evidence, accepted reports, verified quotes or checks. Move them to long-term storage and clear the expiry. |

Keep all saved trees and artifacts available for rewind and resume while the task is active. If a crash leaves uploads without a committed reference, clean them up after 24 hours. Never remove objects with valid references during that cleanup.

### 5.3 Applying migrations without rewriting history

`schema_migrations` uses `(scope, version)` as its primary key. Use increasing positive `INT` versions within each scope. Keep `YYYYMMDDHHMMSS` timestamps in migration names because 14 digits exceed the PostgreSQL `INT` range.

The runner supports `auto` and `manual` execution. Check the scope with this case-sensitive expression.

`scope = 'core' OR (substr(scope, 1, 7) = 'plugin:' AND length(scope) > 7)`

For `core`, leave `plugin_lock_sha256` null. For each plugin, supply the digest of `oh-plugins.lock`.

**SQLite WAL**

Reject symbolic links for the database and lock file with `lstat`. Take an exclusive `flock` on `~/.oh/state/.ledger.migrate.lock` before `BEGIN IMMEDIATE`. Hold the file lock until validation and commit or rollback finish.

**PostgreSQL 16**

Use a dedicated migration pool. Keep the same connection from lock acquisition through the scan, commit or rollback and explicit unlock. Release the advisory lock before returning the connection.

Set `lock_timeout = '30s'`. On timeout, stop startup and let Kubernetes retry. The controller’s idempotent initialization container runs only `--core`.

```text
SELECT pg_advisory_lock(hashtext('oh_migrate:' || scope))
SELECT pg_advisory_unlock(hashtext('oh_migrate:' || scope))
```

**Startup order and failure handling**

1. Lock `core` first. For each locked scope, `MigrationRunner` recomputes `checksum_sha256` for **every** `APPLIED` version on startup. A mismatch produces an audit event and `500 MIGRATION_CHECKSUM_MISMATCH`.
2. Leave the mismatched `APPLIED` row intact. Never overwrite it, reinsert it or mark it `FAILED`. Restarting must reveal the same mismatch until the original file is restored.
3. If history matches, run only pending versions. Commit each version’s changes and `APPLIED` entry together. On error, roll back that version before recording the failure.
4. Only a never-applied version can be inserted or updated as `FAILED`. A successful retry can change it to `APPLIED`. Release the lock and block startup with `/readyz=503` on core failure.
5. After core success, verify each plugin’s pinned commit and `manifest_sha256`. Lock its `plugin:<id>` scope, then repeat the checksum and migration steps. Release the lock on success or failure.
6. On a mismatch or execution failure, mark only that plugin `DISABLED_BY_MIGRATION_FAILURE` in memory. Unload its hooks and tools. The core, built-in hooks and healthy plugins remain available with `/readyz=200`.

Plugins access cross-task settings and rebuildable caches only through `PluginStatePort`. `plugin_records` separates them by `plugin_id`, `namespace` and `record_key`. Plugins cannot obtain raw connections or change the core schema.

Store per-step state in `state_versions`. Route shared external writes through `external_actions`.

During rolling upgrades, add nullable columns or provide defaults so versions N−1 and N can coexist. Remove old columns only in a later major release once no references remain. Never run a destructive downgrade automatically.

```text
oh migrate status [--core | --plugin <id>] [--json]
oh migrate run [--core | --plugin <id>] [--version <V>] [--dry-run]
```

<a id="section-6"></a>

## 6. Database schema

SQLite in write-ahead logging (WAL) mode and PostgreSQL 16 use the same 16 tables. Enable `PRAGMA foreign_keys = ON` for every SQLite connection. Integer flags use `0` and `1` on both systems.

Insert the checkpoint before its state versions in the same transaction. Their foreign key is `(run_id, step)`. A migration belongs to `core` or to `plugin:` followed by a nonempty ID, with the exact case shown.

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

## 7. Commands and network protocols

### 7.1 OH Channel API v1

Web / ChatOps / TUI clients render the same `ApprovalRequest`. Keep layouts and buttons in `oh-ui-web`, `oh-ui-chat` and `oh-ui-tui`. The controller checks permissions on every request.

| Method | Path | Scope | Action |
| --- | --- | --- | --- |
| `POST` | `/v1/channels/tasks` | `channels:operate` | Create a task, set the initial and allowed modes in `TaskPolicy` and reserve budget. |
| `GET` | `/v1/channels/runs/{run_id}/events?since_seq=N` | `channels:read` | Stream events after `N` in ascending order over server-sent events or WebSocket. Resume from the last received sequence number. |
| `POST` | `/v1/channels/cards/{card_id}/actions` | `channels:operate` | Verify an action on the current card. This includes enabling resource control or approving a new plan. |
| `POST` | `/v1/channels/runs/{run_id}/rewind` | `channels:operate` | Lock the actions after step `k`. Match every pending ID before restoring or forking as described in §4.3. |
| `POST` | `/v1/channels/runs/{run_id}/mode` | `channels:operate` | Enter `SWITCHING_MODE` for an authorized change. End old scripts before increasing `mode_version` and `run_generation`. |
| `POST` | `/v1/channels/runs/{run_id}/cancel` | `channels:operate` | Invalidate the current generation and stop proxy traffic. Cancellation cannot confirm a physical stop. |
| `POST` | `/v1/channels/resources/{resource_id}/emergency-stop` | `channels:operate` | Revoke access and abort the run before calling the driver directly. Return `200` only for `stop_confirmed === true`, otherwise `504`. |

### 7.2 Signed decisions

Update one task card in place per channel. `ChannelPort.verifyActionSignature` checks the signer, the current request and the expiry time against these signed fields.

```text
approver_principal_id + policy_id + tree_sha + action_kind + action_digest? + card_rev + nonce + exp
```

1. Match the approver, policy, file snapshot, action and card revision. Reject an expired signature. Return `409 ACTION_ALREADY_USED` for a spent `nonce`.
2. A `rewind` signature cannot approve a new plan. Return `409 REWIND_BLOCKED` with the blocking actions and their digest. Signing `confirm_forward_replan` requires that `action_digest` and a fresh `nonce`.
3. If any action is still `SENDING`, even a signed request must wait. Consume the `nonce` only when the requested change commits. Verification, refusal and rollback leave it unused.

### 7.3 Command line

The proposed `oh` commands use the same permissions as the clients. Angle brackets mark values you supply.

| Command | What happens |
| --- | --- |
| `oh run "<goal>" [--paths ...] [--budget ...]` | Create and immediately start a task. |
| `oh task create` / `oh task list` / `oh task status` / `oh task pause` / `oh task cancel` | Create a task with its scope, mode and budget, list tasks, inspect progress, pause or cancel. Creation alone does not start work. |
| `oh tool search <query>` / `oh tool call <tool_id> --json <args>` | Find tools or call one through ToolRunner. Scripts use oh.call(tool_id, args) with the same checks. |
| `oh mode switch --to <queue\|lead\|team> --reason <text>` | Only the Lead or an authorized operator can request a change at a step boundary. |
| `oh team tasks` / `oh team post` / `oh team wait --since <seq>` | Inspect assignments, post a message or wait for a mention without spending tokens. |
| `oh artifact read <uri> [--lines L1..L2\|--tail N\|--grep <pat>]` / `oh artifact promote` / `oh artifact cleanup` | Read selected lines over mTLS, keep evidence or remove expired files. Check visibility first. |
| `oh media crop <uri> --bbox x,y,w,h` | Read a permitted region over mTLS. Leave the original unchanged. |
| `oh rewind <run_id> --to <step> [--fork] [--replan]` | Restore a step or start another run. A new plan requires separate approval. |
| `oh emergency-stop <target> --reason <text>` | Reach emergency-stop.ts directly via oh.sock for a resource or run. |
| `oh device pair <wss_url> --pair-code <code>` / `oh device status` / `oh device clear-pairing` | The owner pairs a computer, inspects it or removes the pairing. |
| `oh memory search` / `oh memory add` / `oh memory recheck` | Find verified entries, add a candidate or recheck stale sources. |
| `oh review run` / `oh review comment` / `oh review approve` | Run checks, file a finding with location, severity and evidence, or submit an approval. |
| `oh plugin add` / `oh plugin lock` / `oh plugin validate` | Install, pin or validate a plugin. |
| `oh migrate status [--core\|--plugin <id>] [--json]` / `oh migrate run [--core\|--plugin <id>] [--version <V>] [--dry-run]` | An administrator can inspect, preview or apply upgrades in one scope. |
| `oh quota status` / `oh quota cooldown` / `oh quota rotate` | Check the balance, pause an account or choose another one. |
| `oh hook run <event>` | Run the hook for an event such as pre_tool_use. |

### 7.4 Pair a computer for hybrid execution

1. The computer connects outward to `DeviceServer` over secure WebSocket and authenticates with Ed25519. Bind the public key and `owner_principal` in `devices`. Apply the device’s `private` or `team_shared` access policy.
2. The controller records conversation events and sets `runs.device_id` when a phone or browser submits a task. Route follow-ups to that same computer.
3. Check ownership and enforce `local_only=1`. A prolonged disconnect moves work to `WAITING_FOR_DEVICE` without moving code to the cloud. On reconnect, use `SIGKILL` to terminate stale process groups for cancelled runs.
4. Send a typed `DeviceTask` with source metadata. Reject raw shell commands. Only the computer can edit `~/.oh/node-policy.yaml` (`0600`).
5. Resolve paths before checking `allowed_workspace_roots`. Exclude `~/.ssh`, `~/.claude` and `~/.gemini`. Recheck signatures for high-risk actions locally.
6. Verify `ast_sha256` at the local `base_sha`, prepare model input and run the CLI and required checks locally. Before every turn and tool call, check `run_generation` and call `reserveBudget` against cloud storage. Return `503` before execution if unavailable.
7. Stream messages, results, `ReviewComment` records, `prefix_hash` and stale IDs. After a brief disconnect, resume from `last_offset` in the local buffer. Use `edge://<device_id>/...` links with SHA-256.
8. Keep source, credentials, private transcripts and raw logs local. Stream requested log excerpts without storing them in the cloud. Once approved, the computer creates a branch or pushes directly to the target Git server and returns a branch name or review link.

### 7.5 OH Quota API v1

Select an account through `QuotaService` in `packages/contracts/src/quota.ts`. Set `quota_provider.driver` in `~/.oh/config.yaml`. Keep routing rules out of model input and skills.

| Driver | How it selects an account |
| --- | --- |
| `passthrough` | Default. Use the current login or one key from the environment. |
| `static-rr` | Rotate accounts by weight. Keep cooldown times in memory or SQLite. |
| `external-http` | Set `endpoint` to the service below. |
| `external-stdio` | Start `command` and exchange one JSON message per line over standard input and output. |

| Method | HTTP | Result |
| --- | --- | --- |
| `selectAccount` | `POST /v1/quota/select` | Apply role and model-family exclusions. Return the provider, model, account fingerprint and suggested lease duration. |
| `reportUsage` | `POST /v1/quota/report` | Report usage, failure or a rate limit and its cooldown. |
| `getQuota` | `GET /v1/quota/status` | Return remaining quotas and cooldowns with account details removed. |

An example request, response and rate-limit report follow.

```json
{ "role": "reviewer", "exclude_families": ["claude"], "client_request_id": "req_07_r1" }
```

```json
{ "provider": "codex", "model": "gpt-5-codex", "account_fp8": "e72c44d1", "lease_hint_sec": 1800 }
```

```json
{ "account_fp8": "e72c44d1", "model": "gpt-5-codex", "status": "rate_limited", "cooldown_minutes": 30 }
```

`QuotaBridge` identifies an account only by `account_fp8`. Never send keys, cookies or email addresses. For a provider’s `429` in `hybrid`, stop the old process group, report the cooldown, switch accounts and obtain a higher run generation.

External clients, quota services, model drivers and memory indexes cannot directly change core state, access the database, expand permissions or edit `oh-evals`. At `timeout_ms` (for example, 1500), follow `passthrough` or `fail_closed` as configured. Neither option can bypass a failed lease check.

<a id="section-8"></a>

## 8. Access by role

Check the role and `visibility_scope` before issuing a link, reading lines or cropping an image. Artifacts use `public_spec`, `private_changes`, `review_result` or `admin_audit`. Return `403 ACCESS_DENIED` without private content wherever the table says `403`.

| Role | `public_spec` | `private_changes` | `attachments` | `state_versions` | `checkpoint_tree` | `team_messages` | `review_result` | `oh-evals` / core DDL |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Lead | Read/write | Summaries and results | Public or summaries | Metadata | Reference | Read/write | Read | No writes |
| Worker | Read | Own scope | Read, write and crop within scope | Own `CURRENT` versions | Write own snapshot | Mentions only | Returned failures | `403` |
| Queue Scheduler | Read | No content | No bytes | Status only | Scheduling reference | None | Status | No writes |
| Team Member | Read | No edits | Non-private only | Read snapshot | Read | Read/write | Read | No writes |
| V1 Checks | Read | Scan only | Verify type and hash | Validate | Read | None | Write | Run fixed scripts |
| V2 Test Author | Read | `403` | Private `403` | Private `403` | Spec only, no patch | `403` | Write tests | No writes |
| V3 Reviewer | Read | Candidate diff | Evidence | All versions and sources | Read | No defense drafts | Write `ReviewComment` | Read |

<a id="section-9"></a>

## 9. Error responses

A provider’s rate limit affects account selection. A script limit stops that script.

| HTTP | Code | Component | Cause and response |
| --- | --- | --- | --- |
| `401` | `LEASE_INVALID` | `oh-egress-proxy` | An invalid signature or expired lease blocks the request. Record the refusal in the audit log. |
| `402` | `BUDGET_EXHAUSTED` | `ToolRunner` / `oh-egress-proxy` | The reservation exceeds the balance. Stop the run before sending the request. |
| `403` | `ROLE_DENIED` | `switchMode` | Only the Lead or an authorized operator can change modes. |
| `403` | `MODE_NOT_ALLOWED` | `switchMode` | Choose a mode allowed by `TaskPolicy.allowed_modes`. |
| `403` | `SCOPE_DENIED` | `ToolRunner` / `oh-egress-proxy` | Reject an unauthorized model, host, path, tool, Git reference or force push. |
| `403` | `TOOL_NOT_ALLOWED_IN_SCRIPT` | `ToolRunner` | Reject `DIRECT_ONLY` and `COMMAND_ONLY` tools inside scripts. Return the reason to the script. |
| `403` | `SANDBOX_UNAVAILABLE` | `run-script.ts` | Local isolation is unavailable or failed its self-test. Disable `clean_proc` and retain only `monty` and direct calls. |
| `403` | `ACCESS_DENIED` | `StoragePort.readArtifact` | The caller cannot see this content. Withhold private changes, logs, attachments and state from the test author. |
| `409` | `STALE_LEASE` | `ResourcePort` / `ToolRunner` / `oh-egress-proxy` | Stop requests with an old run generation, a mismatched resource generation or an expired resource lease. Do not replay them. |
| `409` | `ACTION_ALREADY_USED` | `ChannelPort.verifyActionSignature` | The card action already used this `nonce`. Refresh the card without repeating the operation. |
| `409` | `STALE_STATE` | `ToolRunner` | Reject writes using a stale version or any status other than `CURRENT`. Return `stale_ids` so the caller can refresh. |
| `409` | `REWIND_BLOCKED` | `planRewind` / `StoragePort` | Wait while any action is `SENDING`. An irreversible `SENT` action or any `UNKNOWN_OUTCOME` needs a separate signed replan. On refusal, roll back without consuming the nonce. |
| `423` | `RESOURCE_LOCKED` | `ResourcePort` | Reject control without authorization or a successful resource check. Both `STOP_PENDING` and `STOP_CONFIRMED` also block new leases. |
| `429` | `SCRIPT_LIMIT_REACHED` | `ToolRunner` | Stop the script at 40 calls, 4 failures of the same call or 8 consecutive errors. Return a short result. |
| `500` | `MIGRATION_CHECKSUM_MISMATCH` | `MigrationRunner` | The checksum differs from the `APPLIED` record. Preserve it and block core startup (`/readyz=503`) or disable only the affected plugin. |
| `503` | `LEASE_CHECK_UNAVAILABLE` | `StoragePort` / `ToolRunner` / `oh-egress-proxy` | Storage cannot confirm permission. Block outbound requests and new calls, even with cached credentials. |
| `504` | `STOP_UNCONFIRMED` | `emergency-stop.ts` | Access is revoked and the run has ended. The driver has yet to confirm a stop. Keep control locked, continue alerting and allow another stop attempt. |
