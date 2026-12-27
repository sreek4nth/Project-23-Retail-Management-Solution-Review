# Project 23 → Project 24: W6 findings that may apply (26 Dec 2026)

For applicability review only. Nothing here is a Project 24 requirement; no code is copied. A finding is not assumed to be a defect in Project 24 until checked there.

| Finding | Why it may apply to Project 24 | Where recorded |
|---|---|---|
| **A switched-off login kept working (F-48).** Long-lived tokens were not re-checked per request; fixed with a per-request check of active user, role and a session version raised by a database trigger on each change. | Any token-based API where staff can be switched off or change role. | P23 GAP-W6-002, `W6_0a_Security_HttpTests` |
| **No screen to switch staff off.** The server rule exists, but the owner has no operator path. | Any admin where deactivation is only possible in the database. | P23 GAP-W6-006 |
| **Server checks on endpoints the screens hide (F-79).** Create / map HSN and supplier list / detail had only "logged in" checks. | Any API where role checks live only in the menus. | P23 GAP-W6-001 |
| **Stock entry without an operation key (F-01 class).** Goods receipt was keyed, manual stock entry was not; a retry could add stock twice. | Any stock-adding endpoint beside the keyed ones. | P23 GAP-W6-003 |
| **One GSTIN on every bill for a second legal entity (F-84).** Invoice identity now comes from the shop's entity; an entity without GSTIN cannot bill. Series per entity waits for the customer. | Any multi-entity retail setup. | P23 GAP-W6-004, `InvoiceIdentity.cs` |
| **A big import in one transaction stalls other screens.** 3000 catalog rows in one job held item / stock rows for minutes; screens showed "Loading". Batching and "outside shop hours" procedure. | Any bulk import that commits once at the end. | P23 GAP-W6-005, F-W6M-04 |
| **Performance seed on the demo database leaves the volume there.** Use a restored copy for load tests. | Any shared demo / UAT database. | P23 code `docs/w6/Performance_W6-3.md` section 0 |
| **Restore rehearsal: one count differs by the act of recording the backup.** `audit_logs` +1 in live after the backup was recorded; explain before calling the restore incomplete. | Any count-comparison restore check. | P23 W6 manual item 4 |
| **Isolated service on a restored copy refuses the placeholder JWT secret in Production.** Use a random one-time key for that window; never weaken the guard. | Any app with a placeholder-secret guard. | P23 F-W6M-02 |
| **PowerShell env names with dots need `${env:...}`.** `$env:Logging__LogLevel__Microsoft.EntityFrameworkCore...` fails; `${env:...}` works. | Any Windows runbook setting .NET logging by environment. | P23 code `docs/w6/Performance_W6-3.md` |
| **AT rows mapped to test classes in CI.** A per-run table marks COMPONENT_PASS / PARTIAL / FAIL and keeps acceptance NOT_RUN; a mapped class with no tests fails the step. | Any project tracing acceptance rows to automated evidence. | P23 code `scripts/acceptance/` |

## Added after the W6 corrections (27 Dec 2026, `450bc55`)

| Finding | Why it may apply to Project 24 | Where recorded |
|---|---|---|
| **Bulk import cost grew with the square of the batch.** Each row was saved in up to three round trips and every saved row stayed tracked, so each save rescanned all earlier rows. One save per row and clearing tracked rows made 1000 rows take 13.7 s on a laptop with screens unaffected. SQL console logging also slows imports heavily. | Any ORM import loop that saves per row inside one long unit of work. | P23 GAP-W6-005, W6-C01 |
| **Staff lifecycle needs an operator path.** Switch off / on and role change by the owner, with reason and audit; the session check makes it take effect at the next request; switching on never revives old sessions. | Any app whose deactivation exists only in the database. | P23 GAP-W6-006, W6-C06 |
| **Prove visibility before proving absence.** A shop-scope probe is only evidence if an authorised user sees the marker first; this caught a report that hid the marker by its default grouping. | Any data-scope test that checks "not present". | P23 GAP-W5-001, W6-C02 |
| **Opening stock: decide, then re-check under the lock.** Eligibility decided at planning must be re-checked when the row lock is held. | Any two-step migration (plan, then post) on live data. | P23 GAP-W6-009, W6-C03 |
| **Opening supplier dues are not purchases.** Reusing the bill mechanism for opening balances counted them as purchases in reports. | Any reuse of purchase documents for opening balances. | P23 GAP-W6-008, W6-C04 |
| **No GSTIN fallback for an unresolved entity.** Refuse instead of taking the main GST settings. | Any multi-entity invoice identity with a default. | P23 GAP-W6-004, W6-C05 |
