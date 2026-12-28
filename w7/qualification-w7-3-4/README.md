# W7-3 and W7-4: residual safeguards (GAP-W7-001, GAP-W7-002) and barcode administration (GAP-W7-003)

Answers the review "W7 - Bounded Engineering Correction Review and Productization Continuity" (28 Dec 2026),
sections 1.3, 1.4 and 2.1. Controlled baseline from that review: `980e6ae5f8f1caf45d4e74746fca3ff730f7d59c`.
Synthetic data only; no customer cutover.

| Slice | PR | Main revision | CI | Results |
|---|---|---|---|---|
| W7-3 | #86 | `e966cdc71fcd3d49d1ac5e1a9bd15b14812b9a29` | #273 success | backend 763/763, 81 migrations; frontend 406/0/0; cutover scripts 32/0 |
| W7-4 | #87 | **`1914f494ffac3411b7cc527bed55e552a4d15bea`** | **#276** success (6m12s) | backend **780/780**, **82** migrations; frontend **417/0/0**; cutover scripts 32/0 |

| Repomix | XML SHA-256 | Coverage | Artifact digest |
|---|---|---|---|
| W7-3 (`e966cdc`) | `85d1a0afe0e6bcb920d4ed11f53328c9d80e56a7ad68d80d9afcec4e9a39055f` | 1431 / 1554 | `sha256:f7f88694e59d3e88cc85d5ca0acd48a471e95ca89b8961c3d86f3b97b6afacbb` |
| W7-4 (`1914f49`) | `86146da83010378564be7cbe88ed713d680c8e4d5f217e175c77c7651bd6fb90` | 1439 / 1563 | `sha256:5910167b9de6635d050c0e1adefa28dcd6345882a06f463fbd2c52a73e9dca47` |

Values are copied from the CI summaries (reported). Individual artifact contents are not independently verified here.
Chain: `980e6ae` -> `e966cdc` (W7-3, 10 files: scripts and documents only) -> `1914f49` (W7-4, 25 files).

## W7-3 - GAP-W7-001 residual (smoke configuration safeguards)

| Review requirement (1.3) | Implementation (`scripts/cutover/smoke-core.mjs`) | Regression (`smoke.test.mjs`) |
|---|---|---|
| Reject an empty effective required-role list | `P23_REQUIRED_ROLES` that is empty or separators only -> configuration FAIL; a release with no required role -> FAIL | "an empty or separator-only required-role list is a configuration FAIL" (`,` ` , ,` `;`) |
| Bind roles to the approved release configuration; no accidental omission | OWNER, MANAGER, CASHIER are required; a role is left out only by naming it in `P23_OMIT_ROLES` (recorded in the results file); OWNER can never be omitted; required and omitted at once -> FAIL | "a release role left out without an explicit omission is a FAIL", "OWNER can never be omitted...", "the default ... requires all three ...; an explicit omission is honoured" |
| Reconcile ALL with the approved organization and shop inventory | `P23_SHOP_INVENTORY` = every approved shop code; ALL passes only when the returned shops equal it; no inventory -> NOT_VERIFIED (INCOMPLETE); a shop more or less -> FAIL | "ALL is reconciled with the approved shop inventory" |

Runbook section 6 and the rehearsal sheet updated. 17 smoke tests in CI.
Updated smoke against the release candidate: **NOT_RUN** (planned against the productized application).

## W7-3 - GAP-W7-002 residual (reconciliation safeguards)

| Review requirement (1.4) | Implementation (`scripts/cutover/after-rollback-core.mjs`) | Regression (`after-rollback.test.mjs`) |
|---|---|---|
| Unavailable or malformed stock responses cannot reconcile | stock places and place stock must be HTTP 200 with the expected shape (place kind and id; each row SKU and numeric quantity); otherwise stock UNAVAILABLE -> NOT_RECONCILED | "unavailable or malformed stock answers can never reconcile" (places 500, a row without quantity, a short list) |
| Incomplete recovery-list retrieval cannot reconcile | every paged list needs HTTP 200, an items array and an integer total; a page that is empty before the total, a total that changes while reading, or more than the page cap stops the run; the CLI then writes no sheet (`list`) or prints NOT_RECONCILED with exit 1 (`compare`) | "an incomplete list stops the run (no silent omission by paging)" (5 refusals, 1 complete case) |
| Reconcile stock by affected location | stock compared per shop and godown for **every** item (not only bill items); the same quantity in another place is a difference | "stock is compared per place for every item: a godown difference in a non-bill item is NOT_RECONCILED", "the same quantity in the wrong place is a difference" |
| Customer and supplier balances | customer dues (posted balance) and supplier payables (payable, unbilled receipts) compared for every row; DIFFERENT or UNAVAILABLE -> NOT_RECONCILED | "customer dues and supplier payables are compared; a difference or an unavailable report is NOT_RECONCILED" |
| Purchase quantities, tax, payment effects; evidence; sign-off | documented manual checks added to `W7_After_Rollback_Reconciliation.md` (shift cash and day book, purchase lines and costs against supplier documents, tax of re-entered supplier bills, settings and staff lines), recorded in the sign-off table | procedure |

15 after-rollback tests in CI (10 W7-2 + 5 W7-3). Not yet re-run on a rehearsal (R8 used the W7-2 tool).

## W7-4 - GAP-W7-003 barcode administration (authorized correction, section 2.1)

Design: `docs/w7/W7_Barcode_Administration.md` in the code repository. The existing barcode table, unique index
and scanner lookup are reused; one nullable column (`UnitOfMeasureId`, migration 82 `20261228010000_W7_4_BarcodeUnit`)
lets a barcode sell in one of the item's units. Existing barcodes keep their meaning (null = base unit).

| Required behaviour (2.1) | Implementation | Evidence |
|---|---|---|
| Add a barcode to an existing product | `POST /api/products/{p}/variants/{v}/barcodes`; Products -> item -> **Barcodes** panel (type or scan into the box) | test "A barcode added to an existing item scans it and is audited"; laptop: barcode 8686868686 added to EMU-20L-WHT, scanned into a POS bill (screenshots) |
| Correct an incorrectly configured barcode | `PUT .../barcodes/{id}` (value, unit, note); old value stops scanning, new one scans | "Scan, bill, correct and remove keep saved bills and stock right" |
| Product-variant and unit mappings | a barcode may name one of the item's own active units (BOX = 12 PCS): one scan adds 1 BOX (12 PCS from stock, line in BOX); base unit = none; a unit used by a barcode cannot be removed; an inactive unit's barcode finds nothing (never 1 PCS for a BOX label) | "A barcode in a unit of the item scans one of that unit"; frontend pack-scan tests |
| No ambiguous or duplicate assignments | unique in the business ignoring case and surrounding spaces; never equal to any item's SKU (the scanner matches barcode or SKU); printable characters only; max 20 per item; concurrent insert caught by the existing unique index | "Duplicate or ambiguous barcodes are refused" |
| Preserve product identity and historical transactions | only the barcode row changes; item id, SKU, price, stock unchanged; bills keep their own snapshot (no barcode on a bill); a sold BOX line is unchanged after the barcode is corrected and removed | "Scan, bill, correct and remove ..." |
| Authorized administration access (server) | GET RequireCashier; POST / PUT / DELETE RequireManager (Owner, Manager) | "Only owner and manager change barcodes, everyone reads" |
| Audit history | `ProductBarcodeChanged` (137) on the item for add, correct (from -> to) and remove | asserted in two tests |
| Lookup resolves the intended sellable item | exact scan returns the item and, for a pack barcode, its unit and factor; the POS never mixes units on one line (refused with the line's unit) and refuses a pack when less than one pack is in stock | scanner tests; `scanUnitRefusal` tests |
| Billing and inventory afterwards | a sale of 1 BOX by the scanned unit: total 720, stock 100 -> 88, line BOX × 1 = 12 | "Scan, bill, correct and remove ..." |
| Other business isolation | same printed code allowed in another business; neither sees the other's item | "Barcodes belong to one business" |

Tests: backend +17 (4 role, 8 text, 5 database) -> 780; frontend +11 (6 panel, 3 pack scan, 2 unit rules) -> 417.
Laptop (developer-reported): build OK, migration 82 applied, backend 780 / 777 passed / 3 CI-only skipped, frontend
417/417, manual add + scan (evidence folder).

Behaviour notes:
- A scan no longer grows a line that is in a different unit (before W7-4 a base code scanned onto a BOX line added a
  BOX); the cashier is told the line's unit. Picking from the item search is unchanged.
- The catalog export's barcode column lists only barcodes that scan as 1 base unit; pack barcodes are on the panel.
- Residual: uniqueness ignoring case is checked by the application; the database index is exact-case (two
  simultaneous adds of `abc` and `ABC` by two managers could both pass). Recorded under GAP-W7-003.
- Physical scanner qualification remains G-08 (customer device).

Disposition proposed: GAP-W7-003 **implemented with regression; independent verification pending**.

## Status after W7-3 / W7-4

| Check | Status |
|---|---|
| GAP-W7-001 configuration safeguards | implemented, regression in CI |
| GAP-W7-001 updated runtime smoke | NOT_RUN (planned on the productized application) |
| GAP-W7-002 automated safeguards (complete reading, stock per place, balances) | implemented, regression in CI |
| GAP-W7-002 complete operational reconciliation | PARTIAL (manual checks documented; not re-rehearsed with W7-3) |
| GAP-W7-003 barcode administration | implemented, CI and laptop evidence; independent verification pending |
| Carried-forward engineering items (review 2.2) | unchanged: concurrent billing NOT_RUN, large import PARTIAL, CPU/memory NOT_VERIFIED, pooling NOT_VERIFIED, main-entity fallback OPEN, scanner/printer BLOCKED, cloud PENDING, backup policy PARTIAL |
| Customer acceptance / cutover | NOT_RUN / BLOCKED |

GAP-ANALYSIS: GAP-W7-001, -002, -003 updated (no new gap). CUSTOMER VALIDATION QUEUE: NO_NEW_CUSTOMER_QUESTIONS.
