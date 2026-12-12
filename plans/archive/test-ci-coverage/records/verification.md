# Verification

## Scope and ownership

Baseline `f2bbc962f20a1c31adb5c1dc1786dfb0415c0060`; fixed paired and independent review head `da44c92e41699de8d87b213f6a16696d345a98e7`. Step 03 review decision was recorded at `4d83b184886006b764ccdea31ba862f994893cdc`. The independent read-only reviewer found no material issues; see [review](review.md) for scope and limits. No test, assertion, workflow or SQL changed, and [assertions](assertions.md) maps every original test to itself and its boundaries. Consequently no assertion-owner migration or coverage metric comparison applies; coverage was not measured. Existing subtest inputs are unchanged; six full unittest logs show the same 12 passing IDs and no skips. Passing subtests are not individually printed by unittest.

A controlled scratch copy of the reviewed candidate changed the overlap condition in `analyze` to always false; the unchanged `PreflightCliTests.test_overlap_fails_with_gate_of_one_member` failed as intended: the latent-overlap CLI returned 0 and reported zero errors instead of exit 1 and the overlap diagnostic. The mutation was confined to scratch, not the tracked checkout. This probes one critical false-negative regression, not every invariant.

## Paired local measurements

On the baseline environment recorded in [baseline](baseline.md), each pair ran preflight, context checks, unittest discovery and `git diff --check` from independent baseline and candidate snapshots, with bytecode writes disabled and the second pair's execution order reversed. All commands passed. Times below sum the three separately timed commands; whitespace-check time is excluded. They are not a single end-to-end stopwatch and include process startup.

| Pair | Baseline seconds | Candidate seconds |
| --- | ---: | ---: |
| 1 | 0.589 | 0.539 |
| 2 | 0.520 | 0.545 |
| 3 | 0.533 | 0.583 |
| Median | 0.533 | 0.545 |
| Range | 0.520–0.589 | 0.539–0.583 |

Three samples overlap in range and are too few for a reliable performance claim. This is local WSL evidence only; no speedup or hosted runner prediction is claimed. Logs contain individual command timings and outcomes. Final record and review-commit additions postdate the paired head, so the pairing is not a measurement of the final eventual candidate.

## Pipeline and SQL limits

The workflow remains push and pull_request `plan-preflight` / `preflight`, with pinned checkout, contents-read permission, no matrix, artifacts or deployment. There is no tag, dispatch, schedule or release workflow to compare. Authenticated baseline rules list no required status context; the plan nevertheless requires successful exact-candidate evidence. The only hosted job checks plans, not SQL or unit tests. SQL chapters, setup, dialect and result boundaries remain unchanged; manual SQL execution and book comparison were not performed and there is no application test lane. The independent review did not rerun tests or inspect the network. Hosted verification of the final candidate remains pending and must be recorded separately, including exact head and latest attempt; baseline or preliminary success cannot establish it.

## Hosted implementation candidate

[PR #8](https://github.com/dullroar/fuzzy-examples/pull/8) had base `f2bbc962f20a1c31adb5c1dc1786dfb0415c0060`, implementation head `4d83b184886006b764ccdea31ba862f994893cdc` and synthetic candidate `83d2865cc9dc198fb9bad497a0e0e83554f6a4ab`. The candidate had the recorded base and head parents and its tree matched the head tree.

- `.github/workflows/plan-preflight.yml` attempt 1 completed with `preflight` (success). [Actions run](https://github.com/dullroar/fuzzy-examples/actions/runs/49026871468)

The archive update requires an independent exact-head run before merge. The PR keeps that final hosted result and merge record.

The Actions checkout log matched synthetic candidate `83d2865cc9dc198fb9bad497a0e0e83554f6a4ab`. No dependency install or SQL execution step exists in the hosted workflow. The final archive requires another exact hosted preflight result before merge.
