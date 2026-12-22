# W4 check run (W4-01 .. W4-06 and UX-05) - for the W4 completion review

Project 23 Retail Management Solution. Code repository: https://github.com/sreek4nth/Project-23-Retail-Management-Solution-Code

**Status: ready for the consolidated W4 review, 23 Dec 2026.** Results below are proposed; acceptance is the reviewer's decision.
- Final tested SHA: `1285026d64388ea65a0504b499fcc66b61974ea9` (merge of PR #56, W4-9a), CI #182 on `main`: backend 718/718 passed, 74 migrations; frontend 314 tests, 0 failures; Repomix XML sha256 `76c56571af83b7a72035a9c0d9e545af6f5d6398809113dc4917575b2826297f` (included 1276 / tracked 1379); Repomix artifact digest `sha256:54699b53123f433b004db192b27bb75d36cdeacbbc48c7ed85044347bf45f562` (artifact checksum, not a commit SHA). Values read by the developer from the run page; not independently re-verified.
- Last recorded run before W4-9a: CI #179 on `main`, commit `4f13534a5e8229131b3b61125a26de7e1da83ee1` (merge of PR #55): backend 718/718 passed, 74 migrations; frontend 309 tests, 0 failures; Repomix XML sha256 `495252870a12785b40c81ccbdac067eec72cbf98dd883b512fec146496cd5879` (included 1274 / tracked 1377); Repomix artifact digest `sha256:149cf489a18a766022174b1ee3567fa93f0379efd792ccf7b871d30b2bc48b77` (artifact checksum, not a commit SHA). Values read by the developer from the run page; not independently re-verified.
- Manual check: `w4/manual-check-2026-12-23/` (developer-reported). Parts 0-13 on `4f13534`; Part 3 failed there (F-01) and passed on re-run at `1285026` together with the exception-link fix (F-06).

**Fixtures.** Synthetic only. Tenants are created per test: entities "Synthetic Paints A Pvt Ltd" and "Synthetic Paints B Traders", shops S1/S2/S3 (C1/C2/C3), synthetic customers, a supplier, items, references (`UPI-SYN-*`, `STMT-SYN-*`) and a test PIN. No customer data, credentials or live provider were used.

**Environment.**
- CI: GitHub Actions with a PostgreSQL service (database `boutiquepos_c1`), full backend regression, frontend typecheck / tests / build, sanitized Repomix and a container smoke test.
- Manual: developer laptop, Windows 10, local PostgreSQL. Script: `w4/W4_MANUAL_CHECK_SCRIPT.md`.

**Evidence labels (Set 05):**
- **artifact-verified**: CI run on the merge commit.
- **developer-reported**: manual check by the FDE engineer.
- **source-inferred**: read from the code only.
- **NOT_RUN**: not yet done.

**Customer decisions.** DEC-01 (cross-entity counterpart, worked example) and DEC-07a..h (advances, allocation default, expense categories, variance and late posting, denominations, UPI display, credit limits) are **not approved**. Every behaviour that depends on them is either C4 behaviour kept by the settings rule or a refusal. Checks that depend on them are reported **PARTIAL**, as directed in the W3 review.

| Check | What was run | Evidence | Proposed result |
|---|---|---|---|
| **W4-01** Shop 1 invoice, Shop 2 delivery, B2B/return; each party; denied operator; no double count | `W4_EntityBooks_Tests`: every money record in one entity's books; reports per entity and consolidated, each row counted once. `W4_Deliveries_Tests`: delivery task from the S1 bill; list shown only to S1/S2 staff, without prices; S3 user sees nothing and gets *not found*; only supplying-shop staff mark it; stock leaves S2 once and returns to S1's place count; company stock unchanged; no second sale or ledger row; delivered once only; cross-entity delivery refused (DEC-01). Manual steps 0, 7. | artifact-verified (CI #158, #173, #176); developer-reported (manual check 22/23 Dec 2026) | **PARTIAL**: same-entity cross-shop delivery and single receivable proven. The B2B counterpart between entities is not built and is refused until DEC-01 (worked example) is approved. |
| **W4-02** Opening dues, partial allocation, over-allocation, duplicate reference, reversal; G-19 and G-20 retest | `W4_Receivables_Tests`: **G-20** (a reversal is not counted as a new charge); chosen dues; over-allocation refused; reference used once; one opening due per entity. `W4_Payables_Tests`: **G-19** (a payment above what is owed is refused, DEC-07b); chosen bills, oldest first; another entity's bill refused; non-cash reversal once with reason; cash reversal refused; pre-W4 payments still reduce the oldest bills. Ageing and reports reconcile. Manual steps 4, 5. | artifact-verified (CI #161, #164); developer-reported (manual check 22/23 Dec 2026) | **PASS with limits** (proposed): G-19 and G-20 fixed and retested. Advances (DEC-07a/b) are not built: customer money stays unapplied as in C4; supplier overpayment is refused. |
| **W4-03** Mixed tender, cash expense, old dues, supplier payment, cash count with shortage; race at cutoff; late post | `W4_DayBook_Tests`: drawer, non-cash and credit kept apart; expected cash equals the C4 shift close; shortage recorded, not balanced away; cash expense not counted twice; day closes only with all shifts closed; version 1, then a late posting shown as a change, version 2 with a note, version 1 kept; collection 1 minute before / after the cutoff falls on the right day; cashier and other-shop denials. Manual steps 2, 6, 9, 10. | artifact-verified (CI #167); developer-reported (manual check 22/23 Dec 2026) | **PARTIAL**: mechanics proven. Expense categories, the variance limit and late-posting policy are synthetic or C4 defaults (DEC-07d/e). |
| **W4-04** Delivery walk, denied items, failed state, linked return, cash close with mismatch (UX) | `DeliveriesPage.test` (no prices, reason needed, delivered sent); `W4ReturnsApprovals.test` (delivery and place chooser); `CashierClose.test` (note count, mismatch); `W4Workspaces.test` (lost answer, stale shop, denied, keyboard); backend delivery and return tests. Manual steps 7, 8, 9, 12, 13. | artifact-verified (CI #173, #176, #179); developer-reported (manual check 22/23 Dec 2026) | **PARTIAL**: workspace walk passes on synthetic data. Posting between entities is still governed by DEC-01. |
| **W4-05** Float, UPI account/QR, cash/UPI/card/credit and drawer movements, denomination count, printed DayBook | `W4_CashierClose_Tests`: the count must add up and use real notes; "required" per shop setting; count kept and shown; UPI/card Recorded until Matched (statement reference used once) or Exception (note); history kept; payee setting accepts only a UPI ID form, empty by default, shop value wins. `CashierClose.test`: payee shown only with a UPI payment, with the "not a bank check" note. Manual steps 0, 1, 2, 9, 10. | artifact-verified (CI #170); developer-reported (manual check 22/23 Dec 2026) | **PARTIAL**: recorded tender is clearly not provider verification. The payee is shown as text only (QR picture: GAP-W4-001). UPI account and denominations not approved (DEC-07f/g). |
| **W4-06** B2B example, inventory/payment exception, credit limits, unauthorised discount/refund, authorised reversal | `W4_ReturnsApprovals_Tests`: goods on a pending delivery not returnable; return limited to what the delivery gave; goods back to the supplying place once; one refund reservation; other-entity place refused. Over-limit credit: cashier refused; self-approval refused; wrong PIN refused; approval for another amount refused by the sale; right approval used once (**gap found and fixed: before W4 the sale accepted any unexpired token of that purpose**). Exception list: failed delivery and customer over limit; cashier and other-shop refused. C4 bound approvals kept: return limit, sale discount, void, collection reversal (C4 suites). Manual steps 3, 8, 11. | artifact-verified (CI #176, #182); developer-reported (manual check 22/23 Dec 2026) | **PARTIAL**: approvals bound to action and amount; no double stock, credit or refund. No approved B2B example (DEC-01); credit-limit rules synthetic (DEC-07h). |
| **UX-05** workspaces | `W4Workspaces.test` and the W4-8 backend tests: an operation ID on every W4 posting; a lost answer shows "Result not confirmed" with the ID and "Check status", never success; a retry with the same ID posts once; no stale or mixed-shop data; denied state with a way back; narrow-width scrolling; Enter / Esc; dialog focus. Manual steps 12, 13. | artifact-verified (CI #179, #182); developer-reported (manual check 22/23 Dec 2026) | **PASS with limits** (proposed): design probes at 1440 / 390 px on the developer laptop only; no formal accessibility certification claimed. |

## Requirements and safeguards carried

- **No autonomous financial posting.**
  - Nothing is posted by itself.
  - DayBook closes, payment checks and exception lists only read or record.
  - Expenses are labels and post to no ledger.
- **Original invoices unchanged.** Deliveries and returns link to the bill; the sale, invoice and receivable are never changed or duplicated.
- **Cross-entity transactions excluded until DEC-01.** Delivery and return to another entity's shop are refused and nothing is saved (tested).
- **DEC-04 / DEC-07 unset rules are not treated as policy.** Defaults keep C4 behaviour or refuse.
- **Least privilege.**
  - Shop grants are checked on every new handler.
  - Owner/manager-only: DayBook, payment checks, exception list, cancel, reversal.
  - The person who sells cannot approve their own over-limit credit.
- **Synthetic data only.** No customer data, credentials or live provider.

## Manual check results

Developer-reported, synthetic data, `w4/manual-check-2026-12-23/` (README, evidence PDF, 87 screenshots). Bills A `INV/26-27/0013`, B `0014`, C `0015`, D `0016`; deliveries `DLV/26-27/0001`, `0002`.

| Check | Manual parts | Result on the developer laptop |
|---|---|---|
| W4-01 | 0, 7 | Only same-entity places offered (S3 of the other entity not offered); bill and payment stay with the billing shop; stock moved C2 -> C1 once, company total unchanged. |
| W4-02 | 4, 5 | Chosen dues; reference used once; supplier payment above the owed amount refused (DEC-07b message, G-19); oldest first; UPI reversal once, kept as Reversed; cash payments not reversible. |
| W4-03 | 2, 6, 9, 10 | Drawer, non-cash and credit apart; expected 6,946 / counted 6,936 / -10 short shown, not balanced away; close v1, late posting shown as "Changed after close", re-close v2 with a note, v1 kept; printed one page. |
| W4-04 | 7, 8, 9, 12, 13 | Delivery without prices for the cashier; failed attempt keeps it Pending; delivered once; linked return to the place that gave the goods, once; note-by-note close after a manager-approved reopen. |
| W4-05 | 0, 1, 2, 9, 10 | UPI ID validated, payee box shown with a UPI payment; UPI/card Matched only with a statement reference (used once) or Exception with a note. |
| W4-06 | 3, 8, 11 | **First run failed (F-01)**: the screen blocked over-limit credit before the approval. **Re-run at `1285026` passed**: approval box, wrong PIN refused, right PIN finished bill D; exception list shows the customer over the limit and the payment exception with its bill and business day. |
| UX-05 | 12, 13 | "Result not confirmed" with the operation ID, retried once with the same ID, Operation status Posted; narrow width; cashier "No access". Keyboard step not done by hand (automated test). |

Findings F-01..F-09 and F-12 fixed in W4-9a (PR #56, CI #182; no migration; 1 new backend check, 5 new frontend tests). F-10 covered by F-06. F-11, F-13 (C4 screens) recorded for a later cleanup (GAP-W4-008). Open questions Q-1..Q-3 recorded as GAP-W4-005..007 for the reviewer; nothing was decided by the developer.
