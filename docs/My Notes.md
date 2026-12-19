1. kopo-prd-v0.3.md  "Currency | SLE only (told)". Without it, the agent would guess USD, SLL, or multi currency support.   

2\. kopo-prd-v0.3.md  Journey: Mariatu Kamara's design retainer table (SMS sign-in, "Invoice Fatmata Koroma Le 2,500 for logo design, due Friday", confirm, share on WhatsApp, record payment, share receipt). Flow: S6 → S7 → S8 → (Confirm) S14 → S15. The journey is the real world goal and feelings; the flow is the screen path.   

3\. kopo-prd-v0.3.md  F12: "after creating 100 invoices, including 20 created from two browser tabs at the same time, there are zero duplicate numbers." Verify by running a two tab concurrent creation test and checking the saved/exported IDs.   

4\. kopo-prd-v0.3.md  Native Android/iOS apps (out of v1 scope) and Krio voice input (F26, Later), kept out so v1 stays light on slow networks.   

5\. AGENTS.md  Migration: agent writes the migration in an approved plan, Moo runs it, agent never runs or edits it after commit. Git: work on feature/F<number>-<short-name>, never commit to main, never force-push, push only after Moo says yes. Without them, bad schema edits can corrupt billing history and bad merges can hit main or leak secrets.   

6\. kopo-prd-v0.3.md \& AGENTS.md  Stale counts and split test set ownership (39 features, S1–S29, 100 sentences). kopo-ai-test-set.md owns the sentences as one source of truth; AGENTS.md owns tool versions.   

7\. kopo-prd-v0.3.md \& AGENTS.md  Neither file contains a skill with load when or skip when lines (only startup read order). Without gating, extra instructions stay in context every turn and burn tokens.   

8\. kopo-prd-v0.3.md \& AGENTS.md  No sensitive skill file is in the repo. In kɔpɔ's flows (F18, F35, F39), failed or pending payments leave status unchanged, numbers stay masked, and the user gets a plain fallback.   

9\. kopo-prd-v0.3.md Why root: The agent reads the root AGENTS.md automatically. docs/ holds the PRD and other files read when needed.

10\. kopo-prd-v0.3.md the customers asked for our price or services, we sent them an invoice with our business logo and details. Receipt are only issue out after payment 

11\. kopo-prd-v0.3.md the agent first suggest USD and we change it to SLL for method or currency of payment

12\. kopo-prd-v0.3.md the first we change is the method of signup/login most local businal owners are not familiar with the email type of registration in our region and the currency we use here in Sierra Leone is SLL not UDS 

