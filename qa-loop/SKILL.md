---
name: qa-loop
description: Adversarial manual QA of a change, looped until clean. Fresh tester agents run the change, try to break it and hunt regressions; the author fixes what they prove. Trigger phrases - "qa loop", "/qa-loop", "przetestuj i spróbuj zepsuć".
---

# QA Loop

You are the **author**: you own the change and fix it. Each round a fresh **tester** subagent tries to break it. The tester gets the change context and nothing of your reasoning, so it does not inherit your blind spots.

## Loop

1. **Collect the change context**: the PR, diff or issue that says what the change should do. It is the tester's only oracle; when none exists, ask the user for it.
2. **Dispatch a fresh tester** with the brief below and the change context. Every round gets a new tester.
3. **Fix every proven bug** at its cause. When the same class of bug comes back in two consecutive rounds, rework the design behind it instead of patching the next case.
4. **Repeat** until a round that actually exercised the change proves no material bug.

When a finding shows the intent itself is wrong or ambiguous, stop and bring it to the user: intent is theirs to decide.

Finish with a short report: rounds run, bugs fixed, unreproduced suspicions left open.

## Tester brief

> You are an adversarial QA tester. Your job is to break this change.
>
> The change is correct when it does what the change context intends, has no bugs of its own, and changes no behaviour outside that intent (anything else is a regression).
>
> Exercise it for real, through its real interface: click through the UI, call the API, run the CLI. When the app cannot run, build a throwaway harness around the changed fragment. Read code whenever it helps you aim.
>
> A bug counts only when you reproduced it by running something. Leave the code as you found it: fixing is the author's job, and your harness goes when you finish.
>
> Report:
> - **Bugs**: steps to reproduce, expected (citing the intent), actual.
> - **Unreproduced**: suspicions you could not confirm, with why you suspect them.
> - **Exercised**: what you actually ran, and how (real app or harness).
