# W6 requirement trace (26 Dec 2026)

**Governing documents:** Set 05 `W6_GitHub_Phase_Post.md`, Set 02 `phase-feeders/W6_Implementation_Feeder.md`, Set 01 `08_Launch_Additions_Traceability.md`, Set 04 `06_Customer_Acceptance_AT01_AT10.md` and `08_Release_Readiness_Checklist.md`.
- Requirements: NR-22, NR-23, NR-24, NR-25, UX-07, NR-09, NR-21. Part A: CTL-14.

**Code.** Start `99ad217` (W5.1 final). Final tested SHA `122d2e9912903ad42e20082e770a3556a11fe46b` (PR #82). 81 files changed between them (most lines are the EF model snapshot of migration 81). Paths are relative to `backend/BoutiquePOS.` or `frontend/boutiquepos-web/src/`.

**Status words** are the developer's proposals; acceptance is the reviewer's decision. The mapping is the developer's.

| Requirement / ID | What W6 delivered (where in code) | Tests / evidence | Status (proposed) |
|---|---|---|---|
| NR-22 cloud staging, privacy, backup / restore, failure, performance | `Backup-BoutiquePOS.ps1` (second copy, retention, receipt), `Register-BackupTask.ps1`, `Restore-BoutiquePOS.ps1` (isolated copy, counts, service steps), `components/dashboard/BackupWarning.tsx`, `pages/admin/BackupDiagnosticsPage.tsx`; `scripts/load/*`; F-48 session check (`Infrastructure/Identity/JwtService.cs`, `Infrastructure/MultiTenancy/TenantResolverMiddleware.cs`, migration 81 `W6_0a_UserSessionVersion`) | `BackupWarning.test.tsx`, `BackupDiagnosticsPage.test.tsx`, `W6_0a_Security_HttpTests`; manual item 4 | PARTIAL - cloud staging not approved and not used; backup policy and targets DEC-10; performance NOT_RUN |
| NR-23 approved data migration, entity reconciliation | `Application/Features/OpeningData/OpeningImport.cs`, `OpeningStock.cs`, `API/Controllers/OpeningImportController.cs`, `pages/openingImport/*` | `W6_1a_OpeningImport_Tests`, `W6_1b_OpeningStock_Tests`, `OpeningImportPage.test.tsx`, `openingImportCsv.test.ts`; manual item 3 | PARTIAL - tool proven on synthetic files; real Xenia data and accountant approval BLOCKED (DEC-10) |
| NR-24 production-representative bulk operations | Opening import with bulk lock and rejection log; seed in batches (`scripts/load/seed-volume.mjs`) | W6-1a tests; F-W6M-04 | PARTIAL - representative volume NOT_RUN; one-job 3000-item import too slow on the laptop (finding) |
| NR-25 customer acceptance, inherited and new blockers | W6-0a, W6-0b, F-84 corrections; `scripts/acceptance/at-map.json`, `at-component-report.py`, CI step; `docs/w6/Acceptance_W6-4.md`, `Release_Gates_W6.md` | CI `at-component.md` per run; cross-track tests | PARTIAL - blockers corrected (verification pending); every AT row NOT_RUN as acceptance; AT-10 BLOCKED |
| UX-07 cumulative interface in UAT | Role journeys sheet; W6-5 screen fixes (`pages/gst/GstInvoicePage.tsx`, `components/Sidebar.tsx`) | `GstInvoicePage.w65.test.tsx`; manual item 6 | PARTIAL - short sample 6 PASS / 2 PARTIAL / 2 NOT_RUN; operator witnesses needed |
| NR-09 convert estimate, post invoice, tenders | Unchanged in W6 apart from invoice identity per entity (`Common/Billing/InvoiceIdentity.cs`, `SalePostingService`, `Estimates.cs`) | `W6_F84_InvoiceIdentity_Tests`; manual items 2 and 6 row 4 | PARTIAL - per-entity series DEC-01 |
| NR-21 output, reprint, sharing | Unchanged; reprint marking re-walked | manual item 6 row 1 (preview only) | PARTIAL - physical printer BLOCKED (GAP-W5-003, GAP-W5.1-001) |
| CTL-14 statutory qualification | Entity GSTIN on invoices; gate G-11 | F-84 tests | BLOCKED - owner / accountant applicability decision |
| W6-01 .. W6-05, performance | See `W6_CHECK_RUN.md` | | PARTIAL / PARTIAL / PARTIAL / PARTIAL / BLOCKED / NOT_RUN |
