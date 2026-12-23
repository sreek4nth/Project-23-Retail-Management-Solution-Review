# W5 entry record - Commission, reports, documents and bulk operations

| Field | Value |
|---|---|
| Phase post | W5 · Commission reports documents and bulk operations (Approval draft), Set 05 `W5_GitHub_Phase_Post.md`. Discussion URL: https://github.com/Redsky-LLP/Project-23---Retail-Management-Solution/discussions/6 |
| Authorization | W4 consolidated engineering review, 23 Dec 2026 (discussions/5): "W4 DEVELOPMENT MILESTONE ACKNOWLEDGED - INDEPENDENT W5 PROGRESSION AUTHORIZED"; no intermediate approvals for work covered by the published W5 instructions; one consolidated W5 completion review. Record: `w4/W4_REVIEW_DECISION.md` |
| Code repository | https://github.com/sreek4nth/Project-23-Retail-Management-Solution-Code (public) |
| Review repository | https://github.com/sreek4nth/Project-23-Retail-Management-Solution-Review (public) |
| Start SHA | `1285026d64388ea65a0504b499fcc66b61974ea9` (W4 submitted, PR #56, CI #182: backend 718/718, 74 migrations, frontend 314/314). W4 is acknowledged, not formally closed (independent verification pending) |
| Start Repomix | sanitized code-only, CI #182: artifact digest `sha256:54699b53123f433b004db192b27bb75d36cdeacbbc48c7ed85044347bf45f562`; XML SHA-256 `76c56571af83b7a72035a9c0d9e545af6f5d6398809113dc4917575b2826297f`; 1,276 of 1,379 tracked files (developer-reported; not reviewer-verified) |
| Final tested SHA | pending |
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
| W5-0 W4 follow-ups and entry | branch `w5/slice-0-w4-followups`, commit `13cd460` | pending | Delivery refused when the supplying place lacks stock; UPI QR picture per shop (migration `W5_0_UpiQrImages`); review records |
