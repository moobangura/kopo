# kɔpɔ PRD audit

**Document audited:** `kopo-prd.md`, labeled Version 1.0, dated 28 November 2026
**Audit date:** 29 November 2026
**Method:** four-reviewer debate, then scorecard, reliability check, ranked fixes, verdict. The revised PRD is in `kopo-prd-v0.2.md`.
**How to read this:** each finding has an ID (D1 to D26 for the rounds, D27 to D30 for the cross-fire). Section 4 maps fixes back to these IDs. Every quote was checked against the PRD file by a search, not from memory.

---

# 1. Debate transcript

## Round 1: Layer 1 and Layer 2 (Amie leads)

> **Amie, Major (D1)**
> **Quote:** "A revenue figure in Leones cannot be set until the paid plan price is decided (OQ2)." (Section 1.3, supporting figure)
> **Problem:** The founder's lead goal is revenue, but goal G1 is measured only as a head count of paid users. No Leone amount is written and no counting rule is given, so "revenue" cannot be checked at month 6.
> **In plain words:** The goal you care about most has no money number yet, and nobody has written down how it will be counted.
> **Challenge to Ibrahim:** You will call "100 paying users" testable. It is a count, not revenue, and it hides price changes and refunds.
> **FIX:** Add a "How measured" column to the goals table. For G1 write: "Counted as accounts with an active paid plan on the last day of month 6, from the admin report. Revenue target in SLE = 100 x plan price, written into G1 when OQ2 is decided (19 December 2026)."

> **Amie, Major (D2)**
> **Quote:** "Many of these people bill clients through WhatsApp messages, handwritten notes or verbal agreements." (Section 1.2, The problem) and "Informal billing can cost credibility with larger clients and organizations, which often require an invoice before they release payment." (Section 1.2, The problem)
> **Problem:** Both statements describe the market as fact. No research was provided, yet neither line carries an assumption tag. Only the line about existing tools does.
> **In plain words:** You wrote what you believe about users as if it were proven, and the document does not mark it as a belief.
> **Challenge to Mariama:** You will say anyone in Freetown knows this. The document's own rule says anything the founder did not state is tagged, and the founder stated neither.
> **FIX:** Add **[ASSUMPTION A34]** to both lines and list it in Layer 5: "Problem statements about how users bill today come from general knowledge, not research. Confirm with 10 user interviews (OQ16)."

> **Ibrahim, Major (D3)**
> **Quote:** "Median time from typing the sentence to confirming the invoice" (Section 1.3, G4)
> **Problem:** No stopwatch rules: which users, which network, whether AI waiting time and reading time count. The baseline is "Unknown" in all four goals, so no goal can show improvement.
> **In plain words:** You cannot say "faster" without first measuring how long it takes today.
> **Challenge to Amie:** You accepted "Unknown" baselines because they are labeled assumptions. A label does not make a goal measurable.
> **FIX:** Add this to G4: "Baseline: 10 target users each bill the same sample job by their usual method (WhatsApp message or notebook) with a stopwatch; the median is the baseline. G4 is met only if kɔpɔ's median is shorter than that baseline and is 90 seconds or less." Add OQ16 for running the test.

> **Mariama, Major (D4)**
> **Quote:** "She sends a professional invoice in under two minutes from her phone and sees which clients have paid" (Section 2.1, Persona 1, Success looks like) and "Share of new sign-ups who confirm their first invoice within 24 hours of sign-up" (Section 1.3, G3)
> **Problem:** Two minutes is compared with nothing. A WhatsApp message with a price can take less. Before a first invoice she must pass SMS sign-in, business setup and a payment method, and no time limit is set for that first path. Goal G3 lets a 20-minute first session pass.
> **In plain words:** If the first use feels slower than WhatsApp, she goes back to WhatsApp.
> **Challenge to Amie:** G3 measures "within 24 hours", which tells you people came back, not that the first try was short.
> **FIX:** Add to G3: "and the median time from first opening the app to the first confirmed invoice is 6 minutes or less [ASSUMPTION A35]." Use the stopwatch test from D3 to check it.

> **Aisha, Critical (D5)**
> **Quote:** "Wants her data protected from the relative who shares the phone" (Section 2.2, Journey 3, step 1) and "(d) the user stays signed in for 30 days on the same device unless they sign out." (F1, Done when)
> **Problem:** The persona need is written, but no feature meets it. ABSENT: I searched Layer 3 features for PIN, lock, and sign out of all devices and found nothing. R6 says "30-day sign-in with option to sign out everywhere; consider optional PIN in a later version", and no feature provides that option either. For 30 days a relative can open the invoices and the saved Orange Money and bank numbers.
> **In plain words:** Isatu's phone is shared, and anyone who picks it up can see her customers and her payment numbers for a month.
> **Challenge to Amie:** You rated the personas sound. A persona need that no feature meets is a gap in the PRD.
> **FIX:** Change F1(d) to a 7-day sign-in after last use [ASSUMPTION A37]. Add F34 (sign out and clear data on the device, plus sign out of all devices) and F35 (app lock PIN, also asked when a new device signs in). Replace the R6 and E11 text to point to F34 and F35.

## Round 2: Layer 3 features and scope (Ibrahim leads)

> **Amie, Major (D6)**
> **Quote:** "(b) after a confirmed payment, the invoice limit is lifted within 60 seconds" (F25, Done when) and "manual plan activation by Moo" (R2, Mitigation)
> **Problem:** F25 is a Must have but needs a payment provider that OQ4 says is not chosen. The way out ("manual plan activation by Moo") appears only in the risk table. If no provider is signed, G1 cannot be met.
> **In plain words:** The feature that earns money depends on a partner you have not signed, and the backup plan is hidden in the risks.
> **Challenge to Ibrahim:** You will want F18 moved up or down. Changing its priority does not create a way to take payment.
> **FIX:** Add F25(f): "(f) if no payment provider is live, the upgrade screen shows a payment code and a contact number; Moo activates the plan within 1 business day [ASSUMPTION A43]; Settings then shows 'Paid plan active'." Keep F18 as Should have.

> **Ibrahim, Major (D7)**
> **Quote:** "(c) a saved profile appears correctly on the next invoice preview." (F2, Done when) and "(a) the page shows the same content as the invoice preview" (F17, Done when)
> **Problem:** "Correctly" and "same content" are not defined. Test table of 14 "Done when" lines follows; 3 fail and 2 are weak.
>
> | Line | Exact quote | Verdict |
> |---|---|---|
> | F1(d) | "the user stays signed in for 30 days on the same device unless they sign out" | Testable; wrong value (D5) |
> | F2(c) | "a saved profile appears correctly on the next invoice preview" | FAIL: "correctly" undefined |
> | F5(c) | "editing a payment method changes it on invoices not yet sent, and leaves already-sent invoices unchanged" | PASS |
> | F6(b) | "typing the first 2 letters of a client name shows matching clients within 1 second for an account with 500 clients" | PASS |
> | F8(a) | "the draft has the correct client, amount and due date in at least 90% of English cases and 80% of Krio cases" | Weak: the test set does not exist (D12) |
> | F11(a) | "rounded to the nearest 0.01, in 20 out of 20 test cases" | PASS |
> | F12(a) | "there are zero duplicate numbers" | PASS |
> | F13(c) | "the PDF opens and is readable in Chrome on Android and Safari on iOS" | FAIL: "readable" undefined (D8) |
> | F15(c) | "the count resets at 00:00 on the 1st of each month Freetown time (GMT)" | PASS |
> | F17(a) | "the page shows the same content as the invoice preview" | FAIL: no field list |
> | F18(a) | "a client can start a mobile money payment from the client page and complete it in a test environment" | Weak: no half-working cases (D13) |
> | F19(b) | "an unpaid invoice becomes Overdue at 00:00 the day after its due date, Freetown time" | PASS |
> | F22(a) | "results appear within 1 second for an account with 500 documents" | PASS |
> | F25(b) | "the invoice limit is lifted within 60 seconds" | PASS, but depends on a provider (D6) |
>
> **In plain words:** A "done" check that two people can read differently is not a check.
> **Challenge to Mariama:** You will point to F2(a), where 8 of 10 users finish in 3 minutes, as the real test. It is. Line (c) still cannot be marked pass or fail.
> **FIX:** Rewrite F2(c): "(c) after saving, the next invoice preview shows the business name, phone number, address and logo exactly as entered, in 10 of 10 test profiles, including names that contain the letters ɔ and ɛ." Rewrite F17(a): "(a) every field listed in F13(a) appears on the page, in the same order, in 10 of 10 test invoices."

> **Ibrahim, Major (D8)**
> **Quote:** "(c) the PDF opens and is readable in Chrome on Android and Safari on iOS." (F13, Done when) and "A server-side PDF generation service" (Section 4.2, PDF generation)
> **Problem:** The PDF is the one document every client sees. ABSENT: I searched for font, character, and page count and found nothing. The product name contains "ɔ", and Krio text will too. A font without that letter prints a box or a question mark. Invoices with many lines can also run over a page. The 500 KB limit in F13(b) has no logo size rule beside it.
> **In plain words:** If the PDF shows boxes where the letter ɔ should be, the invoice looks broken to the client.
> **Challenge to Aisha:** You care about logo safety. A perfectly safe logo can still push the PDF over 500 KB.
> **FIX:** Rewrite F13(c): "(c) on 3 named phones (an Android with 2 GB of RAM, a Samsung Android, an iPhone) the PDF opens; for invoices of 1, 10 and 30 line items no line is cut off at the page edge and multi-page PDFs show page numbers; the letters ɔ and ɛ appear as letters, not boxes or question marks, in 10 of 10 test PDFs."

> **Mariama, Major (D9)**
> **Quote:** "rounded to the nearest 0.01" (F11, Done when) and "Records a Le deposit when the client pays by Afrimoney" (Section 2.2, Journey 2, step 4)
> **Problem:** ABSENT: I searched for decimals, thousands separators and a largest amount and found nothing. Examples write "Le 2,500", but no rule says how amounts are typed, shown, added or rounded. Rounding to 0.01 can produce totals with cents that she would not get by hand. Journey 2 even writes a deposit with no amount.
> **In plain words:** She will add the numbers on her phone calculator, and if kɔpɔ shows a different total, she stops trusting it.
> **Challenge to Ibrahim:** Your F11(a) test passes when tax equals subtotal times rate, yet the total shown can still differ from a hand sum.
> **FIX:** Add F37 (Leone amounts and rounding) with a hand-worked test: "on 20 test invoices the app's total equals the total worked by hand and written on the test sheet." Add OQ17 on whole-Leone rounding and whether users quote prices on an older Leone scale.

> **Aisha, Major (D10)**
> **Quote:** "optionally a logo and a tax ID" (F2, Description)
> **Problem:** ABSENT: I searched for logo file type, size, upload and image check and found nothing apart from F2 and F13(a). Whatever the user uploads appears on every invoice sent to clients. A file that is not really an image, a huge photo that stalls a 2 GB phone, or a photo with hidden location data are all unaddressed.
> **In plain words:** A logo upload is a door into your system, and the PRD does not say who may come through it.
> **Challenge to Ibrahim:** You named uploads as a browser limit in the brief, yet your test table has no upload line.
> **FIX:** Add F36 (logo upload rules): PNG and JPEG only, 2 MB maximum, shrunk to 300 px wide and 100 KB or less, hidden photo data removed, files that are not real images refused.

## Round 3: Layer 3 AI behavior rules, screens and flows (Mariama leads)

> **Amie, Major (D11)**
> **Quote:** "client opens link → S24 → payment details copied or mobile money payment → (status updates) → S25 (receipt)" (Section 3.4, Main flows, flow 9)
> **Problem:** Flow 9 shows only the success path. ABSENT: I searched for expired link, turned-off link and report screens and found nothing. Once links can be turned off or can expire (D21), the client needs a screen for that. A client who meets something wrong also has nowhere to report it (D15).
> **In plain words:** The client's page only works when everything goes right.
> **Challenge to Mariama:** You will say fewer screens use less data. These are two static pages.
> **FIX:** Add S28 (App lock), S29 (Report this invoice), and an "unavailable" state to S24. Add flows 11 and 12 covering link turned off and report sent.

> **Ibrahim, Major (D12)**
> **Quote:** "the draft has the correct client, amount and due date in at least 90% of English cases and 80% of Krio cases" (F8, Done when) and "This example sentence must be verified by a native Krio speaker before use as a test case." (Section 3.3, Example 2)
> **Problem:** The test set is 25 sentences per language and does not exist yet. With 25 Krio sentences, one sentence moves the score by 4 points, so 80% cannot be told apart from 72%. Nobody is named to write the sentences.
> **In plain words:** A test with 25 questions cannot tell you if the AI really understands Krio.
> **Challenge to Amie:** You rank F8 as a Must have, which is right. Without a real test set it cannot be checked.
> **FIX:** Change F8(a): "on a test set of 100 sentences (50 English, 50 Krio) written by native speakers from user interviews, run twice, the draft has the correct client, amount and due date in at least 90% of English and 80% of Krio cases [ASSUMPTION A47]." Add context file `kopo-ai-test-set.md` as a build prerequisite.

> **Mariama, Major (D13)**
> **Quote:** "(c) a failed or cancelled payment leaves the invoice status unchanged and shows the client a message" (F18, Done when) and "(d) fees and who pays them are displayed before the client confirms (see OQ5)" (F18, Done when)
> **Problem:** Failed and cancelled are covered. The common mobile money case is not: money leaves the client, and no confirmation reaches kɔpɔ. ABSENT: I searched for pending, no confirmation and duplicate payment and found nothing. The client is also not told which business number they are paying.
> **In plain words:** The worst case is the client saying "I paid" while the invoice says "unpaid".
> **Challenge to Ibrahim:** Your note on F18(a) asked only for provider testing. Real networks fail halfway, and a test environment does not show that.
> **FIX:** Add F18(e) to (g): "(e) if no confirmation arrives within 15 minutes of the client starting a payment, the invoice detail shows 'Payment pending, not confirmed', the status does not change and the user can record the payment by hand [ASSUMPTION A42]; (f) before paying, the client sees the business name, the last 4 digits of the receiving number, the fee in Leones and the total they will pay; (g) a payment that is confirmed late updates the status within 60 seconds and is never counted twice."

> **Mariama, Major (D14)**
> **Quote:** "Plain words at a primary-school reading level, sentences of 15 words or fewer, no financial jargon" (Section 3.3, Tone and language)
> **Problem:** Fifteen words is countable. "Primary-school reading level" is not a test, and nothing checks the Krio wording of Confirm, GST, balance or overdue.
> **In plain words:** If the owner cannot read the Confirm screen, she may confirm a wrong amount.
> **Challenge to Aisha:** You will rank text safety above this. A reader who misunderstands a screen confirms wrong amounts (E6), which is also a harm.
> **FIX:** Add F3(e): "(e) in a test with 10 target users, at least 8 correctly say what each of these 6 buttons does: Create invoice, Confirm, Share, Record payment, Create receipt, Upgrade; run once in English and once in Krio [ASSUMPTION A47]."

> **Aisha, Critical (D15)**
> **Quote:** "Polite and direct. No jokes about money or about clients." (Section 3.3, Tone and language) and "I cannot send invoices. You decide when to send, after you confirm a draft." (Section 3.3, Example 5)
> **Problem:** Example 5 covers a user telling the AI to break rules. ABSENT: I searched for abuse, scam, threat and report and found nothing. Notes, item names and the AI sentence are shown to the user's client on a public page. A user could send a threatening or scam invoice through kɔpɔ, and the client has no way to report it.
> **In plain words:** kɔpɔ could be used to send scary or fake invoices, and the PRD has no brake.
> **Challenge to Mariama:** Reading level is a quality issue. A scam invoice reaching a real person is harm, and it harms kɔpɔ's name as well.
> **FIX:** Add F38 (text safety): length limits, plain-text display, an AI that refuses to write threats or insults, and a "Report this invoice" button on the client page that reaches support within 2 business days [ASSUMPTION A45].

> **Aisha, Major (D16)**
> **Quote:** "the typed sentence, and the names of saved clients for matching" (Section 3.3, Handling sensitive financial data) and "typed sentences are not used for model training" (Section 5.2, A21)
> **Problem:** Client names leave the app and go to an outside AI provider. A21 is a promise of the app's, not a term the provider has signed. ABSENT: I searched for provider data retention and found nothing.
> **In plain words:** You are sending your users' customers' names to another company, and you have not read what that company does with them.
> **Challenge to Ibrahim:** You see the AI as a cost and speed question. It is also a privacy question.
> **FIX:** Add a dependencies table in Layer 4 with the row: "AI provider: written terms on storing and training reviewed by Moo before launch (OQ22); until then no real client names are sent in tests."

## Round 4: Layer 4 quality rules, technology, context files (Ibrahim and Aisha lead)

> **Amie, Major (D17)**
> **Quote:** "AI cost 0.01 US dollars (about 1 US cent) or less per drafted invoice, and 0.15 US dollars or less per free user per month" (Section 4.1, Cost limits)
> **Problem:** The cap covers free users only. Nothing sets a cost limit for paid users, and the plan price is unknown (OQ2). If paid users draft many invoices, cost could exceed revenue.
> **In plain words:** You limited what free users cost, but not what paying users cost.
> **Challenge to Mariama:** Your data-use concerns do not cover cost, which is where a revenue goal can fail.
> **FIX:** Add: "For paid users, the monthly AI cost ceiling is set when OQ2 is decided; until then 0.15 US dollars per user per month applies to all users [ASSUMPTION A48]."

> **Ibrahim, Major (D18)**
> **Quote:** "the typed text stays on screen and in the browser for 24 hours" (Section 4.1, Connectivity) and "unsent drafts are visible to anyone who opens the app while signed in, which is noted in Help" (E11)
> **Problem:** Browsers can remove saved site data without warning, including Safari on iPhone when a site is unused for a period. The message "Your text is saved here" is a promise the phone can break. The text also stays after sign-out, which clashes with E11.
> **In plain words:** The app tells people their typing is safe, and the phone can quietly delete it, or leave it for the next person.
> **Challenge to Aisha:** You will want browser storage removed entirely. A user on a weak network who loses a typed sentence is worse off.
> **FIX:** Keep the 24 hours but add: "typed text is deleted at sign-out; if the phone removes it earlier, the user sees 'Your phone removed the text you typed. Please type it again.'; no confirmed invoice is lost" [ASSUMPTION A44]. Add these as F34(c) and F34(d). Change the message in Section 4.1 to "No connection. Your text is kept on this phone for up to 24 hours or until you sign out."

> **Ibrahim, Major (D19)**
> **Quote:** "An SMS provider with confirmed Sierra Leone delivery (coverage to be verified before choosing)" (Section 4.2, Sign-in and SMS), "add email sign-in as backup" (R4, Mitigation) and "offered email sign-in if available" (E21)
> **Problem:** Email sign-in is promised in two places and exists in no feature, screen or Done when. ABSENT: I searched for fallback when the AI service, the payment provider or PDF creation fails and found nothing.
> **In plain words:** If the text message does not arrive, or the AI is down, the PRD does not say what the user sees.
> **Challenge to Amie:** You will call email sign-in a small add. For a small team with no budget it is a whole second sign-in path.
> **FIX:** Add F39 (what still works when a service is down) and a dependencies table with a fallback per service. Remove "offered email sign-in if available" from E21 and change R4 to "contact support". Add OQ19 on backup sign-in.

> **Mariama, Major (D20)**
> **Quote:** "First screen usable in 5 seconds or less on a 3G-speed connection (about 1.6 Mbps download, 300 ms delay); initial download 300 KB or smaller after compression" (Section 4.1, Speed: first load)
> **Problem:** ABSENT: I searched for data used per invoice and found nothing. A 300 KB first load means little if each AI draft and each PDF eats more of her prepaid bundle.
> **In plain words:** She pays for data by the megabyte, and the PRD only counts seconds.
> **Challenge to Ibrahim:** Your 8-second draft target matters less to her than what each draft costs in data.
> **FIX:** Add a "Data use" row to Section 4.1: "From the Home screen to sharing one AI-drafted invoice, no more than 400 KB downloaded and uploaded in total after first load, not counting a PDF download [ASSUMPTION A16]."

> **Aisha, Critical (D21)**
> **Quote:** "invoice links use unguessable identifiers of at least 20 random characters" (Section 4.1, Security), "a client sees only the invoice or receipt shared with them by link." (Section 4.1, Privacy) and "the client-facing links of deleted invoices show an" (F4, Done when)
> **Problem:** ABSENT: I searched for link expiry, turning a link off and view limits and found nothing. Links stop working only when the account is deleted. The page shows payment numbers to anyone holding the link, and a link forwarded to a stranger stays live forever.
> **In plain words:** An invoice link is a key left in the door. It never expires, and the owner cannot take it back.
> **Challenge to Ibrahim:** "Unguessable" is a build claim. The harm comes from links that are forwarded or leaked, not guessed.
> **FIX:** Add F33 (invoice link control and expiry): turn off in one tap, expiry 180 days after due date [ASSUMPTION A36], rate limit, "do not list in search" instruction, and a count of opens shown to the owner. Rewrite the Security line to "in a test of 100,000 random link guesses, none opens an invoice."

> **Aisha, Major (D22)**
> **Quote:** "the user contacts support, who verify identity by a method the team defines" (E13)
> **Problem:** A text message code is the only key to the account. Whoever gets the phone number, from a lost SIM or a recycled number, gets every invoice and every saved payment number. Nothing tells the real owner that a new device signed in.
> **In plain words:** If someone else ends up with your phone number, they become you in kɔpɔ.
> **Challenge to Mariama:** You will object that a PIN adds friction. A stolen account costs more than one extra tap.
> **FIX:** Add F35(f): "if a PIN is set, a sign-in on a new device needs the SMS code and the PIN; every other signed-in device shows 'A new device signed in on [date]' at next open." Point E13 to OQ19.

## Round 5: Layer 5 risks, assumptions, edge cases, open questions, then cross-fire

> **Amie, Major (D23)**
> **Quote:** "Measure first-month usage; test other limits or paid features if conversion is under 4% after 3 months" (R5, Mitigation)
> **Problem:** The trigger (4% at 3 months) and G2's target (8% at 6 months) are two untagged numbers. ABSENT: I searched for a retention goal and found nothing. A user who creates one invoice and leaves is counted as success under G3.
> **In plain words:** You measure who starts, not who stays.
> **Challenge to Ibrahim:** You tested lines and counts. A goal set with no stay-or-leave measure passes every test you ran.
> **FIX:** Add goal G5: "Share of users who confirmed an invoice in month 1 and confirm at least one in month 2: 40% [ASSUMPTION A35]." Tag the R5 numbers under A48.

> **Ibrahim, Minor (D24)**
> **Quote:** "(OQ11 relates)" (E13), "The AI box accepts up to 500 characters" (E22) and "#### F32. Help and feedback" (Theme 6)
> **Problem:** OQ11 is about budget and team and has nothing to do with phone numbers. The 500-character AI limit appears only in an edge case, not in F8. Feature F32 sits before F26 in the file.
> **In plain words:** Small slips like these make a tester stop trusting the document.
> **Challenge to Amie:** You will call these cosmetic. A wrong cross-reference sends the engineer to the wrong decision.
> **FIX:** Replace "(OQ11 relates)" with "(OQ19)". Add to F8: "(f) input longer than 500 characters is refused with a message that states the limit." Add a line under Theme 6: "Feature IDs keep their numbers; F32 stays here."

> **Mariama, Major (D25)**
> **Quote:** "In v1 the user voids the receipt by deleting the recorded payment and notes the refund on the invoice" (E10) and "(d) a recorded payment can be deleted by the user, and the status and balance update accordingly." (F20, Done when)
> **Problem:** F21 has no way to void a receipt. If the user deletes a payment, the receipt already shared with the client still looks valid. The client holds a receipt for a payment kɔpɔ no longer shows.
> **In plain words:** A receipt in the client's hand must not say "paid" when the owner's book says otherwise.
> **Challenge to Aisha:** You will treat this as a data-accuracy issue. It is a trust issue between her and her customer.
> **FIX:** Add F21(e): "(e) deleting a payment that has a receipt changes that receipt to 'Void' on the owner's list and on the client's link, within 60 seconds."

> **Aisha, Major (D26)**
> **Quote:** "The default rate is 15%, editable" (F11, Description) and "GST: off." (Section 3.3, Example 1)
> **Problem:** ABSENT: I searched for whether new accounts start with GST on or off and found nothing. The founder said GST is shown and can be turned off. Example 1 shows "GST: off." A user who is not registered for GST could charge 15% to clients without knowing it is a problem. The PRD names the question (OQ9) but sets no safeguard.
> **In plain words:** The app may show a tax line that the user has no right to charge.
> **Challenge to Amie:** You will keep GST on by default, as the founder said. Fine, but the user must be told once what it does.
> **FIX:** Add F11(e): "(e) new accounts start with GST on at 15% and the first time the user opens an invoice form they see once: 'GST is switched on. Switch it off if you do not charge GST.' [ASSUMPTION A46]." Fix Example 1 to show GST on. Add OQ18 for the tax advisor.

### Cross-fire

> **Amie vs Ibrahim (D27), Minor**
> **Quote:** "a test set of 50 sentences (25 English, 25 Krio)" (F8, Done when)
> **Argument:** Ibrahim's D12 demands 100 sentences from a small team with no budget. Writing them is days of unpaid work. Keep 50.
> **Ibrahim's answer:** His flaw was not saying who writes them. Two native speakers can write 100 sentences in one day from interview notes. At 50 total (25 Krio), one sentence moves the score by 4 points. The ruling: finding stands, set size 100.
> **FIX:** Keep D12's fix. Add "written by two native speakers in one working day" as the plan.

> **Ibrahim vs Aisha (D28), Minor**
> **Quote:** "Wants her data protected from the relative who shares the phone" (Section 2.2, Journey 3, step 1)
> **Argument:** Aisha's PIN in a web app is only a screen lock in the browser. It stops a curious relative, not a determined person with browser tools. Calling it protection is false comfort.
> **Aisha's answer:** Her flaw was the word "protection". The PIN keeps out casual snooping and nothing more. The finding stands with that wording.
> **FIX:** Add to F35's description: "The PIN keeps out casual snooping by someone who borrows the phone. It does not stop a person with technical skill, and the Help screen says so."

> **Mariama vs Aisha (D29), Minor**
> **Quote:** "Needs the code to arrive within 60 seconds or she may leave" (Section 2.2, Journey 1, step 2)
> **Argument:** A user who leaves over a 60-second delay will leave over a PIN. A Must have PIN adds friction to every session and works against G4.
> **Aisha's answer:** Her flaw was not saying the PIN is optional. Offering it is a Must have; setting it is the user's choice. Whether to make it mandatory goes to the founder. The finding stands as amended.
> **FIX:** F35 offers the PIN at first sign-in, allows skipping, asks again once after 7 days, and locks only after 5 minutes of no use. Add OQ21 on whether the PIN is mandatory.

> **Aisha vs Amie (D30), Minor**
> **Quote:** "Few users reach 5 invoices in a month, so G2 and G1 are not met" (R5, Risk)
> **Argument:** Amie's retention goal G5 is a metric. Safety fixes should rank ahead of metrics.
> **Amie's answer:** Her flaw was ranking it Major. G5 is one table row and takes no engineering. The finding is downgraded to Minor and kept.
> **FIX:** Keep G5. Rank it 10 in the fix list.

### Findings tally

- 30 findings: Amie 6, Ibrahim 7, Mariama 6, Aisha 7 in the rounds (26), plus 4 cross-fire findings.
- Severity: 3 Critical (D5 shared phone, D15 text safety, D21 public links), 20 Major, 7 Minor.
- 30 findings each carry a challenge, which is more than the 8 disagreements required.

## Referee ruling

| Disagreement | Ruling | Reason |
|---|---|---|
| Email sign-in as backup (Ibrahim vs Amie, D19) | Not in v0.2; goes to OQ19 | It is a second sign-in path, and the small team cannot build and test it before the Must have items. |
| PIN mandatory or skippable (Mariama vs Aisha, D29) | Skippable, offered twice, decision to founder in OQ21 | Mandatory friction works against G4; the risk is covered by 7-day sign-in and new-device alerts. |
| G1 as a count or as revenue (Amie vs Ibrahim, D1) | Keep the count and add a Leone target once OQ2 is decided | The price is undecided; guessing it would put a made-up number into the lead goal. |
| Raise F18 to Must have or build a manual path (D6) | Manual path in F25(f), F18 stays Should have | A manual upgrade lets revenue start without a provider. |
| Remove browser-stored text (Aisha vs Ibrahim, D18) | Keep 24 hours, wipe on sign-out | Weak networks make lost typing worse than a short, wiped store. |
| Test set of 50 or 100 sentences (Amie vs Ibrahim, D27) | 100 | One Krio sentence at 25 moves the score 4 points. |
| Hide payment numbers until the client taps "Show" | Rejected | The link holder can tap too, so it adds a step without a safeguard; link control (F33) is the safeguard. |
| Retention goal G5 (Aisha vs Amie, D30) | Keep, rank 10 | It costs one row and no engineering. |

---

# 2. Layer scorecard

| Layer or part | Rating | Evidence | Why |
|---|---|---|---|
| **Layer 1 overall** | Weak | "A revenue figure in Leones cannot be set until the paid plan price is decided (OQ2)." | Two parts are Weak (problem, goals). |
| Layer 1: Product snapshot | Strong | "1.0 (MVP / v1)" | Name, description, version, date, owners are all present. Minor: the version label should be 0.2 (this audit). |
| Layer 1: The problem | Weak | "Informal billing can cost credibility with larger clients and organizations, which often require an invoice before they release payment." | Concrete, but the untagged claims break rule 3 (D2). |
| Layer 1: The goals | Weak | "Median time from typing the sentence to confirming the invoice" | No baseline or counting method; no retention goal (D1, D3, D23). |
| **Layer 2 overall** | Weak | "Wants her data protected from the relative who shares the phone" | The journeys break on the shared-phone case. |
| Layer 2: Target users | Strong | "Entry-level Android phone shared with a relative, mobile data" | Four personas with every requested field, one outside Sierra Leone. |
| Layer 2: User journeys | Weak | "Records a Le deposit when the client pays by Afrimoney" | Steps depend on controls that do not exist (D5, D9). |
| **Layer 3 overall** | Weak | "(c) a saved profile appears correctly on the next invoice preview." | Three of four sub-parts are Weak. |
| Layer 3: Scope in and out | Strong | "Offline creation of invoices" | Clear lists and one-line reasons for every exclusion. |
| Layer 3: Features | Weak | "(c) a saved profile appears correctly on the next invoice preview." | 3 of 32 "Done when" lines fail; the safety features are missing (D7, D8, D10, D21). |
| Layer 3: AI behavior rules | Weak | "Polite and direct. No jokes about money or about clients." | Misses harmful text and provider data handling (D15, D16). |
| Layer 3: Screens and flows | Weak | "client opens link → S24 → payment details copied or mobile money payment → (status updates) → S25 (receipt)" | Only success paths for the client (D11). |
| **Layer 4 overall** | Weak | "the typed text stays on screen and in the browser for 24 hours" | Quality and technology parts are Weak. |
| Layer 4: Quality rules | Weak | "the typed text stays on screen and in the browser for 24 hours" | Storage promise conflicts with shared phones; no data-use rule (D18, D20). |
| Layer 4: Technology choices | Weak | "An SMS provider with confirmed Sierra Leone delivery (coverage to be verified before choosing)" | No fallbacks for SMS, AI, PDF or payments (D19). |
| Layer 4: Context files | Strong | "kopo-legal-and-tax-notes.md" | Each file has a name and purpose; all are marked to be created. |
| **Layer 5 overall** | Weak | "30-day sign-in with option to sign out everywhere; consider optional PIN in a later version" | Risks and edge cases leave Critical gaps. |
| Layer 5: Risks and assumptions | Weak | "set a per-user daily AI request limit of 30" | Numbers without tags (rule 3). |
| Layer 5: Edge cases | Weak | "unsent drafts are visible to anyone who opens the app while signed in, which is noted in Help" | 22 cases, but the shared-phone answer is not a fix. |
| Layer 5: Open questions | Strong | "Is the name "kɔpɔ" and its domain available and protected?" | Each has a why, owner and date. Minor: one wrong cross-reference (D24). |

**Overall count: 5 Strong, 15 Weak, 0 Missing.**

---

# 3. Reliability check: pass or fail

I did not use the PRD's own check. Each result comes from a search or count on `kopo-prd.md`.

**1. Every feature has a "Done when": FAIL**
- Count: 32 features (F1 to F32), 32 "Done when" statements. The counts match.
- Statements a stranger could not test, each a FAIL for its feature:
  - F2: "(c) a saved profile appears correctly on the next invoice preview."
  - F13: "(c) the PDF opens and is readable in Chrome on Android and Safari on iOS."
  - F17: "(a) the page shows the same content as the invoice preview"
- Weak but not counted as a fail: F8(a), because the 50-sentence test set does not exist yet.

**2. No vague words: PASS (with notes)**
- I searched the body for: fast, easy, intuitive, seamless, robust, secure, scalable, user-friendly, etc., and so on, simple, quick, properly, appropriate, reasonable, as needed, good. Result: 0 hits in the body, including tables.
- The 12 hits are in the PRD's own reliability section, where the words are listed as search terms, not used as claims.
- Near-vague wording that this list does not catch, listed under rule 1 and in the fix list: "professional" (Persona 1 and Journey 1 step 9), "clear success message" (Journey 2 step 3), "clear information about what upgrading costs" (Journey 4 step 5), "A web framework with a small download size" (Section 4.2), "readable" (F13c), "appears correctly" (F2c).

**3. Every assumption is labeled and listed: FAIL**
- Tags: 33 distinct tags in the body (A1 to A33), 33 in the Layer 5 list; none missing in either direction.
- Untagged statements that are assumptions (6 shown of more):
  - "Many of these people bill clients through WhatsApp messages, handwritten notes or verbal agreements."
  - "Informal billing can cost credibility with larger clients and organizations, which often require an invoice before they release payment."
  - "five wrong codes in a row lock sign-in for that number for 15 minutes"
  - "(a) a user can save up to 5 payment methods and mark one or more as default;"
  - "set a per-user daily AI request limit of 30"
  - "19 December 2026" (decision dates in all open questions)

**4. Framework order is intact: PASS**
- Layers 1 to 5 appear in order. Sub-parts present: snapshot, problem, goals; target users, journeys; scope, features, AI rules, screens and flows; quality rules, technology, context files; risks and assumptions, edge cases, open questions.
- Note: F32 appears before F26 (D24); this does not break layer order.

**5. No code and no database design anywhere: PASS (watch)**
- No code, tables, fields or relationships.
- Two lines come close to build details: "invoice links use unguessable identifiers of at least 20 random characters" (Section 4.1, Security) and "Stored: phone number, business profile, clients, payment details, invoices, receipts." (Section 4.1, Privacy). Neither describes how data is structured. The first is rewritten as a testable outcome in v0.2.

**6. Delivered as one Markdown file: PASS**
- `kopo-prd.md` is a single file.

**Tally: 4 of 6 rules passed.**

---

# 4. Ranked fix list

| Rank | Fix (paste-ready wording) | PRD location | Severity | Who decides | Effort |
|---|---|---|---|---|---|
| 1 | Add F33: "Each shared link can be turned off in one tap and expires 180 days after the due date; more than 30 opens a minute from one source are refused; the page asks search engines not to list it; the owner sees how many times it was opened." Replace the Security line with "in a test of 100,000 random link guesses, none opens an invoice." (D21) | F17, S24, Section 4.1 | Critical | Founder (link life); engineer | Medium |
| 2 | Change F1(d) to 7 days after last use. Add F34: "Sign out removes invoices, client names, payment numbers and typed text from that browser; 'Sign out of all devices' ends every other session within 60 seconds." Add F35: app lock PIN, offered at first sign-in, skippable, locks after 5 minutes unused, asked again on a new device. (D5, D18, D22, D28, D29) | F1, R6, E11, E13 | Critical | Founder (PIN mandatory?) | Medium |
| 3 | Add F38: "Notes limited to 300 characters, item names to 100, AI sentence to 500; all shown as plain text with web addresses not clickable; the AI refuses to write threats or insults in 10 of 10 test prompts; a 'Report this invoice' button on the client page reaches support within 2 business days." (D15) | F8, F13, S24, Section 3.3 | Critical | Founder; legal advisor | Medium |
| 4 | Rewrite the three failing "Done when" lines: F2(c), F13(c), F17(a), and grow the F8 test set to 100 sentences. (D7, D8, D12) | F2, F8, F13, F17 | Major | Engineer | Small |
| 5 | Tag every untagged assumption (A34 to A48) and list each in Layer 5; tag decision dates and risk numbers. (D2, D23) | Layers 1 to 5 | Major | Founder | Small |
| 6 | Add F36: "PNG and JPEG only, 2 MB maximum, shrunk to 300 px wide and 100 KB or less, hidden photo data removed, a file that is not a real image is refused." Add a PDF font test for ɔ and ɛ. (D8, D10) | F2, F13 | Major | Engineer | Medium |
| 7 | Add F37: "Amounts are written 'Le 2,500' or 'Le 2,500.50'; total = sum of lines + GST, checked by hand on 20 test invoices; largest amount Le 999,999,999." Add F11(e): first-use GST notice. Add OQ17, OQ18. (D9, D26) | F11, F37, Example 1 | Major | Founder; tax advisor | Medium |
| 8 | Add F18(e) to (g): pending state after 15 minutes without confirmation, client sees business name, last 4 digits and fee before paying, late confirmations never counted twice. (D13) | F18 | Major | Engineer; founder (OQ5) | Medium |
| 9 | Add F39: "If the AI does not answer in 10 seconds the manual form opens with the typed text; if the text message fails after 3 resends the user sees the support contact; if PDF creation fails the share link still works." Add F25(f) manual upgrade. Add the dependencies table. (D6, D16, D19) | F25, Section 4.2 | Major | Engineer | Medium |
| 10 | Add a "How measured" column to the goals; add the stopwatch baseline test; add G5 (40% repeat in month 2); G3 first-invoice time of 6 minutes or less; add OQ16. (D1, D3, D4, D23, D30) | Section 1.3 | Major | Founder | Small |

**Applied in v0.2 without a rank (small fixes):** F3(e) reading test (D14), F21(e) void receipts (D25), F8(f) 500-character limit and E13 cross-reference (D24), data-use row (D20), paid-user cost line (D17), AI provider terms (D16), screens S28 and S29 and flows (D11).

**Moved to open questions (founder or advisor decisions, not guessed):** OQ16 baseline research, OQ17 Leone rounding and older scale, OQ18 GST default and registration, OQ19 backup sign-in and number changes, OQ20 content rules and report handling, OQ21 PIN mandatory, OQ22 AI provider data terms.

---

# 5. Final verdict

## NOT READY TO BUILD

Reasons under the verdict rule: rules 1 and 3 fail, and three Critical findings are open (D5, D15, D21). No layer is rated Missing.

**Three conditions before building starts**
1. Moo accepts the Critical fixes (F33, F34, F35, F38) and decides OQ21 (is the PIN mandatory) and the link life of 180 days.
2. A local legal and tax advisor reviews OQ3, OQ9 and OQ18 (invoice rules, GST), and the payment provider question (OQ4) is answered or the team confirms a launch with the manual upgrade path.
3. The 100-sentence test set exists (50 Krio) and the 10-user stopwatch baseline is done, so F8 and goal G4 can be checked.

**In plain words for the founder:** Your PRD is organized and nearly complete, so the structure is not the problem. What is missing is protection for people who share phones, links that never expire, and a check on what users can type that your clients will read. Add those, fix three vague checks, and tag the numbers you chose yourself. Then you can start building. Version 0.2 already contains these changes. The audit still says not ready, because Moo must decide a few things and the Krio and legal checks have not happened.

---

# 6. Revised PRD

The complete revised PRD is in `kopo-prd-v0.2.md`.
