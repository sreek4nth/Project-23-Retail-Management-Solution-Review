# Project 23 → Project 24: W3 findings that may apply (22 Dec 2026)

For applicability review only. Nothing here is a Project 24 requirement; no code is copied.

| Finding | Why it may apply to Project 24 | Where recorded |
|---|---|---|
| PdfPig 0.1.16 (latest) has open HIGH advisories (uncontrolled recursion in optional-content and AcroForm handling). A stack overflow cannot be caught in .NET and would stop the whole server. | Any project reading untrusted PDFs with PdfPig: avoid those APIs, run reading on a bounded thread, keep a kill switch. | P23 `w3/W3-6_PDF_READER_ASSESSMENT.md`, GAP-W3-001 |
| Tesseract in distribution packages (Ubuntu 24.04: 5.3.4; Debian trixie: 5.5.0) is affected by many 2026 advisories; fixes are in 5.5.3 / 5.5.4. | Any OCR on uploaded images: run as a separate process with limits, or keep off until a fixed version is used. | P23 `w3/W3-7_OCR_ASSESSMENT.md`, GAP-W3-002 |
| `mcr.microsoft.com/dotnet/aspnet:10.0` is Ubuntu 24.04, not Debian (no Debian images for .NET 10). | Dockerfiles that `apt-get install` packages: names and versions come from Ubuntu. | P23 `w3/W3-7_OCR_ASSESSMENT.md` |
| User-written template patterns run with `RegexOptions.NonBacktracking` and a time limit; back-tracking patterns refused when saved. | Any admin-configurable regex: prevents catastrophic back-tracking. | P23 code `DocumentReading.cs` |
