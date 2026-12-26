# W6 manual check, 26 Dec 2026 (developer-reported)

- **Who / where:** Sreekanth (FDE engineer), developer laptop (Windows 10, PowerShell 5.1, PostgreSQL 18, Node 24.21, Chrome); server, client and database on one machine.
- **Code:** checks 1-4 on `main` after W6-4 (`1990494`); check 6 on the final W6 SHA `122d2e9912903ad42e20082e770a3556a11fe46b` (W6-5, PR #82).
- **Data:** synthetic `c4-walkthrough` demo store only (shops C1 main / C2 test with godown G2 / S3 of the entity "Synthetic B Traders"; godown G1 of C1; test customer; `EMU-20L-WHT`, `PRA001`, `PUTTI002`; files in this folder). The GSTIN `29AAAAA0000A1Z5` is a made-up test value. No customer data. Passwords typed hidden (`Read-Host -AsSecureString`); none on screen or in these files.
- **Labels:** developer-reported. A screen that shows a refusal is evidence of what the screen showed; server-side refusals are proven by the automated tests named in `../W6_CHECK_RUN.md`.

## Items

| # | Check | What was done | Result (proposed) | Evidence |
|---|---|---|---|---|
| 1 | Shop B refused for a shop-A manager (W6-0b, GAP-W5-001) | Manager granted C1 only; dashboard "All my shops" = C1. Owner copied a shop-B bill address (`/invoices/76b31342-…`); manager opened it | PASS - "Failed to load GST invoice", no bill data. Note: a "Void sale" button still showed on that page (fixed W6-5: no Void when the server says "Sale not found.") | 01, 02 |
| 2 | Second entity bills with its own GSTIN (F-84, GAP-W6-004) | Owner set a test GSTIN on Synthetic B Traders ("Edit name / GSTIN"); bill in S3 | PASS - S3 bill INV/26-27/0110 shows Synthetic B Traders / 29AAAAA0000A1Z5; C1 bill INV/26-27/0111 shows sree traders / 29ABCDE1234F1Z5. Old bills unchanged: by the automated test only (no pre-W6 bill opened). Note: one invoice number series for both entities (per-entity series = DEC-01) | 03-06 |
| - | Observation | S3 had no stock moved to it; one PRA001 sold there | Stock by place S3 = -1 ("more sold here than moved here"), whole business 96. Shortage policy is a customer rule | 07 |
| 3 | Opening import twice (W6-1a/1b, W6-01) | Files `files/customers.csv` (2), `dues.csv` (1, 500 at C1), `stock.csv` (W6CHK-01: 5 at C1, 3 at G1, unit cost 100). Dues previewed before the customers were imported | PASS - dues refused "Import the customers first"; then 2 + 1 + 2 imported (stock value 800, sree traders); second run of all three: 0 new, all "already imported"; G1 = 3, whole business 8; customer opening due 500 as of 2026-12-01, reason "Opening data import dues.csv" | 08-18 |
| 4 | Backup, daily task, receipt, restore, isolated service (W6-2, W6-02) | See `script-output/` | PASS (rehearsal on one laptop): backup with SHA-checked second copy (same C: drive); task registered (password file for this user only); `Start-ScheduledTask` LastTaskResult 0; backup recorded from its receipt; restore of the 11:23 backup into `boutiquepos_c1_restoretest`: 13 of 14 counts the same, `audit_logs` 1753 / 1754 (the backup record written after the backup); isolated service on 5299 `"status":"ready","database":"connected"`; restore test recorded -> "Latest backup restore-tested". Findings F-W6M-01..03 below | 19-21 |
| 5 | Representative performance (W6-3) | `seed-volume.mjs` (3000 items / 2000 customers) on the demo database | NOT_RUN (stopped by the developer's choice). Finding F-W6M-04 below. The import was cancelled before commit; the demo data is unchanged | - |
| 6 | Role journeys, short sample (W6-04, UX-07) | Rows below | See rows | 22-36 |

### Item 6 rows

| Row | Role | Step | Result (proposed) | Evidence |
|---|---|---|---|---|
| 1 | Cashier | Bill, receipt, reprint | PASS (print preview only) - copy 1 recorded; reprint marked "REPRINT · COPY 2" and "DUPLICATE COPY 2" | 22, 23 |
| 2 | Cashier | `/admin/staff-access` by address | PASS - "Only the owner can open this page." | 24 |
| 3 | Cashier | `/reports/sales` by address | PASS - server refused (permission banner), no figures. Note N-W6-3 | 25 |
| 4 | Manager | Estimate copied and converted | PASS - EST/26-27/0006 Converted; its source copy 0005 stays Draft | 26 |
| 5 | Manager | `/admin/backup` by address | PASS - "No access. Backup records and diagnostics are for the owner." | 27 |
| 6 | Owner | Dashboard, Business reports, DayBook | PASS | 28-30 |
| 7-8 | Owner / cashier | Switch the cashier's login off and on | NOT_RUN - **no screen exists** to switch a user off or change a role (Staff Access grants shops only). Server behaviour (F-48) by automated test only. Finding F-W6M-05. Removing the cashier's only shop grant was tried instead: the open session lost the shop's data at once and regained it when the grant was restored (notes N-W6-4) | 31-34 |
| 9 | Cashier | Counter (full screen), keyboard only | PARTIAL - bill INV/26-27/0117 completed by keys; choosing the customer from the search list needed the mouse (N-W6-5). Note N-W6-6 | 35 |
| 10 | Any | Narrow window (~350 px), POS Billing | PARTIAL - menu folds to "Menu"; usable, but the cart column is very narrow and search hints are cut (N-W6-7) | 36 |

Not done by hand and not claimed: a physical printer or scanner; the switched-off user by screen; a full AT run; operator witnesses; hold / recall, returns and exchanges in this check (tests only).

## Findings and notes

| ID | What | Disposition |
|---|---|---|
| F-W6M-01 | Restore script refused without `PGPASSWORD` although the backup task's password file existed | Fixed W6-5 (PR #82): uses the password file like the backup script. Re-walk: NOT_RUN |
| F-W6M-02 | Printed isolated-service steps failed: Production refuses the placeholder JWT secret; `dotnet run` rebuilds while the live service holds the files | Fixed W6-5: random one-time key line and `--no-build` in the printed steps. Re-walk: NOT_RUN (the manual run used the same lines by hand and worked) |
| F-W6M-03 | Script said "must answer Healthy"; the service answers `"status":"ready"`. Backup page kept "Backup script (pg_dump)" for a restore test, so the recorded restore row says "Backup script" at 11:50 (actual: restore script at 11:52 IST) | Fixed W6-5 (wording; How follows What). The recorded row is left as entered (records are not edited) |
| F-W6M-04 | 3000 items in one catalog import job did not answer within the client's 5-minute limit with the SQL console log on; other screens showed "Loading" meanwhile (one long transaction holds item and stock rows) | Seed now imports in batches (default 250, W6-5); doc: separate copy, quiet log, real shop size, big imports outside shop hours. Performance stays open (GAP-W6-005) |
| F-W6M-05 | The owner cannot switch a staff login off or change a role from the app | New GAP-W6-006 (scope decision for the Product Lead) |
| N-W6-1 | "Void sale" offered on the bill page of another shop | Fixed W6-5 (tests) |
| N-W6-2 | Support Access menu icon showed an empty box on Windows 10 | Fixed W6-5 |
| N-W6-3 | Cashier pages `/suppliers` and `/reports/sales` open by address and then say "Failed to load"; data is refused by the server | Note (screen wording), GAP-W6-007 |
| N-W6-4 | A cashier without any shop still sees the product list with Edit / Deactivate links (catalog is business-wide); server refusal of those edits not exercised here | Note, GAP-W6-007 |
| N-W6-5 | Counter: customer pick from the search list needs the mouse | Note, GAP-W6-007 |
| N-W6-6 | Counter popup after the sale shows "Retail Management Solution" as header, not the entity name / GSTIN (the GST Invoice button shows the entity) | Note, GAP-W6-007 |
| N-W6-7 | Narrow window: cramped cart column | Note, GAP-W6-007 |
