# W5 entry record - Commission, reports, documents and bulk operations

| Field | Value |
|---|---|
| Phase post | W5 · Commission reports documents and bulk operations (Approval draft), Set 05 `W5_GitHub_Phase_Post.md`. Discussion URL: https://github.com/Redsky-LLP/Project-23---Retail-Management-Solution/discussions/6 |
| Authorization | W4 consolidated engineering review, 23 Dec 2026 (discussions/5): "W4 DEVELOPMENT MILESTONE ACKNOWLEDGED - INDEPENDENT W5 PROGRESSION AUTHORIZED"; no intermediate approvals for work covered by the published W5 instructions; one consolidated W5 completion review. Record: `w4/W4_REVIEW_DECISION.md` |
| Code repository | https://github.com/sreek4nth/Project-23-Retail-Management-Solution-Code (public) |
| Review repository | https://github.com/sreek4nth/Project-23-Retail-Management-Solution-Review (public) |
| Start SHA | `1285026d64388ea65a0504b499fcc66b61974ea9` (W4 submitted, PR #56, CI #182: backend 718/718, 74 migrations, frontend 314/314). W4 is acknowledged, not formally closed (independent verification pending) |
| Start Repomix | sanitized code-only, CI #182: artifact digest `sha256:54699b53123f433b004db192b27bb75d36cdeacbbc48c7ed85044347bf45f562`; XML SHA-256 `76c56571af83b7a72035a9c0d9e545af6f5d6398809113dc4917575b2826297f`; 1,276 of 1,379 tracked files (developer-reported; not reviewer-verified) |
| Final tested SHA | `acbf4062473093cf002502848358eaca5daa4d7e` (PR #64, W5-7), CI #206: backend 728/728, 79 migrations, frontend 346/346; Repomix XML SHA-256 `d63544c1d1163cfe5df83bc99fd7928076b53b62bcb0722aea89a89a97bf0c1e` (1336 of 1439 tracked); artifact digest `sha256:2e794d3d19b5aad16f030cbe61a33be6be1205813aa5c00c6774e21cd0d56573` (developer-reported; not reviewer-verified) |
| Instructions repository URL / full SHA | **UNRESOLVED** - maintainer-owned governance item. The Set 05 archive checksum is provenance only, not a Git commit |
| Product Owner / reviewer | **UNRESOLVED** - maintainer-owned governance item |
| Mandatory inputs read | Set 05 `W5_GitHub_Phase_Post.md`; Set 02 `phase-feeders/W5_Implementation_Feeder.md`, `03_Sales_Purchasing_and_Accounts.md` (finance), `04_Migration_Continuity_and_Operator_Screens.md` (bulk, printing), `07_Enterprise_UI_UX_and_Workspace_Contract.md` (W5), `09_Store_POS_and_Hardware_Contract.md`, `10_Administration_Configuration_and_Operations.md`, `11_Supplier_Invoice_Template_and_Provider_Contract.md` as applicable; Set 01 `03_Decision_Register.md` (DEC-08, DEC-09), `08_Launch_Additions_Traceability.md` (ADM-13..18, HW-06, HW-09, HW-10, HW-11, HW-14, OPS-17, OPS-18, OPS-20); Set 04 W5 validation cases; Progressive UI/UX Feeder (continuing); W4 review carry-overs |
| Execution | **AS WRITTEN**, internal slices W5-0..W5-7 below (execution order only; no change to W5 objectives, requirements or checks) |
| Data | Synthetic only. No deployment, no customer data, no commercial transactions, no paid AI, no WhatsApp API |

## Blocking customer decisions (record and continue)

| Decision | Needed for | Until approved |
|---|---|---|
| **DEC-08** commission: painter identification, basis, eligibility, earned event, return and payout rule, sample | NR-19 commission rules | Mechanism only. Rule setting defaults to **not set**: no commission is earned on real data. Tests use a synthetic rule marked NOT APPROVED. Payout manual only (automated payouts excluded). W5-01 stays PARTIAL for policy |
| **DEC-09** reports/print/share: essential reports, ranking metric, print samples and device, message/PDF content, access limits | NR-20, NR-21 sign-off | Reports read posted records with existing C4 cost snapshots and show their date basis; print/PDF uses the existing invoice; share is operator-initiated (link/PDF), no delivery status claimed. Physical printer qualification needs the actual device (HW) |
| DEC-01 (continuing) | Cross-entity totals | Group view adds entities without cross-entity elimination; no inter-entity posting exists to double count |
| DEC-10 (continuing) | Backup policy, hosting | Backup status shows only what is recorded; no restore success claimed before verification |

## Six-axis pre-coding scan (Set 05 `99_Adaptive_Execution_Approval_Guide.md`, against `1285026`)

| Axis | Score (0-2) | Reason |
|---|---|---|
| Domain | 2 | Commission money (earned, reversed, paid), report totals that owners act on |
| Change surface | 2 | New commission ledger and payout; report queries with shop/entity scope; print/share; bulk jobs; dashboard; admin backup/diagnostics |
| Data / integrations | 1 | New tables for commission and jobs; no external integration (WhatsApp manual only, no API) |
| Dependencies / recovery | 2 | Payout once (operation ID), bulk job replay and backpressure under billing; DEC-08/09/10 open |
| Roles / UI | 2 | Owner, manager, cashier, painter view by owner; all launch workspaces in the enterprise shell |
| Verification | 2 | Seven checks; physical print and share need actual device and phone |
| **Total** | **11** | Controlled candidate. The score is recorded; it does not change authority. Execution stays as written |

## Code findings (against `1285026`)

| Area | Present (C4 + W1-W4) | Missing for W5 |
|---|---|---|
| Commission | Nothing (no painter, no commission) | Painter master, link to sale, versioned basis, earned event, return adjustment, manual payout once, painter statement |
| Reports | C4 reports: sales, stock movement, product and customer analytics, tax/HSN, margin, inventory valuation; W4 customer balances and supplier payables per entity + consolidated | Shop and legal entity scope on the C4 reports (today whole tenant), manufacturer/brand and category views, purchases, fast movers with an approved metric, group view without double count, posted-date vs business-date stated, drill-down to the posted documents |
| Print / PDF | Invoice print and reprint with history (PrintController), A4 documents (W2-9), thermal receipt | Reprint after a print failure keeps the same invoice (to verify), test print without posting, print profile settings, manual WhatsApp share (no API) with no delivery claim |
| Bulk | Catalog import preview/commit, catalog master export | Bounded jobs with receipt, rejection log, replay once, backpressure so billing is not slowed, scoped export |
| Dashboard / shell | Dashboard summary and shell (C4/W2) | Owner dashboard measures tied to posted facts under the selected scope with drill-down; old "Boutique" wording left in a few screens |
| Admin / ops | Settings registry, operation status, audit log | Backup policy view (status from evidence only), redacted diagnostic export (allowed and denied user) |

## Slice plan (order of the W5 post)

| Slice | Content | Checks / IDs |
|---|---|---|
| W5-0 | W4 review follow-ups: server refuses delivery from a place without stock (5.2, GAP-W4-006) with negative test; static bank-issued UPI QR picture per shop (5.4, GAP-W4-001); W4 review record, gap dispositions, agenda (DEC-07c/i/j, DEC-08, DEC-09a); this entry record | W4 follow-up |
| W5-1 | Painter commission: painters, sale link, versioned rule (not set by default), earned on the posted sale, reversed on eligible return, manual payout once with operation ID, painter statement | W5-01; NR-19; ADM-13 |
| W5-2 | Reports: shop / entity / group scope on sales, purchases, stock, margin, brand/category, fast movers; date basis shown; bounded queries; drill-down to documents | W5-02; NR-20; ADM-14, OPS-17 |
| W5-3 | Print and share: reprint same invoice after failure, test print without posting, print profiles, operator-initiated WhatsApp share of the PDF (no API, no delivery status) | W5-03, W5-06; NR-21; HW-06, HW-09, HW-10, HW-11, HW-14 |
| W5-4 | Bulk import/export jobs: schema and scope check, preview, rejection log, replay once, backpressure under billing, scoped safe spreadsheet export | W5-04, W5-06; NR-24; ADM-15, ADM-16 |
| W5-5 | Owner dashboard and workspaces: measures from posted facts under the scope, drill-down, empty/failure states, narrow width; remove remaining old branding | W5-05; UX-06 |
| W5-6 | Admin: backup policy status from recorded evidence only, redacted diagnostic export (allowed / denied) | W5-07; NR-22; ADM-17, ADM-18, OPS-18, OPS-20 |
| W5-7 | Run W5-01..07 and the UX check; manual check; evidence by check ID; Repomix; completion comment | all |

Each slice: branch from `main`, tests for allowed and denied paths, CI green, merge; slice log below.

## Slice log

| Slice | Commit / PR / merge | CI | Notes |
|---|---|---|---|
| W5-0 W4 follow-ups and entry | PR #57, merge b72e375; review ec2db13 | #185 (721 / 75 / 318, read from the run page) | Delivery refused when the supplying place lacks stock; UPI QR picture per shop (migration `W5_0_UpiQrImages`); review records |
| W5-1 painter commission | PR #58, merge 7bee504 | #188 (722 / 76 / 322, read from the run page) | Painters, bill link, rule versions (owner; none = nothing earned), ledger from posted bills/returns/voids, manual payout once (migration `W5_1_Commission`) |
| W5-2 business reports | PR #59, merge 97dde75 | #191 (all 4 jobs green; laptop 723 / 326) | Shop / entity / group scope on sales, returns, purchases, brand/category, fast movers, stock; date basis stated; bounded; drill-down to posted documents (no migration) |
| W5-3 print and share | PR #60, merge 0d783b5 | #194 (all 4 jobs green; laptop 724 / 332) | Same posted invoice as numbered copies (Original, Reprint n), reprint reason switch (default off), print profiles (format, 58/80 mm, footer), test print (audit only), manual WhatsApp/copy share (nothing sent by the system), shop check on print/history/share (migration `W5_3_PrintCopies`) |
| W5-4 import/export jobs | PR #61, merge fbf3f30 | #197 (all 4 jobs green; laptop 725 / 335) | Catalog import/export as bounded jobs: receipt, rejection log (safe CSV), replay once by operation ID, one job at a time (billing not blocked), opening stock only with main-shop stock rights, export without cost for users without cost access and with only the manager's shops' stock; row limit setting (migration `W5_4_BulkJobs`; first laptop build failed once on a ChangeTracker call, fixed before merge) |
| W5-5 owner dashboard and branding | PR #62, merge 4cdeb18 | #200 (all 4 jobs green; laptop frontend 341, no backend change) | Owner/manager dashboard from the scoped W5-2 reports (posted records only, scope and date basis shown, each figure opens its report, empty/failure states, narrow width); old product name removed from screens (login placeholders, integrations text, return approval text, role names) with a guard test; cashier view unchanged |
| W5-6 backup status and diagnostics | PR #63, merge d6d35f2 | #203 (all 4 jobs green; laptop 728 / 345) | Backup and restore-test evidence recorded by the owner (status from records only; recovery verified only by a recorded restore test of the latest backup; policy settings default not_set, DEC-10), backup/restore scripts print SHA-256 (restore into a separate test DB), redacted diagnostic export for the owner with refusals audited (migration `W5_6_BackupRecords`) |

## W5 final CI (code repository `main` after W5-6)

| Item | Value | Source |
|---|---|---|
| Commit | `d6d35f281ce311213f4c9090d88d2bf1b49e861d` (PR #63 merge) | CI #203 Repomix summary |
| Backend | total=728 executed=728 passed=728 failed=0; migrations applied: 79 | CI #203 backend summary (screenshot) |
| Frontend | tests=345 failures=0 errors=0 | CI #203 frontend summary (screenshot) |
| Repomix XML SHA-256 | `81775eb621d4382f32c5298af838795be720b6f28c3b66b04fbfc0e110c42550` (`code-repomix-d6d35f2…861d.xml`); included=1336 of tracked=1439 | CI #203 Repomix summary (developer-reported; not reviewer-verified) |
| Repomix artifact digest | `sha256:b8dd5cb4f97b35daa86c7813337e5b1441647122b3e…` (shortened on the run page; not recorded in full. The final run is CI #206 above) | CI #203 artifacts list |

The Repomix XML SHA-256 and the artifact digest are archive checksums; they are not the Git commit SHA.

## W5-7 check run and manual-check fixes

| Slice | Commit / PR / merge | CI | Notes |
|---|---|---|---|
| W5-7 check run and fixes | PR #64, merge acbf406 | #206 | Manual check 23 Dec 2026 (27 items, `w5/manual-check-2026-12-23/`); fixes F-01..F-08: report tabs readable, stale figures cleared on a scope change (new test), Copy text button readable, "Paper: A4" on the A4 test print, import preview shows SKU/code, backup form accepts a pasted "SHA-256:" line, backup/restore scripts find any PostgreSQL version and the restore refuses a non-`restoretest` target, restore migration count works on PowerShell 5.1. No backend change, no migration. Laptop: tsc clean, vitest 88 files / 346 tests |

Check run: `w5/W5_CHECK_RUN.md`. Requirement trace: `w5/W5_REQUIREMENT_TRACE.md`. Completion comment: `w5/W5_COMPLETION_COMMENT.md`.
