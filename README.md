# o-harness

[简体中文](README.zh-CN.md) · [Interactive architecture guide](https://leo-good-staff.github.io/o-harness/?lang=en)

**A reference architecture for handing work between coding agents.** When a worker disconnects, its replacement needs two things. A numbered lease establishes who may act. A cursor pairs a snapshot of the files with the corresponding point in the conversation, so the replacement can resume a coherent step.

![Five layers from client to ledger with a separate verification environment](docs/assets/architecture.svg)

*Figure 1.* Follow ①–⑥ from the client request through dispatch, tool checks, authorized access and snapshot capture to independent verification. Solid arrows carry requests, dashed arrows show feedback and rust marks trust checks.

This repository contains the design and an offline guide. Open `docs/index.html` in a browser to inspect the nodes and try the simulations. The runtime, services and `oh` commands are proposals.

## 01 · Orthogonal architecture

A database migration should leave the rules for approving a change intact. The L0 kernel decides which actions are allowed. Six peer ports let the host carry them out without coupling one adapter to another.

**INV-1.** L0 imports only `contracts`. Given the same event history, command and injected time, it produces the same state and list of pending effects. Processes, database drivers, cloud and model SDKs, the system clock and channel-specific fields stay outside.

| Port | Decision it carries out | Replaceable implementations |
| --- | --- | --- |
| `SurfacePort` | Deliver task updates and collect decisions | `oh-ui-web` or `oh-ui-chatops` |
| `RunnerPort` | Select a quota slot and start a turn | Coding CLIs or a headless API |
| `SandboxPort` | Isolate a workspace and snapshot its tree | Local worktree or cloud sandbox |
| `StorePort` | Commit events, effects and reservations | SQLite WAL or PostgreSQL 16 |
| `ContextMemoryPort` | Recheck facts against the source | Local search or shared index |
| `VerifierPort` | Evaluate the sealed tree independently | Isolated worktree or disposable pod |

The four dependency rings separate the kernel, the context compiler, the six ports and the external egress proxy. A **port** specifies a capability. A **bridge** translates an external protocol, such as the quota service. A **plugin** adds domain skills, roles or checks after the host verifies its digest against `oh-plugins.lock`.

The proposed repositories follow trust boundaries. `oh-core` owns the controller. `oh-sandbox-plane` builds the sidecar and a separately deployed proxy. `oh-evals` holds independent tests and the grader. `oh-deploy-gitops` defines cloud infrastructure. The [change simulator and directory trees](https://leo-good-staff.github.io/o-harness/?lang=en#architecture) show where each kind of change belongs.

## 02 · Four capability domains

### Tool policy

Eight hooks span startup, each turn, tool calls, compaction, handoff and shutdown. Three checks address different failure points. Continuous integration rejects forbidden imports. `PreToolUse` blocks unauthorized actions with exit code 2. At handoff, V1 inspects the actual diff and runs native tests independently.

### Team coordination

Board queues independent work, Lead coordinates shared edits and Swarm supports read-only discussion. A human or Lead can request a gear allowed by the Mandate. `DRAINING_GEAR` finishes the current step, records a receipt in Z4, advances `gear_epoch` and the fence, then replaces the tool rules.

### Context and memory

**INV-6.** Z1 freezes rules and roles. Z2 freezes verified facts ordered by `memory_id` for one Run. Neither prefix includes timestamps. Z3 masks old observations and Z4 receives new messages and stale notices. Tool output over 4 KB moves to `artifact://`, leaving the first and last ten lines and error context in view.

**INV-7.** A fact qualifies for default Z2 only after V1–V3 verification. Its `AnchorProvenance` records a file, range, syntax digest and quote. At startup the host rechecks the anchor against `base_sha` and marks mismatches `STALE_NEEDS_REVERIFY`.

### Independent verification

**INV-4.** The writer and verifiers work in physically separate environments. After V1, the V2 SpecTester sees only the specification and writes tests that run offline against the candidate. A V3 Reviewer from a different model family examines the diff. Disagreements become `DissentRecord` entries. An open P0 blocks completion.

A trusted host or isolated verification pod runs `locked_grader.py` with `evals/` mounted `:ro`. The controller pins `frozen_manifest.sha256` outside the candidate branch. File mode `0444` alone cannot protect the grading baseline.

## 03 · Three runtime profiles

| Profile | Where work happens | What happens on interruption |
| --- | --- | --- |
| `local` | A daemon coordinates trusted worktrees and local CLI sessions. | Kill the old process group before reusing its tree. |
| `hybrid-edge` | A paired node dials out to the controller. Source and personal credentials remain local. | With `code_stay_local=true`, queue in `WAIT_LOCAL_NODE` until the bound device returns. |
| `cloud` | A controller issues short leases to disposable sandboxes. | Restore the sealed cursor under a new lease. |

**INV-2.** A cloud sandbox holds no long-lived keys and has no direct database or object store access. The sidecar reports over mutual TLS. The controller can authorize a single object for 60 seconds with a signed URL. Model and Git traffic goes through `oh-egress-proxy`.

**INV-3.** The proxy verifies the signed lease against the authoritative `active_fencing_token`. A stale lease returns 409. Loss of the authoritative ledger fails closed with 503. The proxy reserves funds atomically before streaming and settles actual usage afterward.

**INV-5.** Each channel updates one card per Task in place. A signed decision binds the approver, Mandate, tree hash, revision, single-use nonce and expiry. For `AWAITING_DECISION` the controller commits the last cursor before destroying the sandbox. This 0-Pod wait ends on approval or expires with cancellation and a refund. A `PARKED` Swarm seat retains its workspace until mentioned.

## 04 · Data and contracts

One Task may have several Runs. The immutable Mandate limits paths, gears and spending. SQLite and PostgreSQL 16 share 12 logical tables. `runs.target_node_id` references `edge_nodes.node_id`, so a device-bound attempt retains its destination across reconnects.

`shadow_tree_sha` restores files. `artifact://` identifies evidence subject to role checks. Both remain pinned during active work. After termination, intermediate objects expire after 7 days locally or 14 days in the cloud. Uncommitted orphans expire after 24 hours. Explicitly promoted evidence persists.

**OH Surface API v1** defines task control and event replay via `since_seq`. **OH Quota Bridge API v1** defines slot selection, outcome reporting and pool snapshots. Both are open contracts defined internally by o-harness. Neither is an industry standard. [Explore the state machine, SQL and nine message flows](https://leo-good-staff.github.io/o-harness/?lang=en#contracts).

## 05 · Roadmap and trade-offs

1. **Local replay.** Demonstrate paired rewind across engines. Where a transcript cannot be cut by line, restart from the tree and a ledger summary.
2. **Evidence quality.** Measure the cost of blind tests and how often formatting alone invalidates a source anchor.
3. **Cloud isolation.** Test concurrent reservations, controller outages and restoration from a sealed cursor. The design trades availability for a hard stop when authority cannot be verified.

[Comparison and glossary](https://leo-good-staff.github.io/o-harness/?lang=en#roadmap) · [MIT license](LICENSE)
