# W2 entry record — Estimates, billing, returns and stock

| Field | Value |
|---|---|
| Phase post | https://github.com/Redsky-LLP/Project-23---Retail-Management-Solution/discussions/3 |
| Authorization | W1 review 20 Dec 2026: PASS WITH ACCEPTED LIMITATIONS — W2 authorized (discussion #2) |
| Code repository | https://github.com/sreek4nth/Project-23-Retail-Management-Solution-Code (public) |
| Review repository | https://github.com/sreek4nth/Project-23-Retail-Management-Solution-Review (public) |
| Accepted start SHA | `33c14da7868a37cf845c2004c198edbebb6e80a6` (W1 final; Repomix SHA-256 `7da1df3d…a721`, 1,040 files) |
| Final tested SHA | pending |
| Instructions repository URL / full SHA | **UNRESOLVED** (not supplied) |
| Product Owner / reviewer | **UNRESOLVED** (reviewer posts as maintainer `me2unni`) |
| Mandatory inputs read | Set 01 W2 feeder and validation cases W2-01..08; Set 02/03/04 as applicable; **Progressive UI/UX Feeder v1.0** (20 Dec 2026, mandatory supplement; Section 10 prompt appended) |
| Set 05 | Received 20 Dec 2026: `Retail_Management_Solution_Set_05_GitHub_Workstream_Posts_W0-W7_v1.2.0.zip`, SHA-256 `90aa5531633ed87f16252a39ec8e34756497b25c4dacf02c43deb90c514368f7` (archive provenance; not a Git commit). Completion comment will use `98_Workstream_Completion_Comment_Template.md` |
| Execution | AS WRITTEN (no split or sequence change requested) |
| Data | Synthetic only. No deployment, no customer data. |

## Six-axis pre-coding scan (Set 05 `99_Adaptive_Execution_Approval_Guide.md`, against `33c14da`)

| Axis | Score (0–2) | Reason |
|---|---|---|
| Domain | 2 | Billing, tax, tender, returns, stock: financial integrity |
| Change surface | 2 | Sales, shifts, returns, stock, estimates, printing, many screens |
| Data / integrations | 2 | Migrations adding shop/counter/godown to existing transaction data |
| Dependencies / recovery | 2 | Concurrency, idempotent retry, lost response, uncertain states |
| Roles / UI | 2 | Per-shop Sell/Refund/ManageStock, cost visibility, keyboard flows |
| Verification | 2 | Race tests on independent PostgreSQL sessions, fault injection |
| **Total** | **12** | Controlled candidate: executed **AS WRITTEN** in the approved order, in small slices, each merged only with green CI; no execution change requested. Higher score does not change authority. |

## Code findings (against `33c14da`)

| Axis | Finding |
|---|---|
| Existing capability | C4/W1 already provide: held bills (`SaleDraft`), mixed tender (`PaymentSplit`), operation-key idempotency (`PostedOperation`), returns/exchange, damaged stock, low-stock configuration, stock adjustments, printing, five rates + history, units on Stock Entry/PO, shop grants, settings |
| Missing for W2 | Estimates (NR-08/09), shop/counter/godown on transactions (GAP-W1-021), units in billing/returns (GAP-W1-026), server-side cost restriction (GAP-W1-024), operation status view (W2-08), estimate/invoice PDF |
| Financial integrity | Verify GAP-W0-001, GAP-W0-005 (₹2,400 vs ₹2,832) across bill, invoice, receipt and reports first |
| Concurrency / retry | Reuse C4 posting path (same transaction, operation key, row locking); prove under W2-02 |
| Customer decisions | DEC-02/03/04/06/07/09 not approved: development defaults below, recorded in `Customer_Validation_Queue` |
| UI/UX | Apply feeder §5 W2 focus on screens touched (cashier flow, estimate→bill, lines, units/rates/tax/totals, stock alerts, returns); replace BoutiquePOS customer-facing text where in scope (GAP-W1-034) |

## Plan (sir's priority order)

| Step | Content | Checks / gaps |
|---|---|---|
| 0 | This record; W1 decision in index; gap reconciliation (GAP-W1-008..017) and target phases | Decision items 1, 8 |
| A | Cloud efficiency / DB reliability assessment (record confirmed gaps only; W6 qualification) | Additional assessment |
| W2-1 | Billing integrity: exact barcode, ₹2,400 vs ₹2,832, receipt time | GAP-W0-001/005/006 |
| W2-2 | Shop/counter/godown on sales, shifts, returns, stock | GAP-W1-021; W2-02/03 |
| W2-3 | Server-side Sell/Refund/ManageStock per shop; cost hidden by default | GAP-W1-024 |
| W2-4 | Units in billing, returns, goods receipt | GAP-W1-026 |
| W2-5 | Rate integrity end to end; 401 → login | W2-07; GAP-W1-033/035 |
| W2-6 | Estimates: clone, alternatives, convert selected lines | NR-08/09; W2-01 |
| W2-7 | Operation status view | W2-08 |
| W2-8 | Stock movements, count approval, minimum stock | NR-14/15; W2-03 |
| W2-9 | Estimate/invoice PDF and print preview | NR-21; W2-04 |
| W2-10 | Keyboard flows; W2-01..08 run; manual check; Repomix; one review | UX-03; W2-05 |

## Slice log

| Slice | Code commit / PR / merge | CI on merge | Gaps |
|---|---|---|---|
| W2-1 billing integrity | `1a05ccd` / PR #21 / `bdabd39` | backend 630/630 (0 skipped), 52 migrations, frontend 207/207 | Closed GAP-W0-001, W0-005, W0-006, W1-034. Opened GAP-W2-004 (receipt return text, DEC-09). Disclosed addition: Products page search timer no longer undoes a quick "Next" click (regression test). |
| W2-2a shop and counter on transactions | `ca1ca9c`+`e9c3f55` / PR #22 / `2841e11` | backend 634/634, 53 migrations (W2_ShopCounterOnTransactions), frontend 214/214 | GAP-W1-021 partly fixed (godown stock -> W2-8). Disclosed: Refund check done here (planned W2-3); my-scope lists active counters; held bills not stamped (posting is checked). Opened GAP-W2-005 (no staff user creation), GAP-W2-006 (anonymous signup, escalated), GAP-W2-007 (collections/supplier payments not shop-scoped). |
| W2-2b safe retry for returns | `875e8d7` / PR #23 / `33997f1` | backend 636/636, 53 migrations, frontend 217/217 | GAP-W2-003 closed (failed/uncertain view -> W2-7); wording about sale key corrected. |
| W2-3 cost price restricted on the server | `9c5e0cf` / PR #24 / `4581846` | backend 637/637, 53 migrations, frontend 220/220 | GAP-W1-024 closed (default to confirm with customer). ManageStock check moved to W2-8 (stock has no shop yet). |
| W2-4a units in billing | `d8370f7` / PR #25 / `8ed3073` | backend 638/638, 54 migrations (W2_SaleLineUnits), frontend 223/223 | GAP-W1-026 (billing part). |
| W2-4b units in returns and goods receipt | `c4d0b03` / PR #26 / `53e0231` | CI passed, 55 migrations (W2_ReturnReceiptLineUnits) | GAP-W1-026 closed; GAP-W2-008 opened (purchase returns in units, loose decimal entry on screen). |
| W2-5 login expiry, permission notice, quantity check | `05ad64b` / PR #27 / `6c590a6` | backend 639/639, 55 migrations, frontend passed | GAP-W1-033, W1-035 closed; GAP-W1-007 partly (menu check W2-10). Added: server refuses quantities finer than the base unit decimals (invalid_quantity). |

Plan change (21 Dec 2026): godown stock (was W2-2c) and the ManageStock check move to W2-8 (same requirement NR-14), so units in billing (W2-4) and rate integrity (W2-5) follow sir's priority order.
