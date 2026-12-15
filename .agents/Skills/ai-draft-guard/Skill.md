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
