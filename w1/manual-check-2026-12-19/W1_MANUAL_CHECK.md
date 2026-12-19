# W1 manual check of the complete application

| Field | Value |
|---|---|
| Date | 19 Dec 2026, 12:45–13:24 IST |
| Done by | FDE engineer (Sreekanth), guided by the AI developer |
| Code | `main` at `33c14da7868a37cf845c2004c198edbebb6e80a6` (final W1 commit) |
| How it ran | Engineer laptop (Windows). API `dotnet run --launch-profile http` (Development) on `localhost:5210`; screens `npm run dev` on `localhost:5173`. PostgreSQL local database `boutiquepos_c1`, brought to 52 migrations with `dotnet ef database update` (the 9 W1 migrations were applied in this step). Secrets from .NET user-secrets (outside the repository); nothing added to Git. |
| Data | Synthetic only: tenant `c4-walkthrough` from `docs/c4/c4_walkthrough_seed.sql` (test owner, manager, cashier). One test shop, item and bill created during the check. |
| Screenshots | `screenshots/` (24 files, engineer's screen; `SHA256SUMS.txt`) |

This is a developer check, not an acceptance. It confirms that the W1 features work together on a real API and database, which CI does not fully cover (CI smoke only checks start-up, SPA served and login required).

## Results

| # | Workflow step | Expected | Observed | Screenshot |
|---|---|---|---|---|
| 1 | Owner logs in | New shell; "No shop created yet." | As expected | 01 |
| 2 | Shops & Counters: legal entity, shop, godown, counter | Created; top bar shows the shop | sree traders / C1 main shop, G1, C1 | 02 |
| 3 | Staff Access: cashier → shop C1 → Sell | Listed under Current access | Walkthrough Cashier, C1, Sell, no expiry | 03, 04 |
| 4 | Settings: Brand required at All shops | Company-only setting not editable at "Only for me"; saved at All shops | As expected; "Value now: true from all shops" | 05, 06 |
| 5 | Units PCS and BOX | Added, active | As expected | 07 |
| 6 | Item units: base PCS, 1 BOX = 12 PCS | Saved | As expected | 08 |
| 7 | Five rates: 500 / 440 / 400 | Saved with change history and user | 3 changes, Walkthrough Owner | 09 |
| 8 | Stock Entry 2 BOX | On hand 24 (base unit) | "Updated on-hand quantity: 24 units" | 10, 11 |
| 9 | Second entry 1 PCS at ₹400; valuation | Average (24×500 + 1×400)/25 = ₹496; value ₹12,400 | Reports → Inventory Valuation: 25, ₹496.00, ₹12,400.00. Current Stock and Inventory → Valuation show ₹0 (catalog cost, GAP-W1-003, C4 design) | 11–14 |
| 10 | POS bill, line set to Rate 2 | Line at ₹440, not the ₹500 selling price | INV/26-27/0001: 2 × ₹440 = ₹880, cash | 15 |
| 11 | Price history | Sold ₹440; bought ₹500 and ₹400 | As expected | 16 |
| 12 | Mark cashier as support account | Confirmation; account closed | As expected | 17 |
| 13 | Cashier login without open access | Refused after password check | "Support access is not open for this account. Ask the owner." | 18 |
| 14 | Owner opens access (4 hours, reason) | Open until +4 h; cashier can log in | Open until 5:16 PM; cashier logged in | 19, 20 |
| 15 | Owner stops access | Closed; cashier's next requests refused | History "Stopped"; cashier's data no longer loads; top bar shows "Support access has ended. Ask the owner for new support access." | 21–23 |
| 16 | Unmark; Audit Log | All support events, in order, with role | Marked, Login Refused, Access Given, User Login, Access Stopped, Unmarked; also stock entry, shift, invoice | 24 |

Not checked: product save refused without a brand (step 4 rule); the engineer did not try it. Covered by automated tests only (slice 5c: `W1_BrandRule_Tests.cs`, `ProductForm.test.tsx`).

## Findings (none blocks a function)

| Gap | Finding | Origin |
|---|---|---|
| GAP-W1-031 | Support Access menu icon (🛟, Emoji 14) shows as an empty box on Windows | W1 slice 8b |
| GAP-W1-032 | Units and Support Access pages have no left padding (title and table touch the menu); other pages have it | W1 slices 6a, 8b |
| GAP-W1-033 | Rates panel still says "Billing still uses the selling price for now." This was true after 7a; since 7c bills can use the rates | W1 slice 7a |
| GAP-W1-034 | Printed receipt header still says "BoutiquePOS"; the app shows "Retail Management Solution" since 4a | C4 (receipt not part of 4a) |
| GAP-W1-035 | When the server answers 401 (support access stopped or ended, or login expired), the screens stay on the page with "Failed to load …"; no automatic return to login. The server refusal itself works. | C4 (no 401 handling in `apiClient.ts`); same family as GAP-W1-007 |
| GAP-W1-036 | Support audit descriptions give times in UTC ("until 2026-12-19 11:46 UTC") while the list shows local time | W1 slice 8b |

Also seen, already recorded: GAP-W1-003 (two stock values, ₹0 catalog cost on Current Stock and Inventory → Valuation). Seen and not recorded as W1 gaps: the C4 Reports → Inventory Valuation "Refresh" button is hard to read; the C4 audit log shows user IDs instead of names.

No fix was made during or after the check. The findings are for the reviewer to place.
