# Project 23 → Project 24: W3 findings that may apply (22 Dec 2026)

For applicability review only. Nothing here is a Project 24 requirement; no code is copied.

| Finding | Why it may apply to Project 24 | Where recorded |
|---|---|---|
| PdfPig 0.1.16 (latest) has open HIGH advisories (uncontrolled recursion in optional-content and AcroForm handling). A stack overflow cannot be caught in .NET and would stop the whole server. | Any project reading untrusted PDFs with PdfPig: avoid those APIs, run reading on a bounded thread, keep a kill switch. | P23 `w3/W3-6_PDF_READER_ASSESSMENT.md`, GAP-W3-001 |
| Tesseract in distribution packages (Ubuntu 24.04: 5.3.4; Debian trixie: 5.5.0) is affected by many 2026 advisories; fixes are in 5.5.3 / 5.5.4. | Any OCR on uploaded images: run as a separate process with limits, or keep off until a fixed version is used. | P23 `w3/W3-7_OCR_ASSESSMENT.md`, GAP-W3-002 |
| `mcr.microsoft.com/dotnet/aspnet:10.0` is Ubuntu 24.04, not Debian (no Debian images for .NET 10). | Dockerfiles that `apt-get install` packages: names and versions come from Ubuntu. | P23 `w3/W3-7_OCR_ASSESSMENT.md` |
| User-written template patterns run with `RegexOptions.NonBacktracking` and a time limit; back-tracking patterns refused when saved. | Any admin-configurable regex: prevents catastrophic back-tracking. | P23 code `DocumentReading.cs` |

## After the W3 review (22 Dec 2026, discussions/4)

The reviewer asked to share applicable purchasing, costing, authorization and transaction-integrity findings with Project 24 for independent applicability assessment. Additional items:

| Finding | Why it may apply to Project 24 | Where recorded |
|---|---|---|
| Reviewer decision: keep affected PDF processing **disabled** until reachability and containment are established; P23 now defaults PDF text reading to off and tests that the PDF library is not called by default. | Any PDF parsing of untrusted uploads: default off until qualified; test the "not called" path. | P23 GAP-W3-001, `w3/W3_REVIEW_DECISION.md` |
| Unset costing/accounting rules are stored as `not_set` settings; unset means "not allocated" or refused, never a silent default. | Any configurable financial rule waiting for an accountant decision. | P23 `w3/W3_REQUIREMENT_TRACE.md` (ADM-09), GAP-W3-004 |
| Posting from a reviewed draft goes through the normal purchase command with a fixed key per document (one posting under retries and concurrency); approval is bound to an exact draft version. | Any "draft then post" financial flow. | P23 `SupplierDocuments.cs`, `W3_SupplierDocuments_Tests` |
| Later cash discount and its reversal are separate ledger rows with row locks; the bill itself never changes; one active discount per bill. | Supplier or customer settlement adjustments. | P23 `SupplierSettlement.cs`, `W3_SupplierSettlement_Tests` |
| Receiving place is authorized per shop/godown (ManageStock for that place), not only by role. | Multi-location receiving. | P23 `W3_GoodsReceiptPlace_Tests` |
