# Goal: declare the full level of a repository with no executable suite

## Ralph loop prompt

Use this prompt for each loop iteration. It has no chat history, so keep it complete.

> You work on plan `test-levels` in this repository. Read `AGENTS.md`, then `plans/test-levels/goal.md` and `plan.md`.
> Open the step file you were given. Work only in the worktree you were given, on its branch.
> Do only that step. Change only the files in `touches`.
> Run the `gate` command. If it fails, find the cause and fix it. Do not weaken or delete the gate.
> When the gate passes, commit. The driver checks the gate and the scope again.
> If you cannot finish, write what remains under "Resume notes" in the step file, and commit.
> If you are blocked, write the reason under "Resume notes". Do not guess.
> Never push, publish, change a remote or change a GitHub setting. Never run `ralph-pusher`.
> Never change a control, the pin, `controls.toml`, a workflow or the gate of an existing plan.
> Never write secrets or personal data in any file. Write in Simplified Technical English.

## Goal

Only the plan checker and the context checks run in this repository. This plan either declares the `full` level with those commands, or records `not applicable` with the reason. It adds no check.

## Done when

- Either `test-levels.toml` has the `full` level with the plan checker and the context checks, and the validator and the full check pass, or `plans/test-levels/records/declare.md` says `declaration: not-applicable` with a `reason:` line.
- The step is `done` with evidence.

## Out of scope

- Any other repository. Pushing, publishing, changing a remote or a GitHub setting.
- A new check, a new CI job, a change to a workflow, a control, the pin or the gate of an existing plan.
