# Review Findings: `app/`

Scope: `app/src/Game.ts`, `app/src/Game.test.ts` and the project configuration.

## Baseline

| Check | Result |
|---|---|
| Tests | 10 of 10 pass, 96.9 % line coverage |
| Type check (`tsc --noEmit`) | Passes |
| Lint | 80 problems (53 errors, 27 warnings) |

## Bugs and missing rules

| # | Severity | Finding |
|---|---|---|
| 1 | High | `Winner()` checks rows only. Three in a column returns `' '`; diagonals are not checked either. |
| 2 | High | An out-of-bounds first move (`Play('X', 5, 5)`) throws a `TypeError`, and `_lastSymbol` is already updated, so X can no longer make a valid first move. |
| 3 | Medium | Any symbol is accepted: `Play('A', 0, 0)` succeeds. |
| 4 | Medium | Moves are accepted after a player has won. |

## Code smells

| Smell | Where |
|---|---|
| Duplicated code, long method | `Winner()` repeats the same block for each row |
| Primitive obsession | Symbols are plain strings, `' '` means empty |
| Data clump | `x` and `y` always travel together |
| Data class, feature envy, message chain | `Game` reaches into `Tile.Symbol` to decide what `Board` could answer |
| Misleading comments | Rows 2 and 3 are labelled "first row" and "middle row" |
| Dead code | Unused variable `tile` in `Board.AddTileAt` |

## TypeScript and tooling

- `==` and `!=` are used where the lint rules require `===` and `!==`.
- Unnecessary non-null assertions in `Winner()`.
- Tests use `var` instead of `const`.
- `package.json` points `main` and `types` to `./build`, but `tsc` writes to `./dist`. `clean` removes `build`.
- `ts-node` is listed as a runtime dependency but no script uses it.

## Test gaps

No tests for columns, diagonals, invalid symbols, out-of-bounds moves, moves after a win, or a draw.
