# Project instructions

Tic-tac-toe code smells kata. The code is in `app/`; run all commands there.

## Tech stack
- TypeScript 5.9, strict mode, compiled to CommonJS (ES6)
- Jest with ts-jest
- ESLint with typescript-eslint (type-checked rules)

## Commands
- `npm test`
- `npm run lint`
- `npm run build`

## Architecture rules
1. `Game` owns turn order and game rules. `Board` owns tiles and their positions. Do not access board storage from `Game`.
2. Validate a move fully before changing any state.
3. Refactor in small steps and run the tests after each one.

## Conventions
- Use `===` and `!==`, and `const` or `let`, never `var`.
- Do not add new lint errors.

## Do not change
- The public API: `Game.Play(symbol, x, y)` and `Game.Winner()`, including names, parameters and return values (`' '` means no winner).
- Existing tests in `app/src/Game.test.ts`: do not edit or delete them to make a change pass. Adding tests is fine.
