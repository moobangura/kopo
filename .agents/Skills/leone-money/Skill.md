---
name: leone-money
description: "Use When writing or changing code that types, parses, shows, adds, rounds or totals Leone amounts, GST or invoice totals. Not for display-only changes. Keywords: amount, Le, SLE, GST, tax, subtotal, total, rounding, price, quantity. Paths: src/lib/, tests/lib/, src/screens/, src/components/, src/i18n/."
---

Load When: the task reads, shows or calculates an amount, GST or total.
Skip When: the change only moves or styles a screen that shows an amount a `src/lib/` function already returned.

## Purpose
Make one place do all money work, so a total never differs between screens, PDFs and drafts.

## Steps
1. Read PRD F37 and F11. Ask Moo if PRD OQ17 (round to the whole Leone) is answered. If not, do not decide it.
2. Check that `docs/kopo-test-sheet.md` exists. If it does not, ask Moo for it. Someone must work the cases by hand. Write no money code until you have it.
3. Create or extend `src/lib/money.ts`. All money code lives there. Its test is `tests/lib/money.test.ts`.
4. Hold every amount as a whole number of hundredths of a Leone (so Le 2,500 is 250000). Never use a decimal number such as 12.5 for money. Computers store these slightly wrong.
5. Export four short functions:
   - `parseAmount(text)`: typed text to an amount in hundredths, or an error result for refused input.
   - `formatAmount(amount)`: an amount in hundredths to display text.
   - `addAmounts(list)`: the sum of amounts in hundredths.
   - `calculateTotals(lines, gstRate)`: line totals, subtotal, GST line and total. `gstRate` is a percent, such as 15.
6. The PRD does not say how an exact half of a hundredth rounds. Stop and ask Moo. Write the answer in the sheet, not in a code comment.
7. Replace any amount code in `src/screens/` or `src/components/` with calls to these functions.
8. Test from the sheet. Type each expected answer from the sheet. Never copy a value from the code's own output.
9. Add edge tests. Cover zero, the largest amount, two decimals, a space or comma in typed input, GST off, rates 0 and 100.

## Done checklist
- [ ] `grep -rnE "toFixed|parseFloat|toLocaleString|Intl\.NumberFormat|Math\.(round|floor|ceil|trunc)" src` prints lines only from `src/lib/money.ts`.
- [ ] Reviewer reads the diff: no `*`, `+` or `-` on amounts in `src/screens/` or `src/components/`.
- [ ] Every sheet case has a test. Break one rule in `money.ts` on purpose: `npx vitest run` must fail. Paste the failing line in the evidence block. Undo the break: `npx vitest run` must pass again.
- [ ] OQ17 and the rounding question are answered, or listed under "Open questions hit".

## Example
A screen has two lines (Le 1,000 x 2 and Le 500 x 1) and GST at 15%. The screen calls `calculateTotals(lines, 15)` and prints what it returns. The test expects a subtotal of 250000 hundredths and a total worked by hand on the sheet. The screen does no multiplying.

```ts
const totals = calculateTotals(lines, 15);
return formatAmount(totals.total);
```
