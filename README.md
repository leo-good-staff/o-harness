# o-harness

[English](README.md) · [简体中文](README.zh-CN.md) · [Interactive blueprint](https://leo-good-staff.github.io/o-harness/?lang=en)

**A reference architecture for coordinating coding agents across laptops and cloud sandboxes.** One kernel decides who may act, how much a step may spend and what evidence a change needs. Six ports connect it to the outside world.

This repository contains the design and an interactive guide. The runtime, services and `oh` commands are proposals. Open [docs/index.html](docs/index.html) in a browser to explore the simulations offline. No build or account required.

## What & why

Suppose a worker is fixing duplicate invoices. Halfway through a patch its model hits a rate limit. A replacement takes over, then the first worker reconnects. Who owns the files? Which version did the reviewer see? Can an approval for the old patch release the new one?

o-harness tracks the request as a **Task** and each attempt as a **Run**. An immutable **Mandate** limits paths, budget and team structure. A numbered lease grants temporary authority. A cursor pairs the file tree with the conversation at each step. That gives a replacement a place to resume and a reviewer a specific tree to check.

## Core features

### 1. Check every handoff

Eight hooks cover a session from startup through shutdown. Before a tool runs, `PreToolUse` checks the role and path. A worker outside its scope gets exit code 2. At handoff, missing evidence sends the work back.

### 2. Load skills on demand

One `oh` command line exposes tasks, artifacts and reviews. A short skill file tells an agent when to use them. PluginHost checks the SHA-256 digest in `oh-plugins.lock` before loading domain rules, keeping unused tools out of the prompt.

### 3. Keep one task card in sync

A terminal reports explicit status via OSC 7501. Each connected interface updates one card per task in place. After a disconnect, `since_seq` retrieves missing events so a phone can pick up where a desktop left off.

### 4. Change teams without losing ownership

Board queues independent work, Lead coordinates overlapping changes and Swarm convenes a read-only discussion. Only a human or Lead can switch within `allowed_gears`. DRAINING_GEAR finishes the active step, captures a snapshot, advances `gear_epoch` and the fence, then installs new tool rules. On HTTP 429 the quota bridge cools the account and a fresh lease fences out the old worker.

### 5. Release idle compute

Cloud workers hold short leases. Before waiting for human approval, the controller confirms the last snapshot, enters `AWAITING_DECISION` and destroys the sandbox (0-Pod). A Swarm seat waiting for a mention stays PARKED with its workspace intact. Neither wait consumes model tokens.

### 6. Rewind code and conversation together

To fork from step six, stop the old process, restore `shadow_tree_sha` from a separate Git object store and truncate a copy of the transcript to the paired line. Engines without line-based history start a clean session from the tree and a ledger summary.

### 7. Ask an independent team to verify

V1 runs mechanical checks. V2 gives SpecTester only the specification to write tests, such as submitting the same invoice twice. V3 gives a Reviewer from another model family the diff. Disagreements become DissentRecord entries. An unresolved critical finding blocks completion.

### 8. Keep evidence close to the code

Freeze rules and roles (Z1) and verified facts sorted by `memory_id` (Z2) for the Run. Keep timestamps out of this reusable key/value cache prefix. Z3 holds masked history. Z4 takes new messages, stale notices and gear receipts. Tool output over 4 KB moves to `artifact://` with the first and last ten lines and error context left in view.

## Orthogonal architecture

Orthogonal means that changing one decision leaves unrelated decisions alone. Moving from SQLite to PostgreSQL changes the storage adapter. It should leave the rules for approving an invoice patch untouched.

![Six ports around the deterministic kernel](docs/assets/architecture.svg)

**INV-1.** The headless `oh-core` kernel (L0) imports only `contracts`. It receives events, a command and injected time, and returns state plus queued effects. Processes, database drivers, cloud and model SDKs, system clocks and channel-specific fields stay outside.

| Port | Responsibility | Example adapters or clients |
|---|---|---|
| `SurfacePort` | Sync tasks and approvals | WebLedgerHub / oh-ui-tui |
| `RunnerPort` | Select a slot and run a turn | CliHarnessAdapter / HeadlessApiAdapter |
| `SandboxPort` | Isolate files and capture trees | LocalWorktreePtyAdapter / CloudSandboxAdapter |
| `StorePort` | Commit events and budgets | SqliteWalStore / PostgresObjectStore |
| `ContextMemoryPort` | Recheck facts against source | LocalAnchorFts / OpenVikingAnchorStore |
| `VerifierPort` | Dispatch independent checks | LocalCleanroomRunner / EphemeralVerifyPod |

**Three ways to extend it.** A Port defines a replaceable capability. A Bridge translates an external protocol in a separate process, for example a quota service. A Plugin adds skills, roles, hooks or checks. Bridges have timeouts and no direct ledger writes. Extensions cannot widen a Mandate or edit the grader.

**Four proposed repositories** divide trust. `oh-core` owns the headless controller. `oh-sandbox-plane` separates the in-sandbox sidecar from a trusted proxy. `oh-evals` holds independent tests and the locked grader. `oh-deploy-gitops` describes cloud infrastructure. Interfaces and business plugins live in their own repositories.

## Three deployment modes

- **local** — A daemon, SQLite in write-ahead logging mode and separate Git worktrees share a trusted machine. Personal command-line (CLI) OAuth sessions stay there. Worktrees share user privileges, so use trusted code.
- **hybrid-edge** — A local node opens an outbound connection to a cloud controller. With `code_stay_local=true`, the cloud stores conversation events and receipts. Code, large logs, credentials and verification stay on the node. Offline work queues in `WAIT_LOCAL_NODE`. There is no cloud fallback.
- **cloud** — Stateless controllers manage disposable sandboxes with short leases. Model and Git requests pass through a credentialed proxy. Personal OAuth profiles never enter the sandbox.

## Safety, verification & data contracts

**INV-2 & INV-3.** Cloud sandboxes have no long-lived secrets or direct database or object-store access. State reports use mutual TLS. A signed URL authorizes a specific operation on one object for 60 seconds. The sole outbound gateway for model and Git traffic, `oh-egress-proxy`, checks the lease against the authoritative `active_fencing_token`. It rejects stale holders (409) and fails closed if the ledger is unreachable (503). It reserves budget atomically before streaming and settles actual use afterward. Locally, kill the old process group before reusing a worktree.

**INV-4 & INV-7.** Separate the writer, blind test author and reviewer physically. Only facts verified through V1–V3 enter Z2 by default. Each carries AnchorProvenance (file, range, syntax digest and quote) rechecked against `base_sha`. Run `locked_grader.py` on a trusted host or isolated verifier with `evals/` mounted `:ro` and a manifest pinned on the controller.

**INV-5 & INV-6.** Bind an approval to the approver, mandate, tree hash, card revision, single-use nonce and expiry. A changed patch invalidates the old approval. Timeout cancels the Run and refunds the hold. Keep Z1/Z2 frozen even across gear changes. Active snapshots stay pinned. After termination, staging expires in 7 days locally or 14 days in the cloud. Promoted evidence persists. Uncommitted orphans expire after 24 hours.

SQLite and PostgreSQL 16 share a 12-table logical schema. **OH Surface API v1** covers task control and event replay. **OH Quota Bridge API v1** covers slot selection, outcome reporting and pool snapshots. Both are open contracts defined by this framework, with no claim to industry standard status. [Explore the schema and failure paths](https://leo-good-staff.github.io/o-harness/?lang=en#contracts).

## Roadmap & honest trade-offs

1. **Phase 1 · Local foundation.** Build the kernel, CLI, web interface, tool checks, gear changes and paired rewind. Transcript formats vary across engines.
2. **Phase 2 · Independent evidence.** Add clean-room verification, artifact permissions, retention and anchor checks. Blind tests cost additional model calls. Formatting changes can invalidate anchors unnecessarily.
3. **Phase 3 · Cloud isolation.** Build the sidecar, proxy, replicated control plane and 0-Pod approval flow. Warm sandbox startup under 300 ms is a target awaiting load tests. Ledger outages deliberately stop outbound work.

## License

[MIT](LICENSE)
