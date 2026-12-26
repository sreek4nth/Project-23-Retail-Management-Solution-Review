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
