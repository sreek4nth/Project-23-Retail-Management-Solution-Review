# W5 requirement trace (23 Dec 2026)

**Governing documents:** Set 05 `W5_GitHub_Phase_Post.md` and Set 01 `08_Launch_Additions_Traceability.md`.
- Owning requirements: NR-19, NR-20, NR-21, NR-24, UX-06 and NR-22 (through the owning Part A checks).
- Owning Part A IDs: ADM-13, ADM-14, ADM-15, ADM-16, ADM-17, ADM-18, HW-06, HW-09, HW-10, HW-11, HW-14, OPS-17, OPS-18 and OPS-20.

**Code.** `main` after W5-7; the final SHA is in the completion comment. Start: `1285026` (W4 submitted). Paths are relative to `backend/` or `frontend/boutiquepos-web/src/`.

**Status words** are the developer's proposals; acceptance is the reviewer's decision. "PARTIAL (DEC-x)" means the mechanism is built and tested on synthetic data, but the customer rule is not approved.

## Customer requirements (NR / UX)

| ID | Where in code | Tests / evidence | Status (proposed) |
|---|---|---|---|
| NR-19 painter commission, return adjustment, manual payout | `Features/Commission/Commission.cs`, `Controllers/CommissionController.cs`, `Shifts/RecordCashMovement` (cash payout from the open shift), `pages/commission/PaintersPage.tsx`, `components/commission/PainterPicker.tsx` (POS) | `W5_Commission_Tests`, `PaintersPage.test`; manual items 1-5 | PARTIAL (DEC-08): mechanism done; rule not set by default |
| NR-20 scoped / combined reports tied to posted records | `Features/Reports/Business/BusinessReports.cs`, `Controllers/BusinessReportsController.cs`, `pages/businessReports/BusinessReportsPage.tsx` | `W5_BusinessReports_Tests`, `BusinessReportsPage.test`; manual items 6-9 | PARTIAL (DEC-09a): report list, ranking metric and date basis not approved. The C4 reports under `/reports/*` stay whole-tenant (not changed) |
| NR-21 printer / PDF and operator-initiated WhatsApp | `Printing/PrintInvoice/PrintInvoice_Handler.cs` (copies), `Printing/GetHistory`, `Controllers/PrintController.cs` (invoice, reprint, history, profile, test, share), `pages/receipts/ReceiptPrintPage.tsx`, `TestPrintPage.tsx`, `components/printing/*`, `pages/documents/InvoiceDocumentPage.tsx` | `W5_Print_Tests`, `W5Print.test`, `ThermalReceipt.test`; manual items 10-14 | PARTIAL (DEC-09, HW): physical device not qualified; message content not approved |
| NR-24 bounded import / export without interrupting billing | `Features/Bulk/BulkJobs.cs`, `Controllers/BulkJobsController.cs`, `CatalogImportController.cs`, `CatalogExportController.cs`, `Catalog/Export/ExportMasterCsv_Handler.cs`, `pages/bulk/BulkJobsPage.tsx`, `pages/catalog/CatalogImportPage.tsx` | `W5_BulkJobs_Tests`, `BulkJobsPage.test`, `CatalogImportPage.test`; manual items 15-18 | PARTIAL: billing timing not recorded; volume limits wait for DEC-10 |
| UX-06 launch workspaces, owner dashboard, commission, reports, outputs | `components/dashboard/OwnerDashboard.tsx`, `pages/DashboardPage.tsx`, `services/roleLabel.ts`, `pages/LoginPage.tsx`, W5 pages | `OwnerDashboard.test`, `DashboardPage.roles.test`, `branding.test`; manual items 19-22 | PASS with limits (design probes only) |
| NR-22 continuity through the owning Part A checks | `Features/Admin/BackupAndDiagnostics.cs`, `Controllers/AdminOperationsController.cs`, `pages/admin/BackupDiagnosticsPage.tsx`, `Backup-BoutiquePOS.ps1`, `Restore-BoutiquePOS.ps1` | `W5_AdminOps_Tests`, `BackupDiagnosticsPage.test`; manual items 23-27 | PARTIAL (DEC-10): evidence recording and diagnostics done; no approved policy or managed platform |

## Launch additions owned by W5

| ID | Where in code | Tests / evidence | Status (proposed) |
|---|---|---|---|
| ADM-13 Commission settings | rule versions (owner only, from now, none by default) in `Commission.cs` | `W5_Commission_Tests` | PARTIAL (DEC-08) |
| ADM-14 Printing settings | `print.default_format`, `print.receipt_width` (counter > shop > entity > group), `print.reprint_reason_required` (shop, default off), `receipt.footer_text` (existing) | `W5_Print_Tests` | PARTIAL (DEC-09): defaults keep today's behaviour |
| ADM-15 Communication settings | Share text built by the server (invoice number, date, seller, total) and the bill's 10-digit mobile; no settings for message content | `W5_Print_Tests` | PARTIAL (DEC-09): message wording and settings not approved, so none added |
| ADM-16 Report settings | Report scope, range and ranking are choices on the report screen; no stored report settings | `W5_BusinessReports_Tests` | PARTIAL (DEC-09a): no report setting added without an approved report list |
| ADM-17 Import/export settings | `bulk.max_import_rows` (group, default 5000) | `W5_BulkJobs_Tests` | Done (limit value not approved, DEC-10) |
| ADM-18 Backup settings | `backup.frequency` (default `not_set`), `backup.retention_days` (default 0) | `W5_AdminOps_Tests` | PARTIAL (DEC-10): "not set" by default; nothing called overdue |
| HW-06 Counter print profiles | profile resolution counter > shop > entity > group (`GetPrintProfile`) | `W5_Print_Tests` (counter of the open shift wins) | Done on synthetic settings; device not qualified |
| HW-09 Paper size, layout, alignment | `print.receipt_width` 58 / 80 mm, A4 document; test page with a border check | `W5Print.test`; manual item 14 | PARTIAL: real paper and alignment not qualified (HW) |
| HW-10 Test printing without financial transactions | `TestPrint` (audit line only) | `W5_Print_Tests`; manual item 14 | Done |
| HW-11 Safe reprinting after printer failure | numbered copies of the same invoice; same request recorded once; two first prints give one Original | `W5_Print_Tests`; manual items 10-12 | Done on the browser path; physical failure not exercised (HW) |
| HW-14 Barcode labels (conditional) | not built | - | NOT BUILT: labels not confirmed (gate explicit) |
| OPS-17 Import/export status and failed records | bulk job receipts, rejection log, safe CSV | `W5_BulkJobs_Tests`; manual items 16-17 | Done |
| OPS-18 Backup success, failure, recovery verification | backup and restore-test records; status from records only | `W5_AdminOps_Tests`; manual items 23-25 | PARTIAL (DEC-10): owner-recorded evidence, not a managed platform |
| OPS-20 Diagnostic export with sensitive data removed | `ExportDiagnostics` with the redactor; refusals audited | `W5_AdminOps_Tests`; manual items 26-27 | Done |

## W4 review carry-overs done in W5-0

| Item | Where | Tests | Status |
|---|---|---|---|
| Delivery from a place without stock refused (DEC-07i default, GAP-W4-006) | `Features/Deliveries/Deliveries.cs` | `W4_Deliveries_Tests` (negative test) | Done |
| Bank-issued static UPI QR picture per shop (GAP-W4-001) | `Features/Payments/UpiQr.cs`, `Controllers/UpiQrController.cs`, `components/payments/UpiQrPanel.tsx`, `PaymentCapturePanel.tsx` | `W5_UpiQr_Tests`, `UpiQrPanel.test` | Done; qualify at payment qualification |
