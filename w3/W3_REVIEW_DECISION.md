# W3 consolidated engineering review - record (22 Dec 2026)

Source: reviewer comment on https://github.com/Redsky-LLP/Project-23---Retail-Management-Solution/discussions/4 ("W3 - Consolidated Engineering Review").

## Decision (as written by the reviewer)

**W3 DEVELOPMENT MILESTONE ACKNOWLEDGED - INDEPENDENT W4 PROGRESSION AUTHORIZED.** Proceed with the approved W4 scope without another broad W3 correction cycle. The outstanding mandatory W3 qualification scenarios stay open with their actual verification status. Formal W3 closure remains subject to independent source and evidence verification and the authorized limitation dispositions.

Submitted W3 commit: `e3f73a9af08379b75f7d1d557cf402bcde01a52f` (PR #46, CI #152). Accepted W2 predecessor: `6b6e5daa2e479d6f54f52381df8c8f5e3705e9f6`. Independent source, checksum and runtime verification is **not** completed and must not be described as completed.

## Acceptance matrix (reviewer)

| Check | Status | Required disposition |
|---|---|---|
| W3-01 | PARTIAL | Accountant-approved stock, payable and cost reconciliation under DEC-04 |
| W3-02 | PARTIAL | Validate cash discount and reversal against the approved worksheet |
| W3-03 | PASS WITH LIMITATIONS | Synthetic document scope only; real supplier qualification retained |
| W3-04 | PASS WITH LIMITATIONS | Landed-cost allocation unresolved; complete applicable UX evidence |
| W3-05 | PARTIAL | Actual supplier template, scan and OCR security qualification |
| W3-06 | PASS WITH LIMITATIONS | Disabled default and test-double scope only |

Accountant worksheet comparison: NOT_RUN.

## Actions taken (W4-0)

| Reviewer item | Action | Where |
|---|---|---|
| GAP-W3-001 PdfPig: keep affected PDF processing disabled | `documents.pdf_text_reading` now defaults to **off**; a test proves the PDF reader is not called by default; tests that exercise the reader switch it on explicitly | code W4-0 (`SettingDefinitions.cs`, `W3_SupplierDocuments_Tests`, `W3_DocumentTemplates_Tests`, `W3_Ocr_Tests`); gap register |
| GAP-W3-001 record advisory refs, version, reachability, mitigation, closure criteria | Recorded | `gap-analysis/GAP_REGISTER.csv` |
| GAP-W3-002 Tesseract: OCR off; qualify before enabling | Already off; closure criteria recorded | gap register |
| Gap targets (section 6 table) | GAP-W3-001..006, GAP-W2-014, GAP-W1-003 updated with the reviewer's dispositions and targets; closures GAP-W2-009, -019, GAP-W1-025, GAP-W2-017, -018 kept for independent reconciliation | gap register |
| Requirement trace incl. ADM-09, DOC, ENG, OPS | Written; ADM-09 added (PARTIAL, DEC-04) | `w3/W3_REQUIREMENT_TRACE.md` |
| DEC-04 unset rules must not act as approved policy | Checked: free units refused while `purchase.free_goods_cost` is not set; costing shows "Not allocated" while charge/GST rules are not set; stock value not changed by the bill (DEC-04h); cash discount amount is typed as agreed and labelled as a customer decision (DEC-04f). Covered by `W3_PurchaseCosting_Tests` and `W3_SupplierSettlement_Tests`. | this record |
| Share findings with Project 24 | Updated | `shared/P23_to_P24_W3_findings.md` |
| Customer validation queue | Retained (DEC-04a..h, DEC-05a..e, DEC-06d, W1/W2 items) | `Customer_Validation_Queue/` (no change needed) |
| Maintainer items (instructions SHA, owner/reviewer identification) | Remain maintainer-owned; recorded as unresolved in the W4 entry record | `w4/W4_ENTRY_RECORD.md` |

W3 qualification scenarios that remain open are not converted into PASS.
