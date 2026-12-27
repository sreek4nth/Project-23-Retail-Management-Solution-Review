# W6 — Bounded Corrections and Qualification Completion

**Project:** 23 Retail Management Solution · **Review answered:** Product Lead W6 review, 26 Dec 2026 ("W6 — BOUNDED CORRECTIONS AND QUALIFICATION REQUIRED. W7 — INDEPENDENT PREPARATION AUTHORIZED.") · **Date:** 27 Dec 2026 · **Engineer:** Sreekanth

**Evidence labels:** artifact-verified (CI on the exact merge commit) · developer-reported (laptop, synthetic data) · source-inferred · NOT_RUN · BLOCKED · NOT_VERIFIED. All data is synthetic. Component evidence is not customer acceptance; an implemented correction is not a verified gap closure.

## 1. Source revisions

| | Commit | CI | Repomix (sanitized XML SHA-256) |
|---|---|---|---|
| Start (W6 tested revision) | `122d2e9912903ad42e20082e770a3556a11fe46b` (PR #82) | #261 | `30032f21742a5c65b99b07e601b27d536afe1ee2e02a72c668f31ac9c3646f8b` |
| **Final (this submission)** | **`450bc55195be4c93bd8bb36383100daf04e11636`** (PR #83, branch `w6-6`) | **#264**, all 4 jobs green | **`b56cfa22e23b48a33840d66bb7132934e3eb401bf5c3f67d43ba2417239e350f`** (1421 of 1529 tracked files); artifact digest `sha256:ed9afef20eeee61d6bda10311fb2083dcc04635bc5ccd5b9118682132e140e2a` |

Code repository: https://github.com/sreek4nth/Project-23-Retail-Management-Solution-Code · One change set (26 files, +1458 / −27), no migration (still 81).

**CI #264 (artifact-verified):** backend total 762, executed 762, passed 762, failed 0, not executed 0, migrations applied 81 · frontend 406 tests, 0 failures, 0 errors (Node 24.22.3) · sanitized Repomix of the exact commit · container images and runtime smoke test.

**AT component table #264:** AT-01 47 · AT-02 66 · AT-03 101 · AT-04 48 · AT-05 29 · AT-06 20 · AT-07 91 · AT-08 18 · AT-09 71 passed, 0 failed, 0 not run: COMPONENT_PASS. AT-10 NO_AUTOMATED_TEST. **AT acceptance: NOT_RUN for all ten** (needs approved samples, the integrated run, witnesses and signed disposition).

**Laptop (developer-reported):** first full run 757 passed / 2 failed / 3 skipped (CI-only). Both failures were in the new tests, not the product: (a) C03 expected `DbUpdateException` but the retrying execution strategy wraps the lock timeout (55P03, which proved the wait) in `InvalidOperationException`; (b) C02's new owner-must-see check caught that the items report groups by brand by default, so the item marker was not in the answer. Both corrected in the same branch; the affected tests then 5/5; frontend 406/406.

## 2. Disposition matrix

| Action | Outcome | Change | Evidence | Disposition (proposed) |
|---|---|---|---|---|
| **W6-C01** Bulk-import performance | Principal cause identified from source and measured after correction. Reads during import measured; **billing during import NOT_RUN**; CPU / memory not recorded; 3000 rows in one job not re-run | `ImportCommit_Handler`: one save per row (was up to three) and saved rows no longer tracked; script `scripts/load/import-timing.mjs`; doc `docs/w6/Performance_W6-3.md` 3b | `W6_C01_CatalogImportBatch_Tests` (400 rows: counts, stock 1400, ledger, places, replay 0 / 400); laptop timing, section 3 | **PARTIAL.** Large imports during billing hours stay restricted |
| **W6-C02** 7 NOT_VERIFIED probes | All 7 now proven: the owner sees shop B's marker, the shop-A manager's answer has none | Test only: marker records for the 7 probes; the test fails if the owner cannot see a marker on any of the 28 non-refused probes | `W6_0b_ShopScope_HttpTests` (CI #264), section 4 | **PASS (component).** No cross-shop disclosure found |
| **W6-C03** Opening-stock concurrency | Unsafe path confirmed in source: eligibility was decided at planning, posting did not re-check it under the row lock | `OpeningStock.PostAsync`: re-check under `FOR UPDATE` that only opening rows exist and the quantity equals them; a concurrent first stock row is refused, not doubled | `W6_C03_OpeningStockConcurrency_Tests` (2) | **PASS (component).** Exclusive window still recommended (runbook) |
| **W6-C04** Opening supplier balances | **Defect found and corrected:** opening dues were counted as purchases on their as-of date in business summary, purchase report and purchase documents | `BusinessReports.ReportScopes.Bills` leaves out opening dues (no PO, no lines, `OPENING-` number) | `W6_C04_OpeningSupplierDue_Tests`: no stock / ledger / GR, tax 0, purchases 0, payables 15000 → pay 4000 → 11000 | **PASS (engineering).** Final accounting classification: accountant (DEC-10c) |
| **W6-C05** Entity identity negative paths | Fallback removed: an unknown shop or a shop of another group is refused (`entity_unresolved`) instead of taking the GST settings GSTIN | `InvoiceIdentity.ForShopAsync` returns identity or error; callers updated (sale posting, estimates) | `W6_C05_EntityIdentity_NegativePath_Tests` (3) + existing `W6_F84_InvoiceIdentity_Tests` (posting, saved bills unchanged) | **PASS (component).** Series per entity and statutory documents BLOCKED (DEC-01e, DEC-11) |
| **W6-C06** Staff lifecycle | Owner can switch staff logins off / on and change Manager ↔ Cashier, with a required reason and audit | `StaffLifecycle.cs`, 3 owner-only endpoints, audit `StaffChanged`; Staff Access → **Staff logins** panel | `W6_C06_StaffLifecycle_HttpTests` (3), `StaffLogins.test` (2); manual check, section 5 | **PASS (component + developer-reported manual).** Role policy per customer: DEC-12 |

## 3. W6-C01 bulk-import performance

**Principal cause (source-inferred, then measured):** the catalog import committed each new row in up to three round trips (product, variant, then the rest) inside the one job transaction, and every saved row stayed in the change tracker. Each later save scanned every earlier row (change detection, finance book and stock-place assignment), so cost grew with the square of the batch. The SQL console log (on during the 26 Dec attempt) adds a large per-statement cost. Transaction semantics, rejection rules, replay and the bulk lock are unchanged.

**Measurement (developer-reported, 27 Dec 2026 13:34 IST):** final commit `450bc55`; isolated restored copy `boutiquepos_c1_restoretest`; SQL command log at Warning; Intel i3-6006U, 4 logical CPUs, 9 GB, Windows 10; synthetic `SYNT-12270802-*` items with stock 5 each. Reads looped idle and during each import. Raw file: `evidence/import-timing-results-2026-12-27T08-02-52-700Z.json`.

| Batch | Preview | Import | Rows/s | Reads during import, p95 (max) ms: item search · scan · dashboard · stock at main place | Errors |
|---|---|---|---|---|---|
| 100 | 534 ms | 4,896 ms | 20.4 | 33 (48) · 21 (157) · 36 (85) · 34 (47) | 0 |
| 250 | 42 ms | 5,876 ms | 42.5 | 24 (35) · 20 (34) · 29 (31) · 29 (33) | 0 |
| 500 | 70 ms | 8,855 ms | 56.5 | 27 (40) · 17 (28) · 26 (31) · 30 (40) | 0 |
| 1000 | 99 ms | 13,728 ms | 72.8 | 32 (55) · 20 (28) · 22 (31) · 26 (35) | 0 |

**Reading:** throughput rises with batch size (fixed overhead spread over more rows); no quadratic growth up to 1000. Reads during the import stayed at their idle level; no "Loading" stall was seen.

**Not established / residual limitations:**
- No controlled before/after: the 26 Dec attempt (3000 rows, no answer in 5 minutes) had the SQL log on and no batch measurement. No speed-up factor is claimed.
- 3000 rows in one job: NOT_RUN after the correction (linear projection about 40 s, not measured).
- Billing (sale posting) during an import: **NOT_RUN** (`counter-load.mjs` in parallel is documented, not executed).
- CPU, memory, connection-pool use and lock waits were not recorded; shop computer and shop size unknown (DEC-10b).
- Targets in `Performance_W6-3.md` are proposed, **not approved**.
- **Restriction retained:** large imports outside active billing hours until qualification on the shop's size and computer.

## 4. W6-C02 shop scope: the 7 outstanding probes

Fixture: one group, shop A and shop B, manager granted shop A only; marker records exist only in shop B. The test first requires the owner's answer to contain a shop B marker, then requires the manager's answer to contain none.

| Probe | Shop B marker record | Owner | Manager (shop A) |
|---|---|---|---|
| business items (group, by product) | product `SYNB-ITEM-*` sold on shop B's bill | 200, seen | 200, none |
| exception list | stock count `SYNB-CNT-*` (submitted, shop B) | 200, seen | 200, none |
| operation status list | operation `SYNB-OP-*` (failed sale, shop B) | 200, seen | 200, none |
| customer spending summary | spend `3333.33` (shop B bills) | 200, seen | 200, none |
| estimates | estimate `SYNB-EST-*` (shop B) | 200, seen | 200, none |
| deliveries | delivery `SYNB-DLV-*` (shop B to shop B) | 200, seen | 200, none |
| print history of shop B | print log reason `SYNB-PRINT-*` | 200, seen | 404 |

All 35 probes: on 28 the owner's answer contains a shop B marker and the manager's answer contains none (empty or refused); the other 7 are refused to the manager (403) and the refusal is the evidence. Records with no shop (unassigned operations and estimates) stay visible to every manager by design. Mixed refusal codes (400 / 403 / 404) remain as noted at W6-0b (SAFE_TO_DEFER, GAP-W6-007 class).

## 5. W6-C06 staff lifecycle

| Rule | Automated (CI #264) | Manual, 27 Dec (developer-reported) |
|---|---|---|
| Switch off: the open session's next request refused (401), sign-in refused | yes | Cashier's next click → "Your login has ended. Please sign in again." (`evidence/C06-2-cashier-session-ended.png`) |
| Switch on: the old session stays invalid; a new sign-in works | yes | "Walkthrough Cashier: switched on. Earlier sign-ins of this login no longer work." (`C06-1-owner-switched-on.png`); new sign-in opens POS billing (`C06-3-cashier-new-login-works.png`) |
| Manager → Cashier: old token 401; audit "StoreManager -> Cashier" | yes | NOT_RUN manually |
| Repeat with the same value: no change, no second audit | yes | — |
| Refused: manager 403, own login 403, another owner 403, other group 404, unknown 404, role BoutiqueOwner 400, empty reason 400 | yes | — |
| Account, shop grants and history kept (no delete) | yes | shop access count unchanged (2) |

No new identity platform or role: only Manager and Cashier can be assigned; owners cannot be changed from this screen.

## 6. Cross-track reconciliation

| Finding | State in the primary implementation | Evidence |
|---|---|---|
| F-79 server authorization | Correction present (W6-0a) | `W6_0a_Security_HttpTests` green on #264; manual cashier `/suppliers` refused (W6 manual check) |
| F-48 session validity | Correction present (W6-0a); lifecycle now completed by C06 | `W6_0a_Security_HttpTests`, `W6_C06_StaffLifecycle_HttpTests`; manual C06 |
| F-01 class | **Distinct from the original goods-receipt finding.** Goods receipts are keyed and race-safe since W3-1 (GAP-W2-009, `W3_GoodsReceiptPlace_Tests`). The W6 finding was Stock Entry, which had no key: keyed with replay and row lock in W6-0a (GAP-W6-003) | Stock Entry key tests (W6-0a) green on #264 |
| F-84 entity identity | Correction present; negative paths closed by C05 | `W6_F84_InvoiceIdentity_Tests`, `W6_C05_*` |
| F-47 return on a credit bill | Corrected W5.1 (return first lowers dues; only money received is paid back) | `W5_1_CreditReturn_Tests`, `ReturnSummaryPanel.duesLowered.test`, `ReturnDetailPage.dues.test`; W5.1 manual items 06-08 |
| F-68 duplicate bill | Corrected W5.1 (key kept until the next bill) | `POSBillingPage.counter.test`; W5.1 manual item 04 |
| F-69 scan queue | Corrected W5.1 | `ScannerInput.test`, `scannerService.test`; physical scanner burst BLOCKED (GAP-W5.1-001) |
| F-73 uncertain result | Corrected W5.1 (check by the same operation ID) | `pendingSale.test`, `PendingSaleNotice.test`; lost answer by hand NOT_RUN |

All listed tests ran green on #264. No independent runtime reproduction is claimed.

## 7. W6-5 manual findings re-walk

Re-walked: staff switch-off (now through the screen, section 5). The restored copy from the 26 Dec rehearsal was reused for the C01 run (backend started on it with the quiet log). Not re-walked: the updated restore script, the GST invoice page Void button for another shop's bill, the backup form wording and the Support Access icon (tests only: `GstInvoicePage.w65.test`, `BackupDiagnosticsPage.test`).

## 8. Release gate status (code `docs/w6/Release_Gates_W6.md`, updated here)

| Gate | Status | Change in this submission |
|---|---|---|
| G-01 AT-01..10 | OPEN | Component evidence #264; acceptance NOT_RUN |
| G-02 Role journeys | OPEN | Staff lifecycle journey added (C06) |
| G-03 Tested revision | PARTIAL | Final W6 revision `450bc55` (#264); release candidate SHA chosen in W7 |
| G-04 Retained limitations | OPEN | — |
| G-05 Migration / opening balances | PARTIAL | C03 re-check under lock; C04 opening dues no longer purchases. Real Xenia data and accountant sign-off outstanding |
| G-06 Restore / contingency | PARTIAL | — (local rehearsal only; not a production backup service) |
| G-07 Security and finance blockers | PARTIAL | C02 7 probes proven; C05 negative paths; C06 lifecycle. Independent verification pending; DEC-01 for cross-entity |
| G-08 Printer / sharing | BLOCKED | — |
| G-09 Scanner | BLOCKED | — |
| G-10 Performance | PARTIAL (was OPEN) | C01 measurement; billing during import NOT_RUN; targets not approved |
| G-11 GST / e-invoice / e-way bill | BLOCKED | — |
| G-12 Merchant QR | OPEN | — |
| G-13 Supplier samples / OCR | BLOCKED | — |
| G-14 Privileged access | PARTIAL | Privileged MFA NOT_VERIFIED |
| G-15 Training / support / rollback | OPEN | W7 preparation |
| G-16 Approvals | OPEN | — |
| Cloud qualification (NR-22) | BLOCKED | No approved environment or cost boundary |

## 9. Gap register and customer queue

`gap-analysis/GAP_REGISTER.csv` updated in place (existing IDs kept, review actions associated): GAP-W5-001 (C02), GAP-W5-002 / GAP-W5.1-002 / GAP-W6-005 (C01), GAP-W6-001 (C02 / existing regression), GAP-W6-002 / GAP-W6-006 (C06), GAP-W6-003 (F-01 distinction), GAP-W6-004 (C05). New: **GAP-W6-008** (C04 defect, corrected) and **GAP-W6-009** (C03 unsafe path, corrected). `Customer_Validation_Queue/00_Consolidated_Customer_Agenda.md`: W6 corrections reconciliation section (DEC-01e, DEC-10b..d, DEC-11, DEC-12, DEC-13).

## 10. Remaining blockers

**Customer / accountant (through the Product Lead with Sahir):** approved Xenia exports and opening balance reconciliation (DEC-10c); shop size and computer for performance (DEC-10b); approved performance targets; backup policy off the shop PC (DEC-10d); statutory applicability (DEC-11); second-entity GSTIN and series (DEC-01e); staff role policy (DEC-12); selling below zero (DEC-13); accountant classification of opening supplier balances (C04); printer, scanner, merchant QR; acceptance samples, witnesses, signed disposition.

**Maintainer / engineering:** C01 billing-during-import run and resource figures (can be done on the laptop copy without customer input); independent verification of GAP-W5-001, GAP-W6-001..004; privileged MFA (G-14); cloud environment and cost boundary (NR-22).

No production deployment, live data, commercial transaction, automated payout, WhatsApp API, paid AI or cloud spend took place.
