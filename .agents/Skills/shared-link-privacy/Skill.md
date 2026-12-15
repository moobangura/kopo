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
