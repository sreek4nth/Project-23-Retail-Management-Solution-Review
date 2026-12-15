# W0 consolidated closure update

Responds to the W0 review of 14 Dec 2026, item by item. Execution is **AS WRITTEN**. No product code or UI was changed in W0. This document submits evidence; it is not an acceptance.

## 1. Commit identity (the four distinct identifiers)

| Identifier | Value | What it is |
|---|---|---|
| Original C4 source marker | `06fff2cb03ddfe56f171b1dbfaecd0507b50c229` | Embedded ZIP commit marker of the accepted C4 archive (SHA-256 `2998fd52601398c157e73db28fea0c4c5709d80bee76be80e9d9e9669e21419b`). Upstream tag `C4-ACCEPTED-BASELINE`. The C4 code-tested commit `3ec1e6b…` is developer-reported in the C4 closure docs |
| Accepted C4 tree | `e35929b327ae100fbc6b5d6e97a0222569cf2d06` | Recomputed from the archive (1,006 files) = maintainer's stated tree |
| **Adopted application commit** (Code repo `main`) | `dc3319edeae8ee606082e0044d0a70c80eecc1a0` | Single commit, tree `e35929b3…`; no upstream history. This is the commit the W0 tests apply to (see §3) |
| Local evidence commit (pre-split, superseded) | `15e57a74f4baef17ebba023b4f393d1c9ff091b9` | Earlier single local repo (C4 + docs-only evidence commits). Superseded by the two-repo arrangement. Never pushed |
| Review repository commit | `2a42f0da99149f0d17fd6786abd959f934f839af` (first) → this update | Evidence only, no application source |

Changed product paths vs accepted C4: **none**. See `W0_CHANGED_PATHS.txt` (identical tree object; `git diff --stat e35929b3… dc3319ed` is empty).

## 2. Repository and source linkage (review §2.1)

| Item | Status |
|---|---|
| Two-repo arrangement | Retained. Code and Review repos are both **private** |
| Upstream Git history | **Not imported.** Held until SEC-3/SEC-4 owner disposition |
| Independent reviewer access | **PENDING.** Reviewer GitHub username(s) needed. Will be added as private collaborator(s) on both repos; no public visibility without explicit clearance |
| Governing instructions repo URL + full SHA | **PENDING** (to be supplied by the Product Owner / reviewer) |
| W0 discussion URL | **PENDING** (recorded in the next update) |
| Product Owner / designated reviewer | **PENDING** |

## 3. Regression and runtime evidence (review §2.2)

**Tested source equals the adopted commit.** The engineer ran the tests in `F:\StandalonePOS-phase-c4-costing`, the unmodified C4 archive. `capture/tested_vs_pushed.txt` compares raw-byte git blob IDs (`git hash-object --no-filters`) of all 1,006 files in the tested folder with commit `dc3319ed…` (tree `e35929b3…`). Result: **`differences=1`**, `backend/BoutiquePOS.API/appsettings.json` only (local DB password and JWT secret placeholders replaced; never committed). Note: a first byte-hash comparison reported 959 differences, caused solely by Git for Windows `core.autocrlf=true` line-ending conversion of the checkout. It was superseded by the blob-ID method, which compares exact content.

**Reconciling 491/491 with the database-name guard (GAP-W0-004).** There were two separate runs of the same 491 tests:

| Run | Database | Passed | Skipped | Failed | Valid regression? | Artifact |
|---|---|---|---|---|---|---|
| 1 | `retail_w0_test` | 283 | 199 | 9 | **No.** Environment mismatch: C4 integration tests only run against a database named `boutiquepos_c1` (safety guard). 199 `[PostgreSqlC1Fact]` tests skip; 9 in `C4_P0C_RefundRecoveryTests` assert the name in `GetConfig()` and fail before executing any product logic | `capture/w0_backend.trx` (SHA-256 `9d675198…1c5b62`; TRX: total 491, executed 292, passed 283, failed 9, notExecuted 199; outcome Failed) |
| 2 | `boutiquepos_c1` (fresh, 43/43 migrations) | **491** | **0** | **0** | **Yes.** All tests executed; this is the regression result | `capture/w0_backend_c1.trx` (SHA-256 `4fddb92f…084c62c`; TRX: total 491, **executed 491, passed 491, failed 0**; outcome **Completed**; 19:31:24–19:32:33 IST, host DESKTOP-5IQ4TP5) |

Run 1 does not affect the validity of run 2. Every test that skipped or failed in run 1 executed and passed in run 2.

| Evidence | Value / location |
|---|---|
| Build | `Build: 5 succeeded, 0 failed` (Debug, net10.0), log in `W0_EVIDENCE.md` §10 |
| Migrations | `dotnet ef database update` → `Done.`, last `20261204120000_C4_A03_RefundReservationAllocationKind`; `__EFMigrationsHistory` = 43 on both fresh DBs |
| Backend tests | Run 2 summary `Passed! - Failed: 0, Passed: 491, Skipped: 0, Total: 491`, 1 m 6 s. TRX `ResultSummary outcome="Completed"` with 491/491 passed. `dotnet test` returns exit code 0 only in this state (run 1: outcome Failed, non-zero exit). Exit codes were not separately echoed; the TRX outcome is the machine-readable record |
| Frontend tests | `npx vitest run`: `Test Files 17 passed (17)`, `Tests 128 passed (128)` (engineer machine). Also reproduced in a separate Linux workspace (exit 0) |
| Production build | `vite build` exit 0 (Linux workspace; 796 kB chunk warning, inherited) |
| Application startup | API `http://localhost:5210` (profile `http`, Development), frontend `http://localhost:5173`. Startup is evidenced by a successful authenticated login and API-backed dashboard, product import, search and cart (screenshots `eng-*.png`). The console "Now listening" line was not retained |
| Toolchain (`capture/toolchain.txt`) | Windows 10 Home 10.0.19045 x64; Visual Studio; **.NET SDK 10.0.401** (also 8.0.131 installed); dotnet-ef 10.0.14 (C4 tool manifest); **Node v24.21.0**, **npm 11.19.0**; git 2.56.0.windows.2; **PostgreSQL 18.6** |

**Environment variances vs the C4 handover** (.NET SDK 10.0.403, Node 24.18.1, npm 11.16.0, PostgreSQL 16.15): SDK 10.0.401, Node 24.21.0, npm 11.19.0, PostgreSQL 18.6. All recorded; none changed the inherited results.

**PostgreSQL 18 environment variance.** The inherited baseline is PostgreSQL 16.15 (C4 run log). W0 executed on PostgreSQL 18. This is recorded as an environment variance. Success on 18 is **not** a qualification of every supported deployment environment; the target hosting version is subject to DEC-10.

## 4. Governing documentation and discovery inputs (review §2.3)

The input register is in `W0_INPUT_REGISTER.csv`, with availability, owner, affected requirements and dependent gate for each input. None of the missing inputs has been recreated or inferred. Each needs to be provided or dispositioned by the Product Owner.

Required W0 contents already in the evidence (exact references):

| Item | Reference |
|---|---|
| Part A reuse/adapt/add inventory | `W0_EVIDENCE.md` §5 (owning IDs ENG-14, ENG-16, HW-01, plus capability map) |
| Six-axis execution assessment | `W0_EVIDENCE.md` §2 |
| First demo plan and delivery reforecast | `W0_EVIDENCE.md` §8 |
| Applicable launch-control assessment | §5 below (new) |

## 5. Launch-control assessment (W0-owned Part A IDs)

Set 01 `08_Launch_Additions_Traceability.md` gives ENG-14, ENG-16 and HW-01 the applicability "Mandatory plan · approve applicable customer policy and commercial scope".

| ID | Mandatory plan | Customer policy / commercial scope | W0 assessment |
|---|---|---|---|
| ENG-14 Regression of inherited C4 | Regression floor established: backend 491/491, frontend 128/128 on the adopted commit | None required for the regression itself | Plan met as reported; independent verification pending |
| ENG-16 Preserve and assess 75 gaps | All 75 preserved, with per-gap W0 results (`W0_INHERITED_GAP_QUALIFICATION.csv`) | Gap dispositions need reviewer/PO confirmation; SEC-3, SEC-4, G-19, G-20 remain release blockers | Preserved; assessment submitted |
| HW-01 Reuse C4 barcode scanning | **Adapt**, not reuse as-is: GAP-W0-001 mandatory correction before W2 billing acceptance | DEC-09 device models; physical scanner qualification (burst accuracy, fallback) is a W5.1 release gate (Set 04 `08_Release_Readiness_Checklist.md`) | Software lookup verified with a defect; hardware not qualified |

## 6. W0-05 coverage (review §2.4)

The full path-by-path map with positive and negative evidence is in `W0_05_COVERAGE.md`. Search, barcode model, scan-to-cart, shift open/close/reopen, cash movements, shift attribution and daily reconciliation are covered by the passing inherited suite, including explicit negative paths.

**Runtime completion (15 Dec 2026, `W0_EVIDENCE.md` §12):** shift open → unknown barcode rejected safely → cash sale INV/26-27/0001 (₹2400) → print preview → reprint (REPRINT / DUPLICATE COPY, no new invoice) → Daily Reconciliation expected cash ₹3,400 → shift closed with difference ₹0.00. Printing, which has no automated C4 tests, is now covered at runtime. Two new defects were found and recorded, not fixed: **GAP-W0-005** (Bill Summary estimate ₹2832 vs payment/posted ₹2400) and **GAP-W0-006** (receipt time always 05:30). Physical printer and scanner qualification stays separate (W5.1).

## 7. Repomix and evidence traceability (review §2.4)

| Item | Location |
|---|---|
| Scoped Repomix from the adopted commit tree `e35929b3…` | `repomix/W0_C4_scoped_code_repomix.xml` |
| Full SHA-256 | `b86980af92f6c71ea74f284df423601dbcaa5c26a8c09287343deb40b16dc7c8` |
| Coverage manifest + excluded-path justification | `repomix/W0_REPOMIX_MANIFEST.json`: 909 of 1,006 included; each of 97 exclusions has a reason |
| Changed-path evidence (no product change) | `W0_CHANGED_PATHS.txt` |
| Evidence index W0-01…W0-05 | §8 below |

## 8. Evidence index by check

| Check | Evidence |
|---|---|
| W0-01 | §1, `W0_CHANGED_PATHS.txt`, `W0_EVIDENCE.md` §3 (archive hash, marker, tree recomputation) |
| W0-02 | §3, `W0_EVIDENCE.md` §10, `capture/` (TRX ×2, toolchain, tested_vs_pushed, trx_sha256) |
| W0-03 | `W0_INHERITED_GAP_QUALIFICATION.csv`, `W0_INPUT_REGISTER.csv`, `../gap-analysis/GAP_REGISTER.csv` |
| W0-04 | `W0_EVIDENCE.md` §11, `evidence/eng-dashboard-*.png`, `evidence/eng-pos-desktop.png` |
| W0-05 | `W0_05_COVERAGE.md`, `W0_EVIDENCE.md` §11–§12, `evidence/eng-scan-*.png`, `evidence/live-*.png` |

## 9. Gap records (review §3)

The reviewer-recommended dispositions are recorded in `../gap-analysis/GAP_REGISTER.csv`, with Product Owner confirmation pending: GAP-W0-001 **mandatory integrity correction before W2 billing acceptance** (not implemented in W0); GAP-W0-002 retained to W1; GAP-W0-003 assessment in `W0_SECURITY_ADVISORY_ASSESSMENT.md`; GAP-W0-004 retained (impact reconciled in §3); new GAP-W0-005 and GAP-W0-006 recorded for reviewer disposition. All 75 inherited gaps retained. SEC-3, SEC-4, G-19 and G-20 are open release blockers. EF1003 source excerpts for reviewer verification are in `W0_EF1003_SOURCE_EVIDENCE.md`. The narrow-screen limitation is carried to W1 UX requirements.

## 10. Customer validation queue (review §4)

DEC-01, 03, 06, 09 and 10 retained with owner, classification, dependent gate and fallback (NONE) in `../Customer_Validation_Queue/00_Consolidated_Customer_Agenda.md`. None treated as approved.

## 11. Status

Repository setup: complete. Technical qualification: complete as reported. Independent verification: **PENDING** (reviewer access). Outstanding before closure: reviewer access; instructions URL/SHA, discussion URL, PO and reviewer names; Product Owner disposition of missing inputs. W0 acceptance: **PENDING**. Commercial release: **NOT GRANTED**.

## 12. Correction (15 Dec 2026): unguarded integration tests

Prompted by Project 24 finding P01-G17 and verified against P23 run-1 TRX (`capture/w0_backend.trx`). §3 said run 1 failed or skipped only because of a database-name guard. That is **incomplete**. Besides the 199 skipped and 9 failed guarded tests, **218 PostgreSQL integration tests in 33 classes have no database-name guard and executed in run 1 against `retail_w0_test`** (run-1 passes = 218 DB + 65 non-DB), leaving test data in that synthetic database. Effects:
- Run 2 (`boutiquepos_c1`, 491/491) remains the valid regression result; unaffected.
- The W0 runtime UI evidence ran on `retail_w0_test` after run 1. Test rows belong to separate test tenants; the walkthrough tenant was seeded afterwards and showed empty totals (tenant isolation). No customer data involved.
- GAP-W0-004 is re-classified as a **test data-safety risk** and a re-disposition is requested (see gap register).
