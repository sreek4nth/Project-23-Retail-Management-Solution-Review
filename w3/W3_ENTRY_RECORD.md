# W3 entry record — Purchasing, costing and supplier document reading

| Field | Value |
|---|---|
| Phase post | W3 · Purchasing costing and supplier document reading (Approval draft). Discussion: https://github.com/Redsky-LLP/Project-23---Retail-Management-Solution/discussions/4. Content checked 21 Dec 2026 against Set 05 `W3_GitHub_Phase_Post.md`: same text (formatting differences only) |
| Authorization | W2 review 21 Dec 2026: PASS WITH ACCEPTED LIMITATIONS - W3 PROGRESSION AUTHORIZED (discussion #3) |
| Code repository | https://github.com/sreek4nth/Project-23-Retail-Management-Solution-Code (public) |
| Review repository | https://github.com/sreek4nth/Project-23-Retail-Management-Solution-Review (public) |
| Accepted start SHA | `6b6e5daa2e479d6f54f52381df8c8f5e3705e9f6` (W2 final, PR #36, CI run #117: backend 650/650, 59 migrations, frontend 258/258) |
| Start Repomix | sanitized code-only, CI run #117, 1,126 files. Archive SHA-256 `4451f64df2fad857be2fede2c76a3ec604845e3b523f3d8e7d4ab3333261e001`; extracted XML SHA-256 `2a0ec95e389db89c1fc70076f337e01b753b40278c53aff6b4df3c0cbc1b455a` (reviewer-verified) |
| Final tested SHA | pending |
| Instructions repository URL / full SHA | **UNRESOLVED** - maintainer-owned governance item (W2 review decision section 9) |
| Product Owner / reviewer | **UNRESOLVED** - maintainer-owned governance item; reviewer posts as maintainer `me2unni` |
| Set 05 | Archive `Retail_Management_Solution_Set_05_GitHub_Workstream_Posts_W0-W7_v1.2.0.zip`, SHA-256 `90aa5531633ed87f16252a39ec8e34756497b25c4dacf02c43deb90c514368f7` (archive provenance; not a Git commit) |
| Mandatory inputs read | Set 02 `phase-feeders/W3_Implementation_Feeder.md`; Set 02 `03_Sales_Purchasing_and_Accounts.md` (purchasing and draft intake), `08_Data_API_and_Worked_Contracts.md` (purchase and landed cost; W3 landed-cost worked example; ingestion states), `11_Supplier_Invoice_Template_and_Provider_Contract.md`, `07_Enterprise_UI_UX_and_Workspace_Contract.md` (purchase operator workspace); Set 01 `03_Decision_Register.md` (DEC-04/05/06), `08_Launch_Additions_Traceability.md` (ADM-09, DOC-01..18, ENG-11, OPS-09, OPS-10); Set 05 `99_Adaptive_Execution_Approval_Guide.md`, `98_Workstream_Completion_Comment_Template.md`; Progressive UI/UX Feeder v1.0 (continuing). Set 02 `09`/`10`, Set 03 guardrails and Set 04 W3 validation cases to be applied per slice |
| Execution | **AS WRITTEN**, slices W3-0..W3-10 **approved** by the W3 entry review (21 Dec 2026, discussion #4: "APPROVED - PROCEED WITH W3"), provided the published W3 objectives, requirements, architecture and acceptance criteria stay unchanged |
| Data | Synthetic only. No deployment, no customer data, no external or paid AI calls |

## Six-axis pre-coding scan (Set 05 `99_Adaptive_Execution_Approval_Guide.md`, against `6b6e5da`)

| Axis | Score (0-2) | Reason |
|---|---|---|
| Domain | 2 | Money and stock: landed cost, free goods, discounts, freight, tax, payable, cash discount and returns must reconcile exactly |
| Change surface | 2 | New entities for cost components, terms, documents, templates, drafts and adapters; changes to receipt, bill, return and payment posting; new review workspace |
| Data / integrations | 2 | File upload and parsing (PDF text, OCR), new migrations, optional provider adapter boundary |
| Dependencies / recovery | 2 | New libraries for PDF text and OCR (see Dependencies); bounded jobs, retries and duplicate protection; receipts and bills not yet keyed (see findings) |
| Roles / UI | 2 | Buyer, accountant, purchase operator, finance operator, administrator; receiving scope per shop (GAP-W2-009); new workspace |
| Verification | 2 | Six checks W3-01..06 need an accountant worksheet, supplier samples and negative/denied paths |
| **Total** | **12** | Controlled candidate. The score is recorded; it does not change authority. Execution stays as written |

**Concrete risks:** (1) stock added twice by a retried goods receipt or by receipt + bill; (2) cost components applied twice or to the wrong lines; (3) a later cash discount deducted twice; (4) extraction creating a financial effect before human approval; (5) receiving into a shop the user has no stock permission for (GAP-W2-009); (6) guessing customer costing rules (DEC-04) or template rules (DEC-05).

## Code findings (against `6b6e5da`)

| Area | Present (inherited C4 + W1/W2) | Missing for W3 |
|---|---|---|
| Purchase order | Draft → submit → approve → close; lines with expected cost and unit snapshot | Separate ordered / received / billed / returned per line in one view |
| Goods receipt | Adds stock (`MovementType.GoodsReceipt`) and updates moving-average cost at the receipt cost; unit snapshot | **No operation key** (a retry after a lost response can add stock again); receiving place is always the default place; no ManageStock check for the place (GAP-W2-009); free quantity; cost components |
| Supplier bill | Draft → posted with 3-way match against receipt lines, discrepancy approval token, supplier ledger `BillPosted`; adds no stock | **No operation key**; discounts, freight, rounding, recoverable tax recorded separately; frozen components |
| Direct purchase | Stock Entry adds stock and cost but **no payable** | A direct purchase that adds stock once and the payable once |
| Purchase return | Keyed, journalled; reduces stock and records supplier credit; base units only (GAP-W2-008) | Units; link to cost components |
| Supplier payment | Keyed, journalled; supplier ledger | Supplier terms (credit days, cash discount), later cash discount once with reversal |
| Supplier | Code, name, type, contact | Terms, aliases, templates |
| Documents | None (no upload endpoint in the API) | Upload with limits and checksum, duplicate protection, extraction drafts, review, templates, OCR, logs, provider adapter (default off) |
| Operation journal | Sale, return, exchange, purchase return, supplier payment, stock transfer | Goods receipt, supplier bill, direct purchase, draft approval/post (GAP-W2-014: extend types as streams land) |

## Slice plan (order of the W3 post)

| Slice | Content | Checks / IDs |
|---|---|---|
| W3-0 | This entry record; W2 review housekeeping (gap targets, Repomix XML SHA, P24 share note, walkthrough findings); customer questions DEC-04a..h, DEC-05a..e | - |
| W3-1 | Receiving place chosen on the goods receipt; server checks ManageStock for that place; stock placed there; goods receipt keyed and journalled | GAP-W2-009; W3-01 part; NR-11, NR-14 |
| W3-2 | Ordered / received / billed / returned derived per line; direct purchase (stock once, payable once); supplier bill keyed and journalled; receipt and bill never add stock twice | W3-01; NR-11, NR-14, NR-17 |
| W3-3 | Cost components stored separately and frozen at post: paid and free quantity, bill discount, freight, rounding, recoverable tax, source values; allocation by the costing settings (DEC-04 open → synthetic worksheet marked "not approved") | W3-01; NR-12, NR-14; GAP-W1-003, GAP-W2-017 |
| W3-4 | Supplier terms; later cash discount recorded once on the supplier ledger; reversal and retry give one effect | W3-02; NR-12, NR-17 |
| W3-5 | Document intake: type/size/page limits, checksum, duplicate supplier + bill number, states received → review required → approved → posted / rejected; no stock or money effect; bounded jobs; redacted extraction log; manual entry fallback | W3-03; NR-13, NR-24; DOC-11..15, DOC-18, OPS-09 |
| W3-6 | Supplier templates with versions, test and activation; field mappings; supplier item aliases; deterministic digital-PDF extraction | W3-05; DOC-01..05; ADM-09 |
| W3-7 | Conventional OCR for agreed readable scans, independent of the PDF path | W3-05; DOC-06 |
| W3-8 | Invoice review workspace: source, draft, quantities, uncertain matches, cost components; approve an exact draft version (an edit invalidates approval); posting through the normal purchase command | W3-04; UX-04; DOC-12, DOC-13, DOC-18 |
| W3-9 | Typed provider adapter boundary; admin settings (adapter/model, scope, credential reference only, timeout, size/page, quota/cost limits); safe probe with a fake test double; default OFF; usage and failure log | W3-06; DOC-07..11, DOC-16, DOC-17; ENG-11; OPS-10 |
| W3-10 | Run W3-01..06 and the applicable UX check; accountant worksheet comparison; evidence by check ID; Repomix; completion comment | all |

## Unresolved inputs and dependencies

| Item | Status | Effect |
|---|---|---|
| DEC-04 costing rules and accountant-approved worksheet | Open (Customer_Validation_Queue DEC-04a..h) | Built as settings; tested with a synthetic worksheet marked "not approved"; W3-01/02 stay PARTIAL until approved |
| DEC-05 supplier templates and sample documents | Open (DEC-05a..e) | Synthetic sample suppliers/documents; W3-03/05 stay PARTIAL for customer templates |
| DEC-06d receiving at a godown | Open | W3-1 lets the user choose a place where they hold ManageStock; default stays the main place |
| PDF text library | Proposed: PdfPig (Apache-2.0, no fee). Not yet added | Disclosed here; added in W3-6 unless the reviewer objects |
| OCR engine | Proposed: Tesseract (Apache-2.0, no fee); increases container size. Not yet added | Disclosed here; added in W3-7 unless the reviewer objects |
| Paid / external AI provider | Not approved (excluded unless separately approved) | Default OFF; fake test double only; no live provider claim |
| W3 discussion URL, instructions SHA, Product Owner/reviewer | Open (maintainer-owned) | Recorded as UNRESOLVED |

## W3 entry review (21 Dec 2026, discussion #4) - APPROVED, PROCEED WITH W3

| Item | Reviewer direction | How it is applied |
|---|---|---|
| Slices | W3-0..W3-10 approved; proceed without further intermediate approvals | One consolidated W3 completion review at the end |
| DEC-04 | Build configurable costing with explicitly identified synthetic fixtures; synthetic worksheets and defaults are **not** accountant-approved policy | Affected scenarios stay PARTIAL / BLOCKED / NOT_RUN until the customer and accountant decide; questions DEC-04a..h in the Customer Validation Queue |
| DEC-05 | Use representative synthetic digital PDFs and scans; record real supplier document compatibility as an outstanding customer validation | DEC-05a..e in the queue |
| PdfPig / Tesseract | Approved within W3 scope, subject to licence verification, security and maintainability assessment, container/Linux compatibility, bounded processing and resources, no paid or external AI dependency, manual entry and reviewed-draft fallback kept | Assessment recorded with W3-6 / W3-7 before the libraries are used |
| Posting | No autonomous financial posting | Drafts post only after human approval through the normal purchase command |
| Baseline / governance | Continue from `6b6e5da`; instructions SHA and owner/reviewer stay maintainer-owned | Recorded as UNRESOLVED; not delaying work |
| Continuity | Keep UI/UX feeder, all accepted integrity, stock, authorization, idempotency and recovery safeguards; maintain the gap register; no scope expansion | Applied per slice |

No production deployment or live financial transactions are authorized.

Reviewer constraint carried from the W2 decision: affected receiving workflows are not enabled for unauthorized shop scopes while GAP-W2-009 is open (W3-1 closes it first).

## Slice log

| Slice | Commit / PR / merge | CI | Notes |
|---|---|---|---|
| W3-0 entry record and W2 housekeeping | review repo only | - | Gap register targets from the W2 review; GAP-W2-010..016 (outstanding W2 scenarios) and GAP-W2-017..019 (walkthrough 21 Dec 2026) added; customer questions for W3; `shared/P23_to_P24_W2_findings.md` |
| W3-1 receiving place | PR #37, merge `301ec5f` | backend 653, 60 migrations, frontend 262 | Receipt names its shop/godown; ManageStock checked for that place; keyed and journalled. Closes GAP-W2-009, GAP-W2-019 |
| W3-2 quantities and direct purchase | PR #38, merge `0069d36` (CI #127) | 656 / 61 / 266 | Ordered, received, billed, billing-on-hold, returned, net received; direct purchase posts stock once and payable once. Fix 1: tax rate % stored as fraction (CI #122 had failed 3 tests). Fix 2: GAP-W1-025 test dated by India day |
| W3-3 cost components | PR #39, merge `ad06131` | 659 / 62 | Free quantity, line and bill discount, freight, other charges, rounding; costing settings (DEC-04, default not_set); allocation frozen per bill; costing page. Closes GAP-W2-017, GAP-W2-018 |
| W3-4 supplier terms and cash discount | PR #40, merge `cb622cd` | 662 / 63 / 273 | Terms frozen on each bill; later cash discount once; reversal once (row locks, retries); settlement view |
| W3-5 supplier document intake | PR #41, merge `9d7f8e2` | 665 / 64 / 278 | PDF/PNG/JPEG by first bytes, size and page limits, SHA-256 duplicate, draft versions, approve exact version, post once via direct purchase, reject, processing log. Fix 1: change tracking through DbContext |
| W3-6 templates, aliases, PDF text | PR #42, merge `596e663` | 672 / 65 / 281 | Versioned supplier templates (NonBacktracking patterns), try without saving, item aliases learned on approval, PdfPig 0.1.16 text reading (bounded; assessment `w3/W3-6_PDF_READER_ASSESSMENT.md`) |
| W3-7 OCR | PR #43, merge `accaf19` (CI #143) | 681 / 66 / 282 | Tesseract as a separate process (limits, pixel check), scanned-PDF images via PdfPig, unsure words block approval; OFF by default (assessment `w3/W3-7_OCR_ASSESSMENT.md`). Fixes 1-2: compile only. CI installs Tesseract; image check in container job |
| W3-8 review workspace | PR #44, merge `0029b1b` (CI #146) | 684 / 66 / 283 | Server review figures: matching with suggestions (never auto-chosen), paid/free, stock now/after, server vs printed total (difference blocks approval), costing preview (not saved), review queue counts, oldest first |
| W3-9 optional provider boundary | PR #45, merge `b90053a` (CI #149) | 690 / 67 / 285 | Typed adapter boundary, server allow list (empty), credential reference only, test before enable, call/cost limits, usage log, fake test double; default OFF. Fix 1: compile only |
| W3-10 checks and evidence | review repo | - | `w3/W3_CHECK_RUN.md`, gap register (GAP-W3-001..006; closures), completion comment, manual check `w3/manual-check-2026-12-22/` |
| W3-10 manual-check fixes | PR #46, merge `e3f73a9` (CI #152) | 691 / 67 / 285 | PDF preview without sandbox; no "-0.00"; template patterns trimmed and a blank date format no longer stops reading; Operation status Result for a posted supplier document. No migration, no rule change |
