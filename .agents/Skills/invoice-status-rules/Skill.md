---
name: invoice-status-rules
description: "Use When writing or changing invoice status, part or full payments, payment messages (webhooks) from a provider, double taps, retries after a dropped connection, two requests at the same time, Overdue timing, void, duplicate, invoice and receipt numbering or the free monthly invoice limit. Not for display-only changes such as a badge colour. Keywords: status, Paid, Overdue, Void, payment, balance, pending, webhook, callback, retry, race, request ID, transaction reference, INV, RCT, limit, month. Paths: src/lib/, src/services/, src/screens/, tests/lib/, e2e/."
---

Load When: the task changes a status, a payment, a number or the monthly count. Also load it when two requests, a retry or a payment message can arrive.
Skip When: the change only shows a status that a `src/lib/` function already returned, such as a badge colour.

## Purpose
Put every status decision in functions that use only the values you give them. The same invoice then shows the same status on every screen and in every test. These functions also stop a double tap, a dropped connection or a repeated payment message from changing the money twice.

## Steps
1. Read PRD F12, F14, F15, F17(d), F18, F19, F20 and F21. Read edge cases E1 to E5, E8 to E10 and E17, and the Connectivity row in 4.1.
2. Create `src/lib/invoice-status.ts` with `getStatus(invoice, payments, today)`. It never reads the clock. The caller passes `today`.
3. Create `src/lib/invoice-limit.ts` with `countsAgainstLimit(invoice)` and `invoicesUsed(invoices, month)`. The month starts at 00:00 on the 1st, Freetown time (PRD F15(c), A30). Keep that time zone in one constant.
4. Create `src/lib/document-number.ts` with a function that turns a counter into the number text for an invoice or a receipt.
5. Use the `src/lib/money.ts` functions for every balance. Write no amount maths here.
6. Make one request ID each time the review screen opens. Every Confirm sends it. A repeat with the same ID returns the first result and creates nothing new (PRD E2, E3).
7. After a dropped connection, ask whether that request ID was saved before you allow another try (PRD E2). The typed text stays on screen (PRD E1).
8. Two requests at the same time must not both pass. Take the number and the free-limit slot in one step that checks and writes together. Never check first and write later.
   - Write the step as an interface in `src/lib/`, with a fake in `tests/`. The fake lets two calls start before either ends.
   - The real version needs a server. Do not build it (AGENTS.md Layer 4, rule 6). List it in the report.
9. Write `applyPaymentEvent(invoice, payments, event)` in `src/lib/payment-events.ts`. An event holds three things. The first is the provider's transaction reference (its own number for one payment). The others are the amount and the result: confirmed, failed or cancelled.
   - The same reference twice returns the first result. It is never counted twice.
   - Failed or cancelled leaves the invoice unchanged.
   - A confirmed event that comes late is applied once.
10. A payment message may never arrive. After the pending time the invoice shows "payment pending" and the user may record the payment by hand (PRD F18(e)). Never wait for ever. Never guess "paid".
11. A provider message is untrusted. Reject any message that fails the signature check (proof that the provider sent it) before it reaches `applyPaymentEvent`. The provider is TBD (PRD OQ4), so test this with a fake check.
12. Asking the provider for a payment status is an outside service call. Ask Moo first (AGENTS.md Layer 3).
13. Ask Moo, and do not guess, for each of these:
   - Does "Record payment" need the same request ID rule? PRD E3 names only Confirm.
   - What happens to a provider payment above the balance? PRD E9 covers only hand records.
   - How do you match a hand record with a late message for the same money?
14. Write the tests as one table. Each row holds an invoice, its payments, a fixed `today` and the expected status.
15. Add a row for every transition the PRD names, and one for each edge case in step 1.
16. Add one test for each case:
   - the same request ID twice gives one invoice
   - two reserves started together give two different numbers
   - two reserves started together with one slot left give one success
   - a drop after saving, then a retry, finds the saved invoice
   - the same transaction reference twice is counted once
   - a late confirmation is applied once
   - a failed event changes nothing
   - no event in the pending time shows "payment pending"
17. Screens call these functions. A screen never sets a status itself.
18. Plan three pieces of 5 changed files or fewer (AGENTS.md Layer 5, step 4). Do steps 2 to 5, then 6 to 8, then 9 to 13.

## Done checklist
- [ ] `grep -rnE "(status|setStatus) *[:=(] *['\"]" src/screens src/components` prints nothing.
- [ ] `grep -rn "applyPaymentEvent" src/screens src/components` prints nothing.
- [ ] `grep -nE "Date\.now\(|new Date\(\)" src/lib/invoice-status.ts src/lib/invoice-limit.ts` prints nothing.
- [ ] All eight cases in step 16 have a test, and `npx vitest run` passes.
- [ ] `npx vitest run --reporter=verbose` lists one table row for each status and each edge case in step 1.
- [ ] The numbering question and the step 13 questions are under "Open questions hit" until Moo answers.

## Example
The provider sends the same confirmed message twice. The second call must not add a payment.

```ts
const event = { reference: 'TEST-0001', amount: 100000, result: 'confirmed' } as const;
const once = applyPaymentEvent(invoice, [], event);
const twice = applyPaymentEvent(invoice, once.payments, event);
expect(twice.payments).toHaveLength(1);
```
