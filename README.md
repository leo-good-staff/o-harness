# o-harness

Two coding agents on one branch can overwrite each other’s work. An agent that writes both the patch and the tests can miss the same edge case twice.

**o-harness** gives each agent a separate workspace and limits which files it can change. For high-risk changes, a second agent writes tests from the requirements without seeing the patch.

> [!NOTE]
> **Architecture Preview** · Explore the design and offline simulator here. The runtime and `oh` CLI are still in design, so the transcript below is simulated.
> Full verification is estimated to use 1.3–1.5× as many tokens.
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
  verify    fresh checkout in a separate workspace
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

### Common commands

```text
oh tool search "invoice"                # find a tool
oh tool call <tool_id> --json <args>    # use it with current permissions
oh rewind <run> --to 6                  # restore files and conversation
oh emergency-stop <target> --reason "drift"  # revoke access and request a stop
```

Each tool call inside a script gets its own permission and budget checks. If the bank has already received an irreversible payment request, the runtime blocks a rewind past that step.

An operator can request an emergency stop even if the model hangs. The device must confirm it has stopped before the alert clears.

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
    check arguments, permissions and budget before each tool call
    execute in the workspace and save a checkpoint
    if approval is needed, pause for a human and resume
    if more work remains, take another turn
  verify in isolation  · choose checks by risk
    V1 -> blind V2 -> cross-model V3  (billing change)
    if a check fails, return evidence to the turn loop
  complete when the required checks pass and blockers clear
```

1. **Clients** send a task and keep the same approval card up to date across screens.
2. **The controller** decides who can work next and how much they can spend.
3. **Hooks and the tool runner** check file access, tool calls, and the remaining budget before work starts.
4. **The worker** runs the coding tool in its own worktree or sandbox.
5. **Storage** keeps the files, conversation and results together so another worker can resume.

**Independent checks** run on a separate copy. The writer cannot change the tests used to grade it.

The prompt starts with the same rules and verified facts on every turn so the model can reuse cached input.
Tool output over 4 KB goes to storage.
The model sees a summary and relevant error lines, and can ask for more.

[Inspect the diagram and try a change](https://leo-good-staff.github.io/o-harness/?lang=en#architecture)

## Run anywhere

Choose where the code runs before assigning a job. The same task rules apply in all three modes.

| Mode | Where the code runs | Where credentials live | When work pauses |
| --- | --- | --- | --- |
| `local` | Git worktree on your machine | Your local CLI session | Resume from the last checkpoint |
| `hybrid` | Your laptop, scheduled from the cloud | Source and CLI sign-in stay local | Close the lid and the job waits for that laptop |
| `cloud` | Disposable sandbox without keys | An outbound proxy adds credentials in memory | The sandbox is destroyed while approval is pending |

With `oh device pair <wss_url> --pair-code <code>`, your laptop opens the connection to the controller.
You can approve from your phone without opening an inbound port on the laptop.

[Simulate a disconnect or approval](https://leo-good-staff.github.io/o-harness/?lang=en#runtime)

## Where new behavior goes

Start with the change you want to make. The names below refer to the proposed repositories and interfaces.

| Goal | Where it plugs in |
| --- | --- |
| Add a coding CLI | Implement `DriverPort` in `oh-core` to start a turn and receive tool events. |
| Replace the cloud sandbox | Use `WorkspacePort` to create workspaces, save files and release resources. The sidecar lives in `oh-sandbox`. |
| Approve from Web / ChatOps / TUI | Connect via `ChannelPort`. The chat client lives in `oh-ui-chat`. |
| Connect a device or shared test environment | Use `ResourcePort` for exclusive access and emergency stops. |
| Add an independent test or benchmark | Run checks through `ReviewPort`. Keep fixed test suites in `oh-evals`. |
| Change databases | Implement `StoragePort` to save run history and checkpoints. |
| Search shared project notes | Use `MemoryPort` to find verified notes and recheck their sources. |
| Add a project check or skill | Pin an `oh-plugin-*` package with `checks/` or `skills/`. |
| Choose a model account | Connect `oh-quota-*` to a quota service and report usage. |
| Change a cluster deployment | Configure sandboxes and network access in `oh-deploy`. |

For example, adding an approval button to a chat client changes how the decision gets to the controller.
The worker, its workspace, and the tests stay the same.

[Browse the four proposed repositories](https://leo-good-staff.github.io/o-harness/?lang=en#repo)

## Trade-offs & roadmap

- **Verification costs tokens.** The design estimates 1.3–1.5× total token usage for all three checks. Minor changes can skip blind testing.
- **An outage can stop work.** If storage goes offline, new calls wait until the runtime can confirm the worker still has permission.
- **Some actions stick.** Restoring files cannot refund a payment. A human must approve a new plan that accounts for it.
- **A stop request needs confirmation.** Access is cut first. The alert stays on until the device confirms it has stopped.

### Planned releases

1. **Local first.** Run isolated worktrees, check tools, and rewind a session.
2. **Independent verification.** Add blind tests, cross-family review, and reusable evidence linked to source.
3. **Cloud and devices.** Add disposable sandboxes, remote execution, and emergency stops for physical equipment.

You can explore the design offline today by opening [the guide](docs/index.html) in your browser.

[Interactive architecture](https://leo-good-staff.github.io/o-harness/?lang=en#architecture) · [Formal specification](docs/spec.md) · [MIT license](LICENSE)
