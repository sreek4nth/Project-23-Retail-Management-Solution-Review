# W3 manual check - 22 Dec 2026 (screenshots)

Project 23 Retail Management Solution, W3 completion evidence.
App tested: `main` at `b90053a` (PR #45, CI #149). Defects found here were fixed in PR #46 (merge `e3f73a9`, CI #152); see "Defects found and fixed" below.

Environment: developer laptop (Windows 10, local PostgreSQL), app started from `main`. Synthetic data only (DEC-04, DEC-05): demo logins from `docs/c4` (`*.test` accounts), supplier "Synthetic Paint Distributors", synthetic PDFs made for this check (`synthetic-bill-1.pdf`, `synthetic-bill-2.pdf`, a text file renamed `fake.pdf`). No real supplier document, customer data or password appears in the screenshots.
Evidence label: **developer-reported** (manual check by the FDE engineer).

## Results

| # | Check | Steps | Result |
|---|---|---|---|
| 1 | W3-01 | Added supplier SUP-001 "Synthetic Paint Distributors". Direct purchase DP/26-27/0001: receipt GRN-001, bill SPD/3000, PRA001 5 x 40.00 and PUTTI002 10 x 100.00, GST 18% as printed, freight 20.00, total ₹1,436.00. Opened "See quantities" and "See costing". | **PASS.** Stock and payable posted once. Ordered = received = billed, variance 0. Costing shows "Not allocated" because the DEC-04 rules are `not_set` (correct). |
| 2 | W3-02 | On that bill: cash discount 28.72, then reversal. | **PASS.** Amount owed 1,436.00 -> 1,407.28 -> 1,436.00 after the reversal. The bill itself did not change. Shown as "outside the agreed period" because no supplier terms were set (synthetic). |
| 3 | W3-03 | Supplier documents: took in `synthetic-bill-1.pdf`; took in the same file again; tried `fake.pdf` (text renamed to .pdf). | **PASS.** First file: "Needs review", processing log Received / TextRead (267 characters) / ManualEntry. Same file: "taken in before", no second document. Fake PDF refused. |
| 4 | W3-05 | Reading templates: new template "Synthetic distributor bill" for the supplier; Try on the document; saved versions 1, 2 and 3; added alias EMULSION WHITE 4LTR -> PRA001. | **PASS.** Try read bill SPD/3001, date 20-12-2026, 2 lines, freight and total 1,436.00. Each save made a new version. With version 2 the draft showed "Difference 1,416.00 - does not agree" and approval was blocked (correct). |
| 5 | W3-04 | Read into draft with version 3; opened the review workspace. | **PASS.** 1 matched / 1 not matched; stock now and after posting shown (86 -> 96); server total = printed total 1,436.00, "0.00 - agrees". |
| 6 | W3-04 / W3-03 | Matched PUTTY 1KG to PUTTI002 (draft version 4), saved, approved version 4, posted. | **PASS.** Posted once. Page became read-only with "Posted" chips and links. Stock added once (96 and 124). Provenance shows "read with template ... version 3". |
| 7 | W3-03 / OPS | Operation status. | **PASS with defect 4.** One "Supplier document posted" row (Posted), plus the cash discount, reversal and direct purchase rows. Its Result column was empty (fixed, see below). |
| 8 | W3-06 / settings | Settings and "Optional outside reading provider" as owner. | **PASS.** Provider OFF, "No outside reading provider is installed", adapter None, 0 calls. OCR off, PDF text reading on, DEC-04 costing rules `not_set`. |
| 9 | W3-04 roles | Logged in as cashier. | **PASS.** No SUPPLIERS or PURCHASING menu sections. (Server refusal for the cashier role is covered by the automated tests.) |

Not done by hand (covered by CI tests only): posting the same document twice (the Post button is gone after posting), and opening the supplier-documents address directly as cashier.

## Defects found and fixed

| # | Found in step | Defect | Fix (PR #46) |
|---|---|---|---|
| 1 | 3, 6 | Source-file PDF preview showed "This page has been blocked by Chrome" (sandboxed frame). | Preview shown without the sandbox (the file is the stored copy, checked as a PDF by its first bytes); link "Open the file in a new tab" added. |
| 2 | 1, 5 | Zero bill discount shown as "₹-0.00" (costing page) and "− 0.00" (review panel). | Zero shown as 0.00 with no minus. Frontend tests check this. |
| 3 | 4 | An item-line pattern pasted with spaces before `^` read no lines, with no message. | Patterns, match text and date formats are trimmed on save and on Try (and when reading older templates). The test for this also showed that a blank date format made reading fail; a broken date format now marks the date "to check" instead. |
| 4 | 7 | Operation status: "Supplier document posted" had no Result. | The posting now stores a small result (document, file name, status) under the screen's operation key; Operation status shows "Supplier document *file* (Posted)" with a link. Rows posted before the fix stay empty. |

Tests added: backend 1 (`Spaces_around_patterns_are_removed_before_reading`) and checks inside an existing posting test (`W3_ReviewWorkspace_Tests`); frontend checks in 2 existing tests. CI #152: backend 691/691, 67 migrations, frontend 285/285.

## Screenshots (`screenshots/`, also in `W3_Manual_Check_Evidence_2026-12-22.pdf`)

One personal phone notification on screen in 17 was blurred; a browser tab strip was cropped from 33.

| File | Check | What it shows |
|---|---|---|
| 01-ci-149-final-run.png | CI | CI run #149 on main (merge of PR #45, commit b90053a): all four jobs green. |
| 02-ci-149-backend-frontend-counts.png | CI | CI #149 summary: backend 690/690, 67 migrations, frontend 285/285. |
| 03-ci-149-artifacts-repomix.png | CI / Repomix | CI #149 artifacts for b90053a, including the sanitized Repomix (sha256:81b37663...). |
| 04-w3-01-direct-purchase-supplier.png | W3-01 | Direct purchase form; supplier SUP-001 Synthetic Paint Distributors chosen from the list. |
| 05-w3-01-direct-purchase-lines.png | W3-01 | Bill SPD/3000: putti 10 x 100.00 and PRACTICE Paint 5 x 40.00, GST 18% as printed. |
| 06-w3-01-direct-purchase-posted.png | W3-01 | Posted DP/26-27/0001: receipt GRN-001 at C1, bill SPD/3000 (1,436.00). Costing: not allocated (DEC-04). |
| 07-w3-01-purchase-order.png | W3-01 | Purchase order made by the direct purchase: ordered = received, receipt GRN-001 (15 units). |
| 08-w3-01-purchase-orders-list.png | W3-01 | Purchase orders: DP/26-27/0001 Closed. |
| 09-w3-01-reconciliation.png | W3-01 | Reconciliation: ordered, received, billed, net in stock equal; total cost variance 0.00. |
| 10-w3-01-costing-worksheet.png | W3-01 | Costing worksheet: rules not set (DEC-04), not allocated; bill discount shown as -0.00 (defect 2, fixed). |
| 11-w3-02-settlement-before.png | W3-02 | Settlement before the discount: owed 1,436.00. |
| 12-w3-02-cash-discount.png | W3-02 | Cash discount 28.72: owed 1,407.28; bill total 1,436.00 never changes. |
| 13-w3-02-reversal.png | W3-02 | Cash discount reversed: owed 1,436.00 again; three ledger rows. |
| 14-w3-03-fake-refused-and-list.png | W3-03 | fake.pdf refused (only PDF, PNG, JPEG); synthetic-bill-1.pdf Needs review. |
| 15-w3-03-document-taken-in.png | W3-03 | synthetic-bill-1.pdf: Needs review, draft version 1; PDF preview blocked by Chrome (defect 1, fixed). |
| 16-w3-03-processing-log.png | W3-03 | Processing log: Received, TextRead (267 characters, PdfPig on this server), ManualEntry. |
| 17-w3-03-duplicate.png | W3-03 | Same file again: taken in before, no new document. |
| 18-w3-04-review-empty-draft.png | W3-04 | Review panel for draft version 1: nothing matched yet, total not given. |
| 19-w3-05-new-template.png | W3-05 | New reading template form. |
| 20-w3-05-try-no-lines.png | W3-05 | Try: match text, bill number, date and printed total found; no item line matched (pattern had leading spaces, defect 3). |
| 21-w3-05-saved-version-2.png | W3-05 | Template saved as version 2; version 1 kept. |
| 22-w3-05-try-v2.png | W3-05 | Try with version 2: lines add up to 20.00 against printed 1,436.00. |
| 23-w3-04-total-does-not-agree.png | W3-04 | Draft version 2: difference 1,416.00 - does not agree; approval blocked with the reason. |
| 24-w3-05-pattern-with-spaces.png | W3-05 | Item line pattern pasted with spaces before ^ (cause of defect 3). |
| 25-w3-05-text-read-from-pdf.png | W3-05 | Text read from the synthetic PDF (made-up supplier, GSTIN and amounts). |
| 26-w3-05-try-ok-two-lines.png | W3-05 | After removing the spaces: Try reads both item lines. |
| 27-w3-05-item-alias.png | W3-05 | Item match EMULSION WHITE 4LTR -> PRACTICE Paint PRA001 added by hand. |
| 28-w3-04-review-v3.png | W3-04 | Read with version 3: 1 matched / 1 not matched; stock 86 -> 96; total 1,436.00 agrees. |
| 29-w3-04-review-v4.png | W3-04 | Draft version 4: 2 matched; stock now and after posting; 0.00 - agrees. |
| 30-w3-03-posted.png | W3-03 | Posted once through the normal direct purchase; approved version 4; read with template version 3; read-only. |
| 31-w3-04-posted-review.png | W3-04 | Posted document: 2 matched, Posted chip; stock now 96 and 124 (added once). |
| 32-operation-status.png | W3-03 / OPS | Operation status: supplier document posted, cash discount, reversal, direct purchase - all Posted; document row had no Result (defect 4, fixed). |
| 33-settings-1.png | Settings | Settings page as owner. |
| 34-settings-document-limits-ocr.png | Settings | Largest document 5 MB, most pages 10, OCR off. |
| 35-settings-pdf-reading-ocr-dec04.png | Settings | OCR off, PDF text reading on, DEC-04e rule not_set. |
| 36-settings-dec04-rules.png | Settings | DEC-04b/c, a, d rules not_set. |
| 37-w3-06-provider-off.png | W3-06 | Optional outside reading provider: OFF, none installed, adapter None, 0 calls. |
| 38-w3-04-cashier-menu-1.png | W3-04 roles | Cashier: no Suppliers or Purchasing menu sections. |
| 39-w3-04-cashier-menu-2.png | W3-04 roles | Cashier menu, lower part: still no Suppliers or Purchasing. |
| 40-ci-152-fixes-merge.png | CI | CI run #152 on main (merge of PR #46, commit e3f73a9): all four jobs green. |
| 41-ci-152-counts.png | CI | CI #152 summary: backend 691/691, 67 migrations, frontend 285/285. |
