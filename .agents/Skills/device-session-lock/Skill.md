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
