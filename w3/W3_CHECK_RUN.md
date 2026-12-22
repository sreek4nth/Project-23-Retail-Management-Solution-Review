# W3 check run (W3-01 .. W3-06) - draft for the W3 completion review

Project 23 Retail Management Solution. Code repository: https://github.com/sreek4nth/Project-23-Retail-Management-Solution-Code
Phase post: https://github.com/Redsky-LLP/Project-23---Retail-Management-Solution/discussions/4

Status: 22 Dec 2026. Final tested SHA **`e3f73a9af08379b75f7d1d557cf402bcde01a52f`** (PR #46, fixes from the manual check), CI run #152 on main: backend 691/691, 67 migrations, frontend 285/285, sanitized Repomix (XML SHA-256 `b9da02cf…640e77`), container smoke test - all green.
Before the fixes: `b90053a` (PR #45, CI #149): backend 690/690, 67 migrations, frontend 285/285 - the code used for the manual check.
Fixtures: synthetic only (DEC-04, DEC-05 reviewer direction). Tenants are created per test; sample supplier "Synthetic Paint Distributors", GSTIN-like text `29AAAAA0000A1Z5`, items emulsion 4L and putty 1kg, PDFs made with PdfPig's writer, a drawn bill image and a scanned PDF (`backend/BoutiquePOS.Tests/Fixtures`). No customer document was used.
Environment: CI = GitHub Actions (PostgreSQL service, database `boutiquepos_c1`, Tesseract installed for the OCR tests, full backend regression, frontend typecheck/tests/build, sanitized Repomix, container smoke test). Manual = developer laptop, Windows 10, local PostgreSQL.

Evidence labels (Set 05): **artifact-verified** = CI run on the merge commit; **developer-reported** = manual check by the FDE engineer; **source-inferred** = read from code only; **NOT_RUN** = not yet done.

**Accountant worksheet comparison:** NOT_RUN. No accountant-approved worksheet exists (DEC-04a..h open). Every costing and cash-discount figure below comes from synthetic worksheets written into the tests and marked "NOT ACCOUNTANT-APPROVED". Following the reviewer's DEC-04 direction, the dependent checks are reported PARTIAL.

| Check | What was run | Evidence | Proposed result |
|---|---|---|---|
| W3-01 purchase quantities, cost and return | `W3_GoodsReceiptPlace_Tests` (receipt at a chosen shop/godown, ManageStock for that place, replay, key conflict); `W3_PurchaseQuantities_Tests` (ordered / received / billed / on hold / returned / net received per line; direct purchase posts stock once and payable once; receipt + bill never add stock twice; retries replay); `W3_PurchaseCosting_Tests` (free units refused while the rule is not set; spread vs zero-cost layers; bill discount, freight, rounding; two synthetic rule sets; frozen allocation with zero difference; old bills not re-priced); purchase return of received and free units (C4 + W3-3). | artifact-verified (CI on PRs #37-#39) | **PARTIAL**: mechanics and reconciliation proven; costing rules and figures are synthetic (DEC-04a..e, g, h open). Stock value is not changed by the bill (DEC-04h). |
| W3-02 later cash discount and reversal | `W3_SupplierSettlement_Tests`: terms frozen on the bill; bill 1180.00 -> cash discount 23.60 -> 1156.40 -> reversal -> 1180.00 -> new discount 20.00 -> 1160.00; the bill itself never changes; one discount per bill; two reversals at once and a retried reversal give one effect; settlement view shows the unchanged bill and the ledger rows. | artifact-verified (CI on PR #40) | **PARTIAL**: no double deduction proven; timing and amount rules are synthetic (DEC-04f open). |
| W3-03 intake, review and one posting | `W3_SupplierDocuments_Tests` (type by first bytes; empty, fake and over-limit files refused; same file -> first document; nothing posted before approval; approval of an exact version; an edit clears approval; stale version refused; two posts at once -> one posting; duplicate bill refused and logged; reject); `W3_DocumentTemplates_Tests` (template read only fills a draft); `W3_Ocr_Tests` (unsure words block approval); bounded reading (size, pages, time, 2 at a time). | artifact-verified (CI on PRs #41-#43) | **PASS with limits** (proposed): synthetic templates and scans only (DEC-05a..d); real supplier documents not validated. |
| W3-04 review workspace (UX-04) | `W3_ReviewWorkspace_Tests` (matched / not matched / to check; suggestions never auto-chosen; paid and free quantities with stock now and after posting; server total vs printed total, a difference blocks approval; costing preview equals the posting calculation and saves nothing; posted documents show no preview; review queue counts, oldest first); frontend `SupplierDocumentPage.test` (review panel, red "to check" fields, pick a suggestion then save), `ExtractionProviderPage.test`. Manual walkthrough: see list below. | artifact-verified (CI #146, #152); developer-reported: manual check 22 Dec 2026 (`w3/manual-check-2026-12-22/`), all 9 steps passed; 4 display/usability defects found and fixed in PR #46 | **PASS with limits** (proposed): costing preview shows "Not allocated" while the DEC-04 rules are not set; synthetic documents only (DEC-05). |
| W3-05 templates, PDF text and OCR | `W3_DocumentTemplates_Tests` (versions, stale save refused, inactive template not used by itself, try without saving, aliases learned on approval, PdfPig lines top to bottom, broken/no-text files reported, printed-total check, back-tracking patterns refused); `W3_Ocr_Tests` (Tesseract reads the synthetic image; a scanned PDF gives its page image to OCR; image size limits; missing Tesseract reported; take-in of scan and photo -> drafts for review; unsure words; OCR off unless switched on). Provenance: template and version on the document, text source, unsure words, processing log with durations. | artifact-verified (CI #143, #146) | **PARTIAL**: deterministic PDF and OCR paths work independently on synthetic samples; OCR is OFF by default because of open Tesseract advisories (GAP-W3-002); PdfPig has open advisories on paths not used (GAP-W3-001); real templates not validated (DEC-05). |
| W3-06 optional provider | `W3_ExtractionProvider_Tests` (OFF by default and no call made; server allows no adapter unless configured; only `env:NAME` credential references, pasted keys refused, errors redacted; enabling refused until allowed + secret found + limits set + connection test passed; changing adapter/model/credential switches it off; a read makes a new draft for review, never posts; usage, units and estimated cost logged; cost cap stops the next call before the provider is asked; failure and 5-second timeout handled; supplier scope). All with a **fake test double**. | artifact-verified (CI #149) | **PASS for the disabled default and the test-double scope** (proposed). No live provider is installed or claimed (GAP-W3-006, DEC-05e). |

## W3 manual check list (developer laptop, synthetic data only)

Use the `docs/c4` demo logins (`owner@` / `manager@` / `cashier@c4walkthrough.test`). Never type a password on camera. Take a screenshot at each **[S]**.

1. **Direct purchase (W3-01):** Purchasing → Direct purchase. Supplier, bill number, 2 items, GST amounts as printed, freight 20 → Post. **[S]** result with purchase number. Open "See quantities" **[S]** and "See costing" **[S]** ("Not allocated" while rules are not set is correct).
2. **Cash discount (W3-02):** on that bill's costing page, give a cash discount, then reverse it. **[S]** settlement panel showing the unchanged bill and the ledger rows.
3. **Document intake (W3-03):** Supplier documents → take in a synthetic PDF (any small PDF you make, no real bill). **[S]** Take in the same file again → "taken in before". **[S]** Try a `.txt` renamed to `.pdf` → refused. **[S]**
4. **Template (W3-05):** Reading templates → new template for the supplier, "Try" on the document **[S]**, Save (version 1), edit and save again (version 2) **[S]**.
5. **Review workspace (W3-04):** open the document → Read into draft. **[S]** whole page: source file, draft, review panel. Pick a suggested item for a "Not matched" line, Save. Type a wrong printed total → red "does not agree", Approve disabled **[S]**. Fix it, Approve, Post. **[S]** posted state with links. Post again → same result, no second bill (check Operation status) **[S]**.
6. **Denied posting (W3-04):** log in as cashier → Supplier documents is not in the menu; opening its address shows no documents (the server refuses the request). **[S]**
7. **Optional provider (W3-06):** as owner, Settings → Optional outside reading provider. **[S]** "OFF" and "No outside reading provider is installed".

Results: `w3/manual-check-2026-12-22/README.md` with the screenshots.

## Manual check results (22 Dec 2026, developer-reported, synthetic data)

All 9 steps passed: direct purchase posted once (quantities equal, variance 0, costing "Not allocated"); cash discount 28.72 and its reversal with the bill unchanged; intake, duplicate and fake-file refusal; template versions 1-3 with Try, a printed-total difference that blocked approval, and an item alias; review workspace (1 matched / 1 not matched, totals agree); approve version 4 and post once (stock added once, provenance shown); Operation status; provider OFF and settings; cashier menu without Suppliers or Purchasing.

Defects found and fixed (PR #46, CI #152):
1. Source PDF preview blocked by Chrome (sandboxed frame) - now shown, plus "Open the file in a new tab".
2. Zero bill discount shown as "-0.00" - now 0.00.
3. A template pattern with spaces before `^` read no lines - patterns, match text and date formats are trimmed; a blank date format no longer stops reading (the date is marked "to check").
4. "Supplier document posted" had no Result in Operation status - the posting now stores a small result shown there.

Not done by hand (CI tests only): posting the same document twice; opening the supplier-documents address directly as cashier.

## Requirements and safeguards carried

* No autonomous financial posting: drafts post only after a person approves the exact version, through the normal direct-purchase command; one posting under retries and concurrency.
* Draft extraction writes no stock or money (asserted in every document test).
* Original files kept unchanged with SHA-256; processing log has counts and times, never file content.
* External AI default OFF; no adapter installed; no paid call possible in this build.
* Synthetic data only; no customer documents, credentials or live data.
