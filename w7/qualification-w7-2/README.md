# W7-2 bounded engineering qualification (review of W7, section 2)

Answers the W7 review ("W7 Independent Preparation - PASS WITH ACCEPTED LIMITATIONS; Collaborative UI/UX
Productization - AUTHORIZED", 28 Dec 2026), sections 2.1 and 2.2. Synthetic data only; no customer cutover.

| | |
|---|---|
| Predecessor (controlled W7 baseline) | `5493477e1671eb796f6d5a986057424c8e6d245f` (CI #267) |
| Tested revision | **`980e6ae5f8f1caf45d4e74746fca3ff730f7d59c`** (PR #85, CI **#270**, all 4 jobs green) |
| CI #270 | backend total 763, passed 763, 81 migrations; frontend 406 / 0 / 0; **cutover scripts tests=22 failures=0** (new CI step); AT-01..09 COMPONENT_PASS (unchanged), AT-10 NO_AUTOMATED_TEST, AT acceptance NOT_RUN |
| Repomix | XML SHA-256 `7bc1e503aa3efbd7b0a5abd91ca5ef8e354dd24f142c480e7518040b53428a92`, 1431 / 1554 files; artifact digest `sha256:dbd88027f4a8437619388d2075fb6f9b40e205ec5141b07e500e9cd17a4de9b9` |
| Change | 13 files: scripts and documents only (no application, schema or migration change) |

## Finding A - mandatory smoke acceptance (GAP-W7-001)

| Required correction | Implementation (`scripts/cutover/smoke-core.mjs`, `first-day-smoke.mjs`) | Regression (`smoke.test.mjs`) |
|---|---|---|
| Distinguish mandatory checks from optional diagnostics | Each check carries `mandatory`; roles not required are optional and never change the result | "a role that is not required is an optional diagnostic" |
| Require the expected release SHA | `P23_EXPECT_SHA` must be the full 40-character commit; missing or short -> build NOT_RUN -> INCOMPLETE; different -> FAIL | "no expected release SHA", "a short SHA", "a different running build" |
| Require applicable release roles | `P23_REQUIRED_ROLES` (default OWNER, MANAGER, CASHIER); a required role without credentials -> its 4 checks NOT_RUN -> INCOMPLETE | "a required role without credentials refuses the PASS" |
| Compare returned shop scope with approved expectations | `P23_<ROLE>_SHOPS` = `ALL` or approved shop codes; exact set comparison; no approved scope -> NOT_VERIFIED -> INCOMPLETE; one shop more, or all shops for a limited role -> FAIL | "no approved shop scope", "a manager who sees one shop more", "a cashier who sees all shops" |
| Refuse release PASS when mandatory checks are missing, inconclusive or unsuccessful | Result PASS only if every mandatory check is PASS; any FAIL -> FAIL; otherwise INCOMPLETE; exit 0 / 1 / 2 | "every mandatory check passes" (14 mandatory), "rules: ... overall result" (CHECK -> INCOMPLETE) |
| Negative cases kept | wrong role, owner-only list allowed to a manager, failed sign-in, database disconnected (the 28 Dec case) -> FAIL | 3 tests |

12 tests, positive and negative, run in CI (#270). Writing them caught a defect in the new code before delivery (the
sign-in body was passed in the token position) - fixed before the first commit.
Runbook section 6 and first-day checklist A2b now require the result **PASS**; FAIL or INCOMPLETE = no trading.
Disposition proposed: **correction implemented, regression in CI**; laptop run against the release with the new rules:
NOT_RUN (next rehearsal); independent verification pending. MANDATORY_GATE retained until verified.

## Finding B - post-rollback transaction reconciliation (GAP-W7-002)

Procedure `docs/w7/W7_After_Rollback_Reconciliation.md`; tool `scripts/cutover/after-rollback.mjs` (read-only;
`after-rollback-core.mjs`; 10 tests in `after-rollback.test.mjs`).

| Review item | How it is qualified |
|---|---|
| Identification of all affected transactions | `list` reads the preserved (pre-rollback) server and the restored server: every keyed posting (sales, returns, exchanges, receipts, supplier bills and payments, transfers, purchases) and every audited business action at or after the cutoff that is not in the restored database (checked by operation key and audit row; postings found by key are left out); sign-ins / prints counted only |
| Preservation of the pre-rollback evidence | The preserved database is never dropped or reused; backed up with SHA-256; read only by the owner through the tool on an isolated server; paper bills and receipts collected |
| Paper or equivalent recovery records | The re-entry sheet (CSV to print, JSON for compare) in time order with invoice numbers, items, tenders, shop, user; paper as the second source |
| Controlled re-entry | In the sheet's order, **before any new bill**: the invoice counter is restored with the database, so re-entry in order gives the **same invoice numbers** customers hold (exchanges included); a number that does not match stops the re-entry for the accountant |
| Duplicate prevention | One line, one re-entry, ticked; unsure -> check by operation ID first; `compare` flags any bill after the cutoff that is not a re-entry (EXTRA) and any number given to a different bill (MISMATCH) |
| Reconciliation of sales, stock and payments | `compare`: each bill same number, total, items, tenders; stock of the bills' items restored = preserved; tender totals; RECONCILED / NEEDS_SIGNOFF / NOT_RECONCILED |
| Approval before normal trading resumes | Section 6 sign-off table (owner); staff sign in only after it |

### R8 rehearsal (developer-reported, synthetic copies, 28 Dec 2026)

Preserved = `boutiquepos_c1_cutover_restoretest` (traded after the rollback point); restored =
`boutiquepos_c1_rollback_restoretest` (from the rollback point `1e5e8b45…`, 05:25 UTC). Tool at `980e6ae`.

| Step | Result |
|---|---|
| Preserve | backup of the preserved database `boutiquepos_backup_20261228_131953.sql`, SHA-256 `5723ea77df293deef6c11270ebd0176da7e900212b1e2edeb15ef4968888d1f6` |
| Servers | restored on 5210, preserved on 5299 (isolated, own JWT secret), both ready / connected |
| `list` (07:51:46Z, cutoff 05:25:00Z) | 7 lines in time order: **PO-005** created / submitted / approved (11:02-11:03 IST), **GRN-005** posted (5 units) and PO closed (11:03), **sale INV/26-27/0118** W7REH-01 × 1, cash 300 (11:09); 6 sign-in / print events need nothing; 0 already in the restored database. The purchase was not known to the operator before the sheet showed it. (One earlier attempt: sign-in 401 at 5299, password retyped.) |
| Re-entry on the restored system, in order | PO-005 (PRA001 × 5 @ 1,000 = 5,000), submitted, approved, received as **GRN-005**: **same numbers**; then the cashier's sale: **INV/26-27/0118**, same number | 
| `compare` (08:07:19Z) | `MATCH INV/26-27/0118` (same number, total, items, tenders); `MATCH stock W7REH-01: preserved 9, restored 9`; tenders Cash 300 = Cash 300; 6 non-bill lines confirmed by hand -> **NEEDS_SIGNOFF** (exit 2), as designed |
| Owner sign-off | developer-reported (rehearsal; no customer witness) |

Evidence: `evidence/R8_reentered_PO-005_GRN-005.png`, `evidence/R8_reentered_sale_INV0118.png`. The sheet and compare
files stay local (they hold bill details by design and are git-ignored).

Residual limitations (recorded in GAP-W7-002):
1. The sheet gives the number, total and time of non-bill postings but not their lines (the purchase's item and
   supplier were read from the PO screen).
2. `compare` compares stock only for the items on bills; items moved by other postings (PRA001 by GRN-005) are checked
   by hand.
3. Rehearsed on a laptop with synthetic data, one bill and one purchase; no paper re-entry under shop conditions.

Disposition proposed: **procedure and tool implemented and rehearsed: PASS WITH ACCEPTED LIMITATIONS (developer-
reported)**; MANDATORY_GATE retained for the customer cutover until the residuals are accepted or closed.

## Carried-forward qualification (review section 2.1) - status at `980e6ae`

| Area | Status | Next |
|---|---|---|
| Concurrent billing during import | NOT_RUN | laptop run: `counter-load.mjs` during `import-timing.mjs` on the restored copy (no customer input needed) |
| Large-volume import | PARTIAL (up to 1000 rows measured) | laptop run with 3000 / 5000 rows |
| CPU and memory utilisation | NOT_VERIFIED | record Task Manager / `Get-Counter` during the two runs above |
| Database pooling and contention | NOT_VERIFIED | record lock waits and pool use during concurrent billing |
| Main-entity identity fallback | OPEN | verify the invariant or bounded refusal in a focused slice (GAP-W6-004) |
| Physical scanner and printer | BLOCKED | customer devices (G-08, G-09) |
| Production backup policy | PARTIAL | approved environment (DEC-10d) |

No customer performance target is invented. These do not block the UI/UX productization (review 2.3).

## New finding (GAP-W7-003): barcodes cannot be added to existing items

Source-confirmed on 28 Dec while explaining scanning: barcodes are written only by the catalog import when it creates
a new item (`ImportCommit_Handler`); the product / variant screens have no barcode field and no endpoint adds one; an
import row for an existing SKU with a new barcode is reported as a conflict and changes nothing. Scanning works by
exact barcode or SKU. Effect: items created by hand, or packs whose maker changes the barcode, cannot be scanned by
their barcode (work-around: SKU label or item search). The go-live import of the Xenia items is not affected.
Classification proposed: AFFECTED_WORK_DEFERRED; candidate for the productization workstream (product screen), to be
assessed because it needs a small backend addition. Not implemented (no unapproved functional expansion).

GAP-ANALYSIS: GAP-W7-001, GAP-W7-002, GAP-W7-003 added. CUSTOMER VALIDATION QUEUE: references reconciled (DEC-01e,
DEC-04..DEC-14 all present with their definitions); NO_NEW_CUSTOMER_QUESTIONS.
