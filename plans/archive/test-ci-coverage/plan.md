---
gist: "Read me when: you need to shorten the fuzzy-examples test gate and preserve coverage."
---

# SQL excerpt and context checks

Reduce repeated parsing, fixture construction and equivalent assertions where the measurements support it. Preserve the existing full test and release paths. The [goal](goal.md) specifies what must pass.

## Baseline at bd8544abefd58ada8aeb25c250794a2fef9b784f

Default branch `main`. These entries come from the tracked tree. Confirm branch protection, exact checks, timings and the complete local inventory in step 01.

- [.github/workflows/plan-preflight.yml](../../../.github/workflows/plan-preflight.yml) runs on pull_request, push with jobs preflight. Entry points include `python3 scripts/plan_preflight.py --all`.

Inventory the published chapter SQL excerpts and their documented expected tables. Use one snapshot of chapter file metadata and a disposable SQLite or DuckDB database only where the README already specifies that dialect. Compare overlapping assertions about exercise output and formatting by chapter and query.

Keep SQL dialect differences, data-cleaning edge cases and result column order. The hosted preflight check only covers plans. Record manual verification and absence of an application test lane before proposing any workflow work.

## Steps

| Step | Evidence | Depends on |
| --- | --- | --- |
| [01-baseline](steps/01-baseline.md) | Test inventory, timing and candidate duplicate list | None |
| [02-reuse](steps/02-reuse.md) | Assertion map, parser counts and fixture isolation | 01-baseline |
| [03-guidance](steps/03-guidance.md) | Maintenance instructions and review decisions | 02-reuse |
| [04-verify](steps/04-verify.md) | Coverage, workflow parity and full gate results | 03-guidance |

## References

- [Ralph runner efficiency](https://github.com/dullroar/ralph-looper/pull/29) and [template efficiency](https://github.com/dullroar/repo-template/pull/13) show fixture reuse, full discovery and verification on the exact candidate.
- [LOS performance](https://github.com/dullroar/reg-driven-los-poc/pull/12) describes the baseline, assertion map and common gate. `compliance_poc` local commit `94da1e6b6530eb492391865dff952a411560dfc6` is the source prototype for counting parses, protecting mutations and refreshing changed input.
- [Ralph review workflow](https://github.com/dullroar/ralph-looper/pull/28) and [template guidance](https://github.com/dullroar/repo-template/pull/12) describe the implementation order, fresh review, decisions and shortcut log.
