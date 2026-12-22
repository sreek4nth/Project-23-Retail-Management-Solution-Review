# W3-6 — PDF text reader assessment (PdfPig)

Project 23 · Wave 3 · slice W3-6 · prepared 22 Dec 2026

Approval from the W3 entry review: "PdfPig and Tesseract are approved, subject to licence verification, a
security and maintainability assessment, container/Linux compatibility, bounded processing, no paid or
external AI, and keeping manual entry and the reviewed-draft fallback." This record covers PdfPig.
Tesseract is covered in W3-7.

## 1. What is used

| Item | Value |
|---|---|
| Package | `PdfPig` (NuGet), version **0.1.16** (latest stable when checked, listed on nuget.org as last updated 22 Aug 2026) |
| Source | github.com/UglyToad/PdfPig, tag `v0.1.16`, commit `a7bb35662bbbf405efddad50aedc9bcdcf515afc` |
| Added to | `backend/BoutiquePOS.Infrastructure` only (`PdfPigTextReader`). The application layer only sees `IPdfTextReader`. |
| Used for | Reading the **text layer** of supplier PDF bills (words and their positions), and, in tests only, writing small synthetic PDFs. |
| Not used | Rendering, images, forms (AcroForm), optional content, annotations, encryption passwords, writing PDFs in the product. |

## 2. Licence

| Check | Result |
|---|---|
| Licence | **Apache License 2.0** (file `LICENSE` in the repository at the tag; nuget.org shows Apache-2.0) |
| Commercial use | Allowed. No copyleft. Notice must be kept when redistributing. |
| NOTICE file | The repository has `NOTICES.txt` (parts ported from Apache PDFBox, also Apache-2.0). Keep it with any redistributed build. |
| Dependencies on net6.0+ | **None** (nuget.org lists dependencies only for .NET Framework / .NET Standard 2.0 targets) |
| Cost | Free. No account, no key, no network service. |

Action for release packaging (not done in W3): add PdfPig's licence and NOTICES text to a third-party
notices file shipped with the product. Recorded as a W3 open item.

## 3. Container and Linux

* Managed .NET code only; no native libraries, no system packages, no fonts needed for reading text.
* Restored by the existing `dotnet restore` step in the Dockerfile; no Dockerfile change.
* Same behaviour on the Windows laptop and in the Linux container. CI runs the reader tests on Linux.

## 4. Security assessment

### 4.1 Known advisories (checked 22 Dec 2026)

| Advisory | Affects | Status | Is it on our path? |
|---|---|---|---|
| CVE-2026-150677 — uncontrolled recursion in `Page.GetOptionalContentsRecursively` (CVSS 8.7) | ≤ 0.1.16 | No fixed version yet | **No.** Only reached through `Page.GetOptionalContents()`. The product never calls it (checked in the 0.1.16 source). |
| CVE-2026-135173 — uncontrolled recursion in `AcroFormFactory.GetAcroField` | ≤ 0.1.16 | No fixed version yet | **No.** Only reached through `PdfDocument.TryGetForm()`. The product never calls it. |

There is no PdfPig version without open advisories. The decision for W3 is: use 0.1.16, never call the
affected parts, keep the extra limits below, and upgrade when a fixed version is published. Recorded as
a W3 open item with the reviewer to decide whether this is acceptable before any customer use.

### 4.2 Limits in the product (bounded processing)

| Risk | Limit |
|---|---|
| Very large file | Upload limit from setting `documents.max_file_mb` (default 5, max 20) plus a hard 21 MB request limit |
| Many pages | Page limit from `documents.max_pages` (default 10, max 50); only that many pages are read |
| Slow or stuck file | 15 second time limit per file; after it the draft is typed by hand |
| Many files at once | At most 2 files are read at the same time; a stuck read keeps its slot, so slow files cannot use all CPU |
| Deep nesting | PdfPig `MaxStackDepth` = 256, and reading runs on its own thread with a 64 MB stack (a stack overflow cannot be caught in .NET) |
| Huge text | At most 200 000 characters kept |
| Damaged or encrypted file | Caught; the log says "could not read"; no file content is logged |
| Bad template pattern | Patterns run with `RegexOptions.NonBacktracking` (linear time) and a 1 second time limit; patterns needing back-tracking are refused when saved; each pattern ≤ 500 characters |
| Wrong file type | Only PDF, PNG, JPEG by their first bytes (W3-5) |
| Who can upload | Owner / manager only |
| Kill switch | Setting `documents.pdf_text_reading` = `off` stops all PDF reading; every draft is then typed by hand |

### 4.3 Data handling

* Reading is done inside the server process. Nothing is sent to any outside or paid service. No AI.
* The original file is kept unchanged (bytes and SHA-256, W3-5). The text read is kept on the document
  so a reviewer can compare it with the file.
* Logs (processing log and server log) never contain file content, only counts and times.

## 5. Maintainability

* Active project (release 0.1.16 in Aug 2026, prereleases 0.1.17-alpha since). About 1 400 GitHub stars.
* Below 1.0: "minor versions will change the public API without warning". The product uses only a few
  calls (`PdfDocument.Open`, `GetPage`, `GetWords`, word letters and boxes), all inside one class
  (`PdfPigTextReader`), so an upgrade touches one file plus the tests.
* If PdfPig ever has to be removed: switch the setting off (manual entry keeps working) and replace the
  one class.

## 6. Fallback kept (as required)

* Manual entry is always available (W3-5); reading only proposes a draft.
* Every read draft is "Needs review". Approval is for one exact draft version and is cleared by any
  change or new read. Posting uses the normal direct purchase, once.
* A value that cannot be read is left empty and listed as "to check"; item names with no saved match
  are left unmatched. Nothing is guessed.
* No autonomous financial posting.

## 7. Tests (synthetic samples only, DEC-05)

`backend/BoutiquePOS.Tests/W3_DocumentTemplates_Tests.cs` makes small synthetic PDFs with PdfPig's writer
(invented supplier, GSTIN-like text, items and amounts) and checks: lines read top to bottom; broken files
and pages without text are reported, not thrown; template values and the printed-total check; rule checks
(back-references refused, groups needed, length limit); take-in fills a draft only when exactly one active
template matches; item matches from aliases; new template versions; stale saves refused; re-reading clears
approval; aliases learned on approval; inactive templates not used by themselves.
