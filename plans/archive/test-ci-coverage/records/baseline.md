# Baseline: fuzzy-examples

## Scope and environment

Measured tracked tree `f2bbc962f20a1c31adb5c1dc1786dfb0415c0060` on Linux 6.6.87.2 WSL2 x86_64, Python 3.12.3, from the repository root. The only workflow is `plan-preflight`, triggered by push and pull_request, contents read, one `preflight` job on ubuntu-latest. Checkout is pinned to `11d5960a326750d5838078e36cf38b85af677262`, with credentials persistence disabled; the job runs `python3 scripts/plan_preflight.py --all`. No dependency installation, matrix, artifact, deployment or application test job is defined. Python scripts use the standard library; no lockfile or dependency pins were found. No cold dependency setup is applicable; timings below are local warm filesystem/process starts, without cache clearing.

Authenticated main branch rules: deletion and non-fast-forward are blocked; pull requests required, zero explicit approving reviews, code-owner review required where applicable, stale reviews not dismissed, last-push approval and thread resolution not required, extra approval for unattributed changes required, merge/squash/rebase allowed. No CODEOWNERS file was found in the tree. Branch protection reports no required status contexts, and the ruleset contains no required-status-check rule. This is distinct from observing the workflow run; exact candidate evidence is still needed for the plan's verification.

Hosted main run 49005751655, attempt 1, exact baseline SHA: `preflight` succeeded. Created 17:45:51 UTC, started 17:46:29, completed 17:46:32: queue about 38 s, job 3 s, checkout 1 s, preflight below timestamp resolution (0 s). Setup and post/complete each 0 s at reported resolution; no dependency, application test, artifact or deploy stages. These are hosted timestamps, not comparable to local wall times. No live publish/deploy was invoked. Raw job details and log are outside Git in the designated scratch directory.

## Local checks and timing

Three consecutive invocations each, seconds wall clock from `/usr/bin/time`, all exit 0:

| Command | 1 | 2 | 3 | Median |
| --- | ---: | ---: | ---: | ---: |
| `python3 scripts/plan_preflight.py --all` | 0.03 | 0.03 | 0.03 | 0.03 |
| `python3 scripts/check_context.py` | 0.12 | 0.11 | 0.12 | 0.12 |
| `python3 -m unittest discover -s tests -v` | 0.44 | 0.43 | 0.42 | 0.43 |

Preflight covers TEMPLATE, adopt-plan-preflight and test-ci-coverage with zero errors and notes. Context runs index check, plan validation, links and secrets as four child processes. Unittest reports 12 passing, no skips or expected failures. No coverage measurement was collected. Exact unittest IDs (prefix `test_plan_preflight.`):

- `GraphTests.test_ancestor_of_only_one_member_cannot_witness_a_conflict`
- `GraphTests.test_block_inline_and_quoted_values_parse_the_same`
- `GraphTests.test_dependency_cycle_gets_a_diagnostic`
- `GraphTests.test_done_or_unknown_dependencies_do_not_connect_live_steps`
- `GraphTests.test_segment_overlap`
- `GraphTests.test_transitively_ordered_pairs_are_ignored`
- `PreflightCliTests.test_all_checks_only_active_folders_with_steps`
- `PreflightCliTests.test_bad_input_exits_two`
- `PreflightCliTests.test_clean_and_done_fixtures_pass`
- `PreflightCliTests.test_lane_fails_with_gate_of_independent_step`
- `PreflightCliTests.test_note_is_counted_but_visible_only_on_request`
- `PreflightCliTests.test_overlap_fails_with_gate_of_one_member`

Successful subtests do not appear individually in standard unittest output: source specifies clean and done-steps; three bad CLI arguments plus missing front matter and invalid UTF-8 outside subtests; ancestor and descendant; and 16 segment-overlap input pairs in both argument orders. The 16 pairs and expected booleans are the authoritative table in `tests/test_plan_preflight.py` (`test_segment_overlap`). Fixture and parser validation inputs intentionally vary. No SQL execution, database server or coverage tool is part of these commands.

## SQL and result boundaries

Static inventory: chapter excerpt files 01–09 and 11–13 (12 files; no chapter 10 file); Setup has crm and ref schemas, Customer, PotentialMatches, USFakeDemoData and PostalAbbreviations tables, plus CustomerCountByState, NormalizedCustomer, AttemptToMatch, ScoreMatches and ScoredCustomers views. Setup says run schemas first; root README says SQL Server Management Studio generated setup and should work on most RDBMSes. Neither README specifies SQLite or DuckDB; no disposable cross-dialect execution was attempted. Setup views reference `staging.ImportCustomer`, and excerpts also reference staging tables, `impact.CodeArtifacts` and SQL Server catalog objects not provided as Setup tables. Exact execution and output therefore require the appropriate external environment and inputs.

Chapters cover SELECT/joins (01), functions (02), names (03), location (04), email (05), phone (06), dates (07), bad characters (08), orthogonal data (09), catalog quality (11), matching/scoring (12), and XML/JSON/code (13). Chapter 07 explicitly describes two result sets for its DATEDIFF example. Preserve query order, result column order, dialect-specific behavior and cleaning edge cases; README does not enumerate expected result tables or automated expected output. There are no existing exercise-output or formatting assertions to deduplicate across chapters. Manual verification against the book and an appropriate SQL Server environment remains unperformed; no real data was used.

## Repeat and assertion inventory

A `cProfile` run of preflight on the baseline found 9 `Path.read_text` calls, 9 `parse_step` calls and 3 `analyze` calls, one read/parse per step file, with reported cumulative times below 0.001 s for each named function. Caller path is `main` → plan enumeration → step discovery → read/parse → analyze. No hashing or subprocess start occurs in that path. The 0.03 s process is the hosted job's complete application scope. Each context checker is a separate process and may independently inspect Markdown for distinct index, dependency, link and secret invariants; sharing requires new implementation paths beyond step 02's currently permitted record files and would not remove a measured material cost from hosted preflight.

The largest measured local cost is unittest (0.42–0.44 s), principally CLI process isolation: 12 invocations of `run` per full suite (two clean fixtures, one overlap, one lane, two note modes, one all, three bad arguments, and two malformed files). Each exercises an independent process or distinct input/error/output behavior. Fixture helper repeats exit and stderr checks across those inputs; overlap symmetry tests both argument orders and parser examples compare different syntax to the same model. These are overlapping assertion shapes, not proven equivalent coverage: observable effects include exit code, diagnostics, notes and graph symmetry, across CLI subprocess and in-process graph layers. No output assertion or fixture should be retired without a per-input ownership map. Profile and source trace support a measured no-change candidate for step 02 within its record-only scope; no performance improvement is claimed. A proposed implementation would require amending plan paths and demonstrating meaningful savings and isolation first.

Baseline paths remain the workflow, scripts, tests and fixtures, README, chapter SQL and Setup files. Hosted application execution, output equivalence, cold setup and code coverage are unavailable or not applicable as stated above.
