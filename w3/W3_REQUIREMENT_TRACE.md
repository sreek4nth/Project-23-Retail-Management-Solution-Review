# W3 requirement trace (W3 review action, 22 Dec 2026)

The W3 review (discussions/4, 22 Dec 2026, section 3) asked to reconcile the complete W3 requirement trace, **including ADM-09** and the DOC, ENG and OPS controls, against the governing W3 documentation (Set 05 `W3_GitHub_Phase_Post.md`; Set 01 `08_Launch_Additions_Traceability.md`).

Source: code `main` at `e3f73a9af08379b75f7d1d557cf402bcde01a52f` (PR #46, CI #152). Paths are relative to `backend/` or `frontend/boutiquepos-web/src/`. Status words are the developer's proposals; acceptance is the reviewer's decision. Evidence labels: artifact-verified = CI #152; developer-reported = manual check 22 Dec 2026 (`w3/manual-check-2026-12-22/`).

## Customer requirements (NR / UX)

| ID | Where in code | Tests / evidence | Status (proposed) |
|---|---|---|---|
| NR-11 receive at shop/godown | `Features/GoodsReceipts` (receiving place, ManageStock for that place) | `W3_GoodsReceiptPlace_Tests`; CI | Done (W3-1) |
| NR-12 ordered/received/billed/returned | `Features/Purchasing/DirectPurchase.cs`, reconciliation per line | `W3_PurchaseQuantities_Tests`; manual step 1 | Done; costing PARTIAL (DEC-04) |
| NR-13 supplier documents reviewed before posting | `Features/SupplierDocuments/*` | `W3_SupplierDocuments_Tests`, `W3_DocumentTemplates_Tests`, `W3_ReviewWorkspace_Tests`; manual steps 3-7 | Done with limits (synthetic documents, DEC-05) |
| NR-14 (purchase parts) stock place | receiving place on receipts and direct purchase | `W3_GoodsReceiptPlace_Tests` | Done (purchase side); fulfilment side is W4 |
| NR-17 (W3 parts) supplier terms, cash discount, reversal | `Features/SupplierBills/SupplierSettlement.cs` | `W3_SupplierSettlement_Tests`; manual step 2 | PARTIAL (DEC-04f); allocation/advances are W4 |
| NR-22 (W3 parts) role scope | supplier/purchasing permissions; cashier menu | role tests in W3 suites; manual step 9 | Done for W3 screens |
| NR-24 traceable operations | operation journal types for purchases and document posting | `W3_ReviewWorkspace_Tests` (journal result), CI | Done; filters open (GAP-W2-014) |
| UX-04 invoice review workspace | `SupplierDocumentReview.cs`, `components/supplierDocuments/ReviewWorkspacePanel.tsx` | `W3_ReviewWorkspace_Tests`, `SupplierDocumentPage.test.tsx`; manual steps 5-6 | PASS with limits |

## Launch additions owned by W3

| ID | Requirement | Where in code | Tests / evidence | Status (proposed) |
|---|---|---|---|---|
| **ADM-09** | Purchase policies | Purchase policy **settings** in `Features/Settings/SettingDefinitions.cs`: `purchase.free_goods_cost`, `purchase.charges_allocation`, `purchase.gst_in_cost`, `purchase.allocation_remainder` (all default `not_set`, DEC-04); supplier terms on each bill (`SupplierSettlement.cs`); document limits `documents.max_file_mb`, `documents.max_pages`; reading switches `documents.pdf_text_reading` (OFF from W4-0, GAP-W3-001) and `documents.ocr` (OFF). Shown read-only to non-owners; owner can set group-wide. | `W3_PurchaseCosting_Tests` (free units refused while not set; costing "Not allocated" while not set; two synthetic rule sets), `W3_SupplierSettlement_Tests`; manual step 8 (settings screenshots 34-36) | **PARTIAL**: the policy mechanism exists and unset policies block or stay "not allocated"; the customer policy values are DEC-04 (not approved). Not counted as approved customer policy. |
| DOC-01 | Supplier-specific templates | `SupplierDocumentTemplates.cs` (template per supplier, family + version) | `W3_DocumentTemplates_Tests`; manual step 4 | Done (synthetic) |
| DOC-02 | Configurable field mappings | template rules: bill number, date, line, discount, freight, other charges, rounding, total patterns; date formats | `W3_DocumentTemplates_Tests` | Done (synthetic) |
| DOC-03 | Reusable product aliases | `SupplierItemAlias`, learned on approval, added by hand | `W3_DocumentTemplates_Tests`; manual step 4 | Done |
| DOC-04 | Template testing, activation, versions | Try without saving; versions kept; "used by itself" flag | `W3_DocumentTemplates_Tests`; manual step 4 | Done |
| DOC-05 | Deterministic extraction (agreed templates) | `DocumentReading.Apply` (NonBacktracking patterns, 1 s limit); PdfPig text reader | `W3_DocumentTemplates_Tests` | Built; **PDF processing OFF by default from W4-0** (GAP-W3-001); real templates DEC-05 |
| DOC-06 | Conventional OCR | `Infrastructure/Documents/TesseractOcrEngine.cs` (separate process, limits) | `W3_Ocr_Tests` (CI with Tesseract) | Built; **OFF by default** (GAP-W3-002) |
| DOC-07 | Pluggable provider architecture | `ExtractionProviders.cs` interfaces, `ProviderBoundary.cs` | `W3_ExtractionProvider_Tests` (fake test double) | Done for boundary; no live provider (GAP-W3-006) |
| DOC-08 | Admin settings for optional providers | `ExtractionProviderFeatures.cs`, `pages/settings/ExtractionProviderPage.tsx` | `W3_ExtractionProvider_Tests`, `ExtractionProviderPage.test.tsx`; manual step 8 | Done (OFF) |
| DOC-09 | Provider and model selection | server allow list (empty), adapter/model settings | `W3_ExtractionProvider_Tests` | Done (none allowed) |
| DOC-10 | Secure credential references | `env:NAME` references only; pasted keys refused; errors redacted | `W3_ExtractionProvider_Tests` | Done |
| DOC-11 | Document and usage limits | size/page limits at intake; provider call and cost limits | `W3_SupplierDocuments_Tests`, `W3_ExtractionProvider_Tests` | Done |
| DOC-12 | Confidence / validation exceptions | unsure OCR words, uncertain fields, printed-total check blocks approval | `W3_Ocr_Tests`, `W3_ReviewWorkspace_Tests`; manual step 4 | Done |
| DOC-13 | Manual correction and fallback | draft typed or corrected by hand; works with all readers off | `W3_SupplierDocuments_Tests`; manual steps 3-6 | Done |
| DOC-14 | Duplicate-document prevention | SHA-256 per file; duplicate bill number refused at posting | `W3_SupplierDocuments_Tests`; manual step 3 | Done |
| DOC-15 | History, durations, failure logs | processing log per document with durations | `W3_SupplierDocuments_Tests`; manual step 3 (screenshot 16) | Done |
| DOC-16 | AI consumption and estimated cost | provider usage log, units, estimated cost, monthly cap | `W3_ExtractionProvider_Tests` | Done for the test double |
| DOC-17 | Safe connection testing | test before enable; changing adapter/model/credential switches off | `W3_ExtractionProvider_Tests` | Done for the test double |
| DOC-18 | Human review before posting | approve exact draft version; post once via direct purchase | `W3_SupplierDocuments_Tests`; manual step 6 | Done |
| ENG-11 | Pluggable adapters for approved integrations | typed adapter boundary; no adapter registered | `W3_ExtractionProvider_Tests` | Done for boundary (GAP-W3-006) |
| OPS-09 | Document extraction logs | processing log; operation journal "Supplier document posted" with result (PR #46) | `W3_SupplierDocuments_Tests`, `W3_ReviewWorkspace_Tests`; manual step 7 | Done |
| OPS-10 | Provider failures and consumption | provider failure, timeout and usage records | `W3_ExtractionProvider_Tests` | Done for the test double |

## Corrections to the W3 completion comment

- **ADM-09 was owned by W3 but not listed** in the completion comment's workstream line. It is traced above (PARTIAL, DEC-04).
- After the W3 review, PDF text reading is **OFF by default** (W4-0). DOC-05 therefore works only when an owner switches it on, which the reviewer has not approved for customer use.
