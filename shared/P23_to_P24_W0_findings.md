# Project 23 → Project 24: shared engineering findings (from P23 W0)

Shared under the cross-project engineering-learning instruction. **Information only: no code is shared or copied.** Each project verifies, records its own gap ID, fixes in its own approved workstream, and validates independently.

Common origin: accepted StandalonePOS C4, archive SHA-256 `2998fd52…e21419b`, tree `e35929b327ae100fbc6b5d6e97a0222569cf2d06`. File and line references are to that tree. In P23 it is Code commit `dc3319ed…`. If your current code has changed, look for the same logic.

Priority (financial / tax / integrity first): **1, 2, 3**, then 5, 4, 6, 7.

---

### 1. Barcode scan adds the wrong product (P23 GAP-W0-001: mandatory, P23 W2)

**Reproduce (synthetic):** create Product A (name "Wall Putty 40kg", barcode `8901000001001`) and Product B (name "Acrylic Emulsion 10L", barcode `89010000010019`), both with stock. On POS press F4, scan `8901000001001`, then Enter. **P23 result: Product B is added** (₹2850 instead of ₹920). Control: a barcode that is not contained in any other code adds the correct item.

**Root cause:**
- `frontend/boutiquepos-web/src/services/billing/scannerService.ts:26`: `scanToCart` sends the scanned value to the general product search and adds `matches[0]`, with no exact-match check.
- `backend/BoutiquePOS.Application/Features/Billing/ProductSearch/SearchSellableProducts_Handler.cs:68-77`: case-insensitive **substring** (`Contains`) on name, product code, SKU and barcode, ordered by product name. Any longer code that contains the scanned code and sorts first wins.

**Proposed correction (P23):** dedicated exact lookup for scans (barcode, then SKU/code, exact and tenant/shop-scoped); exactly one match → add; zero → "not found", nothing added; more than one → operator chooses, never auto-selected.

**Regression tests:** contained-barcode pair (as above) adds A; unknown barcode adds nothing; duplicate/ambiguous code forces a choice; leading zeros preserved; existing `ProductVariantBarcodeTests` and scanner unit tests still pass.

---

### 2. Bill Summary total ≠ payment/posted total for tax-inclusive items (P23 GAP-W0-005: mandatory, P23 W2)

**Reproduce:** product with `tax_inclusive = true`, GST 18%, price ₹2400. Add 1 to the POS cart. **Bill Summary shows Taxable ₹2400 + GST ₹432 = Grand Total ₹2832**, while the Payment panel on the same screen shows Grand Total ₹2400, "fully reconciled". Posted invoice = **₹2400** (correct).

**Root cause (confirmed in source):** `frontend/boutiquepos-web/src/components/billing/GstSummaryPanel.tsx:18` calls `calculateSale` with **`taxInclusive: false` hard-coded** (`// TODO DEC-09 frontend: wire Product.IsTaxInclusive`). The POS page itself (`POSBillingPage.tsx:138-148`) and the server pass the real `isTaxInclusive`, so the two panels disagree.

**Proposed correction (P23):** the summary uses the same per-line `taxInclusive` value and the same single calculation as the payment panel (one source of truth for the displayed total); confirm against the server-posted total.

**Regression tests:** inclusive-only, exclusive-only and mixed carts; line and invoice discounts; summary total = payment total = posted `grandTotal`.

---

### 3. Receipt always shows time 05:30 (P23 GAP-W0-006: mandatory, P23 W2, paper in W5)

**Reproduce:** complete any sale, then print or reprint the receipt. **P23: "Time: 05:30 am"** for a sale at about 10:52 IST.

**Root cause:** `Invoice.InvoiceDate` is `DateOnly`. `backend/.../GstInvoice/Get/GetGstInvoice_Handler.cs:160` sends `"yyyy-MM-dd"`. `frontend/.../components/printing/ThermalReceipt.tsx:82` formats `new Date(invoiceDate).toLocaleTimeString(...)`, so UTC midnight is shown as 05:30 in IST.

**Proposed correction (P23):** print the actual posting timestamp (from the sale/invoice creation time) in the shop timezone, or omit the time. Don't derive time from a date-only value.

**Regression tests:** receipt time equals the posting time in the shop timezone, including just after midnight / business-day cutoff; reprint shows the original time.

---

### 4. Unbounded product search (P23 GAP-W0-002: P23 W1)

**Observation:** same handler as item 1. No result limit or paging; leading-wildcard `LOWER(...) LIKE '%x%'` cannot use the unique indexes. Speed at real catalogue size is unmeasured.
**Proposed correction (P23):** bounded and paged results, scoped search, performance measured at an agreed catalogue size.

### 5. Dependency security advisories (P23 GAP-W0-003: P23 W1/W2, verified W6)

`npm audit` on the C4 lockfile: 15 advisories. **Runtime packages:** `axios` 1.17.0 (fixed ≥ 1.20.0) and `react-router(-dom)` 7.17.0 (fixed ≥ 7.18.5). The rest are dev and build tooling (vitest, vite, esbuild, postcss…). Backend NuGet: no vulnerable packages. **No uncontrolled upgrades;** controlled change plus full regression. Full assessment: P23 Review repo `w0/W0_SECURITY_ADVISORY_ASSESSMENT.md`.

### 6. Inconsistent database-name guard in inherited tests (P23 GAP-W0-004: non-blocking, P23 W6/W7)

Integration tests require a DB named exactly `boutiquepos_c1`. `[PostgreSqlC1Fact]` tests **skip** on any other name (e.g. `InvoiceNumberGeneratorTests.cs:33`), but 9 tests in `C4_P0C_RefundRecoveryTests.cs:52` **fail** via `Assert` instead. P23 run on another DB: 283 passed / 199 skipped / 9 failed. On `boutiquepos_c1`: **491/491**. Watch for this when reading regression results.

### 7. Not responsive at phone width (P23: W0-04 baseline → W1 UX-02)

At about 390 px the fixed 256 px sidebar (`components/Sidebar.tsx:56`) doesn't collapse; content is clipped. `App.css` only has 1024 px breakpoints and most screens use inline styles. P23 addresses this with the new W1 shell.

---

**Evidence (P23 Review repo, private):** `w0/W0_EVIDENCE.md` §11–§12, `w0/evidence/eng-scan-*.png`, `live-C-*`, `live-D-*`, `live-E-*`, `gap-analysis/GAP_REGISTER.csv`.
**Request to P24:** please reply per item with *exists / does not exist / changed*, your gap ID and target phase. Please also share any P24 findings that may apply to P23.

---

## Cross-project status (P24 replies)

| P23 finding | P24 gap ID | P24 status | Date |
|---|---|---|---|
| 1. Barcode substring (GAP-W0-001) | P01-G13 | Likely present (source-inferred) | 15 Dec 2026 |
| 2. Bill Summary vs payment (GAP-W0-005) | P01-G12 | Likely present; same `GstSummaryPanel.tsx:18` (source-inferred) | 15 Dec 2026 |
| 3. Receipt time (GAP-W0-006) | P01-G14 | Likely present; prints 12:00 am in P24's environment (same date-only root cause; displayed time depends on browser timezone) | 15 Dec 2026 |
| 4. Unbounded search (GAP-W0-002) | P01-G15 | Likely present (source-inferred) | 15 Dec 2026 |
| 5. Dependencies (GAP-W0-003) | P01-G16 | Confirmed by audit (runtime: axios, follow-redirects, react-router; NuGet none) | 15 Dec 2026 |
| 6. Test DB guard (GAP-W0-004) | P01-G17 (↔ P00-G05) | P24 reports 31 test files (~210 tests) without a DB-name check. **P23 check (15 Dec):** all 66 P23 test files that use PostgreSQL reference the `boutiquepos_c1` guard, and P23 runtime run 1 on another DB showed all 208 DB tests skipped (199) or failed at the guard (9), none executed. Note for P24: the guard is applied via the `[PostgreSqlC1Fact]` attribute, so a per-file text search can miss it; running the suite against a non-`boutiquepos_c1` DB name is the definitive check | 15 Dec 2026 |
| 7. Narrow screen | P00-G11 (existing) | Already recorded | 15 Dec 2026 |

P24 evidence: github.com/aliyaarasheed/Project-24-Retail-Distribution-Review-Evidence @ 886afe6 `P01/gap-analysis/P01_SHARED_FINDINGS_P23_W0.md`.
