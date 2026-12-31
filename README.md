# o-harness

Running one coding agent is easy, but several can collide on a branch, leak keys, or weaken tests to pass their own patches.

**o-harness** gives Claude Code, Codex, and hosted models a shared runtime with separate workspaces, permissions enforced in code, and independent blind tests on your laptop, a cloud-managed local node, or a cloud sandbox that holds no keys.

> [!NOTE]
> **Architecture Preview** · This repo contains a reference design and an offline simulator.
> The runtime and `oh` command line are proposed. The transcripts below are examples.
>
> [Interactive guide](https://leo-good-staff.github.io/o-harness/?lang=en) · [Formal specification](docs/spec.md) · [简体中文](README.zh-CN.md)

## What a run looks like

A payment provider retries a webhook. Your sequential retry test passes, but two deliveries can arrive at the same time.

```console
$ oh run "Fix duplicate invoice charge on webhook retry" --paths "src/billing/**" --budget 5.00
  run       bill-42 · $5.00 limit
  workspace own Git worktree · short lease
  writer    add a lookup before charging
  denied    write evals/retry.ts · exit 2
  verify    clean room · fresh checkout
  V1 ✓      static checks + existing tests
  V2 ✗      blind test · concurrent retries
            expected 1 charge, got 2
  writer    use invoice ID for idempotency
  verify    rerun on a fresh checkout
  V1 ✓ · V2 ✓ · V3 cross-family review ✓
  complete  one charge for two deliveries
```

A second agent writes a test from the requirement without seeing the patch.
An independent runner tries it against the candidate.
The writer gets the failing case and can change only the billing code.

### Three controls worth knowing

```text
oh cap search "invoice"              # find a tool
oh cap call <id> --json <args>       # call it with the current permissions
oh rewind <run> --to 6               # restore the files and conversation
oh estop <target> --reason "drift"   # cut access and request a stop
```

- **Tools.** Discover a tool when you need it. Every call inside a batch script goes through the same checks.
- **Rewind.** Start again at step six. A payment already sent to the bank blocks a rewind across that step.
- **Emergency stop.** The operator can reach the device or test environment directly, even when the model is stuck.

[Step through the message flows](https://leo-good-staff.github.io/o-harness/?lang=en#contracts)

## How it fits together

![Follow a task from the client through a sandbox to independent verification](docs/assets/architecture.svg)

### Turn & Run lifecycle

```text
task admitted  · freeze paths, permissions and budget
workspace leased
  turn loop
    build the prompt from the task and recent results
    ask the agent for its next action
    check each tool call through hooks + tool gateway
    execute in the workspace and save a checkpoint
    if approval is needed, pause for a human and resume
    if more work remains, take another turn
  clean-room verify  · choose checks by risk
    V1 -> blind V2 -> cross-model V3  (billing change)
    if a check fails, return evidence to the turn loop
  complete when the required checks pass and blockers clear
```

1. **Clients** send a task and keep the same approval card up to date across screens.
2. **The controller** decides who can work next and how much they can spend.
3. **Hooks and the gateway** check file access, tool calls, and the remaining budget before work starts.
4. **The worker** runs the coding tool in its own worktree or sandbox.
5. **Storage** keeps the files, conversation, and receipts together so another worker can resume.

**The clean room** sits outside all five layers. It checks a frozen copy using tests the writer cannot edit.

The prompt starts with the same rules and verified facts on every turn so the model can reuse cached input.
Tool output over 4 KB goes to storage.
The model sees a summary and relevant error lines, and can ask for more.

[Inspect the diagram and try a change](https://leo-good-staff.github.io/o-harness/?lang=en#architecture)

## Run anywhere

Choose where the code runs before assigning a job. The same task rules apply in all three modes.

| Mode | Where the code runs | Where credentials live | When work pauses |
| --- | --- | --- | --- |
| `local` | Git worktree on your machine | Your local CLI session | Resume from the last checkpoint |
| `hybrid-edge` | Your laptop, scheduled from the cloud | Source and CLI sign-in stay local | Close the lid and the job waits for that laptop |
| `cloud` | Disposable sandbox without keys | An outbound proxy adds credentials in memory | The sandbox is destroyed while approval is pending |

With `oh node join`, your laptop opens the connection to the controller.
You can approve from your phone without opening an inbound port on the laptop.

[Simulate a disconnect or approval](https://leo-good-staff.github.io/o-harness/?lang=en#runtime)

## Where new behavior goes

Start with the change you want to make. The names below refer to the proposed repositories and interfaces.

| Goal | Where it plugs in |
| --- | --- |
| Add a coding CLI | Implement `RunnerPort` to start turns and map tool events. |
| Swap a local worktree for a cloud sandbox | Implement `SandboxPort` to allocate, snapshot, and release it. |
| Approve from Web, ChatOps, or a terminal UI | Connect a client to the Surface API through `SurfacePort`. |
| Add a project check or domain skill | Package an `oh-plugin-*` extension and pin its version. |
| Protect a device or shared test environment | Use `EffectorPort` for exclusive access and emergency stops. |
| Connect a model quota pool | Supply a quota bridge for the runner to pick an account. |
| Add a read-only benchmark | Put the suite in `oh-evals` and run it through `VerifierPort`. |

For example, adding an approval button to a chat client changes how the decision gets to the controller.
The worker, its workspace, and the tests stay the same.

[Browse the four proposed repositories](https://leo-good-staff.github.io/o-harness/?lang=en#repo)

## Trade-offs & roadmap

- **Verification costs tokens.** The design estimates 1.3–1.5× token overhead for all three checks. Minor changes can skip blind testing.
- **An outage can stop work.** If the ledger goes offline, new calls wait until the runtime can confirm the worker still has permission.
- **Some actions stick.** Restoring files cannot refund a payment. A human must approve a new plan that accounts for it.
- **A stop request needs confirmation.** Access is cut first. The alert stays on until the device confirms it has stopped.

### Planned releases

1. **Local first.** Run isolated worktrees, check tools, and rewind a session.
2. **Independent verification.** Add blind tests, cross-family review, and reusable evidence linked to source.
3. **Cloud and devices.** Add disposable sandboxes, remote execution, and emergency stops for physical equipment.

You can explore the design offline today by opening [the guide](docs/index.html) in your browser.

[Interactive architecture](https://leo-good-staff.github.io/o-harness/?lang=en#architecture) · [Formal specification](docs/spec.md) · [MIT license](LICENSE)
