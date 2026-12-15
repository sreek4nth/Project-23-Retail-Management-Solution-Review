# W0 · Accepted C4 adoption and discovery — evidence record

Retail Management Solution v1.2.0 · Workstream W0 · Prepared 14 Dec 2026 (IST) by an AI developer (Claude) for the assigned FDE engineer.
**AI cannot approve. Every status below is a developer submission for an independent reviewer. No item is accepted.**

Execution: **AS WRITTEN.** No split or re-sequence is proposed. Set 05's adaptive guide was not supplied (see Missing inputs).

## 1. Review identity

| Field | Actual value |
|---|---|
| Project / phase | Retail Management Solution v1.2.0 / W0 |
| Instructions repo URL / approved SHA | **UNRESOLVED.** Not supplied. Instruction sets were received as ZIPs, verified below. |
| Phase post URL | **UNRESOLVED.** Not supplied. |
| Application repo URL | **UNRESOLVED.** No approved private repo. This record lives in a *local, unapproved* adoption repo `retail-management-c4`, delivered as a git bundle. |
| Accepted start (source) | Upstream `Redsky-LLP/StandalonePOS` `phase-c4-costing`, tag `C4-ACCEPTED-BASELINE`, marker `06fff2cb03ddfe56f171b1dbfaecd0507b50c229`, tree `e35929b327ae100fbc6b5d6e97a0222569cf2d06` |
| Local import commit (code as tested) | `dc3319edeae8ee606082e0044d0a70c80eecc1a0` (tree `e35929b3…`, identical to upstream; no upstream history) |
| W0 evidence commit | Docs-only commit on top of the import; SHA in the bundle and completion comment. No code path changed. |
| Product Owner / reviewer | **UNRESOLVED.** The NR-25 actor is named as Sreekanth. The reviewer is not assigned. |
| Environment | Linux x64 cloud workspace. Node v22.23.5 / npm 10.9.9 (handover: Node 24.18.1 / npm 11.16.0). PostgreSQL 16 installed but **not used** (no .NET). .NET SDK **not available**. Chrome for Testing 158.0.8127.107; Playwright 1.63.0. |
| Fixtures | None loaded. No customer data was used or seen. |

### Instruction-set integrity (artifact-verified)

| Input | ZIP SHA-256 | Internal SHA256SUMS |
|---|---|---|
| Set 01 Product Bible v1.2.0 | `99422645a80aef1e74231a931e2220cf956c6ca2ef16835bb42d1481a34cf442` | all OK |
| Set 02 Feeder Documents v1.2.0 | `7264bf38d28b1f08af35b76045738ac131b14e4ebec55763f62caf072dd19837` | all OK |
| Set 03 Engineering Guardrails v1.2.0 | `8f63ffc5e71392f7c221171e17243c458b4093bb66b49ddfe225e5dafe0c71a3` | all OK |
| Set 04 Execution Validation & Evidence v1.2.0 | `477189bcbe79ddb81a915bb1b0e32d77c72ea59b8d214a5b586c7f1025f4a958` | all OK |
| Set 05 | **NOT SUPPLIED** | — |

## 2. Pre-coding six-axis scan (Set 03 · 03)

| Axis | Score 0–2 | Note |
|---|---|---|
| Domain rules | 0 | No business rule touched |
| Change surface | 0 | No product code or UI change; docs only |
| Data / integration risk | 1 | Inherited SEC-3/SEC-4 history exposure; must not import upstream history blindly |
| Dependencies / state | 2 | Backend toolchain unreachable; repo and approvals unassigned |
| Workflow breadth | 1 | Whole C4 baseline inspected; no flow changed |
| Validation burden | 2 | Full inherited regression (491 + 128) and runtime replay required |

Total 6/12, advisory. Recommendation: **AS WRITTEN.** The blockers are environmental and authority-related, not a reason to re-sequence.

## 3. Check results

Evidence levels: REPRODUCED_BY_REVIEWER is not used, because no reviewer has run anything. **DEV-EXECUTED** = run by the developer in this environment, with output retained. ARTIFACT_VERIFIED = checked against a supplied artifact or hash. SOURCE_INFERRED = read from code, not executed. DEVELOPER_REPORTED = from C4 handover docs. UNAVAILABLE = could not be obtained.

| Check | Req | What was done | Observed | Level | Status |
|---|---|---|---|---|---|
| **W0-01** | NR-22, NR-25 | (a) SHA-256 of archive. (b) Read ZIP comment marker. (c) Safe-extraction scan. (d) `git add -A && git write-tree` over the extracted tree. (e) Import unchanged into a new local repo. (f) Check config for secrets without printing values. | (a) `2998fd52…e21419b`, 2 336 676 bytes, = Set 02 BASELINE_MANIFEST. (b) `06fff2cb03ddfe56f171b1dbfaecd0507b50c229` = manifest. (c) 1 292 entries, single root, no absolute or `..` paths, no symlinks. (d) **tree `e35929b327ae100fbc6b5d6e97a0222569cf2d06` = maintainer tree exactly, 1 006 files.** (e) Import commit `dc3319ed…` has the same tree. Differences: **none**. Local commit SHA differs from upstream because history is not included. (f) `appsettings.json` password and JWT secret are 27-char placeholder-like values; `appsettings.Development.json` holds logging only. | ARTIFACT_VERIFIED, DEV-EXECUTED | **BLOCKED.** Identity is pinned and differences are accounted for (none). The approved private repo, access and source-ownership confirmation are not provided, and "explicitly approved" cannot be met. Remote tree/tag check is not done (no repo access). The tested code commit `3ec1e6b…` vs package HEAD `06fff2cb…` code-equivalence is DEVELOPER_REPORTED only (docs-only commit per C4 closure). |
| **W0-02** (superseded by §10) | NR-22 | Frontend: `npm ci`; `npm ci --legacy-peer-deps`; `tsc -b`; `tsc --noEmit -p tsconfig.app.json`; `vitest run`; `vite build`; `npm audit`. Backend: tried to obtain .NET 10.0.403 SDK and NuGet. | Frontend: `npm ci` **exit 1** (ERESOLVE, = inherited G-17). `npm ci --legacy-peer-deps` exit 0, lockfile SHA-256 unchanged (`7853ba59…`). `tsc -b` exit 0. `tsc --noEmit` exit 0. **vitest 2.1.9: 17 files / 128 tests passed, exit 0.** `vite build` 8.0.16 exit 0, 796 kB chunk warning (known). npm audit: 15 advisories (2 critical, 8 high, 5 moderate); see GAP-W0-003. Backend: `dot.net`, `builds.dotnet.microsoft.com`, `api.nuget.org` refused by the workspace network policy (HTTP 403). **No backend build, no EF migration, no API start, no backend tests.** Migration inventory from source: **43** migrations (`20260613171728_InitialCreate` → `20261204120000_C4_A03_RefundReservationAllocationKind`) = handover count. | DEV-EXECUTED (frontend); SOURCE_INFERRED (migration count); UNAVAILABLE (backend) | **BLOCKED.** Frontend half reproduced the handover's 128/128. Backend 491/491 and 43/43 migrations remain *historical reference* (DEVELOPER_REPORTED, C4 closure 10 Dec 2026), not re-qualified. Node 22 differs from handover Node 24. |
| **W0-03** | NR-25 | Reconciled C4 `GAP_REGISTER.csv` against Set 04 `07_C4_Inherited_Gap_Triage.csv`; indexed inputs (§4); traced priority gaps. | 75 gap IDs in source = 75 in Set 04 triage; zero IDs missing either way; zero status/severity drift. All 75 retained with per-gap W0 result in `W0_INHERITED_GAP_QUALIFICATION.csv`. Release blockers carried: G-19, G-20 (financial), SEC-3, SEC-4 (security); pending validation VAL-TRADE-07, VAL-REPORT-02-R, EVID-01. "EF1003" (Set 04 runbook) is **not a gap ID** in the C4 register; it matches EF Core analyzer warning EF1003. Raw-SQL sites found in `ShiftGuard.cs`, `StoreCreditService.cs`, `ApproveSupplierBillDiscrepancy_Command.cs` all use `{0}` positional parameters (source-inferred safe). Analyzer output needs a build. | ARTIFACT_VERIFIED (gap reconciliation); SOURCE_INFERRED (EF1003) | **BLOCKED.** Gap reconciliation is complete. Source coverage is not clear: Set 05, the accepted C4 Repomix (`7115a53d…`), Nandu Requirements v1.0, Proposal v1.4, implementation plan, Baseline Handover, Environment & Startup, C5 entry record, assignment brief, Sahir call review and Discovery v0.3 were **not available** and were not inspected. |
| **W0-04** | UX-01 | Served unmodified `vite build` via `vite preview`. Headless Chrome opened `/billing/pos` at 1440×900, 1024×768 and 390×844, took screenshots and checked Tab order. | All three widths redirect to `/login` with no API call. Login card (Store ID, Email, Password, Sign In) renders; no horizontal overflow at 390 px. Tab moves between inputs. POS workspace, navigation and F2/F4/F9 keyboard search **not reachable** without the API. Keyboard map is read from source: F2 search, F4 scanner, F9 complete, Esc close, Ctrl+Backspace clear cart (`POSBillingPage.tsx` ~L246). | DEV-EXECUTED (login/redirect only); SOURCE_INFERRED (shortcut map) | **BLOCKED.** Partial evidence only, pinned to tree `e35929b3…`. Screens: `evidence/login-redirect-*.png` (SHA-256 in §6). |
| **W0-05** | NR-04, NR-22, NR-25 | Inspected `ProductVariantBarcode`, `SearchSellableProducts_Handler`, `ProductSearchController`, `scannerService.scanToCart`, `POSBillingPage`, shift / `ShopConfiguration` / `InvoicePrintLog` / daily reconciliation, barcode and scanner tests. | Barcode alias entity: string-typed, unique per (TenantId, Barcode). Search route `GET /api/product-search` requires `RequireCashier`; tenant-filtered; case-insensitive **substring** on name, product code, SKU and barcode; unbounded result; ordered by name. Scanner fast-path adds `matches[0]` with no exact-match or ambiguity check (→ **GAP-W0-001**, escalated). Tests: `ProductVariantBarcodeTests` ×4 (leading zeros, duplicate rejected in tenant, allowed across tenants, search by barcode); scanner unit tests ×5 with single-result stubs; no multi-match test. Single `StoreId` pinned per tenant via `ShopConfiguration`; `InventoryStock` has one row per variant (no shop/godown dimension); one `SellingPrice` per variant (no rate categories); no unit-of-measure model. Synthetic search replay and route replay **not run** (no API). | SOURCE_INFERRED; UNAVAILABLE (replay) | **BLOCKED.** Reuse candidates identified but not proven by execution. Barcode model and lookup **do not** qualify physical scanners (DEF-02 retained). All 75 gaps retained with separate results. |
| UX check (Set 02 · 07) | UX-01 | Same as W0-04 | 1440 / 1024 / 390 probes captured for the reachable screen only | DEV-EXECUTED | **BLOCKED** (as W0-04) |

## 4. Input index and missing inputs

| Input | Status in W0 |
|---|---|
| C4 source ZIP | Available; verified (W0-01) |
| C4 in-source handover (`docs/c4/*`, incl. closure candidate 10 Dec, run log, gap register, 43 migrations) | Available; read |
| Sets 01–04 v1.2.0 | Available; checksums OK |
| Set 05 (workstream post, 98 completion template, 99 adaptive guide) | **MISSING** |
| Accepted C4 Repomix (SHA-256 `7115a53d7d8748b7760afdc14240be81972ff549a48286d61dcae9e478c93405`) | **MISSING**. Earlier C2 Repomix files exist in `docs/c2` and are *not* the accepted export. |
| Nandu Requirements v1.0; Customer Proposal v1.4; Sreekanth implementation plan; Baseline Handover; Environment & Startup; C5 entry record; Assignment brief | **MISSING** (library links only, not accessible here) |
| Sahir call review; Discovery v0.3; original Sets 01–05 on C4 handover branch | **MISSING** |
| Approved instructions repo / SHA / phase post; approved application repo | **NOT ASSIGNED** |
| Customer samples (invoices, supplier templates, print samples, device models) | **NOT SUPPLIED** (DEC-01…DEC-10 owners per Set 01 · 03) |
| Interactive prototype v1.2.0 HTML | Received; **inspiration only**. Not used to change anything. |

Material DECs touched by W0 findings: DEC-01 (shops, GST, series: C4 has a single pinned store per tenant), DEC-03 (five rates: C4 has one selling price), DEC-06 (units/godowns: C4 has none), DEC-09 (print/device samples for HW qualification), DEC-10 (volumes for search performance).

## 5. Part A inventory (owning IDs ENG-14, ENG-16, HW-01) and capability map

| Part A ID | Decision | Basis | Status |
|---|---|---|---|
| ENG-14 Regression of inherited C4 functionality | **REUSE** the C4 suites (77 backend test source files, 17 frontend test files) as the regression floor | Frontend 128/128 reproduced; backend not run | BLOCKED (backend) |
| ENG-16 Preserve and assess all 75 gaps | **REUSE** register as-is; W0 qualification file added | 75/75 reconciled | Done for preservation; assessment awaiting reviewer |
| HW-01 Reuse C4 barcode scanning | **ADAPT**: keep the alias model and keyboard-wedge input; scan resolution needs exact-match behaviour (GAP-W0-001); hardware qualification separate (W5.1) | Source-inferred | BLOCKED (no runtime, no device) |

Capability map (source-inferred, for W1+ planning; not a per-ID disposition of all 124 Part A IDs, which stays with each owning workstream):

| Area | C4 basis | Decision |
|---|---|---|
| Billing posting, idempotency, held drafts, tender, void, price override | `Features/Billing`, `CompleteSale_Handler` | REUSE, then verify (W2) |
| Returns, exchange, damaged disposition | `Features/Returns`, ADR-002/007 | REUSE, then verify (W2) |
| PO, goods receipt, supplier bills, payments, purchase return | `Features/PurchaseOrders`, `GoodsReceipts`, `SupplierBills`, `SupplierPayments`, `PurchaseReturns` | ADAPT: free qty, bill/cash discount, freight per DEC-04 (W3). G-19 blocker. |
| Inventory ledger, weighted-average valuation, low stock | `Features/Inventory` | ADAPT: add shop/godown dimension and units (DEC-06) |
| Catalogue, barcode, search | `Products`, `ProductVariants`, `Catalog`, `ProductSearch` | ADAPT: manufacturer/category rules, rate categories (DEC-03), exact scan |
| Multi-entity / multi-shop / counters | Tenant + single pinned `StoreId` | **ADD** (W1, DEC-01) |
| Five selling rates, price history | Single `SellingPrice` | **ADD** (W1, DEC-03) |
| Shifts, cash movement, daily reconciliation, print log | `Shifts`, `Reconciliation`, `Printing` | REUSE, then adapt to the counter model (W4/W5.1) |
| Customer credit, collections, store credit | `CreditSales`, `Collections`, `CustomerCredit` | REUSE with G-20 / VAL-TRADE-07 blockers |
| Integrations (external orders, sync) | `Features/Integrations` | Not in Retail launch scope until reviewed; keep disabled |
| Supplier invoice reading / OCR | None | **ADD** (W3, DEC-05) |
| Painter commission | None | **ADD** (DEC-08) |

## 6. Artifacts and hashes

| Artifact | SHA-256 |
|---|---|
| `W0_C4_scoped_code_repomix.xml` (Repomix 1.19.0, XML, 909 files, from import commit `dc3319ed…`) | `b86980af92f6c71ea74f284df423601dbcaa5c26a8c09287343deb40b16dc7c8` |
| `evidence/login-redirect-desktop-1440.png` | `b82b870c0a049b8249056391c6481a45c44e469c71ff177fc0303112f0df1c11` |
| `evidence/login-redirect-mid-1024.png` | `28c711dcc4bea229a9b05d7c0c458aad8832548359e860650d735295c619be03` |
| `evidence/login-redirect-narrow-390.png` | `f7b573d933611723ef433404f41ac63fdd89f58a5fd4c8183e612c0181358c76` |
| `frontend/boutiquepos-web/package-lock.json` (omitted by Repomix, reviewed directly) | `7853ba59c82b411e9ddb2e788e2ebc24e19ae36835df0e33dc7eec3ff040b3fa` |

Repomix coverage: 909 of 1 006 tracked files. That covers all backend `.cs`/`.csproj`/`.sln` files, 86 migration files (43 + designers), 78 test files, frontend `src`, config, Dockerfile, compose and PS1 helpers. Omitted (97): `docs/**` (evidence, not code), `package-lock.json` (Repomix default; EVID-02), `appsettings.Development.json` (gitignored by C4; logging only), `BoutiquePOS.API.http`, frontend `README.md`, `.gitignore`, `eslint.config.js`, `public/*.svg`, `src/assets/hero.png`, root `README.md` (empty) and `c1-savechanges-inventory.txt`. Command:

```
npx -y repomix@1.19.0 <repo> --style xml --no-security-check \
  --include "backend/**/*.cs,backend/**/*.csproj,backend/*.sln,backend/dotnet-tools.json,backend/Dockerfile,backend/BoutiquePOS.API/appsettings*.json,backend/BoutiquePOS.API/Properties/*.json,frontend/boutiquepos-web/src/**,frontend/boutiquepos-web/*.json,frontend/boutiquepos-web/*.ts,frontend/boutiquepos-web/index.html,docker-compose.yml,*.ps1,.gitignore" \
  --ignore "**/node_modules/**,**/bin/**,**/obj/**"
```

`--no-security-check` was used because the secretlint preset is deprecated and noisy. Config secrets were checked separately (W0-01 f) and are placeholders.

## 7. Release blockers identified

1. SEC-3, SEC-4: credential history and real-data backup in upstream Git history. Do not push upstream history to the Retail repo until the owner records a disposition.
2. G-19, G-20: financial blockers (supplier overpayment/reversal; collection reversal allocation).
3. VAL-TRADE-07: store-credit concurrency not established.
4. GAP-W0-001 (new, escalated): scanner may add a non-exact match.
5. GAP-W0-003 (new, escalated): high/critical npm advisories, including runtime axios and react-router.
6. No approved repos, instructions SHA, reviewer or Set 05. These block W0 acceptance itself.

## 8. First demo plan and reforecast

**First demo (once backend runs):** a synthetic tenant from `docs/c4/c4_walkthrough_seed.sql` (fictional data). Show login, open shift, POS search by name/code/barcode, a two-line sale with tender and print preview, a return, and daily reconciliation, all on the unmodified C4. It's a qualification demo, not customer acceptance.

**Reforecast:** W0 cannot close until (1) a .NET 10 SDK + NuGet environment runs the backend half (est. ½ day including 491 tests, migrations-from-zero and route replay), (2) repo/reviewer assignments and Set 05 are supplied, and (3) the missing scope inputs are provided for W0-03. Independent synthetic work (W1 design against the UX contract, fixture authoring) can proceed meanwhile, if authorized.

## 9. Exact commands run (frontend, Linux)

```
npm ci                              # exit 1  ERESOLVE (G-17)
npm ci --legacy-peer-deps           # exit 0; package-lock.json SHA-256 unchanged
npx tsc -b                          # exit 0
npx tsc --noEmit -p tsconfig.app.json   # exit 0
npx vitest run                      # exit 0; 17 files, 128 passed (13.2 s)
npx vite build                      # exit 0; 796.20 kB JS chunk warning
npm audit                           # 15 advisories: 2 critical, 8 high, 5 moderate
```


## 10. Backend run on the engineer's machine (14 Dec 2026, 19:05–19:32 IST)

Run by the FDE engineer on Windows (`F:\StandalonePOS-phase-c4-costing`, the unmodified C4 archive). Console output was relayed to the AI developer, so these results are **DEVELOPER_REPORTED with console output retained**. TRX files are on the engineer's machine and are not yet attached.

| Step | Observed | Status |
|---|---|---|
| Toolchain | Visual Studio, .NET 10 (`net10.0`), EF Core product version 10.0.14. **PostgreSQL 18** (handover used 16.15). This is a recorded deviation. | Recorded |
| Config | `appsettings.json` placeholders replaced locally with test values (DB password, JWT secret); not committed. No code or project change. EF Tools NuGet package deliberately **not** added; used the C4 local tool manifest (`dotnet tool restore`). | Recorded |
| Build | `Build: 5 succeeded, 0 failed` (Debug, 04:33). Warnings: nullable (CS8600/8602/8603), xUnit2010, and **EF1003 ×2** at `ProcessReturn_Handler.cs:181` and `ProcessExchange_Handler.cs:276`. | PASS |
| EF1003 assessment | Both sites concatenate only the EF-model table name (`GetTableName()` for `SaleItem`); the values are `{0}`/`{1}` parameters. No user input reaches the SQL text. **False positive; no change.** This corrects §3 W0-03, which named other raw-SQL sites and missed these two. | SOURCE_INFERRED, build-confirmed |
| Migrations, fresh DB `retail_w0_test` | `dotnet ef database update` → `Done.`; last applied `20261204120000_C4_A03_RefundReservationAllocationKind`; `SELECT count(*) FROM "__EFMigrationsHistory"` = **43**. An earlier reading of 41 was a query on an unrelated database (`fmcg_local_dev`); it was discarded. | PASS |
| Tests run 1, against `retail_w0_test` (`w0_backend.trx`) | Total 491: **283 passed, 199 skipped, 9 failed**. Cause: C4 tests hard-require the database name `boutiquepos_c1` (safety guard). `[PostgreSqlC1Fact]` tests skip; 9 tests in `C4_P0C_RefundRecoveryTests` assert the name in `GetConfig()` and **fail** instead of skipping. Environment mismatch, not a product defect. | Environment failure, recorded |
| Migrations, fresh DB `boutiquepos_c1` | `dotnet ef database update --connection …` → `Done.`, last applied as above | PASS |
| Tests run 2, against `boutiquepos_c1` (`w0_backend_c1.trx`) | **`Passed! - Failed: 0, Passed: 491, Skipped: 0, Total: 491`**, 1 m 6 s, net10.0 | **PASS**: matches handover 491/491 |

New observation (test hygiene, inherited, not implemented): **GAP-W0-004**. The database-name guard is inconsistent. Some tests skip on a wrong DB and others fail, and the required name is hard-coded. Optional; reconcile at W6/W7.

**W0-02 updated status: PASS for build, migrations from zero (43/43) and the full inherited regression (backend 491/491, frontend 128/128), with the PostgreSQL 18 deviation recorded.** API start/readiness is still to be captured with W0-04.


## 11. Runtime UI and search/scan replay on the engineer's machine (14 Dec 2026, 19:37–20:58 IST)

Runtime: backend `dotnet run` (Visual Studio, profile `http`, `http://localhost:5210`, `ASPNETCORE_ENVIRONMENT=Development`) → `retail_w0_test`. Frontend `npm ci --legacy-peer-deps` (15 advisories, the same count as GAP-W0-003; `npm audit fix` deliberately **not** run), `npx vitest run` **17 files / 128 passed**, `npm run dev` (Vite 8.0.16, `http://localhost:5173`; deprecation warnings about `esbuild`/`jsx` options are inherited and non-blocking). Fixtures are fictional only: `docs/c4/c4_walkthrough_seed.sql` (tenant `c4-walkthrough`, 3 users), run on `retail_w0_test` instead of `boutiquepos_c1` as written in its comment (recorded deviation), plus category `Paints` and `evidence/W0_synthetic_catalog.csv` (3 products, barcodes, stock) via **Import Catalog**. No code or config committed. All evidence below is **DEVELOPER_REPORTED with screenshots** (engineer-run, relayed).

Environment incident, resolved: the first login returned "Tenant not found." The cause was `$env:ConnectionStrings__DefaultConnection` (set to `boutiquepos_c1` in the Visual Studio Package Manager Console for the test run), which the debugged API inherited. Fixed with `Remove-Item Env:ConnectionStrings__DefaultConnection` and an API restart. Not a product defect.

| Check | Observation | Result |
|---|---|---|
| W0-04 login + desktop | Owner login works; Owner Dashboard renders with all ₹0 KPIs (empty shop) | PASS (baseline captured) |
| W0-04 narrow (Chrome device mode, ~390 px) | Sidebar does **not** collapse and takes about 2/3 of the width; content clipped (KPI cards cut off, welcome text wraps per word, header email truncated) | Baseline captured. **Not responsive** → input to W1 redesign (no change in W0) |
| W0-04 POS | `/billing/pos` renders scan box (F4), product search, cart, "shift not open" banner, Resume Last Draft. Page header still reads "Owner Dashboard" on POS (label inconsistency) | Baseline captured |
| W0-04 keyboard search | Product search `primer` → "Primer Water Based 20L — W0-PRIMER-20 … ₹2400 · 15 in stock" | PASS |
| W0-05 import | Catalogue import of 3 synthetic rows → 3 products listed (category shown as `paints`) | PASS |
| W0-05 scan, control | Scan `8901000002002` + Enter → **Primer Water Based 20L** added (correct) | PASS |
| **W0-05 scan, GAP-W0-001** | Scan `8901000001001` (exact barcode of **Wall Putty 40kg**, ₹920) + Enter → **Acrylic Emulsion 10L (₹2850)** added. Its barcode `89010000010019` merely *contains* the scanned code, and it sorts first by name | **FAIL → GAP-W0-001 CONFIRMED (runtime-reproduced)** |

Screenshots (SHA-256):

```
48700913bc4f15cdb2a1031f24d659ddf9e066fef8bce5e305676ea6501d7f0b  eng-dashboard-desktop.png
9f19bab2224773802c638a44da2484cc0bb701390d26d827d0133f94d70ad2af  eng-dashboard-narrow-devtools.png
3040ae5ce9f59519ee4a95aaee87243db4f8edefbaabe780a1eb4feb621da54c  eng-pos-desktop.png
2212d20d8d90ba4d6a9951422e8889b5d5ec8b6831c79c898fc03de71934fdde  eng-products-after-import.png
60da5334be6d15264e841d266d897267bceac9288157656b9bec07c1f33eb40f  eng-scan-8901000001001-WRONG-ITEM.png
d76ec6ac08b729d26e7db07833cea2544cc46c71349a6f18f1aa9231c09355b8  eng-scan-8901000002002-control-ok.png
c336713002dde44d327c79bdbcd19b54792072cfe03494929dcd69086d2b2350  W0_synthetic_catalog.csv
```

**W0-04 updated status:** baseline captured at desktop and narrow widths, with keyboard search verified, on unmodified C4. **W0-05 updated status:** search and scan replayed in isolated C4; reuse candidates confirmed, **except** scan resolution, which is defective (GAP-W0-001). Barcode lookup still does not qualify physical scanners (DEF-02 retained).


## 12. Live shift, sale, print, reprint and reconciliation check (15 Dec 2026, 10:50–11:01 IST)

Same runtime as §11 (unmodified C4, `retail_w0_test`, fictional shop `c4-walkthrough`, owner login). Engineer-run, relayed with screenshots: **DEVELOPER_REPORTED**.

| Step | Action | Observed | Result |
|---|---|---|---|
| A | My Shift → open, float ₹1000 | "Shift open … Business day 2026-12-15 · Starting cash ₹1000.00"; POS "shift not open" banner cleared | PASS |
| B | Scan unknown barcode `0000000000000` | "No product matches that barcode"; cart empty | PASS (negative path) |
| C | Sale: 1 × Primer Water Based 20L, cash received ₹2500 | Posted **INV/26-27/0001**, Grand Total ₹2400.00 (tax-inclusive: taxable ₹2033.90 + GST 18% ₹366.10), Cash ₹2400, change ₹100 | PASS, with **GAP-W0-005**: before posting, the Bill Summary showed Grand Total **₹2832.00** (GST added on top) while the Payment panel showed ₹2400.00 |
| D | Print | Receipt print preview (1 sheet) renders | PASS, with **GAP-W0-006**: receipt shows **"Time: 05:30 am"** (sale was about 10:52 IST). GSTIN blank / "Jurisdiction unavailable" because no GST settings exist for the synthetic shop (expected) |
| E | Reprint via invoice page | Same invoice INV/26-27/0001 marked "*** REPRINT ***" and "*** DUPLICATE COPY ***"; no new invoice | PASS |
| F | Daily Reconciliation (15-12-2026, store from shift) | Opening ₹1,000 + cash sales ₹2,400 = **Expected cash ₹3,400.00**; sales (net) ₹2,033.90; cutoff 04:00 Asia/Kolkata | PASS |
| G | Close shift, counted ₹3400 | Expected ₹3400.00, counted ₹3400.00, **difference ₹0.00**; reopen requires manager email + PIN | PASS |

Receipt footer "Goods once sold will not be returned" is inherited C4 wording. It conflicts with the supported returns flow and is a customer-policy text item under DEC-09 (print sign-off). No change made.

Screenshots (SHA-256):

```
4b88d74b6ffe1db031ba5e26607803730b570ce88aaa133805079c062fa33c11  live-A-shift-open.png
3842e8094b06b57eb9e4831f66538fb3d5c5020f4a2bf828b6225e47bdbb2537  live-B-unknown-barcode-rejected.png
eb12447d9f932078e7fbf24b7a328eece5a88ca146b5c33b7cec582a6fc42a79  live-C-bill-summary-2832-vs-payment-2400.png
41a5c04ece7ea383831e6aa6ff6a28f7266519200f6171ec19184376c36a9bee  live-C-sale-invoice-INV-26-27-0001.png
74aa52b7ac940bdbc9158f9e15bcb51b802fb0a4746e0a570e3473b52557fe8f  live-D-print-preview-time-0530.png
d34e8e219c0df303b50826eab0f5345af040b4b7b266d6ce4c13fb4bc8bc6d9b  live-E-reprint-duplicate.png
14134f7db642916cf495a834c0577ea141c635973a41da888f634092452d56b6  live-F-daily-reconciliation.png
74b2b793eb36f011427a3673f7287187a89c73b122f6ad4887823c8dc49a3698  live-G-shift-closed-variance-0.png
```
