# Improvement Plan

Based on `ReviewFindings.md`. Each step is a separate commit, and tests must pass after every step.

| Step | Change | Done when |
|---|---|---|
| 1 | Remove dead code and wrong comments, use `===`/`!==` and `const`, drop needless `!` | Behaviour unchanged, lint errors reduced |
| 2 | Extract one line-checking method and use it for all rows | Duplication in `Winner()` gone |
| 3 | Add failing tests for columns and diagonals, then support them | Findings 1 fixed |
| 4 | Add tests, then validate symbol and coordinates before changing state | Findings 2 and 3 fixed |
| 5 | Add a test, then reject moves after a win | Finding 4 fixed |
| 6 | Introduce `Symbol` and `Position` types inside the implementation; move tile queries into `Board` | Public `Play` and `Winner` signatures unchanged |
| 7 | Align `package.json` paths with `tsconfig.json` and review unused dependencies | `build` and `clean` use the same folder |

Steps 3 to 5 change behaviour. Steps 1, 2, 6 and 7 do not.
