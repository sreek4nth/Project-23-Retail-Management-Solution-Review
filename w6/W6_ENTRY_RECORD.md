# W6 entry record - Migration, UAT and cloud qualification

| Field | Value |
|---|---|
| Phase post | W6 · Migration UAT and cloud qualification (Approval draft), Set 05 `W6_GitHub_Phase_Post.md`. Discussion URL: **UNRESOLVED** (to be recorded when the W6 post is published) |
| Authorization | W5.1 consolidated engineering review, 24 Dec 2026 (https://github.com/Redsky-LLP/Project-23---Retail-Management-Solution/discussions/7): "W5.1 DEVELOPMENT MILESTONE ACKNOWLEDGED — INDEPENDENT W6 PROGRESSION AUTHORIZED". W5.1 acknowledged, not formally closed. Include the outstanding W5.1 qualification items without expanding the published W6 scope; one consolidated W6 engineering and operational qualification package; no routine intermediate approvals for established corrections within scope; escalate only material policy, architecture, security or integrity decisions |
| Code repository | https://github.com/sreek4nth/Project-23-Retail-Management-Solution-Code (public) |
| Review repository | https://github.com/sreek4nth/Project-23-Retail-Management-Solution-Review (public) |
| Start SHA | `99ad2175b3574e46ea29d8785c3a65eafb8e1724` (W5.1 final, PR #73, CI #234: backend 736/736, 80 migrations, frontend 386) |
| Start Repomix | sanitized code-only, CI #234: artifact `repomix-99ad2175b3574e46ea29d8785c3a65eafb8e1724`; extracted XML SHA-256 `57478621760b45eebfe5f08f5cfb41c55bb335346508f992c40493a2421aea2b` (1385 of 1488 tracked files; exclusion manifest in the artifact); artifact digest `sha256:af1711965a46d02d5f9d6bc3d3286d9f30799ebe5e806532e318af5a0470454b` (an artifact checksum, not a commit SHA). Developer-reported; not reviewer-verified |
| W5.1 review evidence | Review commits `9e8f064` (W5.1 completion records) and `836f079` (discussion URL); full SHAs recorded in the W6 completion package |
| Final tested SHA | `122d2e9912903ad42e20082e770a3556a11fe46b` (PR #82, CI #261) |
| Instructions repository URL / full SHA | **UNRESOLVED** - maintainer reconciliation item. The Set 05 archive checksum is provenance only and is not substituted for a Git commit |
| Product Owner / reviewer | Product Lead (reviewer of W5.1); formal assignment **UNRESOLVED** |
| Mandatory inputs read | Set 05 `W6_GitHub_Phase_Post.md`; Set 02 `phase-feeders/W6_Implementation_Feeder.md`, `04_Migration_Continuity_and_Operator_Screens.md`, `07_Enterprise_UI_UX_and_Workspace_Contract.md`, `09_Store_POS_and_Hardware_Contract.md`, `10_Administration_Configuration_and_Operations.md`, `11_Supplier_Invoice_Template_and_Provider_Contract.md` (as applicable); Set 01 `08_Launch_Additions_Traceability.md`; Set 04 `06_Customer_Acceptance_AT01_AT10.md`, `08_Release_Readiness_Checklist.md`; Set 03 guardrails; W5.1 review |
| Owning Part A IDs | CTL-14 (plus the applicable launch controls reviewed at qualification) |
| Requirements | NR-22, NR-23, NR-24, NR-25, UX-07, NR-09, NR-21 |
| Checks | W6-01 .. W6-05 (+ applicable UX check of Set 02 `07`) |
| Excluded | Automatic go-live; full archive conversion; unapproved paid services; unsupported performance promises; payment confirmation, offline billing, external AI and a broader hardware ecosystem (W5.1 review). No W7 scope |
| Execution | **AS WRITTEN**, internal slices below (execution order only) |
| Data | Synthetic only. No customer data, live financial transactions, commercial release, autonomous financial posting, automated payouts, WhatsApp API or paid AI. Any staging stays within approved environment, hosting and cost boundaries (none approved yet) |

## Six-axis pre-coding scan (Set 05 `99_Adaptive_Execution_Approval_Guide.md`, against `99ad217`)

| Axis | Score (0-2) | Reason |
|---|---|---|
| Domain | 2 | Opening balances (stock, value, receivables, payables), GST identity per legal entity, statutory documents; money and stock integrity |
| Change surface | 2 | Import / opening paths, authorization on existing endpoints, session handling, Stock Entry posting, invoice header, backup tooling |
| Data / integrations | 2 | Migration of the old system's exports (Xenia) - not available; restore into an isolated target; cloud staging not approved |
| Dependencies / recovery | 2 | Restore, restart, lost response, concurrent posting and export; backup automation and off-machine copy |
| Roles / UI | 2 | All role journeys (UX-07), shop-limited manager validation (GAP-W5-001), cashier denied paths (F-79), switched-off users (F-48) |
| Verification | 2 | Customer UAT (AT-01..10), accountant approval, actual printer and hardware, statutory applicability are external; representative performance needs a defined workload |
| **Total** | **12** | Controlled candidate. The score is recorded; it does not change authority. Execution stays as written |

## Inherited and cross-track items (handled first)

Source check against `99ad217` (developer, 24 Dec 2026). Reproduction details and regression scenarios are to be obtained from Aliya's candidate evidence; a defect is not assumed from the candidate's report alone.

| Item | Reported | Applicability in primary code (source evidence) | Planned action | Slice |
|---|---|---|---|---|
| F-79 | Cashier reaches manager functions by calling the server directly | **Confirmed (source).** `HsnController` `POST /api/hsn` (create HSN) and `POST /api/hsn/map-variant` (item tax mapping) carry only `[Authorize]`; handlers have no role check. `SuppliersController` `GET /api/suppliers` and `GET /api/suppliers/{id}` carry only `[Authorize]` | Server-side policies (manager/owner) on these endpoints; scan of every controller for write endpoints without a policy and handler check; allowed and denied tests | W6-0a |
| F-48 | A switched-off login becomes usable again | **Confirmed in a stronger form (source).** Tokens last 43,200 minutes (30 days); no per-request check that the user is still active or still has the token's role (`TenantResolverMiddleware` checks the tenant only). No screen exists to switch staff off (database only) | Per-request check of user active and a session version (role / switch-off invalidates older tokens); tests for switch-off, switch-on (old token stays invalid), role change | W6-0a |
| F-01 | Same goods receipt twice adds stock twice | **Goods receipt not affected (existing correction):** W3-1 (GAP-W2-009) - operation key required, `posted_operations`, purchase order row lock and pending check; tests `W3_GoodsReceiptPlace_Tests` (retry replays; two at once never over the ordered quantity). **Same class found in Stock Entry:** `POST /stock-entries` (`AddStockEntry`) has no operation key, so a retry can add stock twice | Operation key and replay for Stock Entry (and the screen), tests for retry and two at once; evidence reference for goods receipt | W6-0a |
| F-84 | Every bill shows the one GSTIN of GST Settings, also for a shop of another legal entity | **Confirmed (source).** `SalePostingService` takes the invoice GSTIN and legal name from the single active `GstConfigurations` row for every bill; `LegalEntity.Gstin` is not used on invoices; one invoice series per business (`InvoiceNumberGenerator`; part of GAP-W1-021). No screen edits an entity's GSTIN | Invoice identity from the shop's legal entity (correction within existing rules); the per-entity invoice series and cross-entity documents need the owner / accountant decision (DEC-01, W6-05) - escalated, with containment for a second GSTIN until decided | W6-0a (identity) / W6-05 (decision) |
| GAP-W5-001 | Older screens read the whole business for shop-limited users | Remediated W5.1-0a (tests) | Focused shop-limited manager validation: report pages, direct API, drill-down, export, cross-shop attempts; restrict any remaining path | W6-0b |

## Readiness by check (dependencies recorded before coding)

| Check | What can be done now | External dependency (blocker if missing) |
|---|---|---|
| W6-01 opening data | Preview / dry-run / reject / idempotent replay of product, party, stock-by-place, stock value and opening dues files with entity reconciliation, on synthetic files in the old system's format if known | Actual Xenia exports and their format (DEC-10); accountant approval of opening data; approved data scope |
| W6-02 recovery | Restore an independent backup into an isolated target, restart, count comparison, concurrent posting and export, lost response; backup automation and off-machine copy mechanism; missing-recent-backup warning assessed against requirements | Approved recovery targets, backup frequency, retention, storage location and hosting (DEC-10) |
| W6-03 regression and blockers | Exact-SHA regression; inherited security / money findings; AT rows with synthetic samples (component evidence) | Customer AT samples and signed disposition (AT-01..10); DEC-01 (AT-01 cross-entity B2B) |
| W6-04 UX / role journeys | All role journeys, negative and keyboard / narrow checks with synthetic data | Operator witnesses; actual printer and scanner (GAP-W5.1-001, GAP-W5-003) |
| W6-05 statutory | Verify that release is withheld while unresolved; record the applicability question | Owner / accountant decision on GST documents, e-invoice and e-way bill applicability; no paid integration |
| Performance (from W5.1-03) | Representative synthetic workload (catalogue size, history, counters, different and shared products, billing during import and reports, latency and interrupted responses, retries, resources); proposed targets for Product Lead disposition | Approved targets and hosting (DEC-10) |

## Slice plan and log

| Slice | Content | Checks / IDs | Merge and CI |
|---|---|---|---|
| W6-0a | Cross-track corrections: F-79 server authorization, F-48 session validity (session version, migration 81), Stock Entry key (F-01 class); tests | W6-03; NR-22, NR-25 | PR #74, `8414cf3d2b7c56281dc7406d462b4292f8ffd3df`, CI #237: backend 743/743, 81 migrations, frontend 388 |
| W6-0b | GAP-W5-001: shifts, collections history, open dues limited to the user's shops; 35-probe HTTP test | W6-03, W6-04 | PR #75, `c3e188efa86d66f9d31594d48e285f5061b27aeb`, CI #240 |
| W6-F84 | F-84 invoice identity per legal entity; owner edits entity name / GSTIN | W6-03, W6-05 | PR #76, `9bc92be36cf4cb2cff3ea23f4e6f97885819f981`, CI #243 (laptop 748 / 745 + 3 CI-only) |
| W6-1a | Opening import: customers, suppliers, customer and supplier dues (preview, import, replay, rejection log) | W6-01; NR-23, NR-24 | PR #77, `9e96222f4dadd6e9fefa14ff9eb8d20a157060d5`, CI #246 |
| W6-1b | Opening stock by shop / godown with unit cost | W6-01 | PR #78, `73cc056530382b37e9f49205ff6e69d47371fc44`, CI green: 752/752, 81 migrations (run number not recorded) |
| W6-2 | Backup second copy and retention, scheduled task, receipt, no-recent-backup warning, restore count comparison and isolated service steps, runbook | W6-02; NR-22, NR-24 | PR #79, `fdb8e2fead5e547a707dec15da0564b8ab2b723f`, CI #252 (laptop 752 / 749 + 3, frontend 401) |
| W6-3 | Synthetic volume and read-load scripts, proposed (not approved) targets | W6-02, W6-03; NR-22 | PR #80, `79bdc61353aed7b9d340cab5e1d08bedf29ffd9a`, CI #255 |
| W6-4 | AT-01..AT-10 component evidence step in CI, acceptance rehearsal and role journey sheet, release gate list | W6-03, W6-04, W6-05; NR-25, UX-07 | PR #81, `19904946204e39f3027dda7d21a4b22f96ad8d3b`, CI #258 |
| W6-5 | Fixes from the manual check (Void on another shop's bill, restore script, backup form, icon, perf doc, seed batches) | W6-02, W6-04 | PR #82, `122d2e9912903ad42e20082e770a3556a11fe46b`, CI #261 (PR run #260); laptop frontend 404 |

Slices are an execution order only. A blocked external dependency is recorded with its exact blocker and the affected release gate stays open; unaffected work continues.
