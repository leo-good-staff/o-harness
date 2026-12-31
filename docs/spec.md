# o-harness · Formal specification · v1.4

[Overview](../README.md) · [Interactive guide](index.html?lang=en) · [简体中文](spec.zh-CN.md)

This reference describes the proposed runtime. It defines what an implementation must do. The simulator illustrates these rules offline. The command transcripts in the overview are illustrative.

1. [Invariants and dependency rules](#section-1)
2. [Seven ports and shared contracts](#section-2)
3. [Run lifecycle and verification](#section-3)
4. [Tool calls and external effects](#section-4)
5. [Storage, retention and migrations](#section-5)
6. [Ledger schema](#section-6)
7. [Control and integration protocols](#section-7)
8. [Visibility by role and data domain](#section-8)
9. [Error responses](#section-9)

<a id="section-1"></a>

## 1. Invariants and dependency rules

A `Task` describes the requested change. Each `Run` attempts it under a `Mandate` that fixes the permitted paths, capabilities, budget and collaboration modes. These rules apply to `local`, `hybrid-edge` and `cloud`.

### INV-1 · Deterministic kernel

The host reads snapshots and passes events, effect summaries and `nowMs` or a tick into the pure `L0` kernel. The kernel may import only `packages/contracts`. It must never read a clock, start a timer, launch a process, query storage, import cloud or model SDKs or interpret channel-specific fields.

### INV-2 · Isolated execution

Cloud sandboxes have no direct access to internal services or PostgreSQL and hold no long-lived Git, object store or model credentials. `oh-sidecar` reports status and relays `RunCodeBatch` calls to the controller over mutually authenticated TLS (mTLS). It uses 60-second presigned URLs for individual objects. Only `oh-egress-proxy` verifies `OH_RUN_LEASE` and injects Git or model credentials in memory for outbound requests.

On `local` and `hybrid-edge`, `clean_proc` runs in its own process group. Strip environment variables matching `KEY/TOKEN/SECRET/PASSWORD/AUTH/CREDENTIAL/COOKIE`. Enforce filesystem and network isolation with `sandbox-exec` on macOS or `bwrap` plus Landlock on Linux.

Allow only the current worktree and explicitly authorized paths. Deny `~/.oh/state`, `~/.oh/artifacts`, `~/.oh/node-policy.yaml`, `~/.ssh`, `~/.claude` and other private host paths. If the sandbox is missing or fails its self-test, return `403 SANDBOX_TIER_UNAVAILABLE` for `clean_proc`. Keep only the `monty` interpreter with no host system calls and the two `oh cap` commands.

### INV-3 · Current generation and prepaid budget

Before a model stream or tool subcall starts, the responsible host component (`oh-egress-proxy`, `CapabilityGateway` or `RunnerPort`) must synchronously check `active_fencing_token` against `StorePort` and atomically reserve the budget. An ordinary `turn_start` hook cannot authorize either operation. Reject a stale generation with `409 FENCING_STALE`, an unavailable authority with `503 FENCE_AUTHORITY_UNAVAILABLE` and an insufficient budget with `402 BUDGET_EXHAUSTED`.

Before local takeover or a policy change, kill the old worker and `CodeMode` process groups with `SIGKILL`. A change of sandbox mode, collaboration mode or fencing token must drain `PolicyProcesses` before admitting new work.

### INV-4 · Independent verification

A worker’s self-test cannot authorize completion. An isolated worktree or offline pod runs V1 for small changes, V1 and V3 for ordinary development, and all three stages for core contracts, security or state machines. A failed required stage or an open P0 dissent blocks `COMPLETED`.

- **V1** runs host checks for path scope and secrets, strips dry-run flags and runs the repository’s full native checks without model calls.
- **V2** gives `SpecTester` the public requirements and interfaces to write tests, then runs those tests against the candidate. Access to the patch, private logs, `impl_private` media or handle payloads and `swarm_board` returns `403 VISIBILITY_WALL_REDACTED`.
- **V3** excludes the writer’s model family. The reviewer sees the diff and verification evidence and records each disagreement in a `DissentRecord` with location, evidence and severity.

### INV-5 · One card, one signed decision

Update one primary card in place per task per channel. `SurfacePort` verifies the signer and the following signed fields. `barrier_digest` is mandatory for `confirm_forward_replan`. A `rewind` signature cannot authorize that action. Consume `nonce` once, only when the business transaction commits. A replay returns `409 NONCE_ALREADY_CONSUMED`. Rejection and rollback leave the nonce unused.

```text
approver_principal_id + mandate_id + tree_hash + action_kind + barrier_digest? + card_rev + nonce + exp
```

On entry to `AWAITING_DECISION`, persist `cursors` before `state_handles` in one transaction, then destroy the sandbox. Waiting uses no worker compute or model tokens. Release the reserved budget on expiry. A `PARKED` Swarm seat instead waits for a mention.

### INV-6 · Stable prompt prefix

`ContextCompiler` assembles four sections in order. Freeze the bytes of Z1 and Z2 for the run, with no timestamps or per-turn reordering. Only Z2 uses `memory_id` ordering.

| Section | Contents |
|---|---|
| Z1 | Rules, role definitions and at most six minimal primitives. Omit full tool schemas. |
| Z2 | Repository facts and verified, anchored memories frozen at startup. |
| Z3 | Conversation history and bounded tool receipts. Mask old outputs deterministically. |
| Z4 | Current updates, invalidation notices, bucketed telemetry and up to four active image variants per turn. |

Keep `wall_s` in `host_trace` only. Once a `MediaRef` leaves the active window or its use ends, retain only its URI and `summary_alt`. Request detail with `media.crop`.

### INV-7 · Provenance, plugin state and trusted grading

Keep working sessions (M0), task drafts (M1), anchored engineering facts (M2) and locked deterministic checks (M3) separate. Each durable fact needs `AnchorProvenance` with a file path, line range or syntax-block hash, and quotation. Only facts verified through V1–V3 qualify for default Z2 recall.

Check affected anchors after a merge and recheck against `base_sha` at run start. Mark mismatches `STALE_NEEDS_REVERIFY`, exclude them from new prefixes and notify active runs in Z4. After two occurrences of the same rework, propose a repeatable check. Promotion from note to skill to gate requires trusted, read-only grading and human approval.

Plugins receive only `PluginStatePort` for cross-task static configuration and rebuildable caches in their own `plugin_state_records` namespace. Step-dependent state belongs in `state_handles` and shared external writes in `outbox_effects`. Deny raw connections, core table DDL and writes to `oh-evals`.

### INV-8 · Subcalls, irreversible actions and emergency stop

Every `oh.call` passes through the shared host `CapabilityGateway`, including each subcall inside `code.batch`. Correlate both directions by `batch_id` and `subcall_id`. Run the four gates in order and log `parent_call_id` in `events`.

For Dual Rewind to step `k`, pass locked effects with `step > k` to `planDualRewind`. Any `SENT` Class C, or any `IN_FLIGHT` or `INDETERMINATE` regardless of class, blocks rewind with `409 REWIND_BARRIER_CROSSED` and no writes. Only a separately signed `confirm_forward_replan` with no in-flight effects permits a forward fork carrying an immutable `IrreversibleEffectNotice`.

All accepted paths must atomically cancel the exact `expectedPendingIds` set against concurrent claims. With no hard barrier, only confirmed `SENT` Class B effects queue idempotent compensation in reverse order. A snapshot alone suffices for Class A.

Classify every effector operation as exactly one of `OBSERVE` and `ACTUATE`. Disable actuation by default and check lease generation on actuation and release. Out-of-band E-Stop bypasses the model and all plugins. First commit the tombstone, advance both fences and set `ESTOP_INTERRUPTED` together. Then call `emergencyStop` directly. Only `stop_confirmed === true` confirms a physical stop. Otherwise keep the lock, return `504 ESTOP_UNCONFIRMED` and continue alerting.

### Dependency rules

The proposed continuous integration checks use `dependency-cruiser` for TypeScript and `depguard` for Go. Paths below are relative to `oh-core` unless marked otherwise. Package names omit `packages/`.

| Module | Allowed dependencies | Enforced boundary |
|---|---|---|
| `contracts` | None at runtime | No other packages, Node I/O, storage, provider or channel SDKs. |
| `kernel` | `contracts` | No I/O, `Date.now`, `setInterval` or channel-specific fields. |
| `context-compiler` | `contracts` | No kernel, storage, network or UI imports. |
| `builtin-kit` | `contracts` | Inject `StorePort`, pure guards and compiler callbacks at runtime. No adapters or drivers. |
| `adapters-local` | `contracts` | No cloud adapters, compiler or kernel internals. |
| `adapters-cloud` | `contracts` | No local adapters or kernel internals. |
| `adapters-*/src/<port-a>/` | Shared utilities within that adapter | Never reach into another port’s private files. |
| `surface-protocol` | `contracts` | No UI frameworks, chat SDKs or kernel internals. |
| `plugin-host` and `oh-plugin-*` | `contracts` | Verify the lock before loading. Expose only projected state to plugins. Deny raw SQL, DDL and grader writes. |
| `apps/daemon/src/estop-fastpath.ts` | `StorePort`, `SandboxPort`, `EffectorPort` | No `RunnerPort`, model client or `plugin-host`. |
| `apps/cli` and external UIs | `contracts` for CLI, `surface-protocol` for UIs | Use `oh.sock` or OH Surface API v1. No daemon, kernel or adapter imports. |
| `apps/daemon` | All packages | Sole composition root. Keep transitions, rewind classification and fencing decisions in L0. |
| `oh-sandbox-plane/cmd/oh-sidecar` | `internal/ptyhost`, `internal/codebatch`, `internal/workspace`, `internal/protocol` | No `internal/proxy`, `database/sql`, `lib/pq` or cloud SDKs. Only `oh-egress-proxy` mounts ExternalSecrets. |

<a id="section-2"></a>

## 2. Seven ports and shared contracts

`oh-core/packages/contracts` defines the port types. `apps/daemon` chooses adapters at startup. A port swaps infrastructure. A bridge translates an external protocol in a separate process with timeouts. A plugin adds domain behavior under a pinned manifest.

The TypeScript excerpts specify method signatures and selected data shapes. Referenced domain types denote other contracts. The excerpts do not form a standalone implementation.

### 2.1 Shared data types

The default `BoundedReceipt` limit is 4096 bytes. Remove noise deterministically, offload large output to `artifact://` and retain the first and last ten lines plus errors as space permits. Shorten `excerpt` first, then remove auxiliary data and `hints` while preserving `spill_ref`. Use `oh artifact read` with `--lines`, `--tail` or `--grep` for details.

`StateHandle.rev` increases monotonically. Seal large payloads as immutable artifacts. For `MediaRef`, verify the MIME type against magic bytes, compute SHA-256 and seal the object with mode `0440`. Record `kind=media` in `artifacts`. Never place raw bytes or Base64 in `events` or JSONL.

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

`SqliteWalStore` and `PostgresObjectStore` implement the same 16-table ledger. Commit the cursor before writing staged handles and invalidations in the same transaction. Outbox claims and rewind must exclude one another. `PluginStatePort` is the restricted projection of this port and does not increase the port count.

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

`LocalWorktreePtyAdapter` manages isolated worktrees and terminals. `CloudSandboxAdapter` delegates to `oh-sidecar`. Both capture and restore shadow trees, run batches in approved slots and drain child processes. In this reference, `onStatusFrame` and `StatusFrame` name the terminal status callback and its event. Each frame contains `state` (`busy`, `idle` or `awaiting`), `step` and `run_id`.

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

`CliHarnessAdapter` exposes `oh cap search <q>` and `oh cap call <cap_id> --json <args>`. `HeadlessApiAdapter` exposes at most six primitives, including `cap.search` and `code.batch`. Both select quota slots, report outcomes, dispatch lifecycle hooks, run turns via the same gateway and control transcripts.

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

`LocalAnchorFts` uses local FTS5 search. `OpenVikingAnchorStore` uses a shared index. Both separate proposed memories from verified anchors and invalidate affected facts by source range.

```ts
export interface ContextMemoryPort {
  queryVerifiedAnchors(repo: string, baseSha: string, scope: string): Promise<MemoryAnchor[]>;
  recordCandidate(anchor: MemoryAnchorDraft, createdByRun: string): Promise<string>;
  reverifyAtBaseSha(anchors: MemoryAnchor[], baseSha: string): Promise<{ valid: MemoryAnchor[]; staleIds: string[] }>;
  invalidateByDiff(changedRanges: FileLineRange[]): Promise<string[]>;
}
```

### 2.6 VerifierPort

`LocalCleanroomRunner` and `EphemeralVerifyPod` run the required independent stages. The trusted control plane pins `frozen_manifest.sha256`. Mount `oh-evals` read-only (`:ro`) on the trusted host or offline pod. Run `python3 -I locked_grader.py --suite <id> --manifest-sha <pinned>`. Reject a manifest mismatch or a regression in score.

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

`WebLedgerHub` serves web and terminal clients. A ChatOps adapter updates one interactive card. Independent `oh-ui-web`, `oh-ui-tui` and `oh-ui-chatops` clients use OH Surface API v1 over HTTP, server-sent events or WebSocket with `surface:read` or `surface:operate` scopes. The gateway verifies signed actions and replays missed events from `since_seq`.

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

Choose `NoopEffectorAdapter` for software-only use, `LocalDeviceEffectorAdapter` for a local rig or `RemoteLeasedEffectorAdapter` for remote exclusive targets. Probe status `UNVERIFIED` or `FAULT` blocks actuation. Acquisition increments the device generation. On execution, check both generations, holder, expiry and safety state. Apply tighter constraints immediately. Looser constraints need new authorization. Timeout enters local `safe_hold`.

Release only if `effector_id`, `holder_run_id` and `fencing_token` match. Set `expires_at_ms=0` and `actuate_enabled=false` without deleting the row. A late release from an old generation returns `released=false` and leaves the new lease intact.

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

### 2.9 CapabilityGateway and pure decisions

`apps/daemon` injects the shared `builtin-kit` gateway into local and cloud runners. Every direct call and batch subcall must pass these checks in order.

1. Check `Exposure` and the immutable `Mandate`. Allow `DIRECT_ONLY`, `AUTO` and `COMMAND_ONLY` for `cli_direct`, but only `AUTO` and `CODE_ONLY` for `code_batch`. Reject prohibited batch access with `403 EXPOSURE_CODE_BATCH_DENIED` and out-of-scope paths or capabilities with `403 SCOPE_DENIED`.
2. Run `pre_tool_use_cage`. Refusal or parser failure stops the call with `exit 2`.
3. Apply INV-3. Overlay `StepStagingBuffer` on `state_handles` so later calls see the latest revision in the same step. Mutations require a current `FRESH` handle. Return `409 PRECONDITION_HANDLE_STALE` with `stale_handles` on failure.
4. Enforce `40/4/8` limits of `max_subcalls=40`, `max_same_call_fails=4` and `max_consecutive_errors=8`. Preserve the exact refusal code in the reply.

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

The kernel exposes two pure functions for changing collaboration mode and planning rewind. Only a human or Lead can switch modes (`403 FORBIDDEN_ROLE`). Reject a mode outside `allowed_gears` with `403 GEAR_NOT_ALLOWED`. The host provides the locked effects, signature and clock.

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

### 2.10 SidecarService streaming protocol

The Go sidecar exposes six remote procedure calls over mTLS. A controller restart resumes terminal output from the ring buffer at `last_offset`. The process group must drain before new work starts.

```text
ExecStream(ExecRequest) -> stream ExecChunk
RunCodeBatch(stream CodeBatchControlFrame) -> stream CodeBatchSidecarFrame
DrainPolicyProcesses(DrainRequest) -> DrainAck
PackThinShadowTree(PackRequest) -> PackReceipt
HydrateShadowTree(HydrateRequest) -> HydrateAck
SignalProcessGroup(SignalRequest) -> SignalAck
```

The controller opens a bidirectional stream with `CodeBatchStart(batch_id)`. Each `oh.call(cap_id, args)` blocks on the local `JsonChannel`, which uses a 4B big-endian length prefix. The sidecar sends `SubcallRequestFrame(batch_id, subcall_id, parent_call_id, cap_id, args_json)`. Return `SubcallReplyFrame(batch_id, subcall_id, bounded_receipt_json)` on the same stream. A frame exceeding `maxMessageBytes` terminates the stream.

Pack thin snapshots against a read-only bare repository with `git pack-objects --thin --revs` and upload via a 60-second presigned `PUT`. Restore the downloaded pack with `git index-pack` and `git read-tree -u --reset`. Signal the old worker group with `SIGKILL` before handoff. `DrainPolicyProcesses` also covers policy changes, mode switches and emergency stops.

### 2.11 Plugin manifest and lock

Every `oh-plugin-*` package must supply `plugin.json` with `id`, `version`, `oh_core_range`, `permissions` and `entrypoints` for `skills`, `roles`, `hooks` and `gates`. A stateful plugin may declare `state_domains` and forward `migrations`. Built-in checks remain mandatory.

`PluginHost` checks the pinned commit and manifest digest before mounting a plugin read-only. Bind `schema_migrations.plugin_lock_sha256` to `oh-plugins.lock`. A failed plugin migration isolates that plugin as `DEGRADED_MIGRATION_FAILED` and unloads its hooks and capabilities. The example uses symbolic source and digest values.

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

## 3. Run lifecycle and verification

### 3.1 Admission and execution profiles

`SurfacePort` removes channel metadata and passes a `CanonicalRequest` to the host. One compare-and-swap (CAS) transaction records the immutable `Mandate`, reserves the deposit, appends the first event and queues the outbox work. The mandate fixes the project, issuer, expiry, risk, branches, allowed and forbidden paths, models, capabilities, effect classes, budget, turn limit, allowed gears and seat limit.

The host compiles context and allocates a workspace at `base_sha`. A short-lived Ed25519-signed `OH_RUN_LEASE` binds mandate, task, run, sandbox, fence, permitted models, hosts, Git refs, remaining budget, expiry and unique `jti`. A lease carries no upstream credential. Invalid or expired leases fail with `401 LEASE_INVALID`.

| `OH_PROFILE` | Authority and placement | Recovery |
|---|---|---|
| `local` | One `oh daemon` on macOS or Linux, SQLite with write-ahead logging (WAL) at `~/.oh/state/ledger.db`, separate Git worktrees and local CLI sessions. The Unix socket `~/.oh/run/oh.sock` uses mode `0600`. The local service uses port `18780`. | Kill the old process group before reusing its worktree. Advance the fence, renew authority and restore the paired cursor. |
| `hybrid-edge` | `oh node join` opens an outbound, authenticated WebSocket to `EdgeTunnelHub`. PostgreSQL 16 holds the cloud ledger. The paired machine owns the CLI login, files, devices and isolated V1–V3 checks. | With `code_stay_local=true`, wait for the bound node. Check cancellation and local policy before replay from `last_offset`. A revoked run must be killed locally. Never fail over to cloud execution. |
| `cloud` | Stateless controllers use PostgreSQL 16 and object storage. Each disposable sandbox has an `oh-sidecar` and a private OverlayFS upper layer over a read-only Git mirror. | The sidecar owns the terminal, buffers output and reports structured status over mutual TLS (mTLS) during controller replacement. After hibernation, restore in a fresh sandbox under a new lease and fence. |

**Node policy.** Pair the Ed25519 public key with `owner_principal` and `private` or `team_shared` visibility. Route only typed `NodeTaskEnvelope` messages to `runs.target_node_id`. The controller cannot edit `~/.oh/node-policy.yaml` (`0600`) or submit arbitrary shell commands. Resolve `allowed_workspace_roots` with `realpath`, exclude private paths such as `~/.ssh`, `~/.claude` and `~/.gemini`, and recheck sensitive signatures locally.

The node checks candidate anchors and builds context locally. The controller receives conversation events, receipts, dissent, stale IDs, `z1z2_prefix_hash` and `edge://` references with SHA-256. Source, private CLI history, packs and raw logs remain local. Authorized log slices stream through memory. After approval the node creates a local branch or pushes directly to the permitted remote and reports the branch or review link.

**Cloud isolation.** GitOps manages `oh-system`. Dynamic `oh-sandboxes` use `Prune=false`. Deny direct Internet, metadata and database access. Allow controller mTLS, short single-object transfers and `oh-egress-proxy:8443`. Only the proxy inserts upstream model or scoped Git credentials in memory.

Before each model stream and controlled subcall, the host runner, gateway or proxy checks `active_fencing_token` directly against the authoritative `StorePort` and calls `reserveBudget` atomically. Edge nodes do this over the reverse tunnel. Reject stale authority with `409 FENCING_STALE`, unavailable authority with `503 FENCE_AUTHORITY_UNAVAILABLE` and insufficient credit with `402 BUDGET_EXHAUSTED`. Settle actual usage at stream end. An upstream 429 or lost worker triggers account cooldown and replacement from the sealed cursor. Kill local workers and script groups before advancing the fence.

### 3.2 Run transitions

| From | To | Condition and effect |
|---|---|---|
| `CREATED` | `LEASED` | Admit the mandate, reserve budget and issue a lease. |
| `LEASED` | `RUNNING` | Authenticate the ready workspace and start the session. |
| `CREATED` or `RUNNING` | `WAIT_LOCAL_NODE` and back | Queue while the assigned node is offline. Check cancellation before returning to the prior state. |
| `RUNNING` | `PARKED` and back | An idle Swarm seat uses no tokens until explicitly mentioned. After 180 seconds without progress an injected tick prompts the responsible seat. |
| `RUNNING` | `DRAINING_GEAR` → `RUNNING` | Switch at a step boundary under §3.3. |
| `RUNNING` | `AWAITING_DECISION` | Commit cursor and handles in order, destroy the sandbox and update the task card in place. Zero pods and zero tokens while waiting. |
| `AWAITING_DECISION` | `RUNNING` | A valid single-use approval restores the approved snapshot. Approval alone cannot complete a run. |
| `RUNNING` | `VERIFYING` | Freeze a complete handoff for the independent verifier. |
| `VERIFYING` | `RUNNING` | A required check failed or a P0 objection remains open. Return evidence for rework. |
| `VERIFYING` | `COMPLETED` | All checks for the risk tier passed and no P0 objection remains. Promote evidence and release the deposit. |
| Any nonterminal state | `REWINDING` | Apply the locked plan in §4.3. Rejection leaves the original state intact. |
| Any active run | `ESTOP_INTERRUPTED` | Phase 1 of the out-of-band stop immediately terminates the run, independently of driver confirmation. |
| Active run or pending approval | `CANCELLED` | Abort or approval expiry revokes authority and refunds the hold without restarting compute. |
| Active run | `BUDGET_ABORTED` | Budget or turn limit exhausted. Stop spending. |

### 3.3 Coordination and handoff

At admission, deterministic rules use slice count, path overlap and risk to choose `Board` for independent work, `Lead` for coordinated edits or `Swarm` for time-limited, read-only discussion. The mandate fixes `initial_gear`, `allowed_gears` and `max_parallel_seats`. Each run owns `active_gear` and `gear_epoch`, starting at epoch 1.

1. Only a Lead or a human with a verified action may request a switch. Reject other roles with `403 FORBIDDEN_ROLE` and unlisted gears with `403 GEAR_NOT_ALLOWED`. On path conflicts or two successive verification failures the Board scheduler may only emit `GearEscalationSuggested`.
2. Enter `DRAINING_GEAR` by CAS. Stop admitting steps, finish the current step and seal its cursor. On timeout kill the worker or destroy the old sandbox. Drain script process groups under §4.1.
3. Keep only the summary, tree and artifact pointers, retired seats and next policy in a `GearSwitchReceipt`. Append it to Z4 without replaying the discussion.
4. Advance `gear_epoch` and `active_fencing_token` together, revoke old leases and replace the tool policy before resuming. In Lead mode only assigned workers may write within scope. Refresh the same card.

### 3.4 Context and memory

- **Z1** holds rules, roles and declarations for at most six primitives. Load skill details on demand. Exclude timestamps, random IDs and full tool schemas.
- **Z2** freezes repository facts and verified memory at run start, ordered by `memory_id`. Recheck anchors synchronously against `base_sha` before freezing. Z1 and Z2 must remain byte-identical across turns. Check their SHA-256 prefix hash.
- **Z3** holds history, excerpts and batch receipts. Replace old long observations with deterministic masks and keep references for retrieval.
- **Z4** receives current instructions, mentions, stale notices, handoffs, recovery notices, active media variants and bucketed telemetry.

Isolate M0 session memory, M1 task drafts, M2 anchored facts and M3 deterministic checks. A `CANDIDATE` cannot enter default Z2. Require V1–V3 evidence and `AnchorProvenance` with path, line range, syntax-tree digest and quote. On merge, compare affected anchors against `git diff`. Mark mismatches `STALE_NEEDS_REVERIFY`, exclude them from future snapshots and warn active runs via Z4.

After at least two instances of the same rework, turn the observation into a reusable skill and propose a deterministic check. A trusted host or isolated pod mounts `evals/` read-only, checks `frozen_manifest.sha256` pinned by the controller and runs `locked_grader.py` (`0444`) with `python -I`. Reject digest changes or score regressions. Promotion requires improvement and human confirmation.

### 3.5 Lifecycle hooks and independent checks

The hook bridge sits between `RunnerPort` and `PluginHost`. Run mandatory built-ins first, then the verified `hooks/hooks.json` subscribers. `oh hook run <event>` accepts JSON on standard input. Native CLI callbacks can invoke this bridge. Wrappers supply missing start, exit and handoff checks. For read-only roles without a native pre-tool hook, enforce a read-only mount or remove write access. The headless adapter invokes the same functions synchronously.

| Event | Required action | Failure policy |
|---|---|---|
| `session_start` | At start or wake-up, check anchors, hydrate Z2 and supply role and mandate. | Block startup if validation fails. |
| `turn_start` | Inject Z4 after the host has checked authority and credit. | Only prompt injection may fail open. |
| `pre_tool_use` | Apply the host tool policy before every call. | Deny with exit 2, including parsing errors and exceptions. |
| `post_tool_use` | Redact sensitive values, offload oversized output and retain excerpts. | Warn and keep the original summary. |
| `pre_compact` | Save key conclusions and error lines before truncation. | Warn and continue. |
| `subagent_stop` | Validate and record the six-field `HandoffReceipt` including tree and artifact references. | Require missing fields before accepting the handoff. |
| `stop` | Check outstanding acceptance items and background jobs. | Reject normal termination until checks pass. |
| `session_end` | At termination, seat retirement or hibernation, check the final cursor, handles and transcript, summarize and release quota locks. | Require durable snapshots before destroying a hibernating workspace. |

Three independent checks cover different stages. Dependency checks fail continuous integration with exit 1. Before execution, `pre_tool_use_cage.mjs` checks role, gear, allowed and forbidden paths, tool name and arguments. Block Lead writes, unauthorized Swarm writes, out-of-scope paths, edits to `oh-evals/` or trusted lock data, and attempts to bypass tests. Exit 0 permits execution. Exit 2 returns a reason on standard error.

After handoff the host verifies the sealed tree in an independent read-only worktree or offline pod. Minor edits require V1, standard work V1 + V3, and core contracts, security or state-machine changes V1 + V2 + V3. The full path has an estimated 1.3–1.5× token cost.

1. **V1** checks `base_sha..shadow_tree_sha` against the allowed paths and protected files, scans changed lines for secrets, removes `--dry-run`, `--skip-tests` and `--no-verify`, and runs the native build, full tests and pinned plugin checks. Emit a zero-token `GateReceipt` with evidence. A failure stops verification here.
2. **V2** gives the `SpecTester` only the requirements and public contracts to author tests. Deny access to the patch, private logs, private media, private handles and Swarm board. Run those tests independently against the candidate.
3. **V3** excludes the writer’s model family. The reviewer checks the patch and available receipts within the declared scope, recording each objection with location, evidence and severity in a `DissentRecord`. Issue a `VerifiedReceipt` only when the required checks pass and no P0 remains open.

<a id="section-4"></a>

## 4. Tool calls and external effects

### 4.1 CodeMode and the shared gateway

| Source | Entry points | Allowed `Exposure` |
|---|---|---|
| `cli_direct` | `oh cap search <q>`, `oh cap call <cap_id> --json <args>` | `DIRECT_ONLY`, `AUTO`, `COMMAND_ONLY` |
| `code_batch` | `cap.search` and `code.batch` extend the four headless primitives. Scripts use only `oh.call(cap_id, args)` for host capabilities. | `AUTO`, `CODE_ONLY` |

**Execution slots.** Use `monty` for pure computation with no host system calls. Local and edge `clean_proc` scripts run in a separate process group. Strip environment variables matching `KEY/TOKEN/SECRET/PASSWORD/AUTH/CREDENTIAL/COOKIE`. Enforce file and network isolation with macOS `sandbox-exec` or Linux `bwrap` plus Landlock. Allow only the current worktree and authorized paths. Block private state, raw artifacts, daemon socket, node policy and credential directories. A missing or failed isolation check disables this slot with `403 SANDBOX_TIER_UNAVAILABLE`. The two CLI commands and `monty` remain available.

Cloud scripts run under `oh-sidecar`. Local `JsonChannel` frames use a 4-byte big-endian length prefix. The bidirectional mTLS `RunCodeBatch` stream correlates requests and replies by `batch_id` and `subcall_id`. Each reply returns a receipt or the original denial code before the script computes its next call. On a change to `SandboxMode`, `active_gear` or the fence, `PolicyProcesses` calls `killpg(SIGKILL)` and blocks new admissions until the old groups drain.

The daemon injects one shared `CapabilityGateway` implementation. Every `oh.call` passes four checks in order. Record both denials and successful calls in `events` with `parent_call_id`. A denied capability never executes.

1. Check exposure and the immutable mandate. Batches requesting `DIRECT_ONLY` or `COMMAND_ONLY` receive `403 EXPOSURE_CODE_BATCH_DENIED`. Scope violations return `403 SCOPE_DENIED`.
2. Apply the fail-closed `pre_tool_use` policy in §3.5.
3. Check the authoritative fence, resolve current handle revisions and reserve budget before streaming.
4. Enforce the 40/4/8 limits per batch. Reaching `max_subcalls=40`, `max_same_call_fails=4` or `max_consecutive_errors=8` kills the slot and returns `429 SUBCALL_CIRCUIT_BROKEN`.

### 4.2 Receipts, handles and media

**BoundedReceipt.** The default limit is 4096 bytes for the entire model-facing view. Keep `wall_s` exclusively in the audit-only `host_trace`. Remove noise deterministically before trimming `excerpt`, auxiliary data and then `hints`. Preserve `spill_ref`. Offload outputs above 4 KB and select the first and last ten lines plus error context subject to the same cap.

**StateHandle.** Each revision identifies a run, step, handle, source anchor and visibility scope. Store large payloads as immutable artifacts. Read the current step’s `StepStagingBuffer` over the persisted `state_handles`, so the next call in the same batch sees the latest revision. Only the current `FRESH` revision permits a mutation. An old revision or `STALE`, `UNVERIFIED` or `REVOKED` state returns `409 PRECONDITION_HANDLE_STALE` with `stale_handles`.

At step close, verify immutable objects first. In one `commitStepCursorAndHandles` transaction, insert `cursors(run_id, step)` before the staged handles and `invalidated_by_step` updates. A cursor pairs `shadow_tree_sha` with `transcript_ref` and `transcript_line`. Recovery after process replacement or hibernation uses this durable state.

**MediaRef.** Verify MIME type against file signatures, reject disguised content and seal the bytes by SHA-256 under `artifacts.kind='media'`. No raw bytes or Base64 enter `events` or JSONL. Cache deterministic route-specific variants by `requestImageVariantId`. Project at most four images per turn into active Z4. On completion or eviction keep the URI and `summary_alt`. Apply the original visibility policy to variants and `media.crop`. Bucket continuous telemetry before inserting it in Z4 only.

### 4.3 Dual Rewind under concurrent dispatch

For a target step `k`, inspect every effect for the same run with `step > k`. Class A (`SNAPSHOT_REVERSIBLE`) requires proof that restoring a snapshot suffices. Class B (`COMPENSATABLE`) requires a registered idempotent inverse in `compensate_op_json`. Treat any undeclared action as Class C (`IRREVERSIBLE_BARRIER`). An unsent Class C action is still cancellable.

**Lock before reading.** `StorePort.executeRewindTransaction` holds one write transaction from the snapshot through commit or rollback. PostgreSQL 16 locks the matching rows with `SELECT ... FROM outbox_effects WHERE run_id=$1 AND step>$2 FOR UPDATE`. Concurrent `claimOutboxBatch` uses `FOR UPDATE SKIP LOCKED` and must skip these rows. SQLite WAL obtains its write lock with `BEGIN IMMEDIATE` before reading. Claiming `PENDING` as `IN_FLIGHT` and cancelling that same row are mutually exclusive.

**Plan in priority order.** Pass the locked snapshot, run state, target, fork preference, verified action and injected time to pure `L0 planDualRewind`. It performs no database reads. The first matching row below wins across the entire snapshot. Every allowed plan carries `expectedPendingIds`, the complete set of pending effect IDs in that snapshot.

| Priority | Condition | Result |
|---|---|---|
| 1 | Any `SENT` Class C, or any `IN_FLIGHT` or `INDETERMINATE` regardless of class | Reject ordinary rewind. A separately approved `ForwardOnlyReplanFork` is possible only with no in-flight actions. Never schedule compensation on this path. |
| 2 | No higher barrier and at least one confirmed `SENT` Class B | `CompensatableFork`. Queue idempotent `COMPENSATE` in reverse order only for confirmed `SENT` Class B. Add `CompensatedEffectsSummary` to Z4. |
| 3 | Remaining snapshot-only cases, including an empty set, `PENDING` rows and `SENT` Class A | `SnapshotRewind`. Restore or fork the paired snapshot without compensation. |

**Hard barrier.** Immediately `ROLLBACK` a rejected request. Release the locks, write nothing and leave the nonce unused. Return `409 REWIND_BARRIER_CROSSED` with the facts and `barrier_digest`. A signature for `rewind` cannot authorize `confirm_forward_replan`. The latter must bind the principal, mandate, tree, action kind, current barrier digest, card revision, fresh nonce and expiry.

On resubmission open a new write transaction, lock and reread, then validate the approval against the current barrier. Any remaining `IN_FLIGHT` still forces rollback and 409 even with a valid signature. A permitted forward-only child carries a non-removable `IrreversibleEffectNotice` in Z4. The external outcome remains part of its history.

**Commit protocol for every allowed path.** This includes a forward-only fork with both `SENT` and `PENDING` Class C rows.

1. In the same transaction issue `UPDATE outbox_effects SET state='CANCELLED_BY_REWIND' WHERE run_id=$1 AND step>$2 AND state='PENDING' RETURNING effect_id`.
2. Match both the returned ID set **and** row count exactly against `expectedPendingIds`, including the empty case. On any discrepancy roll back the entire transaction, consume no nonce, create no child and queue no compensation. Lock, reread and replan from scratch. A claim that won the race may now trigger priority 1.
3. Only after an exact match, consume the nonce in this transaction, restore or create the run and write its cursor at `k` first. Then materialize the effective handle snapshot through `step <= k` under the destination run, respecting cursor foreign keys. Keep later revisions on the parent. Queue compensation here only for priority 2. Commit all changes together.
4. Before restoring files, stop the previous worker. Restore `shadow_tree_sha` and cut a copy of the transcript at the paired line. If the engine cannot address individual lines, restart with the restored tree and a ledger summary. Preserve the append-only evidence.

### 4.4 Exclusive leases and out-of-band E-Stop

Each public operation must belong to exactly one of `OBSERVE` or `ACTUATE`. Default to `actuate_enabled=false`. A disabled target, an `UNVERIFIED` or `FAULT` probe, or either emergency-stop state blocks actuation and new execution leases with `423 EFFECTOR_ACTUATE_LOCKED`. A successful probe alone grants no authority.

Acquisition increments and returns `effectorFencingToken`. For every actuation check `(effectorId, runId, effectorFencingToken, runFencingToken)`, expiry and safety state. Reject a stale generation or expired lease with `409 FENCING_STALE`. A versioned `ConstraintEnvelope` takes tighter constraints immediately. Relaxation requires new authorization. On timeout enter local `safe_hold` (`SAFE_HOLD`) with safety limits intact.

Release only with `WHERE effector_id=? AND holder_run_id=? AND fencing_token=?`. Set both `expires_at_ms=0` and `actuate_enabled=false` (SQLite `0`). Never delete the row. A delayed release returns `released=false` if the same run already holds a newer generation.

`oh estop <target>` and `POST /v1/surface/effectors/{effector_id}/estop` bypass the model, runner and all plugins. They do not wait for an ordinary lease.

1. **Revoke immediately.** In a single transaction record the non-overwritable `ESTOP_TOMBSTONE`, increment `effector_leases.fencing_token` and `runs.active_fencing_token`, clear expiry and actuation permission, and set `runs.state='ESTOP_INTERRUPTED'`. Both the proxy and device reject old requests. Kill local and sidecar process groups without waiting for a driver reply.
2. **Confirm independently.** Call the driver’s re-entrant `emergencyStop(effectorId, reason)` directly. Append each result, elapsed time and available driver error to `estop_attempts_json`. Only `stop_confirmed === true` sets `ESTOP_CONFIRMED` and returns 200. Otherwise return `504 ESTOP_UNCONFIRMED`, retain the tombstone and keep the card alert active. The operator can retry the stop.

Confirmation leaves the interrupted run terminal and actuation locked. Recovery must never replay an interrupted physical action or preview. The contract defines no automatic reset.

<a id="section-5"></a>

## 5. Storage, retention and migrations

### 5.1 Snapshot and artifact storage

**Trees.** In `~/.oh/shadow/<repo-hash>/`, borrow objects read-only via `objects/info/alternates`. Use a separate `GIT_INDEX_FILE` per run with `git write-tree`, `gc.auto=0` and `refs/oh-shadow/<task>/<run>/step-<n>` to pin the tree. Leave the developer’s index and branches untouched. Restore with `git read-tree -u --reset <shadow_tree_sha>` inside the isolated worktree.

Cloud sidecars use `git pack-objects --thin --revs` against the read-only mirror. Upload to `staging/trees/<task>/<run>/<shadow_tree_sha>.pack`. Restore with `git index-pack` and `read-tree` on the destination node. Local and cross-node restore targets are under 20 ms and 300 ms respectively. These are design targets.

**Artifacts.** Address `tool-out`, `report`, `transcript`, `verify-log` and `media` by `artifact://<run>/<kind>/<name>?sha256=<digest>`. Locally, atomically rename and seal at mode `0440` under `~/.oh/artifacts/<task>/<run>/<kind>/`. Cloud objects live under `staging/artifacts/<task>/<run>/<kind>/`. Use 60-second single-object signed PUT or GET grants. No shared writable filesystem or direct sandbox-to-sandbox transfer is permitted.

Verify the immutable object’s SHA-256 and byte count before committing metadata or cursors by CAS. Issue a URI only after recording its metadata. Check role and `visibility_scope` on every read (`public_spec`, `impl_private`, `verify_receipt`, `admin_audit`). Return `403 VISIBILITY_WALL_REDACTED` for forbidden private reads. Return authorized slices with a digest, never sibling sandbox paths or credentials.

```text
oh artifact read <uri> [--lines L1..L2 | --tail N | --grep <pattern>]
oh media crop <uri> --bbox x,y,w,h
```

### 5.2 Retention

| Tier | Lifetime | Action |
|---|---|---|
| `ephemeral_hot` | While the task is active, including waiting, draining and verification | Pin all trees and sealed artifacts for rewind and wake-up. |
| `ephemeral_warm` | After termination, 7 days locally or 14 days in the cloud | Drop shadow refs, prune the shadow repository and clean local files, or expire staged cloud objects. Retain digest and byte count with `storage_state=EXPIRED`. |
| `promoted_durable` | Permanent on explicit promotion | Move verification receipts, dissent evidence, accepted reports, M2 excerpts or M3 checks to durable storage. Clear expiry and mark `PROMOTED`. |

Sweep unreferenced uploads left by a crash before CAS after 24 hours. The orphan sweep must leave committed references intact.

### 5.3 Forward-only schema changes

Key `schema_migrations` by `(scope, version)`. Versions are increasing positive integers in `YYYYMMDDHHMMSS` form. Use `auto` or `manual` mode. The case-sensitive scope condition is `scope = 'core' OR (substr(scope, 1, 7) = 'plugin:' AND length(scope) > 7)`. Core rows require a null `plugin_lock_sha256`. Plugin rows require the digest bound to `oh-plugins.lock`.

**SQLite WAL.** Use `lstat` to reject symbolic links for the database and lock file. Acquire an exclusive `flock` on `~/.oh/state/.ledger.migrate.lock`, then enter `BEGIN IMMEDIATE`. Keep the file lock through verification and commit or rollback.

**PostgreSQL 16.** Use a separate migration pool. Pin one connection for lock, scan, commit or rollback and explicit unlock. Set `lock_timeout = '30s'`. On timeout stop startup and let Kubernetes retry. The controller’s idempotent init container runs only `--core`. Release the advisory lock before returning the connection.

```text
SELECT pg_advisory_lock(hashtext('oh_migrate:' || scope))
SELECT pg_advisory_unlock(hashtext('oh_migrate:' || scope))
```

**Startup order and failures**

1. Lock `core` first. For each locked scope, recompute `checksum_sha256` for **every** `APPLIED` version at startup. On mismatch, record an audit event and return `500 MIGRATION_CHECKSUM_MISMATCH`. Never update, reinsert or mark the historical row failed. Every restart must detect the same mismatch.
2. When history matches, apply only pending versions. Commit each migration’s changes and `APPLIED` entry atomically. On error roll back that version first. Only a never-applied version may then be inserted or updated as `FAILED`. A corrected retry may advance it to `APPLIED`. Release the lock. Core failure blocks startup with `/readyz=503`.
3. After core success, verify each plugin’s pinned commit and `manifest_sha256`. Lock its `plugin:<id>` scope and repeat the history check and migration protocol. On mismatch or execution failure, set the plugin’s in-memory state to `DEGRADED_MIGRATION_FAILED` and unload its hooks and capabilities. Release its lock. The core, built-in hooks and healthy plugins stay available with `/readyz=200`.

Plugins receive only `PluginStatePort` for cross-task static settings and rebuildable caches in `plugin_state_records`, keyed by plugin, domain and record. They receive no raw connection or core DDL access. Use `state_handles` for per-step domain state and `outbox_effects` for shared external writes.

Use expand-and-contract for rolling upgrades. New columns must be nullable or have defaults so versions N−1 and N can coexist. Remove old columns only in a later major version after confirming no references remain. Never run an automatic destructive downgrade.

```text
oh migrate status [--core | --plugin <id>] [--json]
oh migrate run [--core | --plugin <id>] [--version <V>] [--dry-run]
```

<a id="section-6"></a>

## 6. Ledger schema

SQLite in write-ahead logging (WAL) mode and PostgreSQL 16 share these 16 tables. Enable `PRAGMA foreign_keys = ON` on each SQLite connection. Use `0` and `1` for SQLite boolean values and `FALSE` and `TRUE` for PostgreSQL.

All primary key columns are explicitly non-null. A handle references a cursor by `(run_id, step)`, so the cursor must be inserted first in the same transaction. A migration scope is exactly `core` or the case-sensitive prefix `plugin:` followed by a nonempty identifier. Plugin migrations require `plugin_lock_sha256`. The core must leave it null.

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

## 7. Control and integration protocols

### 7.1 OH Surface API v1

o-harness defines seven endpoints. Web, terminal and ChatOps clients translate their own events and render the same `DecisionDescriptor`. Editor integration, rich widgets and card templates stay in the external `oh-ui-*` bridge.

| Method | Path | Scope | Operation |
| --- | --- | --- | --- |
| `POST` | `/v1/surface/tasks` | `surface:operate` | Create a task, issue a mandate with `initial_gear` and `allowed_gears`, and reserve budget. |
| `GET` | `/v1/surface/runs/{run_id}/stream?since_seq=N` | `surface:read` | Replay events after `N` in increasing `seq` order over server-sent events (SSE) or WebSocket. Resume from the last sequence received. |
| `POST` | `/v1/surface/cards/{card_id}/actions` | `surface:operate` | Verify a signed decision on the current card. This covers enabling `actuate_enabled` and authorizing a forward replan. |
| `POST` | `/v1/surface/runs/{run_id}/rewind` | `surface:operate` | Lock effects for `step > k` and rewind or fork in one write transaction. Match all `expectedPendingIds` or roll back and recompute. Section 4 defines the barriers. |
| `POST` | `/v1/surface/runs/{run_id}/topo-switch` | `surface:operate` | Apply a human override within the mandate. Enter `DRAINING_GEAR`, stop remaining `PolicyProcesses`, then advance `gear_epoch` and the run fence. |
| `POST` | `/v1/surface/runs/{run_id}/abort` | `surface:operate` | Abort a run by advancing its fence and cutting proxy traffic. This cannot confirm a physical stop. |
| `POST` | `/v1/surface/effectors/{effector_id}/estop` | `surface:operate` | Bypass the model and plugins. Commit the stop tombstone, both fence increments and `ESTOP_INTERRUPTED`, then call the re-entrant `emergencyStop`. Return `200` only for `stop_confirmed === true`, otherwise `504`. |

### 7.2 Signed actions and replay protection

Each task updates one card in place. `SurfacePort.verifyCardActionSig` checks the signed envelope against the approver, the current decision and the supplied time. The signature binds the following fields.

```text
approver_principal_id + mandate_id + tree_hash + action_kind + barrier_digest? + card_rev + nonce + exp
```

1. Bind the approving principal to the mandate, the tree being approved, the exact action and the current card revision. Check expiry (`exp`) and reject a reused `nonce` with `409 NONCE_ALREADY_CONSUMED`.
2. An ordinary `action_kind=rewind` cannot authorize crossing a barrier. Return `409 REWIND_BARRIER_CROSSED` with the facts and their digest. A fresh `confirm_forward_replan` signature must bind that `barrier_digest` and a new `nonce`. Any remaining `IN_FLIGHT` effect still blocks the fork.
3. Consume the `nonce` exactly once when committing the business write. Verification alone, rejection and transaction rollback leave it unspent.

### 7.3 Command line

These commands describe the proposed `oh` interface. The walkthrough uses `oh run` as shorthand for creating a task with a path scope and a budget. Its `<run>` argument makes the selected run explicit in the rewind example.

| Command | Caller and behavior |
| --- | --- |
| `oh task create` | Specify the goal, repository, gear and budget. The host issues the mandate. |
| `oh cap search <q>` / `oh cap call <id> --json <args>` | Discover capabilities on demand. Each call passes the four host checks in `CapabilityGateway` and returns a `BoundedReceipt` of at most 4,096 bytes. |
| `oh topo switch --to <gear> --reason <txt>` | Only an operator or the Lead may request an allowed gear at a step boundary. |
| `oh artifact read <uri> [--lines L1..L2 \| --tail N \| --grep <pat>]` / `oh media crop <uri> --bbox x,y,w,h` | Request a slice or crop over mutually authenticated TLS (mTLS). The controller checks `visibility_scope` first. |
| `oh rewind --to <step> [--fork] [--replan-after-barrier]` | Check the locked effects before branching. Requesting a replan still requires its own signature. |
| `oh estop <effector_id\|run_id> --reason <txt>` | An operator can reach `estop-fastpath.ts` directly through `oh.sock`. |
| `oh migrate status [--core \| --plugin <id>] [--json]` / `oh migrate run [--core \| --plugin <id>] [--version <V>] [--dry-run]` | A host administrator checks migration status or runs a locked, checksummed forward migration for the selected scope. |
| `oh swarm post` / `oh swarm park --since <seq>` | A Swarm seat posts or sleeps until explicitly mentioned. Waiting consumes no tokens. |
| `oh node join <wss_url> --pair-code <code>` / `oh node status` / `oh node leave` | The device owner pairs, inspects or detaches an outbound node under local policy. |

### 7.4 Reverse connection for hybrid-edge

1. The node opens an outbound secure WebSocket to `EdgeTunnelHub` and authenticates with Ed25519. Bind `edge_nodes` to the device key, `owner_principal` and either `private` or `team_shared` visibility.
2. A phone or browser submits a task to the controller. Persist conversation events and pin `runs.target_node_id` to the selected machine. Each follow-up returns to that machine.
3. Enforce owner and `code_stay_local=true`. A prolonged disconnect puts work in `WAIT_LOCAL_NODE`. Never move it to a cloud sandbox. On reconnect, kill a cancelled run’s stale process group with `SIGKILL`.
4. Send a typed `NodeTaskEnvelope` and candidate anchor metadata. Reject raw shell commands. Only the device may change `~/.oh/node-policy.yaml` (`0600`). Check resolved paths against `allowed_workspace_roots`, exclude `~/.ssh`, `~/.claude` and `~/.gemini`, and recheck high-risk signatures locally.
5. Recheck `ast_sha256` at the local `base_sha`, compile context and run the CLI and required V1–V3 checks locally. Before each turn or subcall, the host must validate `active_fencing_token` and call `reserveBudget` against the cloud authority. Loss of authority returns `503` before execution.
6. Stream conversation, receipts, `DissentRecord`, `z1z2_prefix_hash` and stale IDs. Resume short interruptions from `last_offset` in the local ring buffer. Record `edge://<node_id>/...` references with SHA-256. Source, CLI credentials, private transcripts and raw logs stay local. Requested log lines stream in memory without cloud storage. After approval, the node creates a branch or pushes directly to the target Git server and returns the branch name or review link.

### 7.5 OH Quota Bridge API v1

The host chooses an account through `QuotaProvider` in `packages/contracts/src/quota-provider.ts`. Configure `quota_provider.driver` in `~/.oh/config.yaml`. Keep account routing out of model prompts and skill files.

| Driver | Behavior |
| --- | --- |
| `passthrough` | Default. Use the current CLI login or a single API key from the environment. |
| `static-rr` | Rotate a weighted list locally. Track rate-limit cooldowns in memory or SQLite. |
| `external-http` | Set `endpoint` to an independent service implementing the three routes below. |
| `external-stdio` | Set `command` to a child process exchanging one JSON message per line on standard input and output. |

| Method | HTTP | Contract |
| --- | --- | --- |
| `selectSlot` | `POST /v1/quota/select` | Apply role and model-family exclusions. Return the provider, model, account fingerprint and lease hint. |
| `reportOutcome` | `POST /v1/quota/report` | Report usage or a rate-limited account and its cooldown. |
| `getPoolSnapshot` | `GET /v1/quota/snapshot` | Read a redacted snapshot of available quota and cooldowns. |

Example selection request and response, followed by a rate-limit report.

```json
{ "role": "reviewer", "exclude_families": ["claude"], "client_request_id": "req_07_r1" }
```

```json
{ "provider": "codex", "model": "gpt-5-codex", "account_fp8": "e72c44d1", "lease_hint_sec": 1800 }
```

```json
{ "account_fp8": "e72c44d1", "model": "gpt-5-codex", "status": "rate_limited", "cooldown_minutes": 30 }
```

A quota bridge may identify an account only by `account_fp8`. Never transmit keys, cookies or email addresses. On an upstream `429` in hybrid-edge, kill the old process group, report the fingerprint for cooldown, select a replacement and request a higher run fence from the controller.

The same process boundary applies to quota, UI, runner and memory-index bridges. Bridges have no direct access to kernel state or the ledger. They cannot widen a mandate or modify `oh-evals`. On timeout (`timeout_ms`, for example `1500`), apply the configured `passthrough` or `fail_closed` fallback. This cannot override a failed fence check.

<a id="section-8"></a>

## 8. Visibility by role and data domain

Check the role and `visibility_scope` before issuing any read grant, slice or crop. The four artifact scopes are `public_spec`, `impl_private`, `verify_receipt` and `admin_audit`. The matrix distinguishes a ban on writes from a denial of both read and write access (`403`).

| Role | `public_spec` | `impl_private` | `media` (`MediaRef`) | `state_handles` | `shadow_tree_sha` | `swarm_board` | `verify_receipt` | `oh-evals` / core DDL |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Lead | Read/write | Read summaries and receipts | Read public specs or summaries | Read metadata | Read pointer | Read/write | Read only | No writes |
| Worker | Read only | Read/write own scope | Read/write and crop own scope | Read/write own `FRESH` handles | Write own tree | Mentions only | Read failures on return | `403` no reads or writes |
| Board Scheduler | Read only | No body access | No byte access | Read freshness only | Scheduling reference only | — | Read status only | No writes |
| Swarm Seat | Read only | No edits in consultation | Read non-private media | Read snapshot handles | Read snapshot | Read/write | Read only | No writes |
| V1 Gate | Read only | Read-only scan | Verify magic bytes and hashes | Read-only validation | `:ro` | No reads | Write | Run fixed scripts only |
| V2 SpecTester | Read only | `403` | `403` (`impl_private`) | `403` (`impl_private`) | Spec only, no patch | `403` | Write test suite | No writes |
| V3 Reviewer | Read only | Read candidate diff | Read evidence media | Read all handles and anchors | `:ro` | No defense drafts | Write `DissentRecord` | `:ro` |

<a id="section-9"></a>

## 9. Error responses

The following 17 codes identify the failing check and its required effect. An upstream provider’s rate limit is separate from the batch circuit breaker.

| HTTP | Code | Component | Trigger and handling |
| --- | --- | --- | --- |
| `401` | `LEASE_INVALID` | `oh-egress-proxy` | Invalid Ed25519 signature or expired `exp`. Reject egress and record a security audit event. |
| `402` | `BUDGET_EXHAUSTED` | `oh-egress-proxy` / `CapabilityGateway` | An atomic reservation before a stream or subcall exceeds the balance. Deny the call and emit `BUDGET_ABORTED`. |
| `403` | `FORBIDDEN_ROLE` | `switchTopologyGear` | Reject a gear change requested by a Worker, SpecTester or Reviewer. |
| `403` | `GEAR_NOT_ALLOWED` | `switchTopologyGear` | Reject a target outside `Mandate.allowed_gears`. |
| `403` | `SCOPE_DENIED` | `oh-egress-proxy` / `CapabilityGateway` | Block an unauthorized model, domain, path, capability, Git ref or force push. |
| `403` | `EXPOSURE_CODE_BATCH_DENIED` | `CapabilityGateway` | Reject a `DIRECT_ONLY` or `COMMAND_ONLY` subcall inside `code.batch` and return the failure to the script. |
| `403` | `SANDBOX_TIER_UNAVAILABLE` | `code-batch-local.ts` | The local or edge filesystem sandbox is unavailable or failed its self-test. Refuse `clean_proc` and retain only `monty` and direct capability commands. |
| `403` | `VISIBILITY_WALL_REDACTED` | `StorePort.resolveArtifactSlice` | Deny V2 access to `impl_private` patches, logs, media or handles. Do not return private content. |
| `409` | `FENCING_STALE` | `oh-egress-proxy` / `CapabilityGateway` / `EffectorPort` | Cut traffic immediately for `runFencingToken < active_fencing_token`, `effectorFencingToken != effector_leases.fencing_token` or an expired effector lease. |
| `409` | `NONCE_ALREADY_CONSUMED` | `SurfacePort.verifyCardActionSig` | A card action or forward replan reuses a spent `nonce`. Reject the replay without repeating the effect. |
| `409` | `PRECONDITION_HANDLE_STALE` | `CapabilityGateway` | A mutation uses an old `rev` or a `STALE`, `UNVERIFIED` or `REVOKED` handle. Block the write and include `stale_handles` in the receipt. |
| `409` | `REWIND_BARRIER_CROSSED` | `planDualRewind` / `StorePort` | For locked effects after the target step, any `IN_FLIGHT` blocks even a signed replan. A `SENT` Class C or any `INDETERMINATE` effect requires valid `confirm_forward_replan`. On denial, roll back without writes or nonce consumption. |
| `423` | `EFFECTOR_ACTUATE_LOCKED` | `EffectorPort` | Reject `ACTUATE` or a new lease when `actuate_enabled=false`, probe status is `UNVERIFIED` or `FAULT`, or state is `ESTOP_TOMBSTONE` or `ESTOP_CONFIRMED`. |
| `429` | `SUBCALL_CIRCUIT_BROKEN` | `CapabilityGateway` | When a batch reaches `max_subcalls=40`, `max_same_call_fails=4` or `max_consecutive_errors=8`, terminate the slot and return a short receipt. |
| `500` | `MIGRATION_CHECKSUM_MISMATCH` | `MigrationRunner` | An `APPLIED` checksum differs. Preserve the row. Block core startup with `/readyz=503` or isolate the affected plugin as `DEGRADED_MIGRATION_FAILED`. |
| `503` | `FENCE_AUTHORITY_UNAVAILABLE` | `oh-egress-proxy` / `CapabilityGateway` / `oh node` | The authoritative `StorePort` cannot be reached. Deny egress and new subcalls without falling back to cached authority. |
| `504` | `ESTOP_UNCONFIRMED` | `estop-fastpath.ts` | Phase 1 committed but the driver timed out or did not return `stop_confirmed === true`. Keep the tombstone, both fences and `ESTOP_INTERRUPTED`. Keep the card alert active and allow another stop attempt. |
