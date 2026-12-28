# W7-1 cutover and rollback rehearsal (synthetic, laptop) - 27/28 Dec 2026

Check **W7-01 (rehearsal part)** and **W7-03 (smoke at the release commit)**. Procedure: code
`docs/w7/W7_Cutover_Rehearsal.md` at the release candidate. **Developer-reported**, synthetic data on two
`*_restoretest` copies of the demo database; the demo database `boutiquepos_c1` was only read (backed up).
No customer data, no customer cutover (not authorized).

| | |
|---|---|
| Release candidate | `5493477e1671eb796f6d5a986057424c8e6d245f` (W7-0, PR #84, CI #267 green: backend 763/763, 81 migrations; frontend 406/406; Repomix SHA-256 `d3247dbc4fa3f251f00241b98c1d3e110b78efafd1391f29b11ee7cf840fa645`, 1426 / 1548 files; artifact digest `sha256:b2468d05452fd4dab77451c441ecc700428f459579ba4d0be02d95dfc2f56d8b`) |
| Machine | Developer laptop (Windows 10, PostgreSQL 18, local backend `dotnet run`, frontend dev server), SQL command log at Warning |
| Copies | `boutiquepos_c1_cutover_restoretest` (the shop's new database); `boutiquepos_c1_rollback_restoretest` (restored from the rollback point) |
| Operator | Sreekanth (with remote guidance); no witness |
| Interruption | The laptop shut down between R1 (27 Dec 18:01 IST) and R3 (28 Dec 10:30 IST). The cutover copy was unaffected (nothing posted in between); the run continued from R3 |

## Results by step

| Step | What | Result | Evidence |
|---|---|---|---|
| R0 | Code at the release commit | `git rev-parse HEAD` = `5493477e…` | console |
| R1 | Demo backup `boutiquepos_backup_20261227_180019.sql` (33,472,601 bytes, SHA-256 `925ad1779ee2d451daaef173f58afdea146bbe69a55399245a9a46a25ea76885`) restored into the cutover copy | **PASS**: 14 of 14 compared counts the same, 81 migrations, 3890 bills | restore summary below |
| R2 | Freeze | 27 Dec ~18:01 IST; Xenia freeze simulated; one server process only | — |
| R3 | Server on the cutover copy at the release commit | Admin centre **This build** = `5493477e1671` · Development | `R3_this_build_5493477.png` |
| R4 | Final openings from the synthetic fixtures (customers, suppliers, customer dues, supplier dues, opening stock for new item W7REH-01) | **PASS**: customer 7000700001 due **750.00**; W7 Rehearsal Supplier payable **2,500.00**; W7REH-01 at C1 **10** (value 2,000.00); Business Reports 26-28 Dec purchases **0.00 / 0 bills** although the 2,500.00 opening due is dated 26 Dec (W6-C04 on screen); re-import of customer dues: **0 new, 1 already imported** | `R4_*.png` |
| R5 | Rollback point: backup of the cutover copy `boutiquepos_backup_20261228_105524.sql` (33,487,103 bytes, SHA-256 `1e5e8b459d3da7fa15b258ebbbf4af9401eebf488b2f0e0de349ded5210b7060`, 05:25 UTC) | taken | console |
| R6 | Smoke at the release commit (cutover copy) | **14 / 14 PASS** (05:27:09Z): ready; build = expected; owner all shops (3), staff list 200; manager C1 only, 403; cashier C1 only, 403 | `smoke-results-2026-12-28T05-27-09-484Z.json` |
| R6 | One cashier sale by hand | **INV/26-27/0118**, W7REH-01 × 1, 300.00 cash, receipt shown (~11:08 IST) | `R6_cashier_sale_receipt_INV0118.png` |
| R7 | Rollback drill: server stopped; rollback point restored into the rollback copy, compared with the cutover copy | **PASS**: 8 counts the same (customers, suppliers, customer / supplier ledgers, supplier bills, stock rows, place stock, migrations); only rows written **after** the rollback point differ: sales 3890 / 3891, invoices 1745 / 1746, sale items 3257 / 3258, stock ledger 3695 / 3697, posted operations 2967 / 2969, audit 1923 / 1934 (the cashier session: shift, sale, sign-ins) | restore summary below |
| R7 | First start on the rollback copy | **Caught failure:** the DB password was mistyped (one character short); `/health/ready` answered degraded / disconnected and the smoke check **FAILED** (ready 503, sign-ins 500) at 05:43:27Z, so the broken start was detected before use | `smoke-results-2026-12-28T05-43-27-588Z.json` |
| R7 | Restart with the correct password | `/health/ready` ready / connected (05:48:53Z); smoke **14 / 14 PASS** (05:49:32Z); W7REH-01 at C1 back to **10** (the sale is not in the rollback point; it would be re-entered from the paper bill) | `R7_health_ready_rollback_copy.png`, `smoke-results-2026-12-28T05-49-32-550Z.json`, `R7_stock_back_to_10_rollback_copy.png` |
| R7 | Rollback time | about **10 minutes** wall clock (server stopped ~11:09-11:10 IST, restore ran 11:10, ready 11:20), of which about 5 minutes were lost to the mistyped password; the restore itself took about 1 minute for a 33 MB backup | times from the console and screenshots |

### Restore summaries (copied from the script output)

R1 (copy / live `boutiquepos_c1`, 27 Dec 12:31 UTC): `__EFMigrationsHistory 81/81, sales 3890/3890, invoices 1745/1745,
sale_items 3257/3257, customers 3694/3694, Suppliers 1626/1626, customer_ledgers 2366/2366, supplier_ledgers 1503/1503,
supplier_bills 813/813, inventory_stocks 4324/4324, inventory_ledger 3694/3694, location_stocks 1647/1647,
posted_operations 2962/2962, audit_logs 1916/1916 - All counts are the same as the live database.`

R7 (copy / live `boutiquepos_c1_cutover_restoretest`, 28 Dec 05:40 UTC): `__EFMigrationsHistory 81/81 same, sales 3890/3891,
invoices 1745/1746, sale_items 3257/3258, customers 3696/3696 same, Suppliers 1627/1627 same, customer_ledgers 2367/2367 same,
supplier_ledgers 1504/1504 same, supplier_bills 814/814 same, inventory_stocks 4325/4325 same, inventory_ledger 3695/3697,
location_stocks 1648/1648 same, posted_operations 2967/2969, audit_logs 1923/1934 - 6 count(s) differ.`

## Classification

| Check | Classification | Why not more |
|---|---|---|
| W7-01 freeze and rollback - **rehearsal** | **PASS (developer-reported, synthetic)** | Laptop, not the shop computer; no witness; Xenia freeze simulated; no paper-bill re-entry done; the real cutover is **BLOCKED / not authorized** (Go / No-Go list, DEC-10c, DEC-14) |
| W7-03 smoke at the release commit | **PASS (developer-reported) on the rehearsal copies**; the build identity is also artifact-verified (CI #267 checks the image label and assembly revision) | Not on the actual release machine; printer and scanner not part of it (G-08, G-09); shift close not done in this run |
| W7-02 first day and handover | **NOT_RUN** | Needs the authorized first trading day, named contacts, terms and trained staff (DEC-14) |
| UX check (Set 02 `07`) at the release | **PARTIAL**: role landing, shop context and denied paths by the smoke check; screens used by owner and cashier | Narrow window and keyboard path not re-walked in this run; no operator witness |

## Observations (no new gap)

- The smoke check did its job: a server started with a wrong database password looked "running" in its window but
  was caught by the readiness and sign-in checks. The runbook already requires the smoke PASS before staff sign in.
- Rollback restores everything up to the rollback point; business done after it must come from the paper bill book
  (runbook section 7). The rehearsal showed exactly which records differ.
- NO_NEW_NONBLOCKING_GAPS. NO_NEW_CUSTOMER_QUESTIONS (DEC-14 already holds the cutover names and terms).

Backups (`.sql`) stay on the laptop and are not attached. The smoke files hold no password or token.
