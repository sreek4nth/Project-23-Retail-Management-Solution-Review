# W2 entry record — Estimates, billing, returns and stock

| Field | Value |
|---|---|
| Phase post | https://github.com/Redsky-LLP/Project-23---Retail-Management-Solution/discussions/3 |
| Authorization | W1 review 20 Dec 2026: PASS WITH ACCEPTED LIMITATIONS — W2 authorized (discussion #2) |
| Code repository | https://github.com/sreek4nth/Project-23-Retail-Management-Solution-Code (public) |
| Review repository | https://github.com/sreek4nth/Project-23-Retail-Management-Solution-Review (public) |
| Accepted start SHA | `33c14da7868a37cf845c2004c198edbebb6e80a6` (W1 final; Repomix SHA-256 `7da1df3d…a721`, 1,040 files) |
| Final tested SHA | `6b6e5daa2e479d6f54f52381df8c8f5e3705e9f6` (PR #36, CI run #117). Repomix archive SHA-256 `4451f64df2fad857be2fede2c76a3ec604845e3b523f3d8e7d4ab3333261e001`; extracted Repomix XML SHA-256 `2a0ec95e389db89c1fc70076f337e01b753b40278c53aff6b4df3c0cbc1b455a` (two different values: archive vs XML); 1,126 files |
| Instructions repository URL / full SHA | **UNRESOLVED** - maintainer-owned governance item (W2 review decision section 9); not supplied |
| Product Owner / reviewer | **UNRESOLVED** - maintainer-owned governance item (W2 review decision section 9); reviewer posts as maintainer `me2unni` |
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
| W2-6a estimates: create, edit, copy, cancel | `bd5de45` + fix `7d7d954` / branch `w2/slice-6a-estimates` / merged to main | backend 640/640, 56 migrations (W2_Estimates), frontend 232/232 | NR-08/NR-09 first half. Estimate numbers EST/yy-yy/nnnn from the invoice series table; server prices lines with the billing rules (rates, units, GST); edits only from the loaded version (estimate_changed -> 409); "Copy" makes a new draft linked to its origin (alternatives); the origin never changes. Fix in `7d7d954`: new lines added on edit are inserted explicitly (EF treated them as existing rows). |
| W2-6b convert selected estimate lines to a bill | `1227fe1` / PR #29 / `e617283` | backend 642/642, 56 migrations (no new migration), frontend 236/236 | NR-09; check W2-01. Selected lines are billed through the normal sale posting (same transaction, operation key). Lines are locked FOR UPDATE in Id order; a line already billed is refused (estimate_line_converted); quantity, unit and rate must match the estimate; the bill keeps the estimate's saved price, rate and unit factor; estimate becomes Partly converted / Converted; the estimate shows the invoice number per line. Test on two independent PostgreSQL sessions: two tills billing the same line -> one invoice. Disclosed: a cashier may bill an estimate line priced at a rate chosen by owner/manager; an estimate made for a shop is billed only in that shop. |
| W2-7 operation status view | PR #30 / `838e270` | backend 644/644, 57 migrations (W2_OperationAttempts), frontend 241/241 | Check W2-08 (OPS-01..06, OPS-12, OPS-16). Every keyed posting request (sale, return, exchange, purchase return, supplier payment) is journaled outside the posting transaction: Pending before, Posted / Failed after (safe error text only; exceptions as `server_error` + correlation ID). Status shown: Posted (posted_operations row, written in the posting transaction), Failed, Pending (< 2 min), Uncertain (no outcome recorded and nothing posted, safe to retry with the same key). Reference from the stored result (invoice / return / purchase return / supplier payment), manager approvals used by a posted sale, user, shop, counter, correlation ID. Filters: date, status, type, key or correlation ID (server also filters user / shop / counter). Cashier sees own; owner / manager see visible shops. GAP-W1-036 closed (Audit Log shows UTC times in descriptions as local time; stored text unchanged). Limits: only operations after W2-7; shop/counter from the user's open shift; user/shop/counter filters not yet on the page (W2-10). |
| W2 fix: estimate to bill | PR #31 / `b7b32c3` | backend 644/644, 57 migrations, frontend 241/241 | Two defects found in the manual check on 21 Dec 2026 and fixed: (1) React StrictMode ran the POS loading step twice in development and the first, cancelled run removed the estimate hand-off, so the cart was empty; the hand-off is now removed only after loading. (2) Saving an edited estimate listed each new line twice in the response (EF fix-up added it to the collection and the code added it again; the database had it once), so "Bill selected lines" sent a line twice; fixed, the estimate test now checks each line appears once, and POS takes each line and item once. Manual re-check passed: estimate edited, line billed, estimate Converted (1 line, 2 x 2,832.00). Cosmetic: Estimates list "Total" and "Date" columns too close (W2-10). |
| W2-8a/8b stock by place and stock transfer | PR #32 / `906ae47` | backend 646/646, 58 migrations, frontend 245/245 (after fix; first CI run: 645/646 - one new test failed on the order of two history rows with the same time (the Opening row was 100 ns before the first movement; PostgreSQL keeps microseconds). Fixed: Opening row 1 ms earlier. migration W2_StockPlacement) | NR-14; check W2-03. `location_stocks` (one row per item and place) and `location_stock_movements`. Every sellable stock change (inventory ledger row with a quantity change) is placed in the same transaction by a save hook: sale / sale return / exchange / sale void at the bill's shop; other movements at the default place (first active shop by code); an item's first placement opens all its company stock at the default place ("Opening"). Atomic upsert keeps the sum over places equal to the company quantity. Stock transfers (TRF numbers) move stock between shops and godowns: ManageStock in both shops, row locks in a fixed order, "from" place must have enough, Idempotency-Key with replay / 409, journaled in the operation status view. Tests: sale at the second shop, transfers, permission, replay, two transfers at once on independent sessions. Manual check 21 Dec 2026: shop 200 + godown 18 = business 218 (emulsion), 170 + 10 = 180 (putti). Company stock and costing unchanged; groups without shops unchanged. A shop may go below zero (sales still checked against the company quantity). |
| W2-8c stock count approval and minimum stock | merge `9f78eb4` | backend 648/648, 59 migrations (W2_StockCounts), frontend 249/249 | NR-14, NR-15; check W2-03. Count at a shop or godown, submitted with the quantity noted at the place; nothing changes before a decision. Owner or manager with ManageStock decides once (row lock); a manager cannot approve a count they made (owner can). Approval adjusts company and place stock by (counted - noted) with the stock-adjustment cost rules (gain at average cost with a cost layer, loss at average cost); refused if the business stock would go below zero. Minimum stock per item and place with a reorder list ("short by"); reordering stays manual. Tests: no change before approval, self-approval refused, loss and gain with cost, reject, decide once, minimum list, two approvals at once on independent sessions. |
| W2-9 estimate and invoice print / PDF | `9826aee` / PR #34 / `bc834c8` | backend 650/650, 59 migrations (none new), frontend 252/252 | NR-21; check W2-04. A4 estimate (issuer from GST settings, shop, lines with HSN, unit, rate name, GST, total; "not a tax invoice") and A4 tax invoice from the saved invoice (CGST/SGST or IGST, payments, VOID when cancelled); browser "Save as PDF". Read only. Manual check 21 Dec 2026: EST/26-27/0001 and INV/26-27/0009 match their records. |
| W2-10 menu by role, keyboard, display fixes | `1dabff3` / PR #35 / `8253891` | CI run #114: backend 650/650, 59 migrations, frontend 256/256 | GAP-W1-007 menu part: manager-only server pages hidden from cashiers (test per role). UX-03 / W2-05: product search by keyboard (Down / Up / Enter) in POS, estimates, transfers, counts, minimums. Display: count titles visible; Estimates Total/Date spacing. Check run: `w2/W2_CHECK_RUN.md`; completion comment draft: `w2/W2_COMPLETION_COMMENT_DRAFT.md`. |
| W2-10b cashier dashboard | `071fdff` / PR #36 / `6b6e5da` (final W2 SHA `6b6e5daa2e479d6f54f52381df8c8f5e3705e9f6`) | CI run #117 on main: backend 650/650, 59 migrations, frontend 258/258; sanitized Repomix artifact digest sha256:4451f64df2fad857be2fede2c76a3ec604845e3b523f3d8e7d4ab3333261e001 | Found in the W2-10 manual check: the cashier's Overview asked for purchase orders and integration errors (manager-only), got 403 and showed the permission notice. Now only owner / manager dashboards ask for them (test per role). Manual re-check: no notice for the cashier. GAP-W1-007 closed. |

Development defaults used in W2-8 (DEC-06 not approved, in Customer_Validation_Queue): existing stock is placed at the default place = first active shop by code (the W2 entry default said "a default godown per shop"; the implementation uses the main shop so a sale never needs a transfer first - reviewer to confirm); a shop may go below zero; stock entry and goods receipt receive at the default place (GAP-W2-009); a counter cannot approve their own count except the owner; counts show the system quantity only after submission.

Development defaults used in W2-6 (DEC-02 not approved, in Customer_Validation_Queue): any subset of lines may be billed, each line once; estimates do not reserve stock and do not expire; a billed line cannot be edited (copy the estimate instead); no price override on estimate lines.

Plan change (21 Dec 2026): godown stock (was W2-2c) and the ManageStock check move to W2-8 (same requirement NR-14), so units in billing (W2-4) and rate integrity (W2-5) follow sir's priority order.

## W2 review decision (21 Dec 2026, discussion #3)

**PASS WITH ACCEPTED LIMITATIONS - W3 PROGRESSION AUTHORIZED.** Accepted W1 baseline `33c14da7868a37cf845c2004c198edbebb6e80a6`; W2 final tested commit `6b6e5daa2e479d6f54f52381df8c8f5e3705e9f6` (main, PR #36, CI run #117). Reviewer verified: backend 650/650, frontend 258/258, 59 PostgreSQL migrations, production build, container smoke test, Repomix 1,126 files, archive SHA-256 verified, direct source and test inspection.

Reviewer disposition by check (recorded as given; limitations are **not** converted to PASS):

| Check | Reviewer disposition | Carried as |
|---|---|---|
| W2-01 | PARTIAL - 20-line, mixed-tender and applicable charge scenarios outstanding | GAP-W2-010, GAP-W2-011 |
| W2-02 | PASS | - |
| W2-03 | PARTIAL - direct godown receiving and receiving-scope authorization open | GAP-W2-009 (W3-1) |
| W2-04 | PASS for tested scenarios; estimate issuer snapshot limitation retained | GAP-W2-012 |
| W2-05 | PARTIAL - integrated failure-state and usability evidence outstanding | GAP-W2-016 |
| W2-06 | PARTIAL - previous-price and remaining integrated scenarios | GAP-W2-013 |
| W2-07 | PARTIAL - year rollover and backdating NOT_RUN pending DEC-07 | GAP-W2-015 |
| W2-08 | PARTIAL - remaining operator-facing filters and diagnostic scenarios | GAP-W2-014 |

Gap targets set by the reviewer are recorded in `gap-analysis/GAP_REGISTER.csv` (approval_ref "W2 review decision 21 Dec 2026"). Reviewer instruction kept for W3: do not enable receiving workflows for unauthorized shop scopes while GAP-W2-009 is open. Manual evidence (developer-reported) published in `w2/manual-check-2026-12-21/` (README index, PDF, 14 screenshots). The safeguards acknowledged in section 4 (tax-inclusive billing fix, estimate lineage, concurrent conversion protection, deterministic locking, return replay, duplicate-posting prevention, operation status, server-side cost visibility, shop/counter enforcement) are to be preserved in later phases; applicable inherited defects shared with Project 24 in `shared/P23_to_P24_W2_findings.md`.
