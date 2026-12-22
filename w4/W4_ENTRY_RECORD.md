# W4 entry record - Cross-shop delivery and shop accounts

| Field | Value |
|---|---|
| Phase post | W4 · Cross-shop delivery and shop accounts (Approval draft), Set 05 `W4_GitHub_Phase_Post.md`. Discussion URL: https://github.com/Redsky-LLP/Project-23---Retail-Management-Solution/discussions/5 (completion comment posted 23 Dec 2026) |
| Authorization | W3 consolidated engineering review, 22 Dec 2026 (discussions/4): "W3 DEVELOPMENT MILESTONE ACKNOWLEDGED - INDEPENDENT W4 PROGRESSION AUTHORIZED"; no additional intermediate approvals for work covered by the published W4 instructions; one consolidated W4 completion review |
| Code repository | https://github.com/sreek4nth/Project-23-Retail-Management-Solution-Code (public) |
| Review repository | https://github.com/sreek4nth/Project-23-Retail-Management-Solution-Review (public) |
| Start SHA | `e3f73a9af08379b75f7d1d557cf402bcde01a52f` (W3 submitted, PR #46, CI #152: backend 691/691, 67 migrations, frontend 285/285). W3 is acknowledged, not formally closed (independent verification pending) |
| Start Repomix | sanitized code-only, CI #152: artifact digest `sha256:a793005b7b78e441917e3ca8af9fc6ebe2e4e2b69a61f85449b3cc67574fc9f5`; XML SHA-256 `b9da02cf1e4e85d8840c421cdff599e51cea73d2d2a816b5c245d7c8b2640e77`; 1,205 of 1,308 tracked files (developer-reported; not reviewer-verified) |
| Final tested SHA | `1285026d64388ea65a0504b499fcc66b61974ea9` (PR #56, W4-9a), CI #182: backend 718/718, 74 migrations, frontend 314/314 |
| Instructions repository URL / full SHA | **UNRESOLVED** - maintainer-owned governance item (W3 review section 10). The Set 05 archive checksum is provenance only, not a Git commit |
| Product Owner / reviewer | **UNRESOLVED** - maintainer-owned governance item |
| Mandatory inputs read | Set 05 `W4_GitHub_Phase_Post.md`; Set 02 `phase-feeders/W4_Implementation_Feeder.md`, `03_Sales_Purchasing_and_Accounts.md` (shared fulfilment requires DEC-01; finance and closing), `08_Data_API_and_Worked_Contracts.md` (W4 shared delivery and settlement reversal examples), `07_Enterprise_UI_UX_and_Workspace_Contract.md` (delivery staff and accounts/cashier workspaces), `09_Store_POS_and_Hardware_Contract.md` (tender dialog); Set 01 `03_Decision_Register.md` (DEC-01, DEC-07), `08_Launch_Additions_Traceability.md` (ADM-11, ADM-12, CTL-02/03/04/06/07/09, ENG-15, OPS-07/08); Set 04 W4 validation cases; W0 inherited gaps G-19, G-20; Progressive UI/UX Feeder v1.0 (continuing). Set 03 guardrails applied per slice |
| Execution | **AS WRITTEN**, internal slices W4-0..W4-9 below (execution order only; no change to W4 objectives, requirements or checks) |
| Data | Synthetic only. No deployment, no customer data, no commercial transactions, no paid AI |

## Blocking customer decisions (record and continue)

| Decision | Needed for | Until approved |
|---|---|---|
| **DEC-01** shops/GST: legal/GST structure, invoice series, stock owner, real cross-shop sale/delivery/B2B/return/settlement example, permissions | NR-03, NR-10, NR-14 financial posting across entities; counterpart documents; group elimination | Built as a mechanism with a setting that defaults to `not_set`. With `not_set`, a delivery or return that crosses legal entities is **blocked** ("waiting for DEC-01"), never posted as an ordinary transfer. Tests use a synthetic model marked NOT APPROVED. W4-01, W4-04, W4-06 stay PARTIAL |
| **DEC-07** accounts/closing: cash-flow categories, advances, allocations, reversals, credit limits, expense and day-close samples | NR-16, NR-17, NR-18 policies (overpayment/advance, unapplied receipts, expense categories, variance limits) | Settings default to `not_set`: an overpayment or advance is **refused**, unapplied money stays unapplied (never auto-applied), expenses use a neutral category. W4-02, W4-03, W4-05 stay PARTIAL for policy |
| DEC-04 (continuing) | supplier costing effects on payables | Unchanged from W3 |

## Six-axis pre-coding scan (Set 05 `99_Adaptive_Execution_Approval_Guide.md`, against `e3f73a9`)

| Axis | Score (0-2) | Reason |
|---|---|---|
| Domain | 2 | Money, stock and cash across shops and legal entities: receivables, payables, allocations, reversals, physical cash |
| Change surface | 2 | Ledgers gain entity/shop; new delivery, allocation, expense, DayBook and denomination records; changes to collection and supplier payment posting |
| Data / integrations | 2 | New migrations with backfill of existing ledger rows; opening dues import; UPI display settings (no provider integration) |
| Dependencies / recovery | 2 | Multi-step cross-shop flows need locks in a fixed order or a recoverable pending state; DEC-01 and DEC-07 not approved |
| Roles / UI | 2 | Delivery staff, accounts operator, cashier, supervisor; scoped workspaces; denied paths |
| Verification | 2 | Six checks W4-01..06 need approved DEC-01/DEC-07 examples; G-19/G-20 retests |
| **Total** | **12** | Controlled candidate. The score is recorded; it does not change authority. Execution stays as written |

## Code findings (against `e3f73a9`)

| Area | Present (C4 + W1-W3) | Missing for W4 |
|---|---|---|
| Organization | Legal entity, shop, godown, counter; user shop grants; shop scope service | Entity on financial records |
| Customer receivables | Customer ledger (posted/pending), opening balance and its reversal, collections with FIFO allocation, collection reversal with manager token, credit limit with approval flow, balances report with FIFO ageing | **G-20 present**: a collection reversal row is a positive ledger row and is picked up again as a new charge by later FIFO allocation. Ledger and collections have **no legal entity / shop**. No choice of which invoice to pay; no duplicate-reference check; advances/unapplied policy (DEC-07) |
| Supplier payables | Supplier ledger (bills, payments, returns, cash discounts), payment keyed and journalled, payables report with FIFO ageing | **G-19 present**: overpayment accepted (balance can go below zero); no supplier payment reversal; no allocation to bills; no advance handling; no entity / shop |
| Cash and closing | Shift open/close with versions (`ShiftClose.Version`, `SupersedesCloseId`), cash movements (paid in/out, supplier payment, petty expense), variance approval token, daily reconciliation per business day separating cash, non-cash, credit, old dues, reversals | No expense register (only petty expense cash movement), no printable DayBook per shop, no denomination count, no UPI merchant/QR setting, no tender reconciliation states |
| Tender | Payment splits: cash (received/change), UPI, card, store credit, exchange credit; references; `IsManual` | "Recorded, not provider-verified" status shown explicitly; approved UPI display |
| Cross-shop | Stock by place, stock transfer between places (W2), shop context on sales | **No delivery task**, no scoped delivery list, no link invoice → supplying shop → movement, no counterpart documents (DEC-01), no cross-shop return |
| Approvals | Manager approval tokens bound to purpose and payload hash (discount, void, credit, collection reversal, variance) | Supervisor approval for delivery exceptions and cross-shop refunds bound to action and amount |

## Slice plan (order of the W4 post)

| Slice | Content | Checks / IDs |
|---|---|---|
| W4-0 | W3 review follow-ups: PDF processing off by default (GAP-W3-001), gap dispositions, W3 requirement trace with ADM-09, DEC-04 path check, P24 note, W3 review record; this entry record; customer questions for DEC-01/DEC-07 | - |
| W4-1 | Per-entity books: legal entity and shop on customer ledger rows, collections, supplier ledger rows and supplier payments (existing rows back-filled from their source document, else the main shop); balances and ageing per entity and consolidated without double count | W4-01 part, W4-02; NR-16, NR-17 |
| W4-2 | Receivables: fix G-20 (reversal rows are not new charges); pay chosen invoices or oldest first; over-allocation and duplicate reference refused; reversal once with history; opening dues import fixture per entity; unapplied money kept unapplied (DEC-07 `not_set`); credit-limit settings | W4-02, W4-06 part; NR-16; ADM-12, CTL-09; G-20 |
| W4-3 | Payables: fix G-19 (overpayment refused while the advance policy is `not_set`); allocate supplier payments to bills; supplier payment reversal once with approval; ageing by bill | W4-02; NR-17; G-19 |
| W4-4 | Expenses and DayBook: expense entries (cash / non-cash, neutral category until DEC-07); printable DayBook per shop and business day (opening float, cash sales, non-cash and credit separate, old dues, supplier payments, expenses, paid in/out, expected, counted, variance); close versions; a late posting after close shown as a traceable correction | W4-03; NR-18; CTL-04 |
| W4-5 | Cashier session close: denomination count; UPI merchant/QR display setting (approved value only; recorded tender is not provider verification); tender reconciliation states and payment exceptions | W4-05; ADM-11, CTL-02, CTL-03, CTL-06, ENG-15, OPS-07 |
| W4-6 | Cross-shop delivery: delivery task from a Shop 1 invoice (or converted estimate) for Shop 2; scoped delivery list (assigned lines and allowed fields only); stock leaves the supplying place once, linked to the invoice; no second sale or receivable; cross-entity counterpart and posting blocked until DEC-01 (synthetic model in tests only); failure kept as a recoverable pending state | W4-01, W4-04; NR-03, NR-09, NR-14; OPS-08 |
| W4-7 | Cross-shop return and supervisor approvals: return linked to invoice and delivery, stock back to the chosen place once, refund/credit once; supervisor approval bound to action and amount for sensitive discount/refund; credit-limit check; inventory and payment exception list | W4-06; NR-10; CTL-07, CTL-09, OPS-08 |
| W4-8 | Workspaces (UX-05): delivery, accounts and cashier screens completed and checked against the UX contract (denied, failed, stale states; narrow width; keyboard) | W4-04; UX-05 |
| W4-9 | Run W4-01..06 and the UX check; manual check; evidence by check ID; Repomix; completion comment | all |

Each slice: branch from `main`, tests for allowed and denied paths, CI green, merge; slice log below.

## Slice log

| Slice | Commit / PR / merge | CI | Notes |
|---|---|---|---|
| W4-0 W3 follow-ups and entry | PR #47, merge 6b9dad9; review 236ed79 | green (691 / 67 / 285) | PDF text reading default OFF (GAP-W3-001) with a test that the PDF reader is not called; review records |
| W4-1 per-entity books | PR #48, merge 1679876 | #158 (695 / 69 / 287) | ShopId + LegalEntityId on customer/supplier ledgers, collections, supplier payments; backfill; reports per entity + consolidated |
| W4-2 receivables | PR #49, merge 9c1e274 | #161 (699 / 69 / 289) | G-20 fixed (reversal not a new charge); chosen dues; over-allocation refused; UPI/card reference once; opening due per entity |
| W4-3 payables | PR #50, merge 9bd0312 | #164 (703 / 70 / 291) | G-19 fixed (no supplier payment above owed, DEC-07b); bill allocations; non-cash reversal once; old C4 tests that encoded G-19 corrected |
| W4-4 expenses and DayBook | PR #51, merge 46a426c | #167 (706 / 71 / 294) | Expenses (neutral label); printable DayBook per shop/day; drawer / non-cash / credit apart; close versions; late posting as a traceable change |
| W4-5 cashier close | PR #52, merge f593896 | #170 (709 / 72 / 297) | Note-by-note count; UPI payee setting (text, empty by default); UPI/card Recorded / Matched / Exception with history |
| W4-6 cross-shop delivery | PR #53, merge b51430d | #173 (712 / 73 / 299) | Task from bill; scoped list without prices; stock leaves supplying place once; failed attempt stays pending; cross-entity refused (DEC-01); void blocked |
| W4-7 returns and approvals | PR #54, merge cedb3cb | #176 (715 / 74 / 303) | Return linked to delivery, goods back to the chosen place once; pending-delivery goods not returnable; over-limit credit needs a second approver bound to the sale (gap: before W4 any token was accepted); exception list |
| W4-8 workspaces (UX-05) | PR #55, merge 4f13534 | #179 (718 / 74 / 309, read from the run page) | Operation ID on W4 postings (posted_operations claim) and "Check status" on a lost answer; no stale / mixed-shop data; denied state; narrow width; keyboard |
| W4-9a manual-check fixes | PR #56, merge 1285026 | #182 (718 / 74 / 314, read from the run page) | F-01 credit above the limit reaches the second-person approval; F-02..F-09, F-12 small fixes from `w4/manual-check-2026-12-23`; no migration |
