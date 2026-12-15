# W1 · Enterprise shell, cloud access, catalog and rates: entry record

Prepared 15 Dec 2026 before any W1 code change. Developer record for review; not an acceptance.

## 1. Source linkage

| Field | Value |
|---|---|
| Instructions repo URL / full SHA | **UNRESOLVED** (Redsky-LLP governing repo; to be supplied) |
| W1 post URL | **UNRESOLVED** (W1 discussion link to be recorded) |
| Application repo | https://github.com/sreek4nth/Project-23-Retail-Management-Solution-Code (private) |
| Accepted start SHA | `dc3319edeae8ee606082e0044d0a70c80eecc1a0` (tree `e35929b3…`; W0 technical objective substantially achieved; formal W0 acceptance pending) |
| Prior sanitized code-only Repomix | `b86980af92f6c71ea74f284df423601dbcaa5c26a8c09287343deb40b16dc7c8` (909/1,006, Review repo `w0/repomix/`) |
| Baseline reproduced | Yes, at W0: backend 491/491 (`w0/capture/w0_backend_c1.trx`), frontend 128/128, 43/43 migrations, tested tree = start SHA (`differences=1`, local config only) |
| Product Owner / reviewer | **UNRESOLVED** |
| Approved W1 additions | GAP-W0-002 (bounded search, W1); GAP-W0-003 (controlled dependency remediation, W1/W2); cloud readiness assessment (§4 of the senior decision) |

## 2. Requirement trace through actual C4 code

| Req | What C4 has today | Gap to W1 contract |
|---|---|---|
| NR-01 entities/shops/godowns/counters, owner switch | `Tenant` (Name, Slug, IsActive) = isolation boundary via one global EF query filter. `ShopConfiguration` pins **one** `StoreId` per tenant (shift, invoice series and reconciliation use it). No legal entity, shop, godown or counter entities. `InventoryStock` has one row per variant (no location) | **Add** separate group (≈ tenant) → legal/GST entity → shop → godown → counter model; no hard-coded shop count; owner switch; read-only consolidated scope |
| NR-02 / ENG-07 per-scope permissions | Single `UserRole` enum per user (SuperAdmin, BoutiqueOwner, StoreManager, Cashier) and five role policies. No entity/location/action grants; no separate cost, rate-override, export, refund or support privileges | **Add** server-resolved grants (user × scope × capability), enforced on API, queries and exports; keep roles as base templates |
| NR-04 search + classification | `SearchSellableProducts` substring on name/code/SKU/barcode, unbounded, ordered by name (GAP-W0-002). `Category` exists; mandatory classification is only category | **Adapt**: bounded, paged, scoped search; approved mandatory classification (manufacturer/category per DEC); inline create |
| NR-05 units | No unit model; quantities `numeric(18,3)` since C1 | **Add** item-specific alternate units with exact conversion and frozen snapshots; final units and precision **DEC-06 / DEC-04** |
| NR-06 five rates + override | One `SellingPrice` (+ `Mrp`) per variant; C4 price-override with approval token at sale time | **Add** five configured rate categories, per-line selection, authorized override reusing the C4 approval-token pattern; names and precedence **DEC-03** |
| NR-07 price history | Sale-line snapshots (`ListUnitPriceSnapshot`, etc.) exist; no rate history query | **Add** scoped read of historical customer/supplier rates from posted snapshots; opening history labelled as import or future data |
| NR-22 / ENG-01–09 configuration | `appsettings` + env; `ShopConfiguration` (cutoff, timezone, limits); no versioned, levelled settings | **Add** setting definitions, platform → entity → shop → counter → user resolution, versions, audit (CTL-13, OPS-15) |
| UX-02 / ENG-12 shell | `Layout` / `Sidebar` / `Topbar`, "BoutiquePOS" branding in 11 files, **about 2,070 inline `style={{…}}` blocks**, no design tokens; not responsive at 390 px (W0 baseline) | **Add** Retail identity, tokens, shared components, scoped navigation, persistent entity/shop context and switch rules; pages migrate W2–W5 |
| CTL-15 / ADM-20 / OPS-14/21/22 privileged and support access | Login lockout (`FailedLoginCount`, `LockedUntil`), manager PIN, audit log. No MFA, no time-bounded support grants, no login-failure event stream | **Add** policy and enforcement; MFA mechanism to be agreed (release gate) |

## 3. Six-axis pre-coding scan (Set 03 · 03)

| Axis | 0–2 | Note |
|---|---|---|
| Domain rules | 2 | Scope, grants, rates and units change who may see or post what |
| Change surface | 2 | New entities and migrations, middleware, many endpoints, new shell over 2,070 inline-styled blocks |
| Data / integration risk | 2 | New migrations on posted-data tables (stock location, rate snapshots); must preserve C4 posted identities |
| Dependencies / state | 2 | DEC-01/03/06 unresolved; .NET builds not possible in the AI workspace (NuGet blocked); single-laptop test runs |
| Workflow breadth | 2 | Every role and route affected by scope |
| Validation burden | 2 | Six W1 checks with allowed and denied paths, plus the full 491+128 regression after every slice |

Total 12/12: highest risk. Recommendation: execute **AS WRITTEN**, in small vertical slices, each with its own tests and a full regression. DEC-blocked rules are recorded as blockers per the post ("record the exact blocker and continue independent approved work"). That's not a sequence change. A proposal is made only for items outside the contract (cloud readiness B1–B5).

## 4. Unresolved inputs and their effect

| Input | Blocks | Continue with |
|---|---|---|
| DEC-01 entity structure | Which entities/shops exist, issuer rules, cross-entity posting (excluded anyway) | Generic model and grants; synthetic Entity A/B, Shop A/B fixtures |
| DEC-03 rate names / precedence | Final rate labels, defaults, override thresholds | Five configurable rate slots, per-line selection, audit; labels as configuration |
| DEC-06 / DEC-04 units and precision | Real units, conversion factors, rounding | Conversion mechanism with exact decimals, snapshots; fixtures only |
| Set 05, missing W0 inputs, instructions SHA, reviewer access | Completion format, pinning | Recorded as unresolved |
| CI / hosted environment (proposal B) | Independent build evidence, test env | Engineer laptop runs (as in W0) |

## 5. Proposed slice order (contract order; DEC-dependent rules last)

1. **Foundation:** cloud readiness A1–A4 (in contract) + test fixtures for two entities/shops/counters.
2. **Scope and grants (NR-01, NR-02, ENG-07):** model, migrations, server-resolved scope, consolidated read-only, denial without data leak.
3. **Configuration framework (ENG-01–06/09, CTL-13, OPS-15, ADM-01–04/19):** definitions, inheritance, versions, audited admin APIs.
4. **Shell and design system (UX-02, ENG-12):** Retail identity, tokens, shared components, scoped navigation, shop switcher with draft and in-flight rules; 1440/1024/390 evidence.
5. **Catalog and search (NR-04, GAP-W0-002):** bounded scoped search, classification, inline create.
6. **Units (NR-05)** → 7. **Rates and history (NR-06, NR-07)**: mechanisms with DEC-pending values as configuration.
8. **Privileged/support access (CTL-15, ADM-20, OPS-14/21/22, W1-06).**
9. W1-01…W1-06 + UX check, Repomix, evidence, submission.

GAP-W0-003 (axios ≥ 1.20.0, react-router ≥ 7.18.5) is done as one controlled change with full regression, early in slice 4 (the shell touches routing).
