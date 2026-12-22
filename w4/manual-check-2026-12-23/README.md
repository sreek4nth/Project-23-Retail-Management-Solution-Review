# W4 manual check - 22/23 Dec 2026 (screenshots)

Project 23 Retail Management Solution, W4 completion evidence.
App tested: `main` at `4f13534` (PR #55, CI #179) for parts 0-13. Defects found here were fixed in W4-9a (PR #56, merge `1285026`, CI #182); Part 3 (credit above the limit) and the exception links were re-run on `1285026` (screenshots 82-87).

Environment: developer laptop (Windows 10, local PostgreSQL), app started from `main`. Synthetic data only: demo logins from `docs/c4` (`*.test` accounts), entities "sree traders" (shops C1, C2) and "Synthetic B Traders" (shop S3), supplier "Synthetic Paint Distributors", customer "test customer", UPI ID `syntheticshop@okbank`, references `UPI-SYN-*`, `CARD-SYN-*`, `NEFT-SYN-*`, `STMT-SYN-*`. No password was typed on screen. No real customer data, credentials or configuration appear in the screenshots.
Evidence label: **developer-reported** (manual check by the FDE engineer, guided step by step). The business day changes at 04:00 (Asia/Kolkata), so steps done after midnight still belong to business day 2026-12-22.

Bills made in the check: **A** `INV/26-27/0013` (cash 3,996 + UPI 36), **B** `INV/26-27/0014` (card 600), **C** `INV/26-27/0015` (cash 2,400 + credit 432), **D** `INV/26-27/0016` (credit 2,832, over-limit approval, re-run). Deliveries `DLV/26-27/0001` (bill A, from C2) and `DLV/26-27/0002` (bill B, from C2). Direct purchase `DP/26-27/0003` (bill SYN-PB-01, 800).

## Results

| Part | Check | Steps | Result |
|---|---|---|---|
| 0 | Setup | Shops and counters, staff access, UPI ID and payee name set for shop C1, "not a upi id" refused, note-count setting. | **PASS.** |
| 1 | W4-05 | Old 2026-12-21 shift closed; cashier and owner shifts opened at C1 (business day 2026-12-22). | **PASS.** |
| 2 | W4-03 / W4-05 | Bill A cash + UPI with the payee box; bill B card. | **PASS.** UPI payee box shown; references kept on the invoice. Invoice window title showed the old product name (F-12, fixed). |
| 3 | W4-06 | Credit limit 500 requested by the owner, approved by the manager. Credit sale of 2,832 above the limit. | **FAIL on `4f13534` (F-01), PASS on re-run at `1285026`.** First run: the screen greyed out Complete Sale, so the second-person approval never opened (bill C made within the limit instead, credit 432). Re-run: notice shown, Complete Sale enabled, "Credit above the limit" opened, wrong PIN refused, right PIN finished bill D `INV/26-27/0016` (credit 2,832); exception list then shows the customer over the limit (owes 3,164, limit 500). |
| 4 | W4-02 | Collect 100 UPI `UPI-SYN-02` on bill C (Choose dues); same reference again. | **PASS.** Allocated to bill C, owed 432 -> 332, available 168. Same reference refused. "Pay now" started at the whole open amount (F-02, fixed). |
| 5 | W4-02 / G-19 | Direct purchase 800; pay 3,772 (above 3,672 owed); cash 100; UPI 50 `NEFT-SYN-01` then Reverse; a second cash 100. | **PASS.** Above-owed refused with DEC-07b message; oldest first; UPI reversed once and kept as Reversed; cash rows have no Reverse. Message after Reverse still said "recorded" (F-03, fixed). Oldest-first used the posting date (Q-1). |
| 6 | W4-03 | Expenses tea 50 cash (drawer), courier 80 UPI. | **PASS.** Drawer expected 8,196 -> 8,146; UPI expenses 80. Credit label read as a balance (F-04, fixed). |
| 7 | W4-01 / W4-04 | Delivery of bill A and bill B from C2; places list; cashier view; could not deliver; delivered; stock by place. | **PASS.** Only C2 places offered (S3 of the other entity not offered, DEC-01). Cashier sees no prices and no Cancel. Failed attempt kept the delivery Pending. Delivered: PRA001 C2 50 -> 49, C1 45 -> 46, total 95 unchanged. Left 0 after delivery. Failed attempt not shown after delivery (F-05, fixed). C2 went below zero for emulsion and putti (Q-2). |
| 8 | W4-06 | Return PRACTICE Paint on bill A against DLV/26-27/0001 to the place that gave it; try again. | **PASS.** Refund 1,200 cash fixed by the bill; C2 49 -> 50, C1 unchanged, total 96; the same unit not returnable again. |
| 9 | W4-05 | Cashier close with note count (after a manager-approved reopen); owner close. | **PASS.** Expected 4,996, counted 4,986 with notes, -10 short; owner 1,950 = 1,950. Minus shown as "₹-10.00" (F-08, fixed). |
| 10 | W4-03 / W4-05 | DayBook totals; UPI/card checks; close; late expense; close again; print. | **PASS.** Expected 6,946, counted 6,936, -10 short; Matched 2 (136), Exception 1 (600); statement reference used once; version 1, "Changed after close", version 2 with note, version 1 kept; print one page. Print showed the top bar (F-07, fixed). |
| 11 | W4-06 | Exception list; Open. | **PASS after fix.** First run: payment exception, stock below zero at C2, stock count to approve listed, but Open did not carry shop, day or item, the date was the clock date and there was no bill number (F-06). Re-run at `1285026`: business day and bill number shown; Open on the payment line opened the DayBook of C1 for 2026-12-22. |
| 12 | UX-05 | Browser offline: add expense; back online: same operation ID again; Operation status. | **PASS.** "Result not confirmed" with operation ID and Check status, no success message; saved once; Operation status Posted for key 8ab3a3d1-6e66-4eb6-b929-c52656fe8047. (First try: offline mode was not applied, the expense saved normally - screenshot 74.) |
| 13 | UX-05 | 390 px width; cashier opens /daybook. | **PASS with finding.** Deliveries fit; DayBook scrolls; cashier gets "No access ... Back to the dashboard". Operation status was cut off and DayBook columns squeezed (F-07, fixed). Keyboard step 13d not done by hand (covered by `W4Workspaces.test`). |

CI #182 on `main` (commit `1285026d64388ea65a0504b499fcc66b61974ea9`, merge of PR #56, W4-9a), final tested SHA: backend 718/718 passed, 74 migrations; frontend 314 tests, 0 failures; Repomix XML sha256 `76c56571af83b7a72035a9c0d9e545af6f5d6398809113dc4917575b2826297f`, included 1276 of 1379 tracked; artifact digest `sha256:54699b53123f433b004db192b27bb75d36cdeacbbc48c7ed85044347bf45f562`.

CI #179 on `main` (commit `4f13534a5e8229131b3b61125a26de7e1da83ee1`), as read by the developer from the run page: backend 718/718 passed, 74 migrations applied; frontend 309 tests, 0 failures; Repomix XML sha256 `495252870a12785b40c81ccbdac067eec72cbf98dd883b512fec146496cd5879`, included 1274 of 1377 tracked files; Repomix artifact digest `sha256:149cf489a18a766022174b1ee3567fa93f0379efd792ccf7b871d30b2bc48b77`. The artifact digest is the zip artifact's checksum, not a Git commit SHA. Not independently re-verified by the reviewer.

## Findings and fixes (W4-9a: PR #56, merge `1285026`, CI #182)

| # | Part | Finding | Fix in W4-9a |
|---|---|---|---|
| F-01 | 3 | Credit above the available credit greyed out Complete Sale; the approval box never opened. | The screen shows a notice ("a second owner or manager must approve") and sends the sale; the server's `credit_limit_exceeded` opens the approval. Rule moved to `creditSaleCheck.ts` with 4 tests. |
| F-02 | 4 | A ticked due or bill started at the whole open amount. | Starts at the money not yet allocated (customer and supplier). 1 test. |
| F-03 | 5 | After Reverse the old "recorded" message stayed; "Amount" and "Bills paid" ran together. | Own "reversed" message; column spacing. |
| F-04 | 6 | "Sales on credit (customer still owes)" read as a balance; "Old dues" for a same-day bill. | "Sales on credit today (added to customer accounts)", "Customer dues collected ...". |
| F-05 | 7 | Earlier failed attempts disappeared once Delivered; "received by" text. | Failed-attempt history kept on the card; "Received by:" label. |
| F-06 | 11 | Exception "Open" lost shop/day/item; clock date shown; no bill number. | Business day shown; payment line names the bill or customer; links open DayBook at that shop and day, Stock by place at that place and item. Backend test checks the link and business day. |
| F-07 | 10, 13 | Print showed the top bar; Operation status cut off at 390 px; DayBook columns squeezed. | Top bar hidden in print; data tables keep a minimum width and scroll sideways. |
| F-08 | 9 | Minus after the rupee sign ("₹-10.00"). | "−₹10.00 short" on My Shift and DayBook. |
| F-09 | 7 | Empty Stock by place search showed nothing. | "No items found" message. |
| F-12 | 2 | Invoice window title showed the old product name. | Shows "Retail Management Solution". |

Recorded, not changed in W4-9a (C4 screens outside W4 scope; for a later cleanup): F-10 Stock-by-place link from exceptions opened the main place (covered by F-06); F-11 refund audit shows a raw user ID and "Reason: Not provided"; F-13 supplier cards "Stock entries / Total value" count only the old stock-entry screen.

## Questions for the reviewer (not decided by the developer)

| # | Question |
|---|---|
| Q-1 | Supplier "oldest first": posting date (as built) or the supplier's bill date? (SPD/3001 dated 20 Dec was paid after SPD/3000.) |
| Q-2 | A delivery from a place with no stock: block, or warn and allow (as built, shown in red and in the exception list)? |
| Q-3 | Should UPI/card **expenses** and supplier payments also be checked against the statement (today only money coming in is listed)? |

## Screenshots (`screenshots/`, also in `W4_Manual_Check_Evidence_2026-12-23.pdf`)

One phone notification in 11 was blurred; the customer's phone number in 18-20 was blurred.

| File | Check | What it shows |
|---|---|---|
| 01-ci-179-main-4f13534.png | CI | CI run #179 on main (merge of PR #55, commit 4f13534): all four jobs green, 4 artifacts. |
| 01b-ci-179-counts.png | CI | CI #179 summary: backend 718/718, migrations 74; frontend tests 309, failures 0. |
| 01c-ci-179-artifacts.png | CI / Repomix | CI #179 artifacts for 4f13534: backend, container, frontend evidence and repomix (sha256:149cf489...). |
| 02-owner-dashboard.png | Setup | Owner dashboard, entity "sree traders", shop C1. |
| 03-shops-and-counters.png | Setup | Shops: sree traders C1 (counter C1, godown G1), C2 (counter P1, godown G2); Synthetic B Traders S3 (counter C3). |
| 04-staff-access.png | Setup | Staff access: cashier Sell + Manage stock on C1, Sell on C2; manager Manage stock on C2. |
| 05-settings-upi-before.png | W4-05 | UPI ID and payee name empty (system default) before the check. |
| 06-settings-upi-refused.png | W4-05 | UPI ID saved for C1 as syntheticshop@okbank; "not a upi id" refused: "Enter a UPI ID like shopname@bank." |
| 07-settings-note-count.png | W4-05 | "Cashiers enter the number of each note and coin" = optional (system default); saved for Shop C1. |
| 08-old-shift-2026-12-21.png | W4-05 | Old shift from business day 2026-12-21 still open (closed before the check). |
| 09-w4-05-cashier-shift-open.png | W4-05 | Cashier shift open: business day 2026-12-22, C1 main shop, counter C1 - sree, starting cash 1000. |
| 10-w4-03-bill-a-upi-payee.png | W4-03 / W4-05 | Bill A: Cash 3996 + UPI 36; box "Pay by UPI to syntheticshop@okbank (Synthetic Paints A)". |
| 11-w4-03-bill-a-invoice.png | W4-03 | Bill A INV/26-27/0013: Cash 3996 + UPI (UPI-SYN-01) 36. Window title "BoutiquePOS" (finding F-12). |
| 12-w4-03-bill-b-card.png | W4-03 | Bill B INV/26-27/0014: Card (CARD-SYN-01) 600. |
| 13-w4-06-credit-limit-requested.png | W4-06 | Credit limit 500 requested by the owner: Pending. |
| 14-w4-06-credit-limit-approved.png | W4-06 | Credit limit approved by the manager: limit 500, exposure 0, available 500. |
| 15-w4-06-over-limit-blocked.png | W4-06 | DEFECT F-01: credit 2832 above available 500 - the screen greys out Complete Sale, so the "Credit above the limit" approval never opens. |
| 16-w4-06-credit-within-limit.png | W4-06 | Bill C entry: Cash 2400, on credit 432 (within the limit). |
| 17-w4-06-bill-c-invoice.png | W4-06 | Bill C INV/26-27/0015: Cash 2400 + on credit 432. |
| 18-w4-02-choose-dues-prefill.png | W4-02 | Collect 100 by UPI UPI-SYN-02, Choose dues: "Pay now" filled with the whole open 432 (finding F-02). |
| 19-w4-02-chosen-more-than-received.png | W4-02 | Refused: amounts chosen 432 are more than the money received 100. |
| 20-w4-02-reference-used-once.png | W4-02 | Same reference UPI-SYN-02 again: "already used for another UPI collection". Bill C open shows 332. |
| 21-w4-02-exposure-after.png | W4-02 | Customer: limit 500, exposure 332, available 168. |
| 22-suppliers-list.png | W4-02 | Supplier SUP-001 Synthetic Paint Distributors. |
| 23-supplier-cards.png | W4-02 | Supplier page cards "Stock entries 0 / Total value 0.00" do not count purchase bills (finding F-13, old C4). |
| 24-direct-purchase-form.png | W4-02 | Direct purchase SYN-PB-01: putti 2 x 400, GST 0%, total 800. |
| 25-direct-purchase-posted.png | W4-02 | Posted DP/26-27/0003, receipt GRN-003, bill SYN-PB-01 (800). |
| 26-supplier-bills.png | W4-02 | Supplier bills SYN-PB-01, SPD/3001 (bill date 20 Dec), SPD/3000. |
| 27-supplier-owed.png | W4-02 | Record payment: owed in these books 3,672.00; oldest-first list shows posting dates (question Q-1). |
| 28-w4-02-above-owed-refused.png | W4-02 / G-19 | 3772 refused: more than the 3672 owed; payment in advance needs a decision (DEC-07b). |
| 29-w4-02-cash-100.png | W4-02 | Cash 100 recorded, balance 3,572; paid SPD/3000 (posting date oldest, Q-1). |
| 30-w4-02-upi-50.png | W4-02 | UPI 50 NEFT-SYN-01 recorded, balance 3,522; Reverse button on the UPI row only. |
| 31-w4-02-upi-reversed.png | W4-02 | UPI 50 Reversed; the green message still says "recorded" (finding F-03). |
| 32-w4-02-cash-no-reverse.png | W4-02 | Second cash 100 (balance 3,472). Cash rows have no Reverse button. |
| 33-w4-03-daybook-drawer.png | W4-03 | DayBook C1 2026-12-22 before expenses: expected cash 8,196. |
| 34-w4-03-daybook-not-in-drawer.png | W4-03 | Not in the drawer: UPI 36, card 600, dues by UPI 100; credit 432. |
| 35-w4-03-expenses.png | W4-03 | Expenses: tea 50 Cash (drawer), courier 80 UPI UPI-SYN-03. |
| 36-w4-03-daybook-after-expenses.png | W4-03 | After expenses: expected 8,146; expenses UPI 80. Label "(customer still owes)" misleading (finding F-04). |
| 37-w4-01-find-bill-a.png | W4-01 / W4-04 | Deliveries: bill INV/26-27/0013 found, goods from Shop C2. |
| 38-w4-04-delivery-1-created.png | W4-04 | DLV/26-27/0001 created for bill 0013, from Shop C2 to Synthetic site 1. |
| 39-stock-search-empty.png | UX-05 | Stock by place: a wrong SKU shows an empty table with no message (finding F-09). |
| 40-w4-04-stock-before-c1.png | W4-04 | PRA001 before delivery: C1 45, whole business 95. |
| 41-w4-04-stock-before-c2.png | W4-04 | PRA001 before delivery: C2 50. |
| 42-w4-04-stock-before-g1.png | W4-04 | PRA001 before delivery: G1 0. |
| 43-w4-04-stock-after-c1.png | W4-04 | PRA001 after delivered: C1 46, whole business 95. |
| 44-w4-04-stock-after-c2.png | W4-04 | PRA001 after delivered: C2 49. |
| 45-w4-04-delivery-2-created.png | W4-04 | DLV/26-27/0002 created for bill 0014 (putti x 1) from Shop C2. |
| 46-w4-04-bill-b-left-0.png | W4-04 | Bill 0014: on deliveries 1, left 0 - cannot be put on a second delivery. |
| 47-w4-04-bill-a-left-0.png | W4-04 | Bill 0013: both items left 0. |
| 48-w4-01-places-same-entity.png | W4-01 / DEC-01 | "Goods given from" list: only Shop C2 and Godown G2; S3 (Synthetic B Traders) not offered. |
| 49-w4-04-cashier-view.png | W4-04 | Cashier: delivery shows bill, shops, item and qty, no prices, no Cancel button. |
| 50-w4-04-could-not-deliver.png | W4-04 | Could not deliver: Pending - 1 failed attempt(s): site closed. |
| 51-w4-04-delivered.png | W4-04 | Both deliveries Delivered; "received by by" and the failed try no longer shown (finding F-05). |
| 52-w4-06-return-from-delivery.png | W4-06 | Return bill 0013: goods given by DLV/26-27/0001 from Shop C2; go back to "The place that gave them". |
| 53-w4-06-refund-fixed.png | W4-06 | Refund 1,200 cash, fixed by the original bill. |
| 54-w4-06-refund-recorded.png | W4-06 | Refund recorded; audit shows a raw user ID and "Reason: Not provided" (finding F-11, old C4). |
| 55-w4-06-stock-c2-after-return.png | W4-06 | After return: C2 PRA001 50 (+1), whole 96. C2 emulsion and putti -1 in red (question Q-2). |
| 56-w4-06-stock-c1-after-return.png | W4-06 | After return: C1 PRA001 46 (unchanged). |
| 57-w4-06-no-second-return.png | W4-06 | Same delivery again: PRACTICE Paint no longer returnable. |
| 58-w4-05-first-close.png | W4-05 | Cashier shift first closed without note count: expected 4,996, counted 4,996. |
| 59-w4-05-note-count.png | W4-05 | After manager-approved reopen: note count total 4,986. |
| 60-w4-05-short-10.png | W4-05 | Closed: expected 4,996, counted 4,986, notes listed, difference -10 (shown "₹-10.00", finding F-08). |
| 61-w4-05-owner-close.png | W4-05 | Owner shift: expected 1,950, counted 1,950, difference 0. |
| 62-w4-03-daybook-drawer-final.png | W4-03 | DayBook: expected 6,946, counted 6,936, variance -10 short. |
| 63-w4-03-daybook-noncash-credit.png | W4-03 | Not in the drawer and credit kept apart. |
| 64-w4-05-shifts-and-tenders.png | W4-05 | Shifts (owner 0, cashier v2 -10 with notes) and UPI/card payments not checked: 3 (736). |
| 65-w4-05-statement-ref-once.png | W4-05 | STMT-SYN-01 again refused: already matched to another payment. |
| 66-w4-05-tender-checks.png | W4-05 | Matched 2 (136), Exception 1 (600 Not on statement). |
| 67-w4-03-close-version-1.png | W4-03 | Closes: version 1, expected 6,946, counted 6,936, variance -10. |
| 68-w4-03-changed-after-close.png | W4-03 | After a late expense: "Changed after close (version 1)" in red. |
| 69-w4-03-close-version-2.png | W4-03 | Version 2 with note "Courier paid after close"; version 1 still listed. |
| 70-w4-03-print.png | W4-03 | Print preview: one page, Closed (version 2); top bar still printed (finding F-07). |
| 71-w4-06-exception-list.png | W4-06 | Exceptions: payment exception 600, stock below zero at C2 (2), stock count to approve. |
| 72-w4-06-exception-open-stock.png | W4-06 | Open on a stock line: Stock by place at C1 without the item (finding F-06). |
| 73-w4-06-exception-open-payment.png | W4-06 | Open on the payment line: DayBook C1 2026-12-22, Closed (version 2). |
| 74-ux-05-offline-not-applied.png | UX-05 | First try: browser offline mode was not applied; tea 20 UPI-SYN-05 saved normally, listed after the close. |
| 75-ux-05-result-not-confirmed.png | UX-05 | Offline (390 px): "Result not confirmed" with operation ID 8ab3a3d1-..., Check status, no success message. |
| 76-ux-05-saved-once.png | UX-05 | Back online, same operation ID sent again: UPI-SYN-06 saved once. |
| 77-ux-05-operation-posted.png | UX-05 | Operation status: key 8ab3a3d1-... RecordExpense Posted. |
| 78-ux-05-operation-status-390.png | UX-05 | Operation status at 390 px: table squeezed, Trace column cut off (finding F-07). |
| 79-ux-05-deliveries-390.png | UX-05 | Deliveries at 390 px: fits. |
| 80-ux-05-daybook-390.png | UX-05 | DayBook expenses at 390 px: scrolls sideways, but columns squeeze first (finding F-07). |
| 81-ux-05-cashier-no-access.png | UX-05 | Cashier opens /daybook: "No access ... Back to the dashboard". |
| 82-w4-06-rerun-over-limit-notice.png | W4-06 re-run (CI #182) | After W4-9a: credit 2,832 above available 168 - orange notice "a second owner or manager must approve it"; Complete Sale stays enabled. |
| 83-w4-06-rerun-approval-box.png | W4-06 re-run | Complete Sale opens "Credit above the limit" with the cursor in the approver email. |
| 84-w4-06-rerun-wrong-pin.png | W4-06 re-run | manager@c4walkthrough.test with a wrong PIN: "Invalid PIN."; nothing posted. |
| 85-w4-06-rerun-sale-approved.png | W4-06 re-run | Right PIN: bill D INV/26-27/0016, on credit 2,832 (title now "Retail Management Solution", F-12 fixed). |
| 86-w4-06-rerun-exceptions.png | W4-06 / F-06 re-run | Exceptions: business day, "Card payment on bill INV/26-27/0014", customer over credit limit (owes 3,164, limit 500, over 2,664). |
| 87-w4-06-rerun-open-daybook.png | F-06 re-run | Open on the payment line: /daybook?shopId=...&date=2026-12-22 - DayBook C1, 2026-12-22, "Changed after close (version 2)" because bill D fell on that business day. |
