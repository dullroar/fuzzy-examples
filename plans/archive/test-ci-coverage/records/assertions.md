# Assertion ownership: no removals

At `a096ff221412cf3d6aacb840035719d50f3c4b81` no tests, assertions or gates are removed. Each old assertion retains itself as owner; no prerequisite or workflow routing is introduced. The common prefix of IDs below is `test_plan_preflight.`. Local unittest discovery consumes all rows; the hosted `preflight` job and step gate consume the preflight CLI against actual plans, not the unittest suite. `check_context.py` runs separate context checks, not these unit tests. These tests support R1 baseline and R2 preservation; R4 requires future comparison and exact candidate checks.

| Retained ID and invariant | Input and boundary | Evidence and reason to retain |
| --- | --- | --- |
| `GraphTests.test_segment_overlap` | 16 glob/literal pairs, both orders; in-process | Positive and negative overlaps, case and nested globs; reverse-order calls protect symmetry. |
| `GraphTests.test_block_inline_and_quoted_values_parse_the_same` | Two syntactic encodings against an explicit `Step`; in-process | Each independently checks a different parser input, not a duplicate assertion. |
| `GraphTests.test_transitively_ordered_pairs_are_ignored` | Three ordered steps; in-process | No false conflict for transitive order. |
| `GraphTests.test_ancestor_of_only_one_member_cannot_witness_a_conflict` | Ancestor and descendant subtests; in-process | Both directions prevent a false witness. |
| `GraphTests.test_done_or_unknown_dependencies_do_not_connect_live_steps` | Done and missing dependencies; in-process | Exact conflict retained when no live ordering exists. |
| `GraphTests.test_dependency_cycle_gets_a_diagnostic` | Cyclic graph; in-process | Raises with cycle diagnostic. |
| `PreflightCliTests.test_clean_and_done_fixtures_pass` | clean and done-steps fixture subtests; separate CLI | Exact successful summary and empty stderr for each. |
| `PreflightCliTests.test_overlap_fails_with_gate_of_one_member` | latent-overlap fixture; CLI | Exit 1 and exact touch conflict and fix. |
| `PreflightCliTests.test_lane_fails_with_gate_of_independent_step` | latent-lane fixture; CLI | Exit 1 and exact lane conflict and fix. |
| `PreflightCliTests.test_note_is_counted_but_visible_only_on_request` | lane-safe fixture, default and notes flag; separate CLI | Both visibility and count, with exact outputs. |
| `PreflightCliTests.test_all_checks_only_active_folders_with_steps` | Temporary copied fixtures and archive/empty folder; CLI | Error and clean plans included in order, inactive/archive excluded. |
| `PreflightCliTests.test_bad_input_exits_two` | Three argument cases, missing front matter and unreadable bytes; separate CLI | Exit 2 and appropriate diagnostics for each negative path. |

`check_fixture` repeats exit/stderr assertion shapes for distinct fixtures; these are not equivalent results on the same input. Replacing them with an assertion on just one fixture would allow false negatives. Likewise, both argument orders and positive/negative glob cases exercise separate inputs. Three baseline unittest runs each passed 12 tests; the source lists all subtest inputs. No assertion is claimed to cover removed work, so the step's mutation condition for such assertions does not apply. Future consolidation requires a per-input map, proof that each failure still fails for its intended reason, and independent mutation checks before removing any owner.

There are no automated SQL excerpt/output/format assertions. Chapters 01–09 and 11–13 and Setup remain unchanged. No supported SQLite or DuckDB dialect is identified; SQL Server-generated setup references external staging and other objects. Manual comparison to the book and execution with the required environment were not performed. Preserve each query's result ordering and columns, dialect behavior, and data-cleaning edge cases; chapter 07 documents two result sets. No application lane is proposed on the strength of the plan-only hosted job.
