# W6-0b shop-scope probes (GAP-W5-001) - laptop run 2026-12-24 22:17 IST
Branch w6-0b (workspace commit 2bdd029). Test W6_0b_ShopScope_HttpTests.A_shop_limited_manager_gets_nothing_of_another_shop_from_the_server.
Synthetic data only. Manager A has grants on shop A only; shop B is in a second legal entity.

Result: 35/35 probes, no shop B data in the manager's answers.

| Probe | owner status, shop B data seen | manager A status | shop B data in manager's answer |
|---|---|---|---|
| dashboard summary | 200, yes | 200 | none |
| business summary (group) | 200, yes | 200 | none |
| business summary (shop B) | 200, yes | 403 | none |
| business documents (shop B) | 200, yes | 403 | none |
| business documents (group) | 200, yes | 200 | none |
| business items (group) | 200, no | 200 | none |
| legacy sales report | 200, yes | 403 | none |
| legacy customers report | 200, no | 403 | none |
| legacy tax / HSN report | 200, no | 403 | none |
| legacy margin report | 200, no | 403 | none |
| customer balances CSV export | 200, yes | 403 | none |
| daily reconciliation | 200, yes | 403 | none |
| day book shop B | 200, yes | 403 | none |
| tenders shop B | 200, no | 403 | none |
| expenses shop B | 200, no | 403 | none |
| exception list | 200, no | 200 | none |
| operation status list | 200, no | 200 | none |
| audit log | 200, no | 403 | none |
| stock ledger | 200, no | 403 | none |
| return history | 200, yes | 200 | none |
| shift list | 200, yes | 200 | none |
| customer purchase history | 200, yes | 200 | none |
| customer spending summary | 200, no | 200 | none |
| customer collections | 200, yes | 200 | none |
| customer open dues | 200, yes | 200 | none |
| estimates | 200, no | 200 | none |
| deliveries | 200, no | 200 | none |
| bill of shop B | 200, yes | 404 | none |
| GST invoice of shop B | 200, yes | 404 | none |
| print history of shop B | 200, no | 404 | none |
| return of shop B | 200, yes | 404 | none |
| returnable items of shop B bill | 200, yes | 400 | none |
| returnable items by B invoice number | 200, yes | 404 | none |
| shift of shop B | 200, yes | 403 | none |
| bill by B operation key | 200, yes | 403 | none |

## Classification (kept as measured)
- PASS (21): owner saw shop B data, manager did not.
- PASS by refusal (7): owner saw no marker data, but manager was refused (403): legacy customers, tax/HSN, margin, tenders, expenses, audit log, stock ledger.
- NOT_VERIFIED by marker (7): no shop B marker data seeded for these, manager got 200/404 with nothing: business items, exception list, operation status list, customer spending summary, estimates, deliveries, print history. Their handlers are shop-scoped in code (W5/W5.1); a marker test is not claimed.
- Fixed in W6-0b (were open before): shift list, shift detail, close shift, cash movement, reopen shift, customer collections, customer open dues (now the user's own legal entities).
- Note: refusals use mixed codes (400/403/404). Not a leak; tidy-up candidate.
- Merged: PR #75, CI run #240 Success, main c3e188e (full SHA to record).
