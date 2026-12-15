# kɔpɔ skills audit, round 2 (five reviewers)

Files read (lines): PRD 768, AGENTS.md 139, triggers 8, earlier audit 337 (background only, not trusted), leone-money 39, ai-draft-guard 43, invoice-status-rules 63, shared-link-privacy 41, device-session-lock 39. None missing.

## Step 0: measures
| Measure | Before | After |
|---|---|---|
| Lines (5 skills) | 39 / 43 / 63 / 41 / 39 | 39 / 45 / 64 / 43 / 42 (all under 100) |
| Header keys, name = folder, "Use When", description length | pass, 303 to 564 chars | same |
| Load When, Skip When, 4 sections | pass | pass |
| Shared 8-word runs (skills, PRD, AGENTS.md, triggers) | 0 | 0 (checked; new lines were reworded until 0) |
| Pointers (F, S, E, OQ, paths, Layer or rule) | all found | all found |
| Tokens, 5 descriptions + triggers | 697 of 20,000 (3.5%) | 698 |
| Sentences over 20 words | 0 | 0 |
| Unexplained terms (signature check, transaction reference, document gone, plain digits, order, whole units) | 6 | 0 |
| Manual word in description, Load When, triggers | consistent for the 2 manual skills | same |

Commands in skills (file:line): see `step0_v2_after.txt` list; 10 commands before, 14 after.

## Round 1: findings by reviewer
- **Aminata.** Each skill has a PRD line: leone-money F37 (line 377), ai-draft-guard F8, F38 and 3.3 "What the AI must never do" (line 434), invoice-status-rules F19 (line 312) with F18 and E17, shared-link-privacy F33 (line 357), device-session-lock F34 and F35 (lines 362, 367). No skill is about a simple thing. No sensitive feature is missing a skill. Finding: I-04 (Viewed status comes from F17(d)). No scope finding otherwise.
- **Fatmata.** I-03, I-09, I-10, I-13, I-14, I-16, I-17, I-20, I-22. The grep commands may not run on a Windows computer (owner decision D-15).
- **Reviewer Moo.** I-05, I-07, I-08, I-12. Descriptions, Load When, Skip When and triggers agree on "manual". Cost is 698 tokens a turn. No line costs tokens for nothing.
- **Isata.** I-01, I-02, I-06, I-11, I-18. Checked for payments, links and sign-in: two requests at once, dropped connection, missing or repeated message, fake message. Payments cover all four. Links: no payment messages. Sign-in: code lock added (I-01). A manual skill can still be skipped by mistake; the triggers line "stop and ask" is the only guard (decision D-16).
- **Azizi.** I-12, I-18, I-19, I-21, I-23. No sentence over 20 words. Steps 5 to 6 in device-session-lock say "Ask Moo" so the owner's part is clear. Checklists are one action per line.

## Round 2: challenges
1. Fatmata challenges Isata on I-02: "If not, build only steps 3 to 6" is safe because the plan is approved anyway. Isata: the line says the agent decides alone. Decision: keep the narrow build, but written into the plan. Fix applied.
2. Isata challenges Aminata's "no finding" on device-session-lock: F1(c) lock is a PRD rule with no test. Aminata accepts with a quote (line 21). Fix I-01.
3. Reviewer Moo challenges Fatmata on I-14: a new function `findLink` adds scope. Fatmata: PRD 4.1 line 562 asks for the 100,000-guess test, so the function is needed. Decision: add it, small.
4. Azizi challenges reviewer Moo on step 18 style: "Plan three pieces" was 27 words. Decision: split into two sentences. Fixed (no sentence over 20 words).
5. Aminata challenges Isata on hashing the PIN: it decides design. Isata: only wording, F35 accepts weak phone PIN. Decision: keep wording, and ask Moo where the PIN is checked (already step 5).
6. Fatmata challenges Aminata on removing the backend gate from device-session-lock: steps 2 to 8 need no backend. Aminata: changing the gate changes a manual rule. Decision: owner decision D-17, not applied.

## Round 3: decisions
Every item above ends in a fix in the table, or an owner decision below.

## Issue table (ranked by severity)

| ID | Problem (exact quote, line) | File | Fix | Severity |
|---|---|---|---|---|
| I-01 | "wrong tries sign the user out" (device-session-lock/SKILL.md line 21). Tests cover only the PIN rule (F35(c)). The sign-in code lock (F1(c), 15 minutes) and the 24-hour delete of typed text (F34(c)) have no test. | `device-session-lock/SKILL.md` | Added both tests to step 7. | High |
| I-02 | "If not, build only steps 3 to 6, against a fake service." (ai-draft-guard/SKILL.md line 14). AGENTS.md line 93 says stop and ask Moo when an OQ is open. This line lets the agent carry on alone. | `ai-draft-guard/SKILL.md` | Agent writes the narrower scope in its plan. Moo approves the plan (Layer 5, step 3). | High |
| I-03 | "result: 'confirmed' };" (invoice-status-rules/SKILL.md line 59). In strict TypeScript the word 'confirmed' becomes a plain string. It will not fit a 'confirmed | failed | cancelled' type. | `invoice-status-rules/SKILL.md` | Added `as const`. | High |
| I-04 | "Read PRD F12, F14, F15, F18, F19, F20 and F21." (invoice-status-rules/SKILL.md line 13). F17(d) sets the status Viewed. It is not in the reading list, so getStatus may never produce Viewed. | `invoice-status-rules/SKILL.md` | Added F17(d). | High |
| I-05 | "any AI draft, prompt, service call or fallback to the manual form." (triggers line 5). 'service call' also matches SMS and payment calls. The AI skill would load for the wrong task. | `triggers` | Now 'AI service call'. Paste-ready diff below. | Medium |
| I-06 | "Send sign-in codes, SMS and device lists through `src/services/`" (device-session-lock/SKILL.md line 25). Does not say to wait for Moo before an outside call. AGENTS.md Layer 3 says wait. | `device-session-lock/SKILL.md` | Added: list each call in the report and wait for Moo's yes. | Medium |
| I-07 | "Create `src/lib/invoice-status.ts`" (invoice-status-rules/SKILL.md line 14). Steps 2 to 9 create more than 5 files. AGENTS.md line 113 caps a piece at 5 changed files. The skill is silent. | `invoice-status-rules/SKILL.md` | Added step 18 with three pieces. Same line added to the other three code-heavy skills. | Medium |
| I-08 | "Give it one clear constant name." (invoice-status-rules/SKILL.md line 15). Vague. The PRD gives the rule: 00:00 on the 1st, Freetown time (F15(c), A30). | `invoice-status-rules/SKILL.md` | Rule named with its PRD pointers. | Medium |
| I-09 | "(count the rows)" (invoice-status-rules/SKILL.md line 52). Counting by eye is not a command that shows pass or fail. | `invoice-status-rules/SKILL.md` | Now `npx vitest run --reporter=verbose` lists the rows. | Medium |
| I-10 | "toFixed|parseFloat|Math.round" (leone-money/SKILL.md line 28). A bad file passes with toLocaleString, Intl.NumberFormat, Math.floor or Math.ceil. | `leone-money/SKILL.md` | Pattern widened. | Medium |
| I-11 | "Paste the failing line in the evidence block, then undo the break." (leone-money/SKILL.md line 30). Nothing proves the break was undone. | `leone-money/SKILL.md` | Added: run the tests again, they must pass. | Medium |
| I-12 | "Hold every amount as a whole number of hundredths of a Leone." (leone-money/SKILL.md line 16). Steps 5 and the example say 'whole units' for the same thing. Two names for one idea. | `leone-money/SKILL.md` | One name: amount in hundredths. Example shows Le 2,500 is 250000. | Medium |
| I-13 | "saveTypedText('draft text');" (device-session-lock/SKILL.md line 36). The example calls saveTypedText and readAllKeys. No step creates them. | `device-session-lock/SKILL.md` | Step 2 now names both. | Medium |
| I-14 | "100,000 random addresses open nothing" (shared-link-privacy/SKILL.md line 26). No function looks an address up, so the test has nothing to call. | `shared-link-privacy/SKILL.md` | Added findLink(address, store) with a fake store. | Medium |
| I-15 | "9. Add 1 Playwright test per client page in `e2e/`." (shared-link-privacy/SKILL.md line 28). F33(d) needs the tag that asks search engines not to list the page. No test checks it. | `shared-link-privacy/SKILL.md` | Playwright test also checks that tag. | Medium |
| I-16 | "Every test uses the fake service (reviewer reads the diff)." (ai-draft-guard/SKILL.md line 35). Reading a diff is not a command. | `ai-draft-guard/SKILL.md` | Replaced with a grep that finds the real service in tests. | Medium |
| I-17 | "No log, test or file holds a PIN or a sign-in code." (device-session-lock/SKILL.md line 31). No command to show pass or fail. | `device-session-lock/SKILL.md` | Added a grep for a PIN set to four digits. | Medium |
| I-18 | "Never keep it as plain digits." (device-session-lock/SKILL.md line 18). Unclear how. | `device-session-lock/SKILL.md` | Keep a scrambled copy (a hash with a salt). | Low |
| I-19 | "an order hidden in the sentence" (ai-draft-guard/SKILL.md line 27). 'order' is unclear for a second-language reader. | `ai-draft-guard/SKILL.md` | 'a command hidden in the sentence, such as "ignore the rules"'. Matches PRD 3.3 rule 6. | Low |
| I-20 | "Write `validateDraft(reply)` in the same file." (ai-draft-guard/SKILL.md line 16). No type for reply. In strict TypeScript the example call with an extra field may not compile. | `ai-draft-guard/SKILL.md` | Added: reply has the type unknown. | Low |
| I-21 | "expired or document gone" (shared-link-privacy/SKILL.md line 17). 'document gone' is unclear. | `shared-link-privacy/SKILL.md` | 'removed'. | Low |
| I-22 | "ownerPhoneNumber: '0000000000'" (shared-link-privacy/SKILL.md line 39). Extra field inside a typed spread can fail the compiler check. | `shared-link-privacy/SKILL.md` | Built in a variable first. | Low |
| I-23 | "signature check" (invoice-status-rules/SKILL.md line 28). Unexplained for a second-language reader. 'transaction reference' too. | `invoice-status-rules/SKILL.md` | Both explained once in brackets. | Low |

## Trigger test (16 tasks)
| # | Task | Should load | Before | After |
|---|---|---|---|---|
| 1 | Change the colour of the Overdue badge | none | pass | pass |
| 2 | Show GST on the invoice preview | leone-money | pass | pass |
| 3 | Home screen "invoices used this month" | invoice-status-rules | pass | pass |
| 4 | Write the prompt that turns a typed sentence into a draft | ai-draft-guard | pass | pass |
| 5 | Add an SMS provider call for the sign-in code | device-session-lock (manual, stop and ask) | FAIL: ai-draft-guard also matched "service call" | pass (I-05) |
| 6 | Retry button after the AI times out | ai-draft-guard | pass | pass |
| 7 | Handle a mobile money confirmation message | invoice-status-rules | pass | pass |
| 8 | Build the client invoice page for a WhatsApp link | shared-link-privacy (manual, stop and ask) | pass | pass |
| 9 | Keep the typed sentence in localStorage | device-session-lock (manual) | pass | pass |
| 10 | Add Krio text for Settings | none | pass | pass |
| 11 | Logo upload 2 MB limit | none | pass | pass |
| 12 | Receipt number format RCT | invoice-status-rules | pass | pass |
| 13 | PDF showing totals | leone-money | pass | pass |
| 14 | "Report this invoice" page | shared-link-privacy (manual) | pass | pass |
| 15 | Restyle the review screen buttons | none | pass | pass |
| 16 | Duplicate-invoice warning (E4) | invoice-status-rules | pass | pass |

## Final corrected content of every SKILL.md

### `.agents/skills/leone-money/SKILL.md`

````markdown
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
````

### `.agents/skills/ai-draft-guard/SKILL.md`

````markdown
---
name: ai-draft-guard
description: "Use When writing or changing the AI invoice draft from a typed sentence, the AI correction step, AI prompts, the AI service call or the fallback to the manual form. Keywords: AI, draft, prompt, model, Krio, refusal, Confirm, timeout, injection. Paths: src/services/, src/lib/, src/screens/, tests/, e2e/."
---

Load When: the task sends text to an AI model or reads a model's answer.
Skip When: the change only styles the review screen and does not touch what the AI sends or returns.

## Purpose
Treat the model's answer as untrusted: it may be wrong or harmful. Only a checked draft reaches a screen, and only a tap on Confirm saves anything.

## Steps
1. Read PRD 3.3 and F8, F9, F38 and F39.
2. Ask Moo if PRD OQ10 and OQ22 are answered. If not, write in your plan that you build only steps 3 to 6, against a fake service.
3. Define the draft shape as a type in `src/lib/draft.ts`. It holds client, line items, due date, and one "check this" flag per field. It has no field for a total, tax or other calculated figure.
4. Write `validateDraft(reply)` in the same file. `reply` has the type `unknown`. It returns `{ ok: true, draft }` or `{ ok: false, error }`.
   - It refuses any extra field.
   - It refuses any text longer than PRD F38(a) allows.
   - A screen never receives the raw reply.
5. Keep the prompt text in one file under `src/lib/`. Send the instructions and the typed sentence as two separate messages (system and user). Never join them into one string.
6. Write a fake AI service in `tests/` that returns fixed replies. Every test uses it.
7. The real call goes in `src/services/ai.ts`. It waits until a backend is named (AGENTS.md Layer 4, rule 6) and Moo approves it (AGENTS.md Layer 3). It runs on the server, so the key never reaches the phone.
8. A slow answer returns an error result. The screen then opens the manual form with the typed text kept (PRD F8(g), F39(a)).
9. Write one test for each case:
   - missing field, two matching clients, conflicting numbers
   - a very large amount
   - a command hidden in the sentence, such as "ignore the rules"
   - a refusal and a timeout
   - a reply with an extra total field
10. Add 1 Playwright test in `e2e/`: nothing is saved until Confirm.
11. Send the report after each small piece: steps 3 and 4 first, then 5 and 6, then 8 to 10. Each piece may change 5 files or fewer (AGENTS.md Layer 5).

## Done checklist
- [ ] A test file sets `total` on a draft under `// @ts-expect-error`, and `npx tsc --noEmit` exits 0.
- [ ] `grep -rnE "services/ai" src/screens src/components` prints nothing.
- [ ] No test or e2e file imports the real service: `grep -rn "services/ai" tests e2e` prints nothing.
- [ ] `npx vitest run` passes with a test for each case in step 9.
- [ ] The report has no real call, or it quotes Moo's approval.

## Example
The fake service returns a draft with an extra `total: 9999` field. `validateDraft` returns an error result. The test expects the manual form to open with the typed text kept.

```ts
expect(validateDraft({ ...goodReply, total: 9999 }).ok).toBe(false);
```
````

### `.agents/skills/invoice-status-rules/SKILL.md`

````markdown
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
````

### `.agents/skills/shared-link-privacy/SKILL.md`

````markdown
---
name: shared-link-privacy
description: "Use When Moo starts the manual skill (/shared-link-privacy) to build or change the client invoice and receipt links and pages: turn off, expiry, open limits, search blocking, the unavailable page and invoice reports. Keywords: link, share, token, expiry, client page, unavailable, report, noindex, rate limit. Paths: e2e/, tests/, src/services/, src/screens/, src/lib/."
---

Load When: this is a manual skill. Moo starts `/shared-link-privacy` after a backend is named and PRD OQ20 is answered.
Skip When: the task is not about what a client can open from a link.

## Purpose
Make sure a link opens only what the owner chose to share, and that a dead link shows nothing private.

## Steps
1. Read PRD F33, F17, F38, F13(a), screens S24, S25 and S29, and the Security row in 4.1.
2. Create `src/lib/public-view.ts` with `buildPublicView(invoice, business)`.
   - It copies only the fields on an allow-list (a fixed list of allowed fields) into a new object.
   - It never returns the stored invoice itself.
3. Create `src/lib/link-state.ts` with `getLinkState(link, today)` and `findLink(address, store)`. `getLinkState` returns on, turned off, expired or removed. `findLink` looks an address up in a stand-in store (a fake in `tests/`).
4. Every state except "on" returns the unavailable view. It shows what PRD F17(e) allows and no invoice data.
5. Make link addresses with the platform's secure random generator. Never build one from a counter, a date or an invoice number. Keep the generator in `src/lib/`, apart from storage.
6. Show typed text on client pages as plain text, never as HTML. The page tells search engines not to list it.
7. The open counter, the rate limit and storage need a server. Write only the plain rules and their tests. Build no server code (AGENTS.md Layer 4, rule 6) and list it in the report.
8. Write one test for each case:
   - the allow-list: add a secret field to a test invoice, and it must not appear in the view
   - each link state
   - a new address after turn-on, with the old address dead
   - 100,000 random addresses through `findLink` find nothing
   - typed page-code text shows as plain text
9. Add 1 Playwright test per client page in `e2e/`. It also checks the tag that asks search engines not to list the page.
10. Split the work so no piece changes more than 5 files (AGENTS.md Layer 5, step 4). Start with the view and link state, then addresses, then tests.

## Done checklist
- [ ] `npx vitest run` passes and includes the allow-list test.
- [ ] A test shows every dead state gives the same unavailable view.
- [ ] The 100,000-address test passes.
- [ ] A test makes addresses for two invoices and finds neither invoice number in them.
- [ ] The report lists the server parts as waiting for Moo.

## Example
```ts
const withSecret = { ...invoice, ownerPhoneNumber: '0000000000' };
const view = buildPublicView(withSecret, business);
expect(JSON.stringify(view)).not.toContain('0000000000');
```
````

### `.agents/skills/device-session-lock/SKILL.md`

````markdown
---
name: device-session-lock
description: "Use When Moo runs this manual skill (/device-session-lock) and the work covers sign-in sessions, sign-out, sign out of all devices, the app lock PIN, the new-device alert, or any code that keeps data or typed text in the browser. Keywords: sign in, sign out, session, PIN, lock, storage, localStorage, cache, device, shared phone. Paths: src/lib/, src/screens/, src/services/, tests/, e2e/."
---

Load When: manual skill. Moo runs `/device-session-lock` after a backend and an SMS service are named and PRD OQ21 is answered.
Skip When: the task does not touch sign-in or the PIN, and keeps nothing in the browser.

## Purpose
Make sure nothing of the account stays on the phone after sign-out. The PIN keeps out casual snooping only (PRD F35).

## Steps
1. Read PRD F1, F34 and F35, and screens S4 and S28.
2. Create `src/lib/browser-storage.ts`. Only this file may call `localStorage`, `sessionStorage`, IndexedDB or the cache. It exports `saveTypedText(text)` and `readAllKeys()`. Every other file calls it.
3. Add one `clearAll()` that removes everything the file ever wrote. Keep every key in one list in that file, so `clearAll()` cannot miss one.
4. Create `src/lib/session-limits.ts`. It holds each time and count from the PRD as a constant with a clear name. No other file types these numbers.
5. Ask Moo where the PIN is checked: on the server or on the phone. Say that a PIN kept on the phone can be broken by a skilled person. PRD F35 accepts this. Put the answer in the report.
6. Never log the PIN. Keep only a scrambled copy (a hash with a salt), never the digits.
7. Write tests with a clock you set by hand and a stand-in storage:
   - sign-out empties the storage
   - typed text is deleted 24 hours after typing (PRD F34(c))
   - five wrong codes lock sign-in for 15 minutes (PRD F1(c))
   - five wrong PINs sign the user out
   - idle time locks the app
   - a sign-in on a new device raises the alert on the old one
8. Add 1 Playwright test in `e2e/` for sign-out then Back, and 1 for the PIN screen.
9. Send sign-in codes, SMS and device lists through `src/services/`. List each outside call in the report and wait for Moo's yes (AGENTS.md Layer 3).
10. Each piece changes at most 5 files, as AGENTS.md Layer 5 (step 4) says. Do the storage file first, then the limits and PIN, then the tests.

## Done checklist
- [ ] `grep -rnE "localStorage|sessionStorage|indexedDB|caches\." src` prints lines only from `src/lib/browser-storage.ts`.
- [ ] `clearAll()` has a test that fills every key and expects an empty store.
- [ ] `session-limits.ts` holds every time and count from the PRD (reviewer reads the diff).
- [ ] `grep -rniE "pin[a-z]* *[:=] *['\"]?[0-9]{4}" src tests e2e` prints nothing.
- [ ] The report states where the PIN is checked.

## Example
```ts
saveTypedText('draft text');
clearAll();
expect(readAllKeys()).toEqual([]);
```
````

### `kopo-skill-triggers.md` (changed line 5 only)
````markdown
## Skill Triggers
Skills live in `.agents/skills/`. If your task matches a line below, open that skill before you write the plan. Name each skill you opened under "Context read".
A manual skill loads only when Moo runs it. If you need one and Moo has not run it, stop and ask.
- `leone-money`: code that types, shows, adds or rounds an amount, GST or total.
- `ai-draft-guard`: any AI draft, AI prompt, AI service call or fallback to the manual form.
- `invoice-status-rules`: invoice status, payments and payment messages, numbering, void, duplicate, free limit, retries, double taps.
- `shared-link-privacy` (manual, `/shared-link-privacy`): client links and client pages.
- `device-session-lock` (manual, `/device-session-lock`): sign-in session, sign-out, PIN, browser storage.
````

## Decisions for the owner (not applied)
- **D-15.** The checks use `grep`. It may not exist on a Windows computer. Recommended: confirm the computer, and if Windows, run in Git Bash or WSL.
- **D-16.** A manual skill is a habit, not a lock. Recommended: keep the "stop and ask" line in AGENTS.md.
- **D-17.** device-session-lock waits for a backend and an SMS service, but steps 2 to 8 do not need them. Recommended: keep it as is until a backend is named, because splitting it changes which skills are manual.
- **D-18.** Earlier open items stay: payment-message questions in invoice-status-rules step 13, PIN place (step 5), OQ17, OQ20, OQ21, OQ22.

## AGENTS.md change (paste-ready, in the Skill Triggers section)
```diff
-- `ai-draft-guard`: any AI draft, prompt, service call or fallback to the manual form.
+- `ai-draft-guard`: any AI draft, AI prompt, AI service call or fallback to the manual form.
```
No other AGENTS.md or PRD change is needed.

## Final checks
- Quotes found by search in the named file and line: 23 of 23 (plus AGENTS.md lines 93 and 113).
- Header, body, section and line rules: all 5 pass.
- Shared 8-word runs with the PRD, AGENTS.md, other skills and triggers: 0.
- Pointers: all found. Paths such as `src/lib/money.ts` do not exist yet. They are files to create, not pointers.
- Sentences over 20 words: 0 before, 0 after. Unexplained terms: 6 before, 0 after.
- PRD and AGENTS.md checksums unchanged (5c94f526..., 94dd9ac3...). The five skills are the same five; manual ones are the same two.
