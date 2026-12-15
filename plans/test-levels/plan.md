---
gist: "Read me when: you declare the test levels of a repository with no executable suite, or you read the shared facts of this child plan."
---

# Plan: declare the full level from the plan and context checks, or record not applicable

This file is the high-level plan. The detail is in `steps/`. Read this file for the shared facts.

## Approach

This repository has no tests. It runs the plan checker and the context checks. The `full` level can list those commands. If the owner of the repository would not gain from a declaration, the plan records `not-applicable` with the reason. Choose one. Do not invent a test.

## Facts

- The runner is in `RALPH_RUNNER`, or `$REPOS_ROOT/ralph-looper`. Check that `lib/levels.py`, `lib/checkpoint.py` and `lib/evidence.py` exist there. If one is missing, set the step `blocked`.
- Read `RALPH_RUNNER`, `REPOS_ROOT` and `RALPH_WORK` with `env`. Write the literal path in each later command. A refused command is not a refused Bash.
- The commands are the local checks of `AGENTS.md` of this repository. Leave out `ids`, `[levels.regression]` and `[[escalate]]`.
- The driver runs each command with `bash -c`, one at a time. A command that runs only in hosted CI goes in `ci_only`, not in `commands`.
- Use `<scratch>` and `<runner>` in a record, not a personal path.

## Steps

| Step | Goal | Depends on |
| --- | --- | --- |
| [f01-declare](./steps/f01-declare.md) | The declaration and the verdict `fresh`, or `not-applicable` with the reason. | none |

## Parallelism

None. Run `python3 scripts/plan_preflight.py plans/test-levels` before the first run. It must pass.

## Risks

- **A declaration that only repeats the gates.** If the repository changes rarely and has no plan, choose `not-applicable`. Write the reason.
