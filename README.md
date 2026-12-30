# o-harness

[简体中文](README.zh-CN.md) · [Interactive architecture guide](https://leo-good-staff.github.io/o-harness/?lang=en)

**Full-Stack Architecture for Production Multi-Agent Engineering.** Single-process prompt wrappers lose control under concurrent agents, rate limits, privilege sprawl, and cloud isolation. `o-harness` separates the system into **five architectural layers plus an isolated clean room**—uniting extensible surfaces and plugins, a deterministic control plane, hook and zero-secret egress governance, isolated execution, transactional ledger and source-anchored memory, and ring-fenced verification on one kernel.

| Pillar | What it guarantees |
| --- | --- |
| **01 · One kernel, three runtime profiles** | The same `L0` state machine and contracts drive `local` worktrees, `hybrid-edge` cloud-controlled local nodes (source and logins stay local), and `cloud` zero-secret sandboxes without changing core workflow rules. |
| **02 · Mechanical checks over prompts** | CI import firewalls, `PreToolUse` exit-2 cages, V1 checks, immutable `Mandate` limits, and authoritative fencing enforce policy in code instead of relying on prompt reminders. |
| **03 · Writer and judge isolated** | V1 zero-token gates, patch-blind V2 `SpecTester` (`403` on private diffs), cross-family V3 `Reviewer`, and `:ro` locked graders certify patches outside the writing tree. |
| **04 · Stable context & anchored memory** | A four-zone frame freezes `Z1`/`Z2` for KV-cache hits and offloads outputs over 4 KB to `artifact://`; facts carry `AnchorProvenance` and recheck `base_sha` at startup. |

![Five layers from interfaces to persistent state with an isolated verification clean room](docs/assets/architecture.svg)

*Figure 1.* Trace ①–⑥ from client intent through dispatch, hook checks, zero-secret lease egress, and snapshot sealing to independent verification. Solid arrows carry requests, dashed arrows show feedback, and rust marks trust checks.

This repository holds the reference design and offline interactive guide. Open `docs/index.html` in a browser (or visit the [hosted guide](https://leo-good-staff.github.io/o-harness/?lang=en)) to inspect nodes and run local simulations. The runtime, services, and `oh` CLI are proposals.

## 01 · Five layers and an isolated clean room

Figure 1 shows the running components and storage backends. The sandbox contains only the scoped worker and its sidecar. The proxy supplies credentials for requests to external model providers and Git remotes (EXT).

| Layer | Pain point solved | Core components & coordination | Enforced invariants |
| --- | --- | --- | --- |
| **01 · Client Surfaces & Extensions** | Channel card JSON and bundled evals couple UI changes to core logic and let plugins edit graders. | Clients send intent and replay via `since_seq`. The surface and session gateway (`OH Surface API v1`) updates one card per Task in place and verifies signatures. `PluginHost` checks `oh-plugins.lock` (commit + SHA-256); `oh-evals` stays separate and `:ro`. | **`INV-5`** · One rolling card; signatures bind `principal_id`, `mandate_id`, `tree_hash`, `rev`, `nonce`, and `exp`. |
| **02 · Deterministic Control Plane** | Mixing state logic with I/O or wall-clock time breaks replay; timestamps in system prompts bust KV caches. | Pure `L0 kernel` maps events + command + injected clock to next state and `outbox_effects`. `ContextCompiler` compiles `Z1–Z4` (frozen `Z1`/`Z2`, masked `Z3`, delta `Z4`) and offloads `>4 KB` outputs. `apps/daemon` (`oh-controller`) is the sole composition root. | **`INV-1`** · L0 imports `contracts` only with injected time. **`INV-6`** · Timestamp-free `Z1`/`Z2` (only `Z2` sorted by `memory_id`); excerpts keep head/tail 10 lines + errors. |
| **03 · Runtime Governance & DMZ Gateway** | Prompt reminders cannot stop bad paths; container API keys leak via injection; stale workers overwrite newer runs. | The hook bus unifies 8 lifecycle hooks (`pre_tool_use` exits 2). On HTTP `429`, the quota router cools down the affected account and selects another. The workspace and snapshot manager allocates isolated trees and restores cursors. DMZ `oh-egress-proxy` checks `OH_RUN_LEASE` against `active_fencing_token`, reserves funds before streaming, injects scoped keys, and settles actual usage. | **`INV-2`** · Keys stay in proxy memory. **`INV-3`** · Stale fence returns `409`; lost authority fails closed with `503`; local takeover `SIGKILL`s the old process group. |
| **04 · Isolated Execution Plane** | Subprocesses inside the controller die on rolling deploys; direct sandbox DB access widens any breach. | Workers run one scoped step under a short lease. Zero-key Go `oh-sidecar` (≈4 MB) keeps terminals alive across restarts with a ring buffer, sends explicit structured terminal status frames (no screen-scraping) over mTLS, and uses 60-second single-object presigned URLs. Model/Git egress uses `oh-egress-proxy` only. | **`INV-2`** · No long-lived secrets, direct DB connections, or object-store credentials in sandboxes. |
| **05 · Persistent Ledger, Staging & Memory Backends** | In-memory sessions drop on disconnect; huge logs fill prompts; unanchored vector facts poison refactors. | The transactional state ledger (SQLite WAL or PostgreSQL 16) commits versions, ordered `events`, idempotent `outbox_effects`, and budget rows in one ACID transaction across 12 tables. `shadow_tree_sha` restores files without touching the user's Git index; `artifact://` stores role-checked evidence. The anchored memory store tracks `AnchorProvenance` and rechecks `base_sha`. | **`INV-6`** · Outputs `>4 KB` offload to `artifact://` with head/tail 10 lines and error context kept (active-pointer pinning is a staging retention rule). **`INV-7`** · Only V1–V3 verified facts enter default `Z2`; mismatches mark `STALE_NEEDS_REVERIFY`. |
| **V · Isolated clean room** | Self-grading hides dry-run flags, tautological tests, and same-family blind spots; writable graders invite tampering. | Separate worktree or offline `:ro` pod runs V1 zero-token checks, patch-blind V2 `SpecTester` (`403` on private diffs), and cross-family V3 `Reviewer` filing `DissentRecord` entries. `locked_grader.py` mounts `evals/` `:ro` against control-plane `frozen_manifest.sha256`. | **`INV-4`** · Physical writer/judge split; open P0 blocks `COMPLETED`. **`INV-7`** · Candidate branches cannot supply or alter the grader manifest. |

<a id="orthogonality"></a>

### Why orthogonal: decoupling, three extension tiers, and four repos

All six Port interfaces are defined in the control plane’s `oh-core/packages/contracts`. At startup, `apps/daemon` binds each interface to the implementation for the selected deployment. For example, `SandboxPort` connects to a local worktree or cloud sandbox in layer 4, and `StorePort` connects to a SQLite WAL or PostgreSQL 16 ledger in layer 5. These code contracts let the kernel keep the same rules when a backend changes. The diagrams show the running subsystems and storage backends.

| Port | Layer served | Contract responsibility | Replaceable implementations |
| --- | --- | --- | --- |
| `SurfacePort` | 01 · Interfaces | Normalize requests, verify signed approvals, replay deltas | `oh-ui-web` or `oh-ui-chatops` |
| `RunnerPort` | 03 · Runtime governance | Map 8 hooks, select quota slots, run turns | Coding CLIs or headless API |
| `SandboxPort` | 03/04 · Execution | Isolate workspaces and snapshot tree cursors | Local worktree or cloud sandbox |
| `StorePort` | 05 · Ledger | Commit events, outbox effects, and reservations | SQLite WAL or PostgreSQL 16 |
| `ContextMemoryPort` | 05 · Memory | Recheck source anchors against `base_sha` | Local search or shared index |
| `VerifierPort` | V · Clean room | Run V1–V3 checks outside the writing tree | Isolated worktree or disposable pod |

- **Four dependency rings**: `0 kernel` → `contracts`; `1 ContextCompiler` → `contracts`; `2 Adapters` → `contracts` (no cross-port internals or local/cloud mixing); `3 DMZ` → `oh-egress-proxy` (sidecar cannot import proxy code).
- **Three extension tiers**: **Port** swaps internal infrastructure adapters; **Bridge** runs an external process (any language) to translate protocols like quota pools or chat clients with timeout breakers; **Plugin** adds domain skills, roles, hooks, and zero-token gates pinned by `oh-plugins.lock`.
- **Four proposed repositories**: `oh-core` (headless controller, kernel, CLI), `oh-sandbox-plane` (`oh-sidecar` + separately deployed `oh-egress-proxy`), `oh-evals` (read-only suites + `locked_grader.py`), and `oh-deploy-gitops` (cloud infra). External UIs, quota bridges, and plugins live outside these four.

[Explore the five-layer walkthrough, blast-radius simulator, and directory trees](https://leo-good-staff.github.io/o-harness/?lang=en#architecture)

## 02 · Three runtime profiles and multi-machine flow

| Profile | Where work executes | On disconnect or wait |
| --- | --- | --- |
| `local` | Local daemon manages trusted worktrees and CLI sessions. | `SIGKILL` the old process group before reusing its tree. |
| `hybrid-edge` | Paired node dials out over `wss://`; source and personal logins stay local. | With `code_stay_local=true`, queue in `WAIT_LOCAL_NODE` until the bound node returns. |
| `cloud` | Controller issues short leases to disposable sandboxes. | Restore the sealed cursor under a new lease and fence. |

- **Boundary invariants**: `oh-sidecar` carries no persistent keys (`INV-2`); `oh-egress-proxy` verifies authoritative `active_fencing_token` (`409` stale / `503` ledger down, `INV-3`); `AWAITING_DECISION` seals the final cursor and destroys the sandbox for **0-Pod** waiting while `PARKED` keeps a Swarm seat idle until mentioned (`INV-5`).
- **Staging pointers and TTL**: `shadow_tree_sha` restores files; `artifact://` references role-checked evidence. Both stay pinned while active. After termination, intermediates expire after **7 days** locally or **14 days** in the cloud; uncommitted orphans expire after **24 hours**; promoted evidence persists in `durable/`.

[Open the 26-node multi-machine map and runtime profile simulator](https://leo-good-staff.github.io/o-harness/?lang=en#runtime)

## 03 · Core engineering mechanisms

- **Three-gear collaboration & `DRAINING_GEAR`**: `Board` queues independent work, `Lead` coordinates shared edits, and `Swarm` runs read-only whiteboard discussions with `PARKED` seats. Within `Mandate.allowed_gears`, only a human or `Lead` triggers a switch: drain the active step, seal `shadow_tree_sha`, emit `GearSwitchReceipt` into `Z4`, advance `gear_epoch` and `active_fencing_token` together, then swap tool rules.
- **8-hook lifecycle bus & three lines of defense**: `session_start` → `turn_start` → `pre_tool_use` → `post_tool_use` → `pre_compact` → `subagent_stop` → `stop` → `session_end`. CI (`dependency-cruiser` / `depguard`) stops forbidden imports at build time; `PreToolUse` denies unauthorized actions with exit code 2 (including parser failure); V1 checks diffs, secrets, bypass flags, and native tests at handoff.
- **Shadow Git & `Dual Rewind`**: Snapshots live in a separate object store (`alternates` + temp `GIT_INDEX_FILE`), leaving `HEAD` and the developer's index untouched. Rewinding stops the old worker, restores `shadow_tree_sha`, and cuts a transcript copy at the paired line (or restarts from tree + ledger summary if line-addressing is unavailable).
- **Context, memory crystallization & cleanroom**: `Z1`/`Z2` freeze without timestamps (`INV-6`); outputs `>4 KB` offload to `artifact://`. Recurring defects promote along note → skill → zero-token check gated by `:ro` `locked_grader.py` (`INV-7`). V1–V3 isolate writer and judge (`INV-4`).

[Inspect the hook bus, three defenses, and mechanism details](https://leo-good-staff.github.io/o-harness/?lang=en#capabilities)

## 04 · Data model, state machine, and open contracts

- **12 isomorphic tables** shared by SQLite WAL and PostgreSQL 16 (`edge_nodes`, `tasks`, `mandates`, `runs`, `events`, `outbox_effects`, `leases`, `budget_ledger`, `cursors`, `artifacts`, `memory_anchors`, `dissent_records`). `runs.target_node_id` references `edge_nodes.node_id` so device-bound attempts survive reconnects.
- **State machine alignment**: `CREATED → LEASED → RUNNING → VERIFYING → COMPLETED`. `AWAITING_DECISION` resumes `RUNNING` on valid approval or moves to `CANCELLED` (with refund) on timeout; there is no direct `AWAITING_DECISION → COMPLETED` edge. Any nonterminal state can `REWINDING` to restore or fork a Run.
- **Two internal open contracts** (defined by `o-harness`, not external industry standards): **OH Surface API v1** (6 control & `since_seq` replay endpoints) and **OH Quota Bridge API v1** (`selectSlot`, `reportOutcome`, `getPoolSnapshot` with `passthrough`, `static-rr`, `external-http`, `external-stdio`).
- **7 × 6 visibility wall** (blocking `V2 SpecTester` with `403` on `impl_private` and `swarm_board`) and **9 logical message flows** covering admission through cloud-controlled local nodes.

[Explore the state machine, 12-table SQL, APIs, visibility matrix, and 9 flows](https://leo-good-staff.github.io/o-harness/?lang=en#contracts)

## 05 · Roadmap, comparison, and trade-offs

1. **Local execution**: Build `L0` and `oh` CLI; prove paired `Dual Rewind` across gear switches without altering the user's Git index.
2. **Verification & anchors**: Validate patch-blind V2 testing, role-scoped `artifact://` reads, and AST anchor staleness under formatting churn.
3. **Cloud isolation**: Stress-test `oh-egress-proxy` fail-closed `503`, concurrent budget reservations, and 0-Pod recovery latency.

| Approach | Control & handoff | Enforcement & isolation | Context & memory | Best fit & cost |
| --- | --- | --- | --- | --- |
| Single CLI wrapper | Local session owns files/chat; manual snapshot | Prompts + OS permissions | Single chat; lossy compaction | Fast solo edits; fragile under concurrency |
| Graph orchestration SDK | In-process DAG/state graph | App-coded guards; shared keys/DB | User-managed prompts & caching | Bespoke flows; DIY leases, rewind, cleanroom |
| Cloud monolith agent | Hosted queue, session, and container | Shared repo/trust domain for grader | Managed vector store without `base_sha` check | Turnkey cloud UX; weaker local-only control |
| **`o-harness`** | 5 layers bind Mandate, lease, fence, paired cursor | CI + exit-2 hooks + V1–V3 + `:ro` grader + DMZ proxy | `Z1`/`Z2` frozen prefix, `artifact://`, `AnchorProvenance` | Auditable multi-agent engineering; extra verify calls & fail-closed stops |

**Honest trade-offs**: Full V1–V3 runs add roughly 1.3–1.5× token overhead (risk-tiered to skip V2 on minor edits). Ledger outages halt cloud egress (`503`) rather than permitting stale writes. `code_stay_local` waits for offline nodes to return. Formatting churn may raise false anchor staleness until measured. All latency and cost numbers remain unmeasured targets.

[Read the full comparison and searchable glossary](https://leo-good-staff.github.io/o-harness/?lang=en#roadmap) · [MIT license](LICENSE)
