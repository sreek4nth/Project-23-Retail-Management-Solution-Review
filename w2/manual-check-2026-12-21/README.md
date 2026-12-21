# W2 manual check - 21 Dec 2026 (screenshots)

Project 23 Retail Management Solution, W2 completion evidence.
Final tested SHA: `6b6e5daa2e479d6f54f52381df8c8f5e3705e9f6` (PR #36); CI run #117 on main: backend 650/650, 59 migrations, frontend 258/258.

Environment: developer laptop (Windows 10, local PostgreSQL), app started from `main`; synthetic walkthrough data from `docs/c4` (`*.test` accounts, test GSTIN 29ABCDE1234F1Z5). No passwords or real customer data appear in the screenshots.
Evidence label: developer-reported (manual), plus CI screenshots (artifact-verified in the CI runs themselves).

| Screenshot | Check | What it shows |
|---|---|---|
| 01-ci-run-114-w2-10-merge-8253891.png | CI | CI run #114 on main (merge of PR #35, commit 8253891): all four jobs green. |
| 02-ci-final-650-59-258.png | CI | CI summary for the final code: backend 650/650, 59 migrations, frontend 258/258. |
| 03-ci-run-117-artifacts-6b6e5da.png | CI / Repomix | CI run #117 artifacts for the final SHA 6b6e5daa2e479d6f54f52381df8c8f5e3705e9f6, including the sanitized Repomix (sha256:4451f64d...). |
| 04-w2-01-estimate-converted.png | W2-01 | Estimates list: EST/26-27/0001 Converted after its line was billed (1 line, 2 x 2,832.00 = 5,664.00). |
| 05-w2-08-operation-status.png | W2-08 | Operation status: sales Posted with invoice links, a stock transfer Failed with the safe reason and code insufficient_place_stock, transfers Posted; shop/counter, key and correlation ID shown. |
| 06-w2-03-stock-by-place-main-shop.png | W2-03 | Stock by place, main shop C1 after a transfer: emulsion 200 of 218, putti 170 of 180. |
| 07-w2-03-stock-by-place-godown.png | W2-03 | Stock by place, godown G1: emulsion 18, putti 10. Shop + godown = whole business. |
| 08-w2-03-stock-count-waiting.png | W2-03 | Stock count CNT/26-27/0002 at the godown: system 10, counted 8, difference -2, waiting for approval (stock not changed yet). |
| 09-w2-03-after-count-approval.png | W2-03 | After approval: godown putti 8, whole business 178 (was 180). |
| 10-w2-04-a4-estimate.png | W2-04 | A4 estimate EST/26-27/0003 with issuer sree traders, GSTIN and shop; "This is an estimate, not a tax invoice". |
| 11-w2-04-a4-tax-invoice.png | W2-04 | A4 tax invoice INV/26-27/0009 from the saved invoice: same number, lines, CGST/SGST and total as the invoice screen. |
| 12-w2-units-thermal-receipt.png | W2-04 / units | Thermal receipt INV/26-27/0011: 3 PCS (30) x 600.00 = 18,000.00 (unit and base quantity printed). |
| 13-gap-w1-007-cashier-before-fix.png | GAP-W1-007 | Cashier Overview before W2-10b: permission notice (dashboard asked for manager-only data). |
| 14-gap-w1-007-cashier-after-fix.png | GAP-W1-007 | Cashier Overview after W2-10b: no permission notice; no manager-only menu items. |

Manual check results (keyboard estimate and POS bill, hold / resume / complete with a customer, cashier menu) are recorded in `../W2_CHECK_RUN.md`.
