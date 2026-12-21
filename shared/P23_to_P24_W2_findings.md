# Project 23 → Project 24: inherited defects and corrections (from P23 W2)

Shared under the W2 review decision of 21 Dec 2026 (section 4: "Share applicable inherited defects and their corrections with Project 24 for independent applicability assessment and regression verification").

**Information only: no code is shared or copied.** Each item describes the symptom, the root cause in the inherited StandalonePOS C4 code, how P23 corrected it and how P23 tested it. Project 24 checks whether the same code exists in its own source, records its own gap ID, fixes it in its own approved workstream and runs its own regression.

P23 W2 final tested commit: `6b6e5daa2e479d6f54f52381df8c8f5e3705e9f6` (CI run #117: backend 650/650, 59 migrations, frontend 258/258).

## A. Corrections to findings already shared in W0 (`P23_to_P24_W0_findings.md`)

| # | P23 gap | Inherited root cause | P23 correction (W2) | How P23 proved it |
|---|---|---|---|---|
| 1 | GAP-W0-001 barcode adds wrong product (P24 P01-G13) | Scanner used the substring product search and added the first match | Scanner uses an exact barcode/SKU lookup; partial codes never added; one code on two items refused | Backend test with codes `8901000001001` vs `89010000010019`; frontend scanner test |
| 2 | GAP-W0-005 Bill Summary 2,832 vs payment 2,400 for tax-inclusive items (P24 P01-G12) | `GstSummaryPanel.tsx` added 18% on top of an inclusive price | Summary uses each line's tax-inclusive flag | Backend test: 2,400 inclusive 18% sale is 2,400 on posted invoice, GST invoice and sales report; panel unit test |
| 3 | GAP-W0-006 receipt time 05:30 / 12:00 (P24 P01-G14) | Receipt formatted a date-only `InvoiceDate` as a time | GST invoice returns the posting instant; receipt prints that time in the shop time zone | Receipt unit test; backend test on the posting time |

## B. New inherited defects corrected in W2

| # | P23 gap | Symptom | Inherited root cause | P23 correction | How P23 proved it |
|---|---|---|---|---|---|
| 4 | GAP-W2-003 | A retried return after a lost response could post a second partial return; multi-line returns could deadlock | Return and refund posting had no operation key; sale lines locked in request order | Idempotency key required on returns; same key + same request replays the stored result, a different request gets 409; lines locked in a fixed order (by Id) | Tests on independent PostgreSQL sessions: same-key concurrent retry → one return; opposite-order multi-line returns → both post, no over-return |
| 5 | GAP-W1-024 | Cashier could read cost prices | Product-variant API returned `CostPrice` to every role | Cost returned only to the owner and to staff with an explicit cost permission for an active shop; others get null (screen shows "Hidden") in variants, current stock and supplier purchase history | Role tests on each endpoint |
| 6 | GAP-W1-007 | Cashier saw manager-only menus and a permission notice on the dashboard | Menu not aligned with server policies; dashboard called manager-only APIs for every role | Menu items for manager-only server pages hidden by role; cashier dashboard requests only cashier data | Menu and dashboard tests per role |

## C. Inherited items found in W2, still open in P23 (for P24 awareness)

| # | P23 gap | Observation | P23 placement (reviewer) |
|---|---|---|---|
| 7 | GAP-W2-006 | `POST /api/tenants/signup` is anonymous and creates a business and owner with no limit or approval | Mandatory before externally accessible hosting |
| 8 | GAP-W2-005 | No screen or API to create, edit or deactivate staff users (demo users come from a SQL seed) | Before customer onboarding |
| 9 | GAP-W2-018 | Stock ledger page labels every movement other than stock entry as "Adjustment" (sales, returns, transfers); the stored type is correct | Proposed W3 |

## Cross-project status (P24 replies)

| P23 item | P24 gap ID | P24 status | Date |
|---|---|---|---|
| 1-9 | | awaiting P24 assessment | |
