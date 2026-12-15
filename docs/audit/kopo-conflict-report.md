# kɔpɔ: Harmonise report (PRD and AGENTS.md)

**Files read in full:** `kopo-prd-v0.2.md` (751 lines, Version 0.2, dated 29 November 2026) and `AGENTS.md` (141 lines on disk; the attached copy has 140, the same text without the last newline).
**Rule applied:** the PRD owns what to build and why. AGENTS.md owns how the coding agent must behave while building.
**Line numbers** in this report point to the **old** files (PRD v0.2 and the old AGENTS.md). Statuses: Clean, Duplicate, Conflict, Gap, Bloat.

**Result in one line:** 27 issues found. 21 are fixed in the cleaned files, 6 need a founder decision (nothing changed for those), and 4 are kept on purpose. No feature, screen or open-question ID changed. One new assumption, A49, was added.

---

## 1. Ownership table

"Before → after" shows the status in the old files and in the cleaned ones. D1 to D6 are founder decisions (Section 3).

| # | Topic | Owner | PRD location | AGENTS location | Repeated? | Status (before → after) |
|---|---|---|---|---|---|---|
| 1 | Product definition and goals | PRD | 1.1, 1.3 | L1 line 5 (one line) | One summary line, on purpose | Clean |
| 2 | Users, personas, journeys | PRD | Layer 2 | none | No | Clean |
| 3 | Scope in and out | PRD | 3.1 | pointer, L1 | No | Clean |
| 4 | Feature list, priorities, "Done when" | PRD | 3.2 | pointer, L1, L4 rule 4 | No | Clean |
| 5 | Feature count | PRD | 3.2 line 410 | none | Stale (32 vs 39) | Conflict → Clean (I-04) |
| 6 | Product AI behavior | PRD | 3.3 | none | Rules 4 and 8 say the same | Duplicate → Clean (I-08) |
| 7 | Screens and flows | PRD | 3.4 | pointer, L1 | S17 and S23 incomplete | Gap → Clean (I-09) |
| 8 | Quality standards and numbers | PRD | 4.1 | none | No | Clean |
| 9 | Test coverage standard (80%) | PRD | missing | L3 line 59 | No | Gap → Clean (I-10) |
| 10 | Technology choices and reasons | PRD | 4.2 | L2 | Tools named only in AGENTS | Gap → Clean (I-11) |
| 11 | Pinned versions and install commands | AGENTS | none | L2 lines 17 to 26 | Versions listed twice | Bloat → Clean (I-16) |
| 12 | Run, build and test commands | AGENTS | none | L2 lines 30 to 41 | No | Clean |
| 13 | Folder layout | AGENTS | none | L2 lines 43 to 51 | No | Clean |
| 14 | Coding conventions | AGENTS | none | L3 lines 54 to 67 | No | Clean |
| 15 | Krio text written by the agent | AGENTS (how); PRD F3(c) (what) | F3(c) | missing | No | Gap → Clean (I-21) |
| 16 | Security promises (HTTPS, link rules, privacy) | PRD | 4.1, F33 to F35 | none | No | Clean |
| 17 | Secrets, test data, logs | AGENTS | 3.3, 4.1 Privacy | L3 lines 70 to 75 | Pointers did not resolve | Conflict → Clean (I-14) |
| 18 | Gitleaks before commit and push | AGENTS | none | L3 line 74; L4 lines 91, 101 | 3 times | Duplicate → Clean (I-17) |
| 19 | Permission list (what needs asking) | AGENTS | none | L4 rule 2; L2 line 28 | Install rule 2 times | Duplicate → Clean (I-17) |
| 20 | Editing AGENTS.md | AGENTS | none | L4 line 87; L5 line 138 | Contradict | Conflict → Clean (I-02) |
| 21 | Git: branch, commit, push | AGENTS | none | L4 rules 2, 7 | Push rule 2 times | Duplicate → Clean (I-17) |
| 22 | Database migrations | AGENTS | 4.2 (no database design) | L4 rule 8 | No | Clean |
| 23 | Backend and hosting | PRD recommends; Moo decides | 4.2 | L2 line 23; L4 rule 6 | Rule 6 blocks most features | Conflict → Decision D1 |
| 24 | PRD file name and version | AGENTS (one line) | title | L1 line 7; L4 line 98 | 2 hard-coded names | Duplicate → Clean (I-13) |
| 25 | Is the PRD ready to build? | PRD (Status) / AGENTS (gate) | 1.1 line 37 | missing | No | Gap → Clean (I-03) |
| 26 | Open questions: lists | PRD | 5.4 | none | No | Clean |
| 27 | Open questions: "stop and ask" | AGENTS | cited in 3.2 blocks | L4 line 95 | Misses indirect OQs | Gap → Decision D4 |
| 28 | Assumptions: product list | PRD | 5.2 (A1 to A49) | none | No | Clean |
| 29 | Assumptions: tool guesses | AGENTS | none | 7 tags `[ASSUMPTION: ...]` | Tag name collides with A# | Conflict → Clean (I-20) |
| 30 | Done when (feature) vs the done loop | PRD / AGENTS | 3.2 | L4 rule 1; L5 loop | 7-check list 2 times | Duplicate → Clean (I-17) |
| 31 | Report format and evidence | AGENTS | none | L4 line 80; L5 line 125 | 70 lines vs 25 lines | Conflict → Clean (I-01) |
| 32 | AI test sentences | PRD | F8, 4.3 | none | 2 files own them; 3 say 50 | Conflict → Clean (I-06, I-07) |
| 33 | AGENTS.md size limit and Lessons | AGENTS | none | L5 line 139; line 141 | 141 + 10 = 151 | Conflict → Clean (I-19) |
| 34 | Setup work with no feature ID | AGENTS | none | L4 rule 4 | No | Gap → Decision D2 |
| 35 | Max 5 files per step | AGENTS | none | L5 line 115 | No | Conflict → Decision D3 |
| 36 | Who confirms ("Engineering lead" vs Moo) | PRD | 5.2 (12 rows) | L2, L4 ("ask Moo") | No | Gap → Decision D5 |
| 37 | Checks for PRD 4.1 numbers (300 KB, WCAG) | AGENTS | 4.1 | missing | No | Gap → Decision D6 |

---

## 2. Issue register (ranked by risk)

Each quote was found by search (`grep -n`) in the old files. "Fixed" means the cleaned files carry the FIX.

### High

| ID | Status | Issue and quotes | FIX (paste-ready) | Result |
|---|---|---|---|---|
| I-01 | Conflict | AGENTS line 80 `Paste the last 10 lines of each output in the report.` for 7 checks = 70 lines. Line 125 `25 lines or fewer`. Both cannot hold. | Layer 4 rule 1: `Paste the last 10 lines of each output in an evidence block after the report. The 25-line limit in Layer 5 does not count it.` Layer 5: `25 lines or fewer not counting the evidence block`. | Fixed |
| I-02 | Conflict | AGENTS line 87 `editing Layer 3 Security or this Layer 4` is something to ask Moo about. Line 138: `Never edit this file yourself.` | Delete the clause from rule 2. Line 138 stays as the only rule. | Fixed |
| I-03 | Gap | PRD line 37: `NOT READY TO BUILD until the 3 conditions in the audit verdict are met`. AGENTS has no gate, so the agent could start on a PRD that says not to. | Layer 1: `Read the Status line in PRD Section 1.1 first. If it says NOT READY TO BUILD, stop and ask Moo whether to start anyway.` | Fixed (confirm: D7) |
| I-22 | Conflict | AGENTS line 99: `Backend and hosting are TBD. Build nothing that needs them.` PRD F1 (sign-in by SMS code), F4, F8, F12 and F33 all need a server. Nearly every feature is blocked, and the file does not say so. | Founder decision D1. | Decision |
| I-23 | Gap | AGENTS line 93: `Every change cites one feature ID`. Line 94: `A request with no feature ID: stop and ask.` Installing tools, lint config and `.nvmrc` have no feature ID, so the first piece of work is blocked. | Founder decision D2. | Decision |

### Medium

| ID | Status | Issue and quotes | FIX | Result |
|---|---|---|---|---|
| I-04 | Conflict | PRD line 410 `Feature count: 32 features (F1 to F32)`. The PRD has 39 features and 39 "Done when" lines (its own check says 39). | `Feature count: 39 features (F1 to F39): 33 in v1 and 6 Later (F26 to F31).` | Fixed |
| I-05 | Conflict | PRD line 589 `Screen designs for S1 to S27`. There are 29 screens (S28 and S29 added in 0.2). | `Screen designs for S1 to S29` | Fixed |
| I-06 | Conflict | PRD F8 (line 241): `100 sentences (50 English, 50 Krio)`. Line 567 `50-sentence set`. Line 594 `The 50 test sentences (25 English, 25 Krio)`. Line 610 (R3) `50-sentence set`. | Replace each with the 100-sentence set (50 English, 50 Krio), pointing to F8. | Fixed |
| I-07 | Conflict | Two files own the AI sentences. Line 594 `kopo-ai-test-set.md` and line 598 `kopo-test-sheet.md` ("the 100 AI test sentences (F8)"). | `kopo-test-sheet.md` keeps the hand-worked totals and other lists "except the AI sentences, which are in `kopo-ai-test-set.md`". | Fixed |
| I-09 | Gap | S17 (line 506) lists `share, remind, void, duplicate` but F33 needs turn-off controls and open count. S23 (line 512) lists `data export and delete` but F34 needs sign out, F25(e) needs cancel renewal, F35 needs the PIN. | S17 and S23 purpose cells now name those controls. | Fixed |
| I-10 | Gap | The 80% coverage number is only in AGENTS (line 59, tagged `[ASSUMPTION: number]`). PRD 4.1 has no testing standard, so the PRD does not own a quality number. | New PRD 4.1 row "Test coverage" and new assumption A49 (80%, 1 end-to-end test per screen). AGENTS keeps the command and says `The minimum is the PRD 4.1 Test coverage number.` | Fixed |
| I-11 | Gap | PRD line 564 `for example React-based`. AGENTS pins TypeScript, React, Vitest, Playwright, ESLint, Prettier and gitleaks with no PRD choice or reason behind them. | PRD 4.2: Front end row names React and TypeScript; new "Build and test tools" row gives the reason. Versions stay in AGENTS only. | Fixed |
| I-13 | Duplicate | `docs/kopo-prd-v0.2.md` is typed in AGENTS line 7 and line 98. A new PRD version makes both stale. | One line (Layer 1) names the PRD file. Line 98 now says `git diff on the PRD file`. | Fixed |
| I-14 | Conflict | AGENTS line 72: `never appear in ... AI prompts. ... See PRD Section 4.1, F38 and OQ22.` PRD 3.3 says saved client names do go to the AI provider. F38 is about text safety and OQ22 about provider terms, so neither pointer supports the rule. | `...commits, prompt files or your messages. ... The running app does send saved client names to the AI provider; that is a product rule in PRD 3.3 (Handling sensitive financial data) and 4.1 Privacy.` | Fixed |
| I-19 | Conflict | AGENTS line 139: `must stay under 150 lines`. Line 141: Lessons up to 10 lines. The old file was 141 lines, so 141 + 10 = 151. | File is now 139 lines. Line 139 text: `kept at 139 lines or fewer before Lessons are added`. Room left for Lessons: 10 (139 + 10 = 149). | Fixed |
| I-21 | Gap | PRD F3(c): `a native Krio speaker has reviewed the Krio text`. AGENTS has no rule on Krio the agent writes, so a draft could pass as reviewed. | Layer 3: `Krio text the agent writes is a draft. List each Krio string in the report as "Krio not reviewed" (PRD F3(c)). Never write that a native speaker checked it.` | Fixed |
| I-24 | Conflict | AGENTS line 115: at most 5 changed files. Line 61 needs 1 Playwright test per screen and line 46 needs `en` and `kri` files. A screen with one helper = screen, helper, helper test, `en`, `kri`, e2e = 6. | Founder decision D3. | Decision |
| I-25 | Gap | AGENTS line 95 stops only if the feature block cites an OQ. F8 cites A17 (confirmed after OQ10), F11 cites A46 (OQ18), F33 cites A36 (OQ20), F37 cites A41 (OQ17). None of those stop. | Founder decision D4. | Decision |
| I-26 | Gap | 12 rows in PRD 5.2 say "Engineering lead" confirms. AGENTS only says `ask Moo`. No one is named (PRD OQ11 is open). | Founder decision D5. | Decision |
| I-27 | Gap | PRD 4.1 sets 300 KB, 3G speed and WCAG 2.1 AA. AGENTS has no check for any of them, and cannot add one without a build tool and new packages. | Founder decision D6. | Decision |

### Low

| ID | Status | Issue and quotes | FIX | Result |
|---|---|---|---|---|
| I-08 | Duplicate | PRD line 425 rule 4 `Do arithmetic differently from the app...` and line 429 rule 8 `Write a total, a tax amount or any calculated figure itself.` | Merge into rule 4; old rule 9 becomes rule 8 (nothing cites rule numbers; searched). | Fixed |
| I-12 | Gap | PRD never mentions AGENTS.md. | 4.3 now says `AGENTS.md (project root) holds the coding agent's rules`. | Fixed |
| I-15 | Bloat | AGENTS line 9 `None of those files exist yet.` repeats PRD A28 and goes stale. | Line removed. The rule `If one is missing, write "not created yet"` stays. | Fixed |
| I-16 | Bloat | Tool versions typed in lines 17, 20, 21 and again in install commands 25 and 26. | Versions only in the two install commands. | Fixed |
| I-17 | Duplicate | 5 repeated 8-word runs inside AGENTS (the 7-check list, lines 79 and 119). Gitleaks before commit 3 times (lines 74, 91, 101). Install permission 2 times (lines 28, 84). Push permission 2 times (lines 87, 104). | "The 7 checks" defined once in Layer 2 commands; gitleaks rule once in Layer 3; install rule once in rule 2; push rule once in rule 7. | Fixed |
| I-18 | Conflict | `npm ls --depth=0`: line 27 says before any install, line 113 says first session only. | Line 27 keeps the rule; Workflow step 2 now only compares the folder layout. | Fixed |
| I-20 | Conflict | AGENTS tags 7 guesses `[ASSUMPTION: ...]`, the same word as the PRD's `[ASSUMPTION A#]`, but they are in no list. | Renamed `[UNCONFIRMED: ...]`; the report's "Assumptions made" lists them. | Fixed |

### Kept on purpose (not issues)

| ID | What | Why it stays |
|---|---|---|
| K-1 | Speed and size numbers repeated in F8, F13, F16 and 4.1 | The feature line is the test of the 4.1 standard, with an A16 tag. |
| K-2 | Edge cases (5.3) and the dependency table (4.2) restate features | Each row points to the feature that owns it. |
| K-3 | Coverage reason in AGENTS line 60 | Moo asked for it by name. It is one line. |
| K-4 | Theme 8 sits before Theme 7, and F32 sits in Theme 6 | Moving blocks would only change the layout. IDs must stay stable. |

---

## 3. Founder decisions (nothing below was changed)

| # | Decision for Moo | Recommended default |
|---|---|---|
| D1 | AGENTS rule 6 blocks anything needing a backend. Most PRD features need one. Name a backend and hosting now, or accept that only browser-only work can start? | Name them before the first plan. Until then allow only pure logic in `src/lib` (F37 money maths, F11 GST maths) and screens using fake data. |
| D2 | Setup work (install tools, lint config, `.nvmrc`) has no feature ID. | Allow the commit prefix `SETUP:` for tooling files only, inside a plan Moo approved. No product code. |
| D3 | The 5-file cap collides with one screen plus its tests and two text files. | Keep 5 source files; do not count the test file and the `en` and `kri` text files. |
| D4 | The "stop and ask about OQ" rule misses OQs reached through an assumption. | Also stop when an assumption the feature cites has an OQ in its "Who should confirm" cell. |
| D5 | Who is the "Engineering lead" in PRD 5.2? | Moo answers for that role until PRD OQ11 names someone. |
| D6 | Add checks for the 300 KB limit and accessibility? | Wait until the build tool is named, then ask Moo to approve each new tool. |
| D7 | New gate: stop if the PRD Status says NOT READY TO BUILD (I-03). Applied. | Keep. Moo can say "start anyway" at any time. |

---

## 4. Change log (12 lines)

1. PRD 0.2 to 0.3: fixed the feature count, the S1 to S27 pointer and the three 50-sentence references.
2. PRD: `kopo-ai-test-set.md` now owns the 100 AI sentences; `kopo-test-sheet.md` owns the hand-worked totals.
3. PRD 3.3: merged AI rules 4 and 8; old rule 9 is now rule 8.
4. PRD 3.4: S17 and S23 list the controls the features need.
5. PRD 4.1 and 5.2: new Test coverage row and assumption A49.
6. PRD 4.2 and 4.3: tools named with a reason; pointer to AGENTS.md.
7. AGENTS: the PRD file is named once; the Status gate is added.
8. AGENTS: report evidence block fixes the 70-line against 25-line conflict.
9. AGENTS: removed the "edit Layer 4" clause that contradicted "never edit this file".
10. AGENTS: one definition of the 7 checks; gitleaks, install and push rules each appear once.
11. AGENTS: client-data rule reworded; Krio-draft rule added; `[ASSUMPTION]` renamed `[UNCONFIRMED]`.
12. AGENTS: 141 to 139 lines, so 10 Lessons fit under 150.

---

## 5. Reliability check (10 points)

| # | Check | Result | Evidence |
|---|---|---|---|
| 1 | One owner per topic | Pass | Table in Section 1: 37 topics; every row has one owner. The 6 open rows are founder decisions D1 to D6. |
| 2 | Zero 8-word runs shared | Pass | Overlap script: shared 8-word runs, AGENTS against PRD v0.3 = 0 (was 0). Repeated runs inside AGENTS = 0 (was 5). |
| 3 | Every pointer resolves | Pass | AGENTS cites F3, F3(c), F6, F37, PRD 1.1, 3.2, 3.3, 4.1, 4.2, 4.3 and `**Priority:** Later`: all found in the PRD. `docs/kopo-test-sheet.md` is named in PRD 4.3. AGENTS cites no OQ. |
| 4 | IDs stable | Pass | F 39 to 39, S 29 to 29, OQ 22 to 22, R 14 to 14, E 28 to 28, A 48 to 49 (A49 added; rows A1 to A48 unchanged, none removed). |
| 5 | No stale counts | Pass | Search for `S1 to S27`, `50-sentence`, `50 test sentences`, `32 features` in v0.3: 0 hits outside the report-check line itself. |
| 6 | PRD rules hold | Pass | 39 features and 39 "Done when"; 49 assumption tags and 49 rows with none missing; 0 code blocks; 0 vague words; 5 layers in order. |
| 7 | AGENTS rules hold | Pass | 139 lines (under 150), 12,019 bytes (Antigravity cap 24,000), 0 code fences, 5 layers, 26 "Check:" lines (was 27; 1 dropped as a duplicate), one AGENTS.md in the project. Room for 10 Lessons: 139 + 10 = 149. |
| 8 | Founder decisions untouched | Pass | Pinned versions identical before and after (7 of 7). No number, name or priority changed in the PRD (23 lines removed, 40 added, all listed above). Decisions D1 to D6 not applied. |
| 9 | Every issue has a status | Pass | 27 issues and 4 kept: 21 Fixed, 6 Decision, 4 Kept. |
| 10 | Three files delivered | Pass | `kopo-harmonise-report.md`, `kopo-prd-v0.3.md`, `AGENTS.md`. |

Not checked by me: the 80% rule in the coverage command still exits as the AGENTS file assumes (tagged `[UNCONFIRMED]`).

---

## 6. Counts before and after

| Measure | Before | After |
|---|---|---|
| AGENTS.md lines / bytes | 141 / 11,508 | 139 / 12,019 |
| PRD lines | 751 | 768 |
| 8-word runs shared between the two files | 0 | 0 |
| Repeated 8-word runs inside AGENTS | 5 | 0 |
| Stale PRD counts or pointers | 6 (lines 410, 567, 589, 594, 610, 598) | 0 |
| Hard-coded PRD file names in AGENTS | 2 | 1 |
| Gitleaks-before-commit rules in AGENTS | 3 | 1 |
| Assumption tags in PRD / AGENTS tags with no list | 48 / 7 | 49 / 0 (renamed `[UNCONFIRMED]`) |
| Issues fixed / waiting for a founder decision | 0 / 0 | 21 / 6 |
| Room for Lessons under 150 lines | 8 (151 with 10 Lessons) | 10 |
