---
id: f01-declare
status: done
depends_on: []
touches:
  - test-levels.toml
  - plans/test-levels/records/declare.md
  - plans/AGENTS.md
  - plans/test-levels/steps/f01-declare.md
lane: none
requirements: [R1]
gate: (test -s test-levels.toml && grep -q '^validator: ok$' plans/test-levels/records/declare.md && grep -q '^full-level: passed$' plans/test-levels/records/declare.md && grep -q '^verdict: fresh$' plans/test-levels/records/declare.md && grep -Eq '^runner-commit: [0-9a-f]{40}$' plans/test-levels/records/declare.md || (! test -e test-levels.toml && grep -q '^declaration: not-applicable$' plans/test-levels/records/declare.md && grep -q '^reason: .' plans/test-levels/records/declare.md)) && (test ! -f scripts/build_indexes.py || python3 scripts/build_indexes.py --check) && python3 scripts/plan_preflight.py plans/test-levels && (test ! -f scripts/check_context.py || python3 scripts/check_context.py) && git diff --check
claimed_by: ""
claimed_at: ""
evidence: "Gate parts passed 2026-12-15: declaration checks, plan_preflight plans/test-levels (0 errors), check_context.py ok, git diff --check clean. Full level CHECK PASSED, verdict fresh."
---

# Declare the full level, or record not applicable

## Change

- This repository may lack `scripts/build_indexes.py`, `scripts/check_context.py` or `plans/AGENTS.md`. Run a script only if it exists; the gate does the same. Create no `plans/AGENTS.md`. A `python3 -I` call with a literal path outside this worktree is allowed. To list or read files there, use the Glob and Read tools, not `ls` or `cat`.
- If `scripts/build_indexes.py` exists, run it first. Commit.
- Read the local checks in `AGENTS.md` and the commands of the workflow, if any.
- Choose one:
  - **Declare.** `test-levels.toml` (new, at the root): `schema_version = 1` and `[levels.full]` with those commands. `timeout_minutes`: three times the longest run, at least 10. Put each CI-only command in `ci_only`. Write `plans/test-levels/records/declare.md` with a `gist` key in the front matter and these lines, each only after you proved it: `runner-commit: <40-character commit>`, `validator: ok` (after `python3 -I <runner>/lib/levels.py validate test-levels.toml` prints `levels: ok`), `full-level: passed` (after `python3 -I <runner>/lib/checkpoint.py check . test-levels <scratch>/rt/test-levels <head> --level full` ends with `CHECK PASSED`; commit first) and `verdict: fresh` (after `python3 -I <runner>/lib/evidence.py status . test-levels <scratch>/rt/test-levels` prints `verdict fresh`).
  - **Not applicable.** Create no `test-levels.toml`. Write `declaration: not-applicable` and `reason: <one sentence>` in the record, each alone on its line.
- List each command with its time, and each skipped check with its reason and next check.

## Do not change

- `.github/workflows/`, `controls.toml`, the pin, the gate and any existing plan. Any file outside `touches`.

## Done when

- The gate passes. Record the revision, the commands and the results in "Resume notes".

## Record

Set `status: done`. Fill `evidence` with the gate command, the result and the date.
If you cannot finish, write "Resume notes" below. Keep the status `in_progress`.

## Resume notes

- Declaration commit: `2a82005` (`test-levels.toml`, level `full`, three commands, `timeout_minutes = 10`).
- Runner commit: `a47f0d493f0858d3a567b382e79c1f28efc0c84a`.
- `levels.py validate`: `levels: ok`.
- `checkpoint.py check ... --level full`: `CHECK PASSED` in 0.6 s.
- `evidence.py status`: `verdict fresh`.
- Skipped: `scripts/build_indexes.py` (file absent). Hosted `preflight` job (not run here).
