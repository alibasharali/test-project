---
item: 5
type: feature
title: "More calculator functions"
status: draft
branch: claude/5-more-calculator-functions
---

# More calculator functions

## Problem

The front page counter (items 2–4) offers Decrement, Increment and Double. After this ships, a visitor also gets Halve, Square, Negate and Reset buttons acting on the same displayed number, so the counter works as a small calculator.

## Domain decisions

- **D1 – Functions:** four new operations, chosen by the developer in round 1: `halve(n) = n / 2`, `square(n) = n * n`, `negate(n) = -n`, `reset() = 0`. No typed operand or number input field. *Why:* developer picked these over a "+ − × ÷ with a number field" option.
- **D2 – Labels:** buttons are labelled "Halve", "Square", "Negate" and "Reset". *Why:* one-word labels matching the existing "Double" style.
- **D3 – Decimals shown:** non-integer results are shown as decimals, e.g. 3 → Halve → "1.5", -3 → Halve → "-1.5". No rounding. Further operations act on the decimal (1.5 → Square → "2.25"). *Why:* developer's answer in round 1, over rounding down or toward zero.
- **D4 – Placement:** one row: `[Decrement] [Increment] [Double] [Halve] [Square] [Negate] [Reset] count`. The row wraps on narrow screens rather than scrolling sideways. *Why:* developer's answer in round 1.
- **D5 – Zero has no sign:** Negate on 0 shows "0", never "-0"; the same for Halve of 0. The pure functions return `0`, not `-0`. *Why:* "-0" would be a confusing display; keeps unit tests exact (`toBe(0)` fails on `-0`).
- **D6 – Same state:** all operations act on the one client-side count; nothing is persisted, a reload shows 0. Reset sets it to 0 from any value.
- **D7 – Pure step logic:** the new functions live in the counter module beside `increment`, `decrement` and `double`; the buttons are added in the Counter component. *Why:* keeps logic unit-testable (CLAUDE.md).
- **D8 – Existing behaviour kept:** Decrement, Increment, Double, the hello world copy and `/api/health` are unchanged. No floor on negatives (item 3 D3, item 4 D4).

## Acceptance criteria

- **AC1 – Buttons present:** Given the app is running, when GET `/`, then the server-rendered HTML contains buttons labelled "Decrement", "Increment", "Double", "Halve", "Square", "Negate", "Reset" in that order, followed by a counter showing "0".
- **AC2 – Halve:** Given the counter shows "8" (Increment once, Double three times), when Halve is clicked, then it shows "4"; given it shows "3", when Halve is clicked, then it shows "1.5"; given it shows "0", Halve shows "0".
- **AC3 – Square:** Given the counter shows "3", when Square is clicked, then it shows "9"; given it shows "-3", then "9"; given "1.5", then "2.25"; given "0", then "0".
- **AC4 – Negate:** Given the counter shows "5", when Negate is clicked, then it shows "-5", and clicking again shows "5"; given "0", Negate shows "0" (not "-0").
- **AC5 – Reset:** Given the counter shows "-7" or "2.25", when Reset is clicked, then it shows "0".
- **AC6 – Mixed use:** Given the counter shows "0", when Increment ×3, Halve, Square, Negate are clicked in that order, then it shows "-2.25".
- **AC7 – Wraps on narrow screens:** Given a 320 px wide viewport, when `/` loads, then all seven buttons and the count are visible and the page has no horizontal scroll.
- **AC8 – Existing page intact:** when GET `/`, the HTML still contains "Hello world" and "This webpage is working."; GET `/api/health` returns 200 with `{ ok: true, ... }`; Decrement, Increment and Double behave as before.

## Slices

Build in this order. Each slice is vertical and ends with green checks.

1. **S1 – Halve and Square:** pure `halve` and `square` functions and their buttons after Double; the button row wraps. Satisfies AC2, AC3, AC7 (and AC1, AC8 for the buttons so far).
2. **S2 – Negate and Reset:** pure `negate` and `reset` functions and their buttons after Square. Satisfies AC1, AC4, AC5, AC6, AC8.

## Test seams and verification

| AC | Test seam | How to verify on the running app |
|---|---|---|
| AC1 | `renderToStaticMarkup` of `HomePage` in vitest (label order) | `curl /`, check the seven labels in order and the 0 |
| AC2 | unit tests of `halve` (8, 3, -3, 0) | browser: Increment, Double ×3, Halve → 4; Reset, Increment ×3, Halve → 1.5 |
| AC3 | unit tests of `square` (3, -3, 1.5, 0) | browser: Increment ×3, Square → 9 |
| AC4 | unit tests of `negate` (5, -5, 0 is `0` not `-0`) | browser: Increment ×5, Negate → -5, Negate → 5; Reset, Negate → 0 |
| AC5 | unit test of `reset` | browser: Decrement ×7, Reset → 0 |
| AC6 | unit test composing the functions | browser: Increment ×3, Halve, Square, Negate → -2.25 |
| AC7 | none (layout) | browser at 320 px: all buttons visible, `scrollWidth <= clientWidth` |
| AC8 | existing `home.test.ts`, `health.test.ts`, counter tests | `curl /` and `curl /api/health` |

## Stack changes

None.

## Data and migrations

None.

## Out of scope

- Typed operands / a number input (+ − × ÷ with a field), square root, other functions.
- Rounding or formatting decimals beyond JavaScript's default number display; floating-point artefacts and overflow to `Infinity` on repeated Square.
- Persisting the count, undo/history, keyboard shortcuts, styling beyond the wrapping row.

## Open questions

