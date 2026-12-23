# W5 manual check - 23 Dec 2026 (screenshots)

Project 23 Retail Management Solution, W5 completion evidence.
App tested: `main` at `d6d35f2` (PR #63, CI #203), the last W5 feature merge. Problems found in this check were fixed in W5-7 (branch `w5-7-fixes`; PR, merge and CI are recorded in `w5/W5_ENTRY_RECORD.md` and the completion comment). The backup and restore steps (items 23-25) were run with the W5-7 scripts, because the W5-6 scripts could not find PostgreSQL 18 on the laptop (finding F-06). Items 23-27 were done after the first W5-7 fix files were placed in the working copy; of those files only the two scripts are used in these items (the backup page and diagnostics are as merged in W5-6).

Environment: developer laptop (Windows 10, PowerShell 5.1, local PostgreSQL 18, database `boutiquepos_c1`), app started from `main`. Synthetic data only: demo logins from `docs/c4` (`*.test` accounts, store `c4-walkthrough`), entities "sree traders" (shops C1, C2) and "Synthetic B Traders" (shop S3), painter "painter ravi", supplier "Synthetic Paint Distributors", customer "test customer", references `UPI-SYN-*`, import file `W5_check_import_v2.csv` (items `SYN-W5-*`).
No password was typed on screen. The database password was put into the PowerShell session from the developer's local user-secrets without being displayed. One screenshot that showed part of a local secret was not kept. The copied share text was pasted into a chat box and not sent; the screenshot is cropped to the text box.
Evidence label: **developer-reported** (manual check by the FDE engineer, guided step by step).

Records made in the check: bill `INV/26-27/0017` (painter ravi, taxable 7,200, GST 1,296, total 8,496), its partial return (1 unit, taxable 2,400), painter payout 50 (`UPI-SYN-01`), reprint copy 2 of `INV/26-27/0016`, import job `f4294f3a`, a manager export job, backup `boutiquepos_backup_20261223_192303.sql` (SHA-256 `e46a4a1624235ebf5b1a6a2a3a31de03ccf68fdd849c20757b2d4f42dbb38a42`) and its restore test into `boutiquepos_c1_restoretest`.

## Results

| # | Check | Steps | Result |
|---|---|---|---|
| 1 | W5-01 | Owner adds a painter; no rule set. | **PASS.** "No commission is earned until the owner sets one." |
| 2 | W5-01 / W5-06 | Rule saved as version 1 (2% of the total with GST, chosen by mistake), then version 2 (2% of the value before GST). | **PASS.** Each rule is a new version "from now"; earlier versions kept. Synthetic rule, not customer policy (DEC-08). |
| 3 | W5-01 | Bill with the painter selected; statement. | **PASS.** `INV/26-27/0017`, taxable 7,200: earned 144.00 = 2% x 7,200 at rule v2; the statement shows the rule version and the base. The bill was made by the owner, not the cashier. |
| 4 | W5-01 | Partial return of 1 unit (taxable 2,400). | **PASS.** "Taken back: return, v2, -48.00" (2% x 2,400, rule of the original bill); balance 96.00. |
| 5 | W5-01 | Payout 50 by UPI with a reference; then 100 (more than the balance). | **PASS.** Paid 50, balance 46.00; 100 refused ("no advance"). The same-operation-ID retry was not repeated by hand (automated test). |
| 6 | W5-02 | Business Reports, whole group, 01-23 Dec; compared with the C4 Sales Report. | **PASS.** 17 bills, sales 1,69,154.00, GST 17,157.05 = C4 report; returns 3,416.95 before GST (4,032 with GST in C4); net 1,48,580.00; purchases 3 bills 3,672.00; stock now by brand. Shops and date basis shown. |
| 7 | W5-02 | Shop C1, then Shop C2. | **PASS, with finding F-02.** C1 has all 17 bills; C2 shows 0 and "No posted records". First try: after changing the scope without pressing Show, the whole-group figures stayed on screen (F-02; fixed in W5-7 and covered by a new automated test, not re-run by hand). |
| 8 | W5-02 | By brand; open the bills behind a figure; open one bill. | **PASS.** colormax 16 bills + tst brand 2 bills = 17 bills (a bill with both brands counted once), net 1,48,580.00 = Summary; drill-down lists the posted bills; `INV/26-27/0017` opens. |
| 9 | W5-02 | Manager opens Business Reports. | **PASS.** "Shops: C2 - Only the shops you are granted are included." |
| 10 | W5-03 | Print `INV/26-27/0016`. | **PASS.** "not printed yet: this will be the original"; printed through the browser dialog. |
| 11 | W5-03 / W5-06 | Print the same invoice again. | **PASS.** "this will be reprint copy 2"; receipt marked REPRINT - COPY 2 / DUPLICATE COPY 2; same invoice number. |
| 12 | W5-03 / W5-06 | Print history. | **PASS.** Original copy 1 and Reprint copy 2 with the reason. A preview alone records nothing (only copy 1 was listed until copy 2 was printed). |
| 13 | W5-03 | Copy the share text. | **PASS, with finding F-03.** "Text copied"; text = invoice number, date, seller, total. The Copy text button was blank but worked (F-03; fixed in W5-7, not re-run by hand). WhatsApp share was not pressed (no real number used). |
| 14 | W5-06 | Test print, thermal and A4. | **PASS.** "TEST PRINT - NOT A BILL", recorded as a test only, no invoice. A4 page said "Paper: 80mm" (F-04). |
| 15 | W5-04 | Import preview of a file with a duplicate SKU, a missing name and a formula-like code without a price. | **PASS.** 2 valid, 1 duplicate in file, 2 invalid, each with its reason. The first file (developer's mistake: no brand) was fully refused with reasons. SKU/code not shown in the preview (F-05, older C3 screen). |
| 16 | W5-04 | Commit. | **PASS.** 2 imported, 3 skipped, 0 conflicts; job `f4294f3a`, 290 ms, "3 row(s) not imported". |
| 17 | W5-04 | Jobs list and rejection log; download the log. | **PASS.** Completed job by the owner; 3 rows with reasons; in the CSV the code is written `'=SYN-W5-05` (formula neutralised). |
| 18 | W5-04 | Manager exports the catalog. | **PASS.** cost_price empty on every row; job "Stock of shops C2; cost left out". |
| 19 | W5-05 | Owner dashboard, all shops. | **PASS.** Scope line, posted records only; today and month figures equal Business Reports. Manager dashboard: C2 only, empty state. |
| 20 | W5-05 | This shop, then Open report. | **PASS.** Business Reports opens for Shop C1, today, and loads by itself. |
| 21 | W5-05 | Narrow window. | **PASS.** Menu button, cards two per line; report table scrolls sideways. |
| 22 | W5-05 | Log out. | **PASS.** Placeholders `your-store-id` / `name@example.com`, title "Retail Management Solution". |
| 23 | W5-07 | Backup script. | **PASS with the W5-7 script.** 17,019,717 bytes, SHA-256 printed. The W5-6 script had the PostgreSQL 16 path fixed (F-06); the fixed script was used for items 23 and 25. |
| 24 | W5-07 | Record the backup. | **PASS.** "Backups recorded (no approved policy)", "Recovery not verified", policy "Not set" (DEC-10). Time entered as 19:31; the script ran at 19:23 IST (13:53 UTC); size and SHA-256 match. |
| 25 | W5-07 | Restore into a separate test database; record the restore test. | **PASS, with finding F-07.** Restore complete into `boutiquepos_c1_restoretest`, same SHA-256, 1974 bills, 79 migrations (counted by hand: the script's count failed on PowerShell 5.1, F-07; fixed afterwards, not re-run); "Latest backup restore-tested". |
| 26 | W5-07 | Diagnostic file (owner). | **PASS.** Versions, 79 migrations / 0 pending, counts, failure codes only; no names, e-mails, phones, GSTINs or secrets. |
| 27 | W5-07 | Manager opens the backup page. | **PASS.** "No access. Backup records and diagnostics are for the owner." |

## Not done by hand (stated, not passed)

| Item | Why | Where it is covered instead |
|---|---|---|
| Physical receipt printer and paper | No approved device on the laptop; prints went to the browser dialog / Save as PDF only. | HW qualification with the actual device (DEC-09). |
| WhatsApp share to a phone | Not pressed, to avoid a real number. Copy text only. | `W5_Print_Tests` (text and the bill's mobile built; only "share opened" recorded). |
| Wrong or denied document; interrupted share | Not done by hand. | `W5_Print_Tests` (another shop's cashier refused, nothing recorded). |
| Payout retried with the same operation ID | Not done by hand. | `W5_Commission_Tests` (same key pays once; a different request with the key refused). |
| Import or export while a sale is posted; billing timing | Not measured by hand. | `W5_BulkJobs_Tests` (second job refused at once while a job runs; a sale is still saved). No timing figure recorded. |
| Cashier view of reports and backup | Not repeated by hand in W5. | `W5_BusinessReports_Tests`, `BusinessReportsPage.test`, `DashboardPage.roles.test`, `W5_AdminOps_Tests`. |
| Labels | Not built: label printing is not confirmed by the customer. | Label gate stays closed (DEC-09). |

## Findings and fixes (W5-7, branch `w5-7-fixes`)

| # | Item | Finding | Fix in W5-7 |
|---|---|---|---|
| F-01 | 6-8 | Business Reports tab names almost invisible (white text on a light background). | Tabs have a dark text colour and an underline on the selected tab. |
| F-02 | 7 | After changing the scope, shop, dates or grouping, the old figures stayed on screen until Show was pressed. | The shown report is cleared when any choice changes. New test in `BusinessReportsPage.test`. |
| F-03 | 12-13 | The "Copy text" share button was blank (white text on white). | Dark text colour. |
| F-04 | 14 | A4 test print said "Paper: 80mm". | Shows "Paper: A4" for the A4 format. |
| F-05 | 15 | Import preview showed "-" for SKU and product code (older C3 screen: the preview result has no SKU). | The preview shows the SKU and code from the parsed file row (screen only, no API change). |
| F-06 | 23 | Backup and restore scripts had the PostgreSQL 16 path fixed; they failed on PostgreSQL 18. | Scripts find any installed version (or `-PgBin`). The restore script now refuses a target database whose name does not contain `restoretest`, so it can never drop the live database. |
| F-07 | 25 | The restore script's migration count failed on Windows PowerShell 5.1 (the quotes around `__EFMigrationsHistory` were removed). | The SQL goes to `psql` on standard input. |
| F-08 | 24 | Pasting the script line "SHA-256: ..." into the backup form cut the value at 64 characters (the server would refuse it). | The form removes a leading "SHA-256" label; the box is longer. The server still checks 64 hex characters. |

Recorded, not changed (for the reviewer):
- N-1: the safe CSV export writes negative stock as `'-1` (a leading minus is treated as formula-like), so a spreadsheet shows it as text.
- N-2: export file names use UTC time (`...-133720.csv` for 19:07 IST).
- N-3: a manager sees the owner's whole-catalog import job in the jobs list (no cost or stock figures in it).
- N-4: the diagnostic file writes the `+` in the version as `\u002B` (JSON escaping); harmless.
- N-5: for a manager the report scope is labelled "Whole group" with the note "Only the shops you are granted are included" and the shop list (C2).
- N-6: in the drill-down, bills made before shops were set up show the shop as "main".

## CI

CI #203 on `main` (commit `d6d35f281ce311213f4c9090d88d2bf1b49e861d`, merge of PR #63, W5-6), as read by the developer from the run page: backend 728/728 passed, 79 migrations applied; frontend 345 tests, 0 failures; Repomix XML SHA-256 `81775eb621d4382f32c5298af838795be720b6f28c3b66b04fbfc0e110c42550`, included 1336 of 1439 tracked files. The artifact digest is the zip artifact's checksum, not a Git commit SHA. Not independently re-verified by the reviewer.
CI #206 on `main` (commit `acbf4062473093cf002502848358eaca5daa4d7e`, merge of PR #64, W5-7), final tested SHA: backend 728/728 passed, 79 migrations; frontend 346 tests, 0 failures; Repomix XML SHA-256 `d63544c1d1163cfe5df83bc99fd7928076b53b62bcb0722aea89a89a97bf0c1e`, included 1336 of 1439 tracked; artifact digest `sha256:2e794d3d19b5aad16f030cbe61a33be6be1205813aa5c00c6774e21cd0d56573` (as pasted by the developer). Read from the run page; not independently re-verified.
Laptop run of the W5-7 fixes before the PR: `npx tsc -b` no errors; `npx vitest run` 88 files, 346 tests passed. No backend change in W5-7.

## Screenshots (`screenshots/`, also in `W5_Manual_Check_Evidence_2026-12-23.pdf`)

| File | Check | What it shows |
|---|---|---|
| 00a-ci-206-main-acbf406.png | CI | CI run #206 on main (merge of PR #64, W5-7, commit acbf406): all four jobs green, 4 artifacts. |
| 00b-ci-206-counts.png | CI | CI #206 summary: backend 728/728 passed, 79 migrations applied; frontend tests 346, failures 0. |
| 01-w5-01-painter-added-no-rule.png | W5-01 | Owner adds "painter ravi": "No rule set. No commission is earned until the owner sets one." Balance 0, 0 bills. |
| 02-w5-01-rule-version-1.png | W5-01 / W5-06 | Rule version 1 saved from now: "Percent of the bill total with GST - 2%" (SYNTHETIC, not customer policy, DEC-08). |
| 03-w5-01-rule-version-2.png | W5-01 / W5-06 | Rule version 2 saved from now: "Percent of the bill value before GST - 2%"; "Earlier versions" kept. Rules are replaced, never edited or back-dated. |
| 04-w5-01-pos-painter-selected.png | W5-01 | POS at C1: Painter "painter ravi" chosen before the sale. |
| 05-w5-01-bill-0017.png | W5-01 | Bill INV/26-27/0017: emulsion 20L x 3, taxable 7,200 + GST 1,296 = 8,496 (made by the owner). |
| 06-w5-01-earned-144.png | W5-01 | Painters list: 1 bill, earned 144.00 (2% x 7,200 at rule v2), balance 144.00. |
| 07-w5-01-statement-earned.png | W5-01 | Statement: "Earned on bill INV/26-27/0017, rule v2, on 7,200.00, 144.00". Payout form: never more than the balance, nothing paid automatically. |
| 08-w5-01-return-taken-back.png | W5-01 | Return of 1 x emulsion (taxable 2,400): "Taken back: return, v2, -48.00"; balance 96.00. |
| 09-w5-01-payout-upi-50.png | W5-01 | Manual payout 50 by UPI, reference UPI-SYN-01: "Paid. Balance now 46.00." |
| 10-w5-01-overpay-refused.png | W5-01 | Payout 100 (UPI-SYN-02) refused: "The painter's balance is 46.00. A payout cannot be more than that (no advance)." |
| 11-w5-02-c4-sales-report-crosscheck.png | W5-02 | Existing C4 Sales Report, 01-23 Dec: 17 invoices, gross 1,69,154.00, tax 17,157.05, 2 returns 4,032.00 (whole tenant). Used to cross-check the W5 report. |
| 12-w5-02-summary-whole-group.png | W5-02 | Business Reports, whole group (C1 main, C2, S3), 01-23 Dec, date basis shown: 17 bills, sales 1,69,154.00, GST 17,157.05, 2 returns 3,416.95 before GST, net 1,48,580.00, 3 purchase bills 3,672.00. |
| 13-w5-02-purchases-whole-group.png | W5-02 | Purchases tab, whole group: Synthetic Paint Distributors, 3 bills, 3,200 + 432 = 3,672 (by the supplier's bill date). |
| 14-w5-02-stock-now-brand.png | W5-02 | Stock now by brand, whole group: colormax, 8 items, 434 units, 2 below zero, value at today's average cost (not historical). |
| 15-w5-02-finding-stale-figures.png | W5-02 finding F-02 | FINDING F-02: scope changed to Shop C1 before pressing Show - the whole-group figures stayed on screen under the new choice. Fixed in W5-7. |
| 16-w5-02-summary-shop-c1.png | W5-02 | Shop C1 (main): all 17 bills (all test bills were made at C1); bills from before shops count in the main shop. |
| 17-w5-02-summary-shop-c2-zero.png | W5-02 | Shop C2: 0 bills, "No posted records in this period." The shop filter works. |
| 18-w5-02-by-brand.png | W5-02 | By brand: colormax 16 bills, net 1,46,700.00, margin 22.05%; tst brand 2 bills, net 1,880.00, margin -5.53%; total 17 bills (a bill with both brands counted once), net 1,48,580.00 = Summary. |
| 19-w5-02-drilldown-bills.png | W5-02 | Drill-down "Bills with this brand - 16 document(s)", posted bills by invoice date, voided left out; INV/26-27/0017 first. "main" = bills made before shops were set up. |
| 20-w5-02-drilldown-invoice.png | W5-02 | The drill-down opens GST invoice INV/26-27/0017: taxable 7,200, CGST 648 + SGST 648, 8,496. |
| 21-w5-02-manager-granted-shops.png | W5-02 | Manager: scope "Shops: C2" with "Only the shops you are granted are included."; 0 records. |
| 22-w5-03-print-original.png | W5-03 | INV/26-27/0016 print page: "not printed yet: this will be the original"; nothing recorded on opening. |
| 23-w5-03-reprint-copy-2.png | W5-03 / W5-06 | After printing: "printed 1 time(s): this will be reprint copy 2"; receipt marked "*** REPRINT - COPY 2 ***" and "DUPLICATE COPY 2". Same invoice number. |
| 24-w5-03-history-copy1-finding.png | W5-03 finding F-03 | Print History after copy 1 was printed and copy 2 only previewed: Original copy 1 only (a preview records nothing). FINDING F-03: the "Copy text" button is blank (white text on white). Fixed in W5-7. |
| 25-w5-03-print-history.png | W5-03 / W5-06 | Print History: Reprint copy 2 (reason "nothing") and Original copy 1, thermal, by Walkthrough Owner. |
| 26-w5-03-copy-text.png | W5-03 | "Text copied. Paste it where you want to send it." Note: "You send it yourself; nothing is sent by the system." |
| 27-w5-03-copied-text.png | W5-03 | The copied text pasted (not sent): "Invoice INV/26-27/0016 dated 23-12-2026 from sree traders. Total: Rs 2832.00. Thank you." Cropped to the text box; the chat is not shown. |
| 28-w5-06-test-print-dialog.png | W5-06 | Test print (thermal) in the browser print dialog: "TEST PRINT - NOT A BILL", 0.00. |
| 29-w5-06-test-print-recorded.png | W5-06 | Test print thermal: "recorded at 6:56:10 pm for C1 - main shop" (audit only, no invoice). |
| 30-w5-06-test-print-a4.png | W5-06 finding F-04 | Test print A4: "TEST PRINT - NOT A BILL" with a border check. FINDING F-04: label said "Paper: 80mm" for A4. Fixed in W5-7. |
| 31-w5-04-preview-first-file.png | W5-04 | First check file (developer's mistake: no brand, placeholder category): all 5 rows refused with reasons; duplicate SKU, missing name and missing price still found; commit offers 0 rows. |
| 32-w5-04-preview.png | W5-04 finding F-05 | Corrected file W5_check_import_v2.csv: 2 valid, row 3 DuplicateInFile (SYN-W5-02), row 4 product_name required, row 5 selling_price required. FINDING F-05: SKU/code columns show "-" in the preview. Fixed in W5-7. |
| 33-w5-04-commit-receipt.png | W5-04 | Commit: 2 imported, 0 already imported, 3 skipped invalid, 0 conflicts. "Job f4294f3a - 290 ms - 3 row(s) not imported". |
| 34-w5-04-jobs-list.png | W5-04 | Import / export jobs: Catalog import, W5_check_import_v2.csv, Completed, Walkthrough Owner, 5 rows, 0.3 s. "One job runs at a time; billing is not blocked by a job." |
| 35-w5-04-rejection-log.png | W5-04 | Rejection log: rows 3, 4, 5 with SKU, product code and reason. |
| 36-w5-04-rejection-csv.png | W5-04 | Downloaded rejection CSV: the formula-like code is written '=SYN-W5-05 (neutralised for spreadsheets). |
| 37-w5-04-manager-export-no-cost.png | W5-04 | Manager export CSV: cost_price empty on every row; the 2 imported items included. Negative stock written '-1 (formula guard). |
| 38-w5-04-manager-export-job.png | W5-04 | Jobs as manager: Catalog export, 5 exported, 0.2 s, "Stock of shops C2; cost left out". |
| 39-w5-05-owner-dashboard.png | W5-05 | Owner dashboard, All my shops: "Whole group - shops: C1, C2, S3 - posted records only - date basis". Today 9,600 / returns 3,416.95 / net 6,183.05; month 1,51,996.95 (17 bills), purchases 3,672 - same as Business Reports. |
| 40-w5-05-manager-dashboard.png | W5-05 | Manager dashboard: "shops: C2 (only the shops you are granted)", zero figures, empty-state text. |
| 41-w5-05-dashboard-drilldown.png | W5-05 | This shop (C1) -> Open report: Business Reports opens for Shop C1, 23 Dec and loads by itself (9,600, 2 bills). |
| 42-w5-05-narrow-dashboard.png | W5-05 | Narrow window: Menu button, cards two per line, text wraps. |
| 43-w5-05-narrow-reports.png | W5-05 | Narrow window, Business Reports: the form wraps, the table scrolls sideways. |
| 44-w5-05-login-placeholders.png | W5-05 | Login page: placeholders "your-store-id" and "name@example.com"; title "Retail Management Solution". |
| 45-w5-07-backup-recorded.png | W5-07 | Backup recorded (17019717 bytes, e46a4a1624235ebf...): "Backups recorded (no approved policy)", "Recovery not verified", policy "Not set" (DEC-10), nothing called overdue. Time entered 19:31 IST; the script ran 19:23 IST (13:53 UTC) - entry difference, size and SHA-256 match. |
| 46-w5-07-restore-script.png | W5-07 finding F-07 | Restore into the separate copy boutiquepos_c1_restoretest: complete; SHA-256 e46a4a16...; 1974 bills. FINDING F-07: migration count failed on Windows PowerShell 5.1 (quotes removed); 79 confirmed by hand. Fixed in W5-7. |
| 47-w5-07-restore-recorded.png | W5-07 | Restore test recorded against the backup e46a4a...: "Latest backup restore-tested", note "copy boutiquepos_c1_restoretest, 1974 bills, 79 migrations". |
| 48-w5-07-diagnostics.png | W5-07 | Diagnostic file (owner): version, .NET 10.0.12, database reachable, 79 migrations, 0 pending; counts only; failures as codes (payout_more_than_balance). No names, e-mails, phones, GSTINs or secrets. |
| 49-w5-07-manager-refused.png | W5-07 | Manager opens /admin/backup: "No access. Backup records and diagnostics are for the owner." |

Also in this folder: `backup-script-output.txt` and `restore-script-output.txt` (the lines printed by the scripts; no password).
