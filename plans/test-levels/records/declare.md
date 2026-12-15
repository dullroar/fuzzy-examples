---
gist: "Read when: you need the evidence that the full test level of this repository is declared and fresh."
---

# Declaration record

declaration: declared
runner-commit: a47f0d493f0858d3a567b382e79c1f28efc0c84a
validator: ok
full-level: passed
verdict: fresh

## Commands

- `python3 -I <runner>/lib/levels.py validate test-levels.toml`: `levels: ok`.
- `python3 -I <runner>/lib/checkpoint.py check . test-levels <scratch>/rt/test-levels 2a82005 --level full`: `CHECK PASSED`. Time: 0.6 s in total.
- `python3 -I <runner>/lib/evidence.py status . test-levels <scratch>/rt/test-levels`: `verdict fresh`.

## Skipped

- `scripts/build_indexes.py`: the file does not exist in this repository. Next check: none.
- The hosted `preflight` job: not run here. It checks plans only. Next check: read its result for the candidate commit.
