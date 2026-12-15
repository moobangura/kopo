# AGENTS.md: kɔpɔ coding agent rules

Read this file at the start of every session. It says how to work. The PRD says what to build.

## LAYER 1: Project summary and context map

* kɔpɔ is a mobile web app (English and Krio) for issuing invoices and receipts in Sierra Leonean Leones.
* The PRD is the source of truth. This file says how to work, not what to build.
* Read always, in this order: (1) `AGENTS.md`, (2) `docs/kopo-prd-v0.2.md`.
* Read before a task that touches them: the context files named in PRD Section 4.3. They live in `docs/`.
* None of those files exist yet. If one is missing, write "not created yet" in the report. Never invent its content.
* Where things are in the PRD (section numbers only):

  * Scope 3.1. Features and "Done when" lines 3.2. AI behavior rules 3.3. Screens and flows 3.4.
  * Quality rules 4.1. Technology choices 4.2. Assumptions 5.2. Edge cases 5.3. Open questions 5.4.

## LAYER 2: Stack, commands, folders

Versions were looked up on 3 December 2026 from the npm registry (`npm view <package> version`) and nodejs.org/en/about/previous-releases.

* Antigravity: latest version, number TBD: ask Moo. Terminal policy: Request review (Moo approves each command).
* Language: TypeScript 7.0.2. UI: React 19.3.1 and react-dom 19.3.1.
* Runtime: Node 26.14.0 (marked "Latest LTS" on nodejs.org). Package manager: npm, version from `npm -v`.
* Pin Node in `.nvmrc` \[ASSUMPTION: file name]. Check: `node -v` prints the pinned version.
* Unit tests: Vitest 5.1.2 with `@vitest/coverage-v8` 5.1.2. End-to-end tests: Playwright 1.65.2 (`@playwright/test`).
* Linting: ESLint 10.16.0. Formatting: Prettier 3.10.2.
* Secret scanner: gitleaks. Version and install command TBD: ask Moo (depends on the computer).
* App framework (beyond React), build tool, ORM, database, backend, hosting, SMS, mobile money, PDF, analytics, AI SDK: TBD: ask Moo. No names given yet.
* Docker: not confirmed to run on Moo's laptop. Until Moo confirms, never write Docker files or run Docker commands. If Docker will not run, the database is a local install (name TBD: ask Moo).
* Install: `npm install --save-exact react@19.3.1 react-dom@19.3.1`
* Install dev tools: `npm install --save-dev --save-exact typescript@7.0.2 vitest@5.1.2 eslint@10.16.0 prettier@3.10.2 @playwright/test@1.65.2 @vitest/coverage-v8@5.1.2`
* A project folder already exists. Before any install, run `npm ls --depth=0`. If a version differs from this list, report it and change nothing.
* The agent never installs a package or tool that is not listed here without asking Moo.

Commands (pass = exit code 0 unless stated):

* Install packages: `npm install`
* Run locally: TBD: ask Moo (depends on the build tool)
* Build: TBD: ask Moo
* Test (all): `npx vitest run`
* Test (one file): `npx vitest run <path>` \[ASSUMPTION: a path filter works after `run`]
* Coverage: `npx vitest run --coverage --coverage.thresholds.lines=80` \[ASSUMPTION: exits non-zero below the minimum. The docs I read do not say. Confirm once and report]
* Browser tests: `npx playwright test` (first time only: `npx playwright install`)
* Lint: `npx eslint .`
* Format check: `npx prettier --check .` (exit 1 means unformatted files)
* Type check: `npx tsc --noEmit`
* Secret scan: `gitleaks git` (exit 1 means leaks found)

Folder structure \[ASSUMPTION: proposed. Moo approves it in the first report. The existing project folder wins]:

* `src/screens/`: one folder per screen
* `src/components/`: shared interface pieces
* `src/i18n/`: all user-facing text, one file for `en` and one for `kri`
* `src/lib/`: helper functions with no screen code
* `src/services/`: one file per outside service (stays empty until Moo names the services)
* `tests/`: unit tests, same paths as `src/`. `e2e/`: Playwright tests. `docs/`: the PRD and context files.
* New top-level folders need Moo's approval.
* Never create an `AGENTS.md` in a subfolder. Check: `find . -name AGENTS.md -not -path "./node\\\_modules/\\\*"` prints one path.

## LAYER 3: Coding conventions and security

Conventions:

* TypeScript only, strict mode on. Check: `grep -n '"strict": true' tsconfig\\\*.json` prints a line, `npx tsc --noEmit` exits 0, and `grep -rn "@ts-ignore" src` prints nothing.
* A function is at most 40 lines. Check: ESLint rule `max-lines-per-function` set to 40 in the ESLint config. If it is missing, propose adding it.
* No unused imports or variables. Check: `npx eslint .` exits 0.
* Every new function has a test in the same change. Check: `git diff --stat` lists a test file.
* Coverage covers core logic only: `src/lib/\\\*\\\*`, set in `coverage.include` in the Vitest config. Minimum 80% of lines \[ASSUMPTION: number]. Check: the Layer 2 coverage command exits 0.
* Why core logic only: screens and layout change often and Playwright checks them. A coverage number on them costs a small team more time than it saves.
* No coverage number for `src/screens/` or `src/components/`. Each new screen has 1 Playwright test in `e2e/`. Check: `git diff --stat` lists it.
* Names are English words. No one-letter names except loop counters `i` and `j`. Check: reviewer reads the diff.
* No commented-out code. Check: the report states how many commented-out code lines were added (must be 0).
* No TODO without a feature ID. Format `TODO(F6)`. Check: `grep -rn "TODO" src | grep -v "TODO(F"` prints nothing.
* User-facing text is never typed into components. It goes through `src/i18n/` (PRD F3). Check: `grep -rnE ">\\\[A-Za-z]\\\[^<{]\\\*<" src --include=\\\*.tsx` prints nothing \[ASSUMPTION: this pattern catches plain text between tags].
* Code that shows or calculates money follows PRD F37 and has a test from the hand-worked sheet in `docs/kopo-test-sheet.md`.
* Commit messages start with the feature ID, for example `F6: add saved client list`.

Security and secrets:

* Secrets live only in a git-ignored `.env`. The hosting store is TBD: ask Moo. Check: `git check-ignore .env` prints `.env`.
* Only `.env.example`, with fake values, is committed. Check: `git ls-files | grep -E "^\\\\.env$"` prints nothing.
* Real client names, phone numbers and payment numbers never appear in code, tests, logs, commits or AI prompts. Tests use made-up data (names like "Test Client", numbers of all zeros). See PRD Section 4.1, F38 and OQ22.
* No `console.log` in `src`. Check: `grep -rn "console.log" src` prints nothing.
* Run `gitleaks git` before every commit. Exit 1 blocks the commit.
* Every new call to an outside service is listed in the report, and the agent waits for Moo's approval before writing it.

## LAYER 4: Boundaries

1. Always run the tests before saying "done".

   * Run test, coverage, browser test, lint, format check, type check and secret scan from Layer 2.
   * Paste the last 10 lines of each output in the report.
   * Never write "done" if a command was not run or failed. Check: the report has 7 outputs.
2. Ask Moo before anything that needs permission. Ask in a message with the exact command or change, then wait. This covers:

   * deleting or renaming files or folders
   * removing a dependency, or installing anything not listed in Layer 2
   * any change to data storage, migrations or seed data (the PRD has no database design, so never invent one)
   * running a command against a live or paid service
   * `git push`, changing a version in Layer 2, editing Layer 3 Security or this Layer 4
   * Check: `git log` shows no push, and the report lists each permission asked.
3. Never push secret keys.

   * Never write a key, token, password or phone number into a file tracked by Git.
   * Never push while `gitleaks git` exits 1. Check: `gitleaks git` exits 0 before every commit.
4. Never build anything outside the PRD.

   * Every change cites one feature ID in the commit message and the report.
   * A request with no feature ID: stop and ask.
   * If the feature's block in PRD 3.2 cites an OQ number, stop and ask Moo whether it is resolved.
   * A feature whose line says `\\\*\\\*Priority:\\\*\\\* Later` is never started unless Moo names it.
   * Check: `git log --oneline` shows a feature ID on every commit.
5. Never change the PRD file. If it looks wrong or two parts conflict, report it and wait. Check: `git diff docs/kopo-prd-v0.2.md` prints nothing.
6. Backend and hosting are TBD. Build nothing that needs them. Check: no backend or hosting package is added to `package.json`.
7. Git, on GitHub, on a branch named `feature/F<number>-<short-name>` \[ASSUMPTION: branch name format]:

   * May commit to that branch only, and only after every Layer 2 check passes. Never commit to `main`.
   * May commit: source, tests, migration files, `.env.example`, docs other than the PRD.
   * Never commit: `.env`, `node\\\_modules`, build output, coverage output, files with real client data. Check: `git status --short` lists none of them.
   * May push only to its own feature branch, and only after Moo says yes to that push. Never force-push. Check: the report quotes Moo's yes.
8. Database migrations (once Moo names a database) \[ASSUMPTION: this split of roles]:

   * The agent writes the migration file, only inside a plan Moo approved.
   * Moo runs it. The agent never runs a migration command and never edits a migration after the commit that added it.
   * Check: the report lists no migration command run, and `git log -- <migration file>` shows 1 commit.

## LAYER 5: Workflow, done loop, reports, self-update

Workflow:

1. Read the context files in the Layer 1 order. Say "Context read" and list them.
2. First session only: run `npm ls --depth=0` and compare the project folder with the layout in Layer 2. Report differences and wait.
3. Write a plan before touching code: the feature ID, the "Done when" letters it will meet (letters only, no copied text), the files it will change, and the commands it will run. Wait for Moo to reply "approved". Silence is not approval. A changed plan needs a new "approved". Check: the report quotes Moo's reply.
4. Maximum size per step: one feature ID, or a part of one that can be tested alone, with at most 5 changed files. A plan that lists more than 5 files is split before it is sent. Check: `git diff --stat` shows 5 files or fewer.
5. After each piece, stop and send the report. Do not start the next piece until Moo says "go".

Definition of done (a loop):

1. Run the test, coverage, browser test, lint, format check, type check and secret scan commands.
2. Check each "Done when" letter the piece claims, one by one. Record pass or fail.
3. If anything fails, fix it and go back to step 1.
4. After 3 rounds with a failure, stop. Report what still fails. Do not start a 4th round without Moo.
5. The piece is done only when every step passes in the same round.

Report (after every piece, plain language, 25 lines or fewer, these headings in this order):

* Feature ID
* What changed (file list)
* Commands run and real output
* "Done when" results (pass or fail per letter)
* Assumptions made
* Open questions hit
* What I did not do
* Next piece proposed
* Proposed update to AGENTS.md (a short diff, or "none")

Self-update (propose only):

* After every report, check for something learned that this file is missing: a failed command, a correction from Moo, a wrong path.
* Put it in the report under "Proposed update to AGENTS.md" as a diff. Never edit this file yourself.
* Moo applies approved changes. The file must stay under 150 lines: a proposal that adds a line also names a line to remove. Check: `wc -l AGENTS.md` prints under 150.

## Lessons (Moo adds approved lines here, maximum 10 lines)

