# o-harness

[简体中文](README.zh-CN.md) · [Interactive architecture guide](https://leo-good-staff.github.io/o-harness/?lang=en)

**Full-Stack Architecture for Production Multi-Agent Engineering (`v1.4`).** Single-process prompt wrappers lose control under concurrent agents, rate limits, privilege sprawl, irreversible external actions, and cloud isolation. `o-harness` separates the system into **five architectural layers plus an isolated clean room**—uniting extensible surfaces and plugins, a deterministic control plane, hook and zero-secret egress governance, isolated execution, a 16-table transactional ledger with source-anchored memory, and ring-fenced verification on one kernel.

| Pillar | What it guarantees |
| --- | --- |
| **01 · One kernel, three runtime profiles** | The same `L0` state machine and contracts drive `local` worktrees, `hybrid-edge` cloud-controlled local nodes (source and logins stay local), and `cloud` zero-secret sandboxes without changing core workflow rules. |
| **02 · Mechanical checks over prompts** | CI import firewalls, `PreToolUse` exit-2 cages, controlled `CodeMode` 4-gate traversal, immutable `Mandate` limits, and authoritative fencing enforce policy in code instead of prompt reminders. |
| **03 · Writer and judge isolated** | V1 zero-token gates, patch-blind V2 `SpecTester` (`403` on private diffs, media, and handles), cross-family V3 `Reviewer`, and `:ro` locked graders certify patches outside the writing tree. |
| **04 · Stable context, rewind barriers & safe effectors** | A four-zone frame freezes `Z1`/`Z2`, emits wall-clock-free `BoundedReceipt`s (`<=4 KB`), seals `MediaRef`s (`<=4` inline variants), guards `Dual Rewind` with 3-class barriers, and isolates exclusive effectors behind generation-bound leases and two-phase out-of-band `E-Stop`. |

![Five layers from interfaces to persistent state with an isolated verification clean room](docs/assets/architecture.svg)

*Figure 1.* Trace ①–⑥ from client intent through dispatch, hook checks, zero-secret lease egress, and snapshot sealing to independent verification. Solid arrows carry requests, dashed arrows show feedback, and rust marks trust checks.

This repository holds the reference design and offline interactive guide. Open `docs/index.html` in a browser (or visit the [hosted guide](https://leo-good-staff.github.io/o-harness/?lang=en)) to inspect nodes and run local simulations. The runtime, services, and `oh` CLI are proposals.

## 01 · Five layers and an isolated clean room

Figure 1 shows the running components and storage backends. The sandbox contains only the scoped worker and its sidecar. The proxy supplies credentials for requests to external model providers and Git remotes (EXT).

| Layer | Pain point solved | Core components & coordination | Enforced invariants |
| --- | --- | --- | --- |
| **01 · Client Surfaces & Extensions** | Channel card JSON and bundled evals couple UI changes to core logic and let plugins edit graders or core tables. | Clients send intent and replay via `since_seq`. The surface gateway (`OH Surface API v1`, 7 endpoints incl. `/estop`) updates one card per Task in place and verifies single-use signed actions (incl. `confirm_forward_replan`). `PluginHost` checks `oh-plugins.lock` (commit + SHA-256) and runs isolated plugin migrations; `oh-evals` stays separate and `:ro`. | **`INV-5`** · One rolling card; signatures bind `principal_id`, `mandate_id`, `tree_hash`, `action_kind`, `barrier_digest?`, `rev`, `nonce`, and `exp`. |
| **02 · Deterministic Control Plane** | Mixing state logic with I/O or wall-clock time breaks replay; dynamic timestamps in receipts or prompts bust KV caches. | Pure `L0 kernel` runs `Mandate`, `DRAINING_GEAR`, `CodeMode` 40/4/8 guards, `StateHandle` freshness, strict total-order `planDualRewind`, and `ESTOP_INTERRUPTED`. `ContextCompiler` builds `Z1–Z4`, trims wall-clock-free `BoundedReceipt`s (`<=4096 B`), projects `<=4` `MediaRef` variants, and buckets telemetry into `Z4`. `apps/daemon` (`oh-controller`) wires 7 ports, injects shared `CapabilityGateway`, and isolates `estop-fastpath.ts`. | **`INV-1`** · L0 imports `contracts` only with injected time. **`INV-6`** · Timestamp-free `Z1`/`Z2` (`Z2` sorted by `memory_id`) and wall-clock-free `BoundedReceipt`s. |
| **03 · Runtime Governance & DMZ Gateway** | Prompt reminders fail; scripts bypass cages or read host secrets; stale workers overwrite newer runs. | Shared `CapabilityGateway` traverses 4 gates serially (`Exposure+Mandate` → exit-2 `PreToolUse` → authoritative fence + pre-stream reserve → `40/4/8` breaker with `parent_call_id`). Local `clean_proc` slots enforce OS sandboxes (`sandbox-exec` / `bwrap+Landlock`, denying `~/.oh` and `~/.ssh`; fails closed `403` to `monty` + 2-op CLI if unavailable). The quota router cools `429` fingerprints. DMZ `oh-egress-proxy` verifies `OH_RUN_LEASE` and `active_fencing_token` (cutting off `E-Stop` bumps with `409`). | **`INV-2`** · Keys stay in proxy memory; OS-sandboxed local slots. **`INV-3`** · Stale fence `409`; lost authority `503 fail-closed`; `SIGKILL` drain on takeover/gear change. **`INV-8`** · Full subcall traversal. |
| **04 · Isolated Execution Plane** | Subprocesses inside the controller die on rolling deploys; direct sandbox DB access widens any breach. | Workers run one scoped step under a short lease. Zero-key Go `oh-sidecar` (≈4 MB) keeps terminals alive with a ring buffer, sends explicit structured terminal status frames (no screen-scraping) over mTLS, bridges bidirectional `RunCodeBatch` + 4B big-endian `JsonChannel` subcalls, and runs `PolicyProcesses` `SIGKILL` drain on policy/gear/fence changes. Large files use 60-second single-object presigned URLs. | **`INV-2`** · No long-lived secrets, direct DB connections, or object-store credentials in sandboxes. |
| **05 · Persistent Ledger, Staging & Memory Backends** | In-memory sessions drop on disconnect; raw media bloats logs; unanchored facts poison refactors; plugin DDL breaks core schemas. | The transactional state ledger spans **16 isomorphic tables** (SQLite WAL or PostgreSQL 16) with explicit `NOT NULL` PKs, cursor-first same-txn `state_handles`, generation-bound `effector_leases`, checksummed `schema_migrations` (`flock` + `BEGIN IMMEDIATE` locally; dedicated-pool `pg_advisory_lock` in cloud), and `plugin_state_records`. `MediaRef` seals magic-byte-verified blobs (`0440`). Anchored memory rechecks `base_sha`. | **`INV-6`** · Outputs `>4 KB` offload to `artifact://` (`wall_s` stays in `host_trace`). **`INV-7`** · Only V1–V3 verified facts enter default `Z2`; plugins cannot run core DDL. |
| **V · Isolated clean room** | Self-grading hides dry-run flags, tautological tests, and same-family blind spots; writable graders invite tampering. | Separate worktree or offline `:ro` pod runs V1 zero-token checks, patch-blind V2 `SpecTester` (`403` on private diffs, media, and handles), and cross-family V3 `Reviewer` filing `DissentRecord` entries. `locked_grader.py` mounts `evals/` `:ro` against control-plane `frozen_manifest.sha256`. | **`INV-4`** · Physical writer/judge split; open P0 blocks `COMPLETED`. **`INV-7`** · Candidate branches cannot supply or alter the grader manifest. |

<a id="orthogonality"></a>

### Why orthogonal: decoupling, three extension tiers, and four repos

All **seven Port interfaces** are defined in `oh-core/packages/contracts`. At startup, `apps/daemon` binds each interface to the adapters for the selected deployment and injects a single shared `CapabilityGateway` into both local and cloud runners. `StorePort` also projects a restricted `PluginStatePort` so external plugins evolve only their own static config and rebuildable cache namespace. Diagrams show running subsystems and physical storage backends only—never `*Port` interface names.

| Port | Layer served | Contract responsibility | Replaceable implementations |
| --- | --- | --- | --- |
| `SurfacePort` | 01 · Interfaces | Normalize requests, verify single-use signed approvals, replay deltas, route out-of-band `E-Stop` | `oh-ui-web`, `oh-ui-chatops`, or `oh-ui-tui` |
| `RunnerPort` | 03 · Runtime governance | Map 8 hooks, select quota slots, run turns via shared `CapabilityGateway` | Coding CLIs (`oh cap`) or headless API (`<=6` primitives) |
| `SandboxPort` | 03/04 · Execution | Isolate workspaces, snapshot tree cursors, host 3-tier `CodeMode` slots & `PolicyProcesses` drain | Local worktree (OS-sandboxed `clean_proc` / `monty`) or cloud `oh-sidecar` |
| `StorePort` (+ `PluginStatePort`) | 05 · Ledger | Commit 16 isomorphic tables, cursor-first `state_handles`, locked rewind txns, checksummed forward migrations | SQLite WAL (`flock`) or PostgreSQL 16 (advisory lock pool) + OSS |
| `ContextMemoryPort` | 05 · Memory | Recheck source anchors against `base_sha` and quarantine mismatches | Local FTS5 or shared anchor index |
| `VerifierPort` | V · Clean room | Run V1–V3 checks and `:ro` locked evaluation outside the writing tree | Isolated worktree or disposable offline pod |
| `EffectorPort` *(v1.4)* | 03/04 · Exclusive targets | Closed `OBSERVE`/`ACTUATE` partition, generation-bound non-deleting leases, plugin-free `emergencyStop` | `NoopEffectorAdapter`, `LocalDeviceEffectorAdapter`, or `RemoteLeasedEffectorAdapter` |

- **Dependency rings**: `0 kernel` → `contracts`; `1 ContextCompiler` → `contracts`; `builtin-kit` (`CapabilityGateway`) → `contracts`; `2 Adapters` → `contracts` (no cross-port internals or local/cloud mixing); `plugin-host` / plugins receive `PluginStatePort` only (zero core DDL); `estop-fastpath.ts` cannot import `RunnerPort`, LLMs, or `plugin-host`; `3 DMZ` → `oh-egress-proxy` (sidecar cannot import proxy code).
- **Three extension tiers**: **Port** swaps internal infrastructure adapters; **Bridge** runs an external process (any language) to translate protocols like quota pools or chat clients with timeout breakers; **Plugin** adds domain skills, roles, hooks, zero-token gates, and isolated migrations pinned by `oh-plugins.lock`.
- **Four proposed repositories**: `oh-core` (headless controller, kernel, CLI), `oh-sandbox-plane` (`oh-sidecar` + `codebatch` + separately deployed `oh-egress-proxy`), `oh-evals` (read-only suites + `locked_grader.py`), and `oh-deploy-gitops` (cloud infra incl. migration `InitContainer`). External UIs, quota bridges, and plugins live outside these four.

[Explore the five-layer walkthrough, blast-radius simulator, and directory trees](https://leo-good-staff.github.io/o-harness/?lang=en#architecture)

## 02 · Three runtime profiles and multi-machine flow

| Profile | Where work executes | On disconnect, gear change, or wait |
| --- | --- | --- |
| `local` | Local daemon manages trusted worktrees, CLI sessions, and OS-sandboxed `clean_proc` / `monty` slots (`403` if OS sandbox unavailable). | `SIGKILL` the old process group and drain `PolicyProcesses` before reusing its tree. |
| `hybrid-edge` | Paired node dials out over `wss://`; source, logins, and local devices stay local. | With `code_stay_local=true`, queue in `WAIT_LOCAL_NODE` until the bound node returns; authority checks fail closed (`503`). |
| `cloud` | Controller issues short leases to disposable sandboxes with bidirectional `RunCodeBatch` mTLS streams. | Restore the sealed cursor and `state_handles` under a new lease and fence; `oh-egress-proxy` stops stale traffic (`409`). |

- **Boundary invariants**: `oh-sidecar` carries no persistent keys (`INV-2`); `oh-egress-proxy` and `CapabilityGateway` verify authoritative `active_fencing_token` (`409` stale / `503` ledger down, `INV-3`); `AWAITING_DECISION` commits `cursors` before `state_handles` in one txn and destroys the sandbox for **0-Pod** waiting while `PARKED` keeps a Swarm seat idle until mentioned (`INV-5`).
- **Staging pointers and TTL**: `shadow_tree_sha` restores files; `artifact://` references role-checked logs, reports, and magic-byte-verified `MediaRef`s (`kind='media'`, `0440` sealed). Both stay pinned while active. After termination, intermediates expire after **7 days** locally or **14 days** in the cloud; uncommitted orphans expire after **24 hours**; promoted evidence persists in `durable/`.

[Open the 26-node multi-machine map and runtime profile simulator](https://leo-good-staff.github.io/o-harness/?lang=en#runtime)

## 03 · Core engineering mechanisms

- **Three-gear collaboration & `DRAINING_GEAR`**: `Board` queues independent work, `Lead` coordinates shared edits, and `Swarm` runs read-only whiteboard discussions with `PARKED` seats. Within `Mandate.allowed_gears`, only a human or `Lead` triggers a switch: drain the active step, `SIGKILL`-drain `PolicyProcesses`, seal `shadow_tree_sha`, emit `GearSwitchReceipt` into `Z4`, advance `gear_epoch` and `active_fencing_token` together, then swap tool rules.
- **8-hook lifecycle bus & three lines of defense**: `session_start` → `turn_start` → `pre_tool_use` → `post_tool_use` → `pre_compact` → `subagent_stop` → `stop` → `session_end`. Authoritative fencing and pre-stream reserve run fail-closed outside `turn_start`. CI (`dependency-cruiser` / `depguard`), exit-2 `PreToolUse` (fail-closed on parser failure), and V1 checks enforce rules mechanically.
- **Dual-track controlled `CodeMode` & 4-gate traversal *(v1.4)***: External CLIs use two verbs (`oh cap search` / `oh cap call`); headless cloud runs stay within `<=6` primitives (`cap.search` + `code.batch`). Three slots isolate compute (`monty`), OS-sandboxed local scripts (`clean_proc`, stripping secret env and denying `~/.oh`/`~/.ssh`), and cloud `oh-sidecar` (`RunCodeBatch` + 4B big-endian `JsonChannel` + `PolicyProcesses`). Every `oh.call` traverses `Exposure+Mandate` → exit-2 `PreToolUse` → authoritative fence + pre-stream reserve → `40/4/8` breaker (`parent_call_id` logged).
- **`BoundedReceipt`, `StateHandle` & 3-class `Dual Rewind` barriers *(v1.4)***: Receipts cap at `<=4096 B` with zero `wall_s` (moved to `host_trace`); `oh artifact read` adds `--tail` and `--grep`. `state_handles` write after `cursors` in the same txn (four freshness states, `409 PRECONDITION_HANDLE_STALE` on stale writes, materialized snapshot on fork). Inside one locked txn (`FOR UPDATE` / `BEGIN IMMEDIATE`), `L0 planDualRewind` rejects any `SENT` Class C or any `IN_FLIGHT`/`INDETERMINATE` with `409 REWIND_BARRIER_CROSSED` (zero writes, `nonce` unconsumed); only single-use `confirm_forward_replan` (`IN_FLIGHT == 0`) forks forward with `IrreversibleEffectNotice`. Class A/B cancel `PENDING` verifying exact `expectedPendingIds` (shortfall rolls back); confirmed `SENT` Class B enqueues reverse-order idempotent compensation.
- **`MediaRef`, exclusive `EffectorPort` & two-phase out-of-band `E-Stop` *(v1.4)***: Zero raw media/Base64 in `events` or JSONL; magic-byte MIME verified, `<=4` active inline variants in `Z4` (evicted to URI + `summary_alt`), `media.crop` on demand, telemetry bucketed into `Z4`. `EffectorPort` partitions 100% of ops into `OBSERVE`/`ACTUATE` (`actuate_enabled: false` default, `UNVERIFIED` locked `423`), binds `effectorFencingToken` + `runFencingToken`, and releases via conditional `expires_at_ms=0` (never `DELETE` row). `/estop` and `oh estop` bypass LLM and all plugins: Phase 1 commits `ESTOP_TOMBSTONE`, bumps both fences, and sets `ESTOP_INTERRUPTED`; Phase 2 calls re-entrant `emergencyStop`, returning `200` only on `stop_confirmed===true` (else `504 ESTOP_UNCONFIRMED`).
- **Checksummed forward migrations & `PluginStatePort` *(v1.4)***: `schema_migrations` tracks `'core'` and case-sensitive `'plugin:<id>'` bound to `oh-plugins.lock`. Startup recomputes `checksum_sha256` without ever overwriting an `APPLIED` row (`500 MIGRATION_CHECKSUM_MISMATCH`); local uses non-symlink `flock` + `BEGIN IMMEDIATE`, cloud uses a dedicated `pg_advisory_lock(hashtext('oh_migrate:' || scope))` pool with Expand-and-Contract. `plugin_state_records` holds cross-task plugin config/caches only; `core` fails closed (`/readyz=503`), while a single failed plugin isolates as `DEGRADED_MIGRATION_FAILED`.
- **Context, memory crystallization & cleanroom**: `Z1`/`Z2` freeze without timestamps (`INV-6`); outputs `>4 KB` offload to `artifact://`; recurring defects promote along note → skill → `:ro` `locked_grader.py` check (`INV-7`); V1–V3 isolate writer and judge (`INV-4`).

[Inspect the hook bus, four v1.4 mechanisms, and three defenses](https://leo-good-staff.github.io/o-harness/?lang=en#capabilities)

## 04 · Data model, state machine, and open contracts

- **16 isomorphic tables** shared by SQLite WAL and PostgreSQL 16 (explicit `NOT NULL` PKs): `tasks`, `mandates`, `edge_nodes`, `runs`, `events` (`parent_call_id`), `outbox_effects` (`reversibility_class`, `compensate_op_json`), `leases`, `budget_ledger`, `cursors`, `artifacts` (`kind='media'`, `media_type`, `summary_alt`), `memory_anchors`, `dissent_records`, **`state_handles`** (FK to `cursors`), **`effector_leases`**, **`schema_migrations`** (`substr(scope,1,7)='plugin:' AND length(scope)>7`), and **`plugin_state_records`**.
- **State machine alignment**: `CREATED → LEASED → RUNNING → VERIFYING → COMPLETED`. `AWAITING_DECISION` resumes `RUNNING` on valid approval or moves to `CANCELLED` on timeout (no direct `AWAITING_DECISION → COMPLETED` edge). Any nonterminal state can enter `REWINDING` via `planDualRewind`; Phase 1 out-of-band `E-Stop` immediately locks the Run in terminal **`ESTOP_INTERRUPTED`**.
- **Two internal open contracts** (defined by `o-harness`, not external industry standards): **OH Surface API v1** (**7 endpoints**, incl. `POST /v1/surface/effectors/{effector_id}/estop`) plus `oh cap/estop/migrate` CLI commands, and **OH Quota Bridge API v1** (`selectSlot`, `reportOutcome`, `getPoolSnapshot`).
- **7 × 8 visibility wall** (`V2 SpecTester` gets `403` on `impl_private`, `media`, `state_handles`, and `swarm_board`), **17 deterministic error codes** (`401`–`504`), and **12 interactive message flows** covering admission through `CodeMode` subcalls, out-of-band `E-Stop` / 3-class barriers, and dual-mode forward migrations.

[Explore the state machine, 16-table SQL, APIs, visibility matrix, and 12 flows](https://leo-good-staff.github.io/o-harness/?lang=en#contracts)

## 05 · Roadmap, comparison, and trade-offs

1. **Phase 1 — Local 16-table core & barriers**: Ship `schema_migrations` + `PluginStatePort` on day one, 16-table `SqliteWalStore`, `BoundedReceipt` + `StateHandle` + 3-class `Dual Rewind`, 2-op `oh cap` 4-gate traversal, `DRAINING_GEAR`, and `NoopEffectorAdapter`.
2. **Phase 2 — Cleanroom, `MediaRef` & anchors**: Add patch-blind V2 testing, cross-family V3 `Reviewer`, magic-byte `MediaRef` (`<=4` variants, `media.crop`), the 7×8 visibility wall, and AST-normalized `AnchorProvenance` staleness checks.
3. **Phase 3 — Cloud zero-secret sandboxes & live effectors**: Deliver `oh-sandbox-plane` (4B `JsonChannel`, `PolicyProcesses`, optional `monty`, `oh-egress-proxy`), PG advisory-lock `InitContainer`, real `EffectorPort` adapters, and mobile out-of-band `E-Stop`.

| Approach | Control & handoff | Enforcement & isolation | Context & memory | Best fit & cost |
| --- | --- | --- | --- | --- |
| Single CLI wrapper | Local session owns files/chat; manual snapshot | Prompts + OS permissions | Single chat; lossy compaction | Fast solo edits; fragile under concurrency |
| Graph orchestration SDK | In-process DAG/state graph | App-coded guards; shared keys/DB | User-managed prompts & caching | Bespoke flows; DIY leases, rewind, cleanroom |
| Cloud monolith agent | Hosted queue, session, and container | Shared repo/trust domain for grader | Managed vector store without `base_sha` check | Turnkey cloud UX; weaker local-only control |
| **`o-harness` v1.4** | 5 layers, 7 ports, 16 tables bind Mandate, lease, dual fence, cursor & handles | CI + exit-2 hooks + 4-gate `CodeMode` + 3-class rewind + V1–V3 + `:ro` grader + DMZ proxy + OOB `E-Stop` | `Z1`/`Z2` frozen prefix, zero-`wall_s` receipts, `MediaRef`, `AnchorProvenance` | Auditable multi-agent engineering; extra verify calls, fail-closed stops & 2-release schema cleanup |

**Honest trade-offs**: Full V1–V3 runs add roughly 1.3–1.5× token overhead (risk-tiered to skip V2 on minor edits). Ledger outages halt cloud egress and subcalls (`503`) rather than allowing stale writes. `code_stay_local` waits for offline nodes. Undeclared external effects default fail-closed to Class C (`IRREVERSIBLE_BARRIER`). Sending an `E-Stop` command does not guarantee physical de-energization until `stop_confirmed===true`. Expand-and-Contract retains old columns for one extra release cycle. All latency and cost numbers remain unmeasured targets.

[Read the full comparison and searchable glossary](https://leo-good-staff.github.io/o-harness/?lang=en#roadmap) · [MIT license](LICENSE)
