# W5.1 manual check - 24 Dec 2026 (screenshots)

Project 23 Retail Management Solution, W5.1 completion evidence.

**App tested.** `main` at `2f4809f` (PR #71, W5.1-2a) plus the working-copy fixes of branch `w5-1-4` as they were made during the check (load script fix `cb9dcdd`, counter dialog colours `c707630`, return detail `7dde344`). These were merged as PR #72 (`9e404b6`, CI #231). The device profile fix found in item 15 was made after the check as W5.1-5 (PR #73, `99ad217`) and re-walked in item 17. The final tested SHA is `99ad2175b3574e46ea29d8785c3a65eafb8e1724`.

**Environment.** Developer laptop: Windows 10, PowerShell 5.1, local PostgreSQL 18 (database `boutiquepos_c1`), Chrome with the OS in dark mode, Node 24.21, .NET 10. API, browser and load script ran on the same laptop.

**Data.** Synthetic only. Demo store `c4-walkthrough` (entity "sree traders", shops C1 / C2; counter `sree`), demo logins `*.test`, customer "test customer", items `EMU-20L-WHT` (emulsion 20L) and `PRA001` (PRACTICE Paint), load bills with references `UPI-SYN-LOAD-*` (operator "Load test"). The dashboard figures of 24 Dec include 86 synthetic load bills.

**Devices.** No Nandu scanner or dot-matrix printer was available. The keyboard (typing and paste) stood in for the scanner; the browser print preview stood in for the printer. **None of these items qualifies a device** (W5.1-02 physical part is BLOCKED).

**Secrets.** No password was shown in a screenshot. The database password was read with `Read-Host -AsSecureString` and removed from the session after use. (Earlier in the session a password was typed visibly into a normal prompt; it is not in any file here and the developer was asked to change it if it is a real one.)

Evidence label: **developer-reported** (manual check by the FDE engineer, guided step by step).

## Records made

Bills `INV/26-27/0104` (cash, 2 x EMU-20L-WHT, 5,664) and `INV/26-27/0105` (credit, 2 x PRA001, 2,400, test customer); two returns of 1 x PRA001 on `0105`; credit limit of the test customer raised to 10,000 (owner request, manager approval); 86 load bills (`UPI-SYN-LOAD-*`); scanner profile "test scanner" (versions 1-3) with one recorded test; backup `boutiquepos_backup_20261224_160353.sql` and its restore test into `boutiquepos_c1_restoretest`.

## Results

| # | Check | Steps | Result |
|---|---|---|---|
| 00 | W5.1-01 | Cashier opens `/counter` (full screen) on an open shift. | **PASS.** Dense grid, payable bar and key bar visible. |
| 01 | W5.1-01 / F-69 | Scan `EMU-20L-WHT` twice (keyboard). | **PASS.** One line, quantity 2, 5,664; "Added" each time. |
| 02 | W5.1-01 | Scan unknown code `NOPE-123`. | **PASS.** Nothing added; the code is put in the item search; focus stays in the scan box. |
| 03 | W5.1-01 | F8 payment dialog. | **FINDING F-W51-01, fixed.** With the OS in dark mode the quick-payment and back buttons had white text on white (looked empty). Fixed (`c707630`) and re-walked: buttons readable (`03a_payment_buttons_fixed`). |
| 04 | W5.1-01 / F-68 | Full cash, F9; with the "Bill saved" window open press F9 again. | **PASS.** `INV/26-27/0104` saved once; the second F9 made no second bill (developer confirmed in the previous bills list, item 05). |
| 05 | W5.1-01 | F3 previous bills. | **PASS.** Lists `0104` only. |
| 06 | F-47 | Test customer: limit 1,000, owed 3,164 (06a); limit raised to 10,000 by request + approval (06b); credit sale 2 x PRA001 = 2,400 (`0105`, 06c). | **PASS.** Exposure 5,564 after the sale. |
| 07 | F-47 | Return 1 x PRA001 of `0105` (07a, 07b); second return with the summary shown before confirming (07); detail after the fix (07c, 07d). | **PASS, with finding F-W51-02 (fixed).** Summary: "Lowers the dues on this bill 1,200.00, Money to pay back 0.00". The first return detail said "Refundable amount 1,200.00 ... Record a refund below" although nothing was to be paid back (07b). Fixed in `7dde344`: detail shows goods value 1,200, dues lowered 1,200, money to pay back 0.00 and "no money is paid back" (07c, 07d). Labels "Refundable amount" / "Total Refundable" above the breakdown changed in W5.1-5 (not re-walked by hand; covered by tests). |
| 08 | F-47 | Customer card after each return. | **PASS.** Exposure 4,364 after the first return (08), 3,164 after the second (08b) = the value before the credit sale. No cash out. |
| 09 | W5.1-03 | Admin centre: find a record by operation ID; open the record. | **PASS.** Return, Posted, tries 1, `INV/26-27/0105`, "Saved. Open the record; do not enter it again."; "Open the record" opens that return (09b). Operation status list (09c). |
| 10 | W5.1-03 | Needs attention (24 h). | **PASS.** Failed 2, still running 0, not recorded 0. The 2 failed are CommissionPayout refusals of 23 Dec (`payout_more_than_balance`, nothing posted) from the W5 check (10b). |
| 11 | W5.1-03 | Posting times on the server (24 h) and counter times in this browser. | **RECORDED (no target).** Server: Sale 89 attempts / 89 saved / 5 retried, p50 148 ms, p95 3.16 s, slowest 4.94 s (includes the load runs); Return 3, p50 1.12 s, p95 4.01 s (3 samples only). Counter (this browser): item lookup 15, p50 46 ms, p95 502 ms; scan to cart 7 (2 "failed" = scans that added nothing; one was the `NOPE-123` test, the other reason was not stored), p50 24 ms, p95 143 ms; bill posting 2, p50 655 ms, p95 762 ms. No approved target (GAP-W5-002, DEC-10). |
| 12 | W5.1-02 (software) | Add scanner profile: shop C1, counter `sree`, prefix `]C1`, Enter, repeat window 1000 ms (a person cannot repeat within 80 ms). | **PASS.** Saved as v1, "not tested". |
| 13 | W5.1-02 (software) | Scanner test page: paste `]C1EMU-20L-WHT` + Enter, twice within 1 s, then once after 2 s (lookup on). | **PASS.** Prefix removed (`EMU-20L-WHT`); second read within the window "ignored (repeat read)"; the read after the window found "emulsion 20L". First try (13a) joined two pastes before one Enter (operator order), retried. Nothing saved by the page. |
| 14 | W5.1-02 (software) | Record test: Passed, note "Keyboard only ... Not the Nandu device." | **PASS.** Last test Passed 24/12/2026 2:11:27 pm with the note. |
| 15 | W5.1-02 (software) | Change the profile: repeat window 80 ms. | **PASS, with finding F-W51-05 (fixed).** Form "version 1 -> 2"; saved v2, 80 ms. The row still showed the v1 test as "Passed" for v2. Fixed in W5.1-5 (PR #73): a change clears the earlier test (audit keeps it) and shows "not tested since version N" (item 17). |
| 16 | W5.1-02 (software) | `print.receipt_width` = `text-80` for shop C1; Test print; then Clear. | **PASS.** Before: thermal 80 mm (16x). With text-80: "Paper: text-80", plain 80-column text, rupee sign written as "Rs." (16a, 16b). After Clear: "80mm from system default" (16c). Screen only, no printer. |
| 17 | W5.1-02 (software) | After W5.1-5: Change + Save without changes. | **PASS.** v3, "not tested since version 3". |
| 18-20 | Continuity | Backup script; restore script into `boutiquepos_c1_restoretest`; record both on Backup & diagnostics. | **PASS.** Backup 23,622,440 bytes, SHA-256 `a56f059c114b57a2912b53c18d9117a5614c37e02565ff017db4fcba49386bc0`, 10:34 UTC; restore 10:39 UTC, same SHA-256, **80 migrations**, 2,814 bills (all tenants of the test database, synthetic). Page: "Latest backup restore-tested"; policy "Not set" (DEC-10), nothing called overdue. Both records were entered as 4:10 pm; the scripts ran at 16:04 and 16:09 IST (entry time, 6 minutes off). Script outputs in `backup-script-output.txt`, `restore-script-output.txt` (table lines omitted). The backup file stays on the laptop (git-ignored). |

## Load runs (W5.1-03)

Script `scripts/load/counter-load.mjs` against `http://localhost:5210/api` on the same laptop (4 CPUs, 9 GB, Windows 10, Node 24.21). 4 counters x 10 bills, one cashier login for all counters, the same item `EMU-20L-WHT`, UPI tender with `UPI-SYN-LOAD-*` references. Result files in `load/` (SHA-256 in `load/SHA256SUMS.txt`).

| Run (UTC) | Lookup p50 / p95 / max | Scan-to-cart p50 / p95 / max | Posting p50 / p95 / max | Errors | Exactly-once checks |
|---|---|---|---|---|---|
| 1 `06:12:43` | 14 / 79 / 157 ms | 12 / 49 / 85 ms | 180 / 4,172 / 5,150 ms | 0 | same ID again OK; same ID twice at once OK; lost answer **FAIL - script bug** (read `saleId`, the stored result uses `SaleId`; fixed `cb9dcdd`) |
| 2 `06:38:25` | 13 / 275 / 396 ms | 11 / 16 / 29 ms | 140 / 1,131 / 1,344 ms | 0 | **3 / 3 OK** ("same bill true") |

Cross-check by stock: `EMU-20L-WHT` was 213 at the start of run 1 and 170 at the start of run 2: 43 units = 40 bills + 3 check bills, so each repeated request made one bill only.

Limits: one machine for server, client and database (no network to a real counter); 40 bills per run; all counters on the same item (posting waits on that item's stock row, which explains the posting p95); one user for all counters; no approved target or representative catalogue size. Times are recorded, not judged.

## Not done by hand (not claimed)

Actual Nandu scanner and dot-matrix printer (model, driver, burst at the device, unplug / reconnect, paper alignment, print failure); hold / recall (F6 / F7) and counter key changes; return started from the previous bills dialog; F-73 uncertain-outcome check on a real lost answer (tests only); GAP-W5-001 scope walk with a shop-limited manager on the older screens (tests only); the "Value of goods returned" labels of W5.1-5 (tests only).

## Notes (not changed)

- N-W51-1: the counter-times "Failed" column counts every scan that added nothing (unknown code, out of stock, all stock already in the bill), not only errors; the reason is not stored per scan.
- N-W51-2: the scanner test page counts any one-character key, including Ctrl+V, in "Keys"; a paste is not a scanner, so the burst figures of a paste mean nothing.
- N-W51-3: backup and restore records take the time typed by the person, not the script's time.
