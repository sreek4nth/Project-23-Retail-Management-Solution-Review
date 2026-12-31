# UI/UX productization P1 to P5d (design package adapted, rebuilt in our code)

Answers the Product Lead direction of 28 Dec 2026 (20:21): comprehensive UI/UX productization with Aliya and client
demonstration readiness, engineering preserved. Baseline before P1: `1914f494ffac3411b7cc527bed55e552a4d15bea`
(W7-4, CI #276). Synthetic data only; no customer cutover; the client demonstration is separate from production
acceptance.

**Method.** Aliya's design package (her candidate `56fb6a41adac7fe4bcc5199cc4bed216c0ffc94a`, based on our older
`26b23f8`) was **not merged** (her note: "Please don't merge it automatically, sir didn't approve that. Take the small
parts by hand, and build the pages in your own code."). Every screen was decided **Adapt**: her look (tokens,
layouts, components) rebuilt in our code on our current routes, roles and services. Copied whole: her `index.css`
(header comment), `Icon.tsx`, `dates.ts`. No backend file changed in P1 to P5c.

## Slices

| Slice | PR | Main after merge | CI on main | Frontend tests | Content |
|---|---|---|---|---|---|
| P1 | #88 | `5e87cbc` | #279 success 5m56s (PR run #278, 5m49s) | 423 | Design base (tokens, type), 8-group menu by role (same lines per role as before, test), top bar, shop switcher, stock transfers trial page |
| P2 | #89 | `c5d39bf` | #282 success 5m44s | 426 | Counter layout, payment window (To pay, change to give, still due, on credit), UPI QR with amount, POS page, receipt print bar (printed receipt unchanged) |
| P2b | #90 | `535dde0` | #285 success 5m28s | 431 | Counter bill lines as a compact table; item search on top of the side column; painter choice in the bill summary |
| P3 | #91 (to confirm) | not recorded here | green at merge (run number not recorded here) | 434 | Purchase orders head and links; direct purchase in three boxes; supplier documents; PO-bill warnings; GRN column names |
| P4 | #92 (to confirm) | not recorded here | green at merge (run number not recorded here) | 437 | Dashboard: My shift / Open counter, compact cards, Needs attention (names what it checks; adds supplier bills to check) |
| P5a | #93 (to confirm) | `c2dec46` | green at merge (run number not recorded here) | 465 | 28 everyday pages: shared page head, tables, notes, buttons |
| P5b | #94 | `0519ec8` | **#297** success 5m42s | 509 | 44 report, purchase-detail, admin, settings, GST, integration and device pages; restores 3 conditional colours lost in P5a |
| P5c | #95 | `8af0e4536bcb09c3bce3d4ad344bfedcbf6db11c` | #300 success 5m39s | 512 | Sign-in page (Enter signs in, labels tied, autocomplete), last 4 admin pages, about 18 older dialogs in the shared window style |
| P5d | #96 | `1468f81` | green at merge (run number not recorded here) | 513 | Counter screen as in Aliya's counter: Find an item window (F2), Stock and GST columns, summary column with To pay and Pay |
| P5d round 2 | #97 | **`d9498cb7244abf887075ebcbe789a426fd6c7c53`** | **#307** success 6m9s | **513** | After laptop review: shift line in the top bar, Find a customer window (F10), Sell on credit in the summary, rate under its line, one row per item |

CI #307 summary at `d9498cb` (latest): backend 780/780 executed and passed, 82 migrations; frontend 513/0/0; cutover scripts 32/0; container smoke PASS. CI #300 summary at `8af0e45`: backend total 780, executed 780, passed 780 (RESULT: PASS), 82 migrations; frontend 512/0/0; cutover scripts 32/0; container smoke PASS (readiness 200, correlation id echoed, no detail leak, SPA served, API requires auth); AT-01..AT-10 component evidence all COMPONENT_PASS except AT-10 (no automated test), AT acceptance NOT_RUN. Backend on every merge: 780/780, 82 migrations (unchanged since W7-4). Laptop runs (developer-reported) matched each
expected frontend count; P5c on `0519ec8`: 118 files / 512 passed.

| Repomix | XML SHA-256 | Coverage | Artifact digest |
|---|---|---|---|
| CI #300 at `8af0e45` (P5c) | `6a4c41a809ea662c4d68fbf663a84b513117f2a5e1c6a98e7bd24322fc688ec5` | 1450 / 1582 | `sha256:801251898e76087603f0bb0cb968fe6948b2b9ce7c9c7bfe2a88ca5200b7d34b` |
| **CI #307 at `d9498cb` (P5d round 2, latest)** | `e2fafb4d98347441b1eb300a45b160152bb5d707635769d8645c0969942dbe95` | 1450 / 1583 | `sha256:3e45ff358bb9fb584442d739e98be06e6f19a416f5aff4392e61ca75c0f964c8` |

The P5b first PR run's AT-01 and AT-07 COMPONENT_FAIL came from the GAP-W7-005 window; CI #300 shows them COMPONENT_PASS. Values are copied from the CI summaries (reported). Individual artifact contents are not independently verified here.

## What was preserved (engineering)

| Area | How it was kept | Evidence |
|---|---|---|
| Calculations | No change to sale, tax, discount, costing or reconciliation code; screens call the same services | backend 780/780 on every merge; all earlier frontend tests unchanged and passing |
| Inventory and purchases | Same posting paths; P3 adds warnings that a PO's bill is posted from its goods receipt (stock added once) | `P3Purchases.test.tsx` |
| Authorization | Menu per role identical to before (`navigation.test.ts` compares each role's lines with the old menu); the server keeps enforcing roles; cashier dashboard asks for no manager data | `navigation.test.ts`, `DashboardPage.roles.test.tsx`, `P4Dashboard.test.tsx` |
| Printed documents | A4 invoice and estimate, GST invoice, thermal receipt and test print not restyled | `documents.test.tsx`, `ThermalReceipt.test.tsx`, `W5Print.test.tsx` unchanged |
| Regression | Each slice adds its own tests (P2 3, P2b 5, P3 3, P4 3+, P5a 28 checks, P5b 44 checks, P5c 3) | CI |

Not added on purpose (would be new business scope): the design package's extra direct-purchase fields (received
date, tax on freight, printed total, due date, cash discount).

## P5d: counter as in Aliya's counter screen

Requested by the developer on 31 Dec with two of her counter screenshots. Round 1 (#96) took her layout; the
laptop review the same day found the customer search still in a box, the shift notice as a box under the scan row and
tall lines (rate choice under the price), fixed in round 2 (#97). Her key layout (F8 change line, Shift+F3 new
customer, Shift+F2 estimates) was **not** taken: those are new functions; our keys stay. Evidence: `P5d_counter.png`,
`P5d_find.png`, `P5d_customer.png`, `P5d_laptop_counter.png` (developer laptop, synthetic walkthrough data),
`P5d_CI307.png`.

## Corrections during the round

- P5a's conversion dropped three conditional colours (low stock at zero, shift variance, disputed supplier bill row).
  Found in review the same day; restored in P5b (the P5a merge was already on main). Values and texts were never wrong.
- P5d round 1 was applied on the laptop from an older download (the browser saved later copies as "(1)", "(2)");
  round 2 was then applied from the newest copy on a new branch. The apply step now picks the newest zip.
- P2b: the item search was below the fold on a 1366 × 768 counter and the painter choice squeezed the customer search;
  both moved before merge.

## CI observations (not product defects)

- **GitHub Actions minutes.** December's included minutes were nearly used (gross $13.72, fully covered by the free
  allowance, $0 billed); P5b's checks queued for several hours. A change of CI triggers (pull requests to main and
  main only) is prepared and **awaits approval**; nothing was enabled that costs money.
- **Time-of-day backend tests.** P5b's first PR run started about 04:30 IST and failed 10 backend tests (daily
  reconciliation, shift attribution, sale void, one shop-scope probe). The product takes the business day in shop time
  (Asia/Kolkata, cutoff 04:00, `BusinessDayResolver`); about 30 older test files take "today" as the UTC date. The two
  differ from 04:00 to 05:30 IST, so these tests fail only in that window. The daytime re-run passed 780/780. Recorded
  as **GAP-W7-005**; until fixed, CI is not run in that window.

## Repository visibility

The code repository is Public, as instructed earlier by the Product Lead (date to be confirmed in the review
comment). It holds synthetic data only; no credentials, customer data or sensitive configuration (Repomix is
sanitized in CI).

## Demonstration readiness

- Integrated paint-shop day walkthrough (15 steps, about 41 minutes, setup list, timing sheet for two rehearsals with
  Aliya, open points) kept as a shared doc; rehearsal with Aliya **NOT_RUN** yet.
- Before / after screenshots: `evidence/` (synthetic mock data for before/after; laptop screenshots where named).
- Screen decisions: walkthrough sheet, all screens **Adapt** (user decision 29 Dec: "adapting her is good only style
  okay not merging her code").

## Status

| Check | Status |
|---|---|
| UI/UX productization P1 to P5d | implemented, merged, CI green; independent verification pending |
| Client demonstration rehearsal | NOT_RUN (walkthrough and timing sheet ready) |
| Customer acceptance / cutover | NOT_RUN / BLOCKED (not authorized) |
| Carried-forward engineering items | unchanged: concurrent billing NOT_RUN, large import PARTIAL, CPU/memory NOT_VERIFIED, pooling NOT_VERIFIED, main-entity fallback OPEN, scanner/printer BLOCKED, cloud PENDING, backup policy PARTIAL; GAP-W7-001 runtime smoke NOT_RUN; GAP-W7-002 complete reconciliation PARTIAL; GAP-W7-003 independent verification pending |

GAP-ANALYSIS: new **GAP-W7-004** (stock transfer between different legal entities / GSTINs not checked) and
**GAP-W7-005** (time-of-day-dependent backend tests). CUSTOMER VALIDATION QUEUE: one new question for Nandu's CA
(stock transfer between shops with different GSTINs), with DEC-01.
