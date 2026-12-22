# W3-7 — OCR assessment (Tesseract)

Project 23 · Wave 3 · slice W3-7 · prepared 22 Dec 2026

Approval from the W3 entry review: "PdfPig and Tesseract are approved, subject to licence verification, a
security and maintainability assessment, container/Linux compatibility, bounded processing, no paid or
external AI, and keeping manual entry and the reviewed-draft fallback." This record covers Tesseract.

**Decision taken in the code: OCR is built and tested, but switched OFF by default** (business setting
`documents.ocr` = `off`). Reason: section 4. Switching it on is a reviewer decision.

## 1. What is used

| Item | Value |
|---|---|
| Program | Tesseract OCR, the `tesseract` command-line program, with English language data (`tesseract-ocr-eng`) |
| Container | Ubuntu package in the `mcr.microsoft.com/dotnet/aspnet:10.0` base image. Since .NET 10 that tag is **Ubuntu 24.04 "Noble"** (Microsoft no longer ships Debian images for .NET 10), so tesseract **5.3.4** |
| CI runner | Ubuntu 24.04 package (tesseract **5.3.4**), the same version, used to read the synthetic test images |
| How it is called | As a **separate process** (`TesseractOcrEngine`), never loaded into the server. No .NET wrapper library, no native DLL in the API. |
| Used for | Scanned PDFs (the page image inside a PDF with no text layer, taken out by PdfPig) and PNG/JPEG photos of bills |

## 2. Licence

| Check | Result |
|---|---|
| Tesseract | Apache License 2.0 |
| English language data (`eng.traineddata`) | Apache License 2.0 |
| Leptonica (image library used by Tesseract) | BSD 2-clause style licence |
| Cost | Free. No account, no key, no network service. |

Action for release packaging (not done in W3): list Tesseract, its language data and Leptonica in the
third-party notices file. Recorded as a W3 open item.

## 3. Container, Linux and the laptop

* Dockerfile runtime stage (Ubuntu 24.04): `apt-get install --no-install-recommends tesseract-ocr tesseract-ocr-eng`,
  then the apt lists are removed. CI checks `tesseract --version` inside the built image and keeps the
  output as evidence (`container/tesseract-version.txt`).
* The API still runs as the non-root `$APP_UID` user; Tesseract runs as that same user.
* Windows laptop: not needed. Without Tesseract the server reports "not installed" and drafts are typed
  by hand. To try it, install Tesseract for Windows and set `Ocr__TesseractPath` (environment) to the
  `tesseract.exe` path, and switch the business setting on. Not required for W3 checks.

## 4. Security assessment

### 4.1 Known advisories (checked 22 Dec 2026)

Many Tesseract advisories were published in 2026 (CVE-2026-73066/73067, CVE-2026-88048 to 88054, and
others), affecting 5.5.3 and earlier. Upstream fixes are in 5.5.3 / 5.5.4. Distribution status when
checked: Debian lists them open for bookworm and trixie and fixed only in forky/sid (5.5.4-1); for
Ubuntu the fixed packages are listed under Ubuntu Pro, and 26.04 was still listed as vulnerable for at
least one of them. **The 5.3.4 package in our image is affected.**

| Group | What | Reaches us? |
|---|---|---|
| CVE-2026-88049 … 88054 (heap out-of-bounds writes, CVSS up to 8.6) | Most need a **crafted `.traineddata` language file** | **Low.** Only the distribution-packaged `eng` data is used; users cannot supply language files; the language name is checked (letters, digits, `+`, `_`). |
| CVE-2026-73066 (heap out-of-bounds write **during recognition**; fixed in 5.5.3) | Can be reached by a crafted image | **Yes, possible.** Debian rates it a minor issue, but an uploaded image is attacker-controlled input. |

### 4.2 Limits in the product (bounded processing)

| Risk | Limit |
|---|---|
| Crash or hang of the OCR program | Separate process: a crash ends only that process; 30 second limit per image, then the process and its children are killed |
| CPU | One thread per OCR process (`OMP_THREAD_LIMIT=1`), at most 2 images at a time |
| Huge images ("decompression bombs") | Width × height checked from the PNG/JPEG header before reading: at most 40 million pixels |
| Many pages | Page limit from `documents.max_pages` (default 10) |
| File handling | Image written to a new random temporary folder, deleted afterwards; the uploaded file name is never used on disk |
| Command injection | Arguments passed as a list, no shell; program path and language come from server configuration, not from users |
| Who can upload | Owner / manager only; PDF/PNG/JPEG checked by their first bytes (W3-5) |
| Kill switch | Business setting `documents.ocr` (default **off**) |

### 4.3 What is still open

A crafted image could reach a memory bug (4.1) inside the OCR process. That process runs as the same
non-root user, in the same container, with the same network as the API. The limits above stop crashes
and hangs from affecting the server, but they are not a full sandbox.

**Recommendation for the reviewer** (choose one before any customer use):

1. Keep OCR off (manual entry and PDF text reading still work); or
2. Switch it on only with a Tesseract **5.5.4 or later** (for example built from the upstream release, or a
   separate OCR container with no network and a read-only file system).

## 5. Data handling

* OCR runs on this server. Nothing is sent to any outside or paid service. No AI.
* The original file is kept unchanged (bytes and SHA-256, W3-5). The OCR text and the words the OCR was
  not sure of are kept on the document for the reviewer.
* Logs contain counts and times only, never file content or OCR text.

## 6. Quality rule: words the OCR is not sure of

Tesseract gives a confidence for every word. Words under 70 (of 100) are kept as "not sure". Any draft
value or item line that uses such a word is marked "to check", and the draft **cannot be approved**
until a person has checked those values against the file and cleared the marks. Example from the
synthetic image: the GSTIN-like text `29AAAAA0000A1Z5` was read as `29AAAAAO0000A1Z5` with confidence
10, so it is listed as not sure.

## 7. Fallback kept (as required)

* Manual entry always works; OCR only proposes a draft ("Needs review").
* Approval is for one exact draft version; any change or new reading clears it.
* Posting uses the normal direct purchase, once. No autonomous financial posting.

## 8. Tests (synthetic samples only, DEC-05)

`backend/BoutiquePOS.Tests/W3_Ocr_Tests.cs` with `Fixtures/w3-synthetic-bill.png` (drawn text image) and
`Fixtures/w3-synthetic-scan.pdf` (the same image as a scanned PDF, no text layer). CI installs Tesseract,
so the OCR tests run there (a skipped test would fail the "every test executed" check):

* Tesseract TSV output becomes text lines and not-sure words;
* image size checks (PNG and JPEG headers, too-large image refused);
* values using not-sure words are marked to check;
* Tesseract reads the synthetic image; a scanned PDF gives its page image to OCR;
* a missing Tesseract is reported, not thrown;
* take-in of the scanned PDF and the photo fills drafts for review (no stock, no money);
* not-sure words block approval until a person clears them;
* OCR is off unless switched on.
