# Project 24 → Project 23: applicability of P24 findings in P23

Source: P24 document "Inherited C4 findings shared with Project 23" (15 Dec 2026, 17 observations). Checked read-only against P23 Code `dc3319ed…` (accepted C4 tree `e35929b3…`) and P23 W0 runtime evidence. No code copied or changed. Placement of any correction needs reviewer/Product Owner approval.

| P24 gap | Finding | In P23? | How checked | P23 gap |
|---|---|---|---|---|
| P00-G07 | CGST/SGST split rounding | **Present.** `GetGstInvoice_Handler.cs:110-115` identical (CGST rounded half, SGST remainder); `GstCalculator` unused at runtime | Source-verified | GAP-W1-001 |
| P00-G08 | FromSqlRaw concatenation (EF1003) | **Present (same code).** P23 assessment: only the EF-model table name is concatenated; values are parameters. Pending reviewer source verification | Source + build warning | Existing W0 record `w0/W0_EF1003_SOURCE_EVIDENCE.md` |
| P00-G02 | GSTIN format-only validation | **Present.** `SetupGstConfig_Validator.cs:13-16`: length 15 + regex only | Source-verified | GAP-W1-002 |
| P00-G01 | Current Stock vs Valuation values differ | **Present.** `GetCurrentStock_Handler.cs:55-56` uses master CostPrice | Source-verified | GAP-W1-003 |
| P00-G03 | Receipt subtotal/taxable + combined tax line | **Present.** P23 receipt shows Sub Total ₹2400, Taxable ₹2033.90, one Total GST line | Observed (`w0/evidence/live-D`, `live-E`) | GAP-W1-004 |
| P00-G04 | Daily Reconciliation needs raw store GUID | **Present.** Store ID GUID field; code comment line 6 | Observed (`w0/evidence/live-F`) + source | GAP-W1-005 |
| P00-G05 | Tests need `boutiquepos_c1`, leave residue | **Present**, and wider: see P01-G17 row | Runtime (TRX run 1/2) | GAP-W0-004 (corrected) |
| P00-G06 | `npm ci` needs `--legacy-peer-deps`; esbuild postinstall blocked by npm 11 allow-scripts | **Present.** Both observed on the P23 engineer machine (npm 11.19.0) | Observed | Inherited G-17 (+ note) |
| P00-G09 | EF warning 10622 Supplier/SupplierContact | **Likely present.** Same model (Supplier filtered, SupplierContact required dependent) | Source-inferred; confirm in API startup log | GAP-W1-006 |
| P00-G10 | 403 shown as generic "Failed"; cashier menu shows refused items | **Partially present.** Generic message on some report pages; sidebar already gates report items by role; full menu-vs-API check pending in W1-04 | Source-inferred | GAP-W1-007 |
| P00-G11 | Narrow screens; header "Owner Dashboard" for all roles | **Present.** Observed at about 390 px; the header label is also seen on POS | Observed (`w0/evidence/eng-dashboard-narrow-devtools.png`) | W0-04 baseline → W1 UX-02 |
| P01-G12…G16 | P24 results for P23 findings 1–5 | Cross-referenced | — | GAP-W0-005/001/006/002/003 |
| P01-G17 | 31 files / ~210 DB tests without a DB-name guard | **Present. P24 is correct.** 218 tests in 33 classes executed in P23 run 1 against `retail_w0_test` | Runtime (TRX run 1) | GAP-W0-004 (corrected) |

Priority for P23: GAP-W1-001 (tax), GAP-W0-004 (test data safety), GAP-W1-002 (tax validation), then the rest.
