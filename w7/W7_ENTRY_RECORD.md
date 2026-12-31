# W7 entry record - Cutover support and warranty (preparation)

| Field | Value |
|---|---|
| Phase post | W7 · Cutover support and warranty (Approval draft), Set 05 W7 phase post (text received 27 Dec 2026). Discussion URL: **UNRESOLVED** (to be recorded when the W7 post is published) |
| Authorization | W6 review, 26 Dec 2026 (https://github.com/Redsky-LLP/Project-23---Retail-Management-Solution/discussions/8): "W6 — BOUNDED CORRECTIONS AND QUALIFICATION REQUIRED. W7 — INDEPENDENT PREPARATION AUTHORIZED." Preparation only: cutover rehearsal, rollback, release documents, training, support readiness, runbooks, configuration readiness, release evidence. **Actual customer cutover is not authorized.** W7 preparation does not assume the open W6 gates are satisfied |
| Code repository | https://github.com/sreek4nth/Project-23-Retail-Management-Solution-Code (public) |
| Review repository | https://github.com/sreek4nth/Project-23-Retail-Management-Solution-Review (public) |
| Start SHA (authorized baseline) | `122d2e9912903ad42e20082e770a3556a11fe46b` (W6 tested revision, PR #82, CI #261; Repomix XML SHA-256 `30032f21742a5c65b99b07e601b27d536afe1ee2e02a72c668f31ac9c3646f8b`, 1412 / 1520 files) |
| W6 corrections reconciled | `450bc55195be4c93bd8bb36383100daf04e11636` (PR #83, CI #264; Repomix XML SHA-256 `b56cfa22e23b48a33840d66bb7132934e3eb401bf5c3f67d43ba2417239e350f`, 1421 / 1529 files). The W7 work branches from this commit, so the release candidate contains the bounded W6 corrections (review section 17: "Reconcile the bounded W6 corrections into the subsequent tested release candidate") |
| W6 submission | review repository `65214bacb18f53101089ba9c3a78e96782e2ab7f` (`w6/corrections/W6_CORRECTIONS_SUBMISSION.md`); W6 decision pending |
| Final tested SHA (W7 preparation) | `5493477e1671eb796f6d5a986057424c8e6d245f` (W7-0, PR #84, CI #267; Repomix XML SHA-256 `d3247dbc4fa3f251f00241b98c1d3e110b78efafd1391f29b11ee7cf840fa645`, 1426 / 1548 files). Release candidate for rehearsal; not a customer release |
| Instructions repository URL / full SHA | **UNRESOLVED** - maintainer reconciliation item. The Set 05 archive checksum is provenance only and is not substituted for a Git commit |
| Product Owner / reviewer | Product Lead (reviewer of W6); formal assignment **UNRESOLVED** |
| Mandatory inputs read | W7 phase post (text); Set 02 `phase-feeders/W7_Implementation_Feeder.md`; W6 review sections 13-17; code `docs/w6/Release_Gates_W6.md`, `Backup_and_Recovery_Runbook.md`, `Acceptance_W6-4.md`. Set 01 Product Bible, Set 02 `04`, `07`, `09`, `10`, `11`, Set 04 `08_Release_Readiness_Checklist.md` as summarised in the W6 records; not re-read in full for this preparation |
| Requirements | NR-25 (cutover, observation, training, support handover), UX-08 (enterprise interface on the actual release, first-day staff access and shop context) |
| Checks | W7-01, W7-02, W7-03 (+ applicable UX check of Set 02 `07`) |
| Excluded | Unapproved cutover, unsupported feature promises, new scope inside warranty; no automatic rollout |
| Execution | **AS WRITTEN** for the preparation part; the cutover part waits for the customer, accountant and Product Owner decision |
| Data | Synthetic only. No production deployment, live data, commercial transaction, automated payout, WhatsApp API, paid AI or cloud spend |

## Six-axis pre-coding scan (against `450bc55`)

| Axis | Score (0-2) | Reason |
|---|---|---|
| Domain | 2 | First trading day: opening balances, stock value, invoices under each GSTIN, cash and tenders |
| Change surface | 1 | Preparation is documents and scripts; one small code change for the deployed build identity (W7-03) |
| Data / integrations | 2 | Final Xenia export and opening reconciliation are external; restore and rollback on the shop computer |
| Dependencies / recovery | 2 | Freeze, rollback point, restore, pause rules, device swap, safe retry |
| Roles / UI | 2 | First-day role landing, shop context and denied paths for every role (UX-08) |
| Verification | 2 | Customer signature, accountant approval, actual hardware and site are external |
| **Total** | **11** | Controlled candidate; the score does not change authority. Execution as written |

## Readiness by check

| Check | Can be done now (synthetic) | External dependency (blocker for the real check) | Status now |
|---|---|---|---|
| W7-01 freeze and rollback | Rehearsal on two `restoretest` copies: freeze, final openings from synthetic files with reconciliation and replay, rollback point, smoke, rollback restore and timing (`docs/w7/W7_Cutover_Rehearsal.md`) | Go decision; final Xenia export; accountant-approved openings (DEC-10c); rollback decision owner; signed release | Rehearsal **PASS** (developer-reported, synthetic, 28 Dec); real cutover **BLOCKED / not authorized** |
| W7-02 first day and handover | First-day checklist, support playbook, defect / change log, training guide with sign-off (`docs/w7/`) | Named contacts and support owner; commercial terms and warranty start; training of the actual staff; backup policy (DEC-10d) | Documents ready; **BLOCKED** for names, terms and the actual day |
| W7-03 smoke at the cutover SHA | Read-only smoke script (ready, build = release commit, role sign-in, role, shop context, owner-only refusal); Admin centre This build; manual sale / receipt / shift on the copy | The actual release on the shop computer; actual printer and scanner (G-08, G-09) | Implemented (W7-0, CI #267); rehearsal copies **14/14 PASS**; actual release machine NOT_RUN |
| UX check (Set 02 `07`) | Role landing and shop context per role at the release commit; denied screens; narrow window | Operator witnesses | NOT_RUN |

## Open W6 gates carried (not assumed satisfied)

G-01 acceptance, G-04 retained limitations, G-05 migration, G-06 backup policy, G-07 independent verification,
G-08 printer, G-09 scanner, G-10 performance (PARTIAL), G-11 statutory, G-12 merchant QR, G-13 supplier samples,
G-14 privileged MFA, G-16 approvals; cloud qualification (NR-22) BLOCKED. W7 adds no closure to any of them.

## Slice plan and log

| Slice | Content | Checks / IDs | Merge and CI |
|---|---|---|---|
| W7-0 | Deployed build identity: `GET /api/system/build` (signed-in only), Admin centre "This build", image label and assembly revision checked in CI; read-only first-day smoke script; `docs/w7/` runbook, rehearsal with fixtures, first-day checklist, support playbook, defect / change log, training guide, configuration readiness, release notes | W7-01 (rehearsal), W7-02 (documents), W7-03; NR-25, UX-08; G-03, G-15 | PR #84, `5493477e1671eb796f6d5a986057424c8e6d245f`, CI #267 (PR run #266): backend 763/763, 81 migrations, frontend 406; laptop 763 / 760 + 3 CI-only |
| W7-1 (laptop) | Rehearsal R0-R7 on synthetic copies; smoke JSON; rollback time | W7-01, W7-03 | 27-28 Dec: rehearsal PASS (developer-reported), smoke 14/14 on both copies, one caught failure (mistyped DB password), rollback ~10 min; `w7/rehearsal-2026-12-28/README.md` |

| W7 review | 28 Dec 2026: W7 independent preparation PASS WITH ACCEPTED LIMITATIONS; UI/UX productization AUTHORIZED; Findings A and B (MANDATORY_GATE) | — | — |
| W7-2 | Finding A: release smoke acceptance (mandatory checks, SHA, roles, approved shop scope; PASS / FAIL / INCOMPLETE). Finding B: after-rollback reconciliation procedure and tool; 22 node tests in CI | W7-01, W7-03; GAP-W7-001, GAP-W7-002 | PR #85, `980e6ae5f8f1caf45d4e74746fca3ff730f7d59c`, CI #270: backend 763/763, frontend 406, cutover scripts 22/22; laptop 22/22 |
| W7-2 R8 (laptop) | After-rollback rehearsal on the synthetic copies: PO-005, GRN-005, INV/26-27/0118 found, re-entered in order with the same numbers, compare MATCH, NEEDS_SIGNOFF | W7-01; GAP-W7-002 | 28 Dec: `w7/qualification-w7-2/README.md` |

| W7 correction review | 28 Dec 2026: W7 bounded corrections PASS WITH ACCEPTED LIMITATIONS; productization CONTINUE; baseline 980e6ae; GAP-W7-003 AUTHORIZED | — | — |
| W7-3 | GAP-W7-001 / -002 residual safeguards (role binding, shop inventory; complete reading, stock per place, dues and payables) | GAP-W7-001, GAP-W7-002 | PR #86, `e966cdc71fcd3d49d1ac5e1a9bd15b14812b9a29`, CI #273: 763/763, 406, scripts 32/32 |
| W7-4 | Barcodes of existing items (add, correct, remove, pack unit; migration 82) | GAP-W7-003 | PR #87, `1914f494ffac3411b7cc527bed55e552a4d15bea`, CI #276: 780/780, 82 migrations, 417, scripts 32/32; laptop 777/780 (3 CI-only), 417 |

| Productization direction | 28 Dec 2026 20:21: UI/UX productization with Aliya and client demonstration readiness; engineering preserved; proceed autonomously | — | — |
| P1 | Design base, 8-group menu by role, top bar | UI/UX | PR #88, `5e87cbc`, CI #279: 780/780, frontend 423 |
| P2 | Counter, payment window, UPI QR, receipt print bar | UI/UX | PR #89, `c5d39bf`, CI #282: 780/780, 426 |
| P2b | Counter bill lines table, search on top, painter in summary | UI/UX | PR #90, `535dde0`, CI #285: 780/780, 431 |
| P3 | Purchase screens; PO-bill warnings; GRN column names | UI/UX | PR #91 (to confirm), CI green at merge (run not recorded): 434 |
| P4 | Dashboard; Needs attention names its checks | UI/UX | PR #92 (to confirm), CI green at merge (run not recorded): 437 |
| P5a | 28 everyday pages on the shared page style | UI/UX | PR #93 (to confirm), `c2dec46`, CI green at merge (run not recorded): 465 |
| P5b | 44 report, admin, settings, GST, integration, device pages; 3 P5a colours restored | UI/UX; GAP-W7-005 observed | PR #94, `0519ec8`, CI #297: 780/780, 509 (first PR run: 10 time-of-day failures, re-run green) |
| P5c | Sign-in page, last admin pages, older dialogs | UI/UX | PR #95, `8af0e4536bcb09c3bce3d4ad344bfedcbf6db11c`, CI #300: 780/780, 82 migrations, 512, scripts 32/0, Repomix `6a4c41a8…8ec5` (1450/1582); `w7/productization-p1-p5c/README.md` |
| P5d | Counter as in the design package's counter (Find an item window, Stock and GST, summary column) | UI/UX | PR #96, `1468f81`, CI green at merge (run not recorded): 513 |
| P5d round 2 | Shift line in the top bar, Find a customer window, compact rows | UI/UX | PR #97, `d9498cb7244abf887075ebcbe789a426fd6c7c53`, CI #307: 780/780, 82 migrations, 513, scripts 32/0, Repomix `e2fafb4d…dbe95` (1450/1583) |
| S1 | Stabilization slice 1: CI triggers (approved), GAP-W7-005 test dates, GAP-W7-004 cross-entity transfer refusal | CI / tests / bounded server rule | PR #98, `8dbd8e47ba8ec41ee46e80ae18d1bb584b55c31e`, PR run #308 and main run #309: 790/790, 82 migrations, 513, scripts 32/0, Repomix `5c5f4a3b…0211f` (1452/1585); `w7/s1-stabilization/README.md` |

GAP-ANALYSIS: NO_NEW_NONBLOCKING_GAPS at entry. CUSTOMER VALIDATION QUEUE: the W7 names and terms (contacts,
support owner, warranty start, rollback decision owner, training dates) are added as DEC-14 in the agenda.

Productization round (P1 to P5d): GAP-ANALYSIS: new GAP-W7-004 (stock transfer across legal entities / GSTINs,
CA decision) and GAP-W7-005 (time-of-day-dependent backend tests). CUSTOMER VALIDATION QUEUE: stock transfer between
shops with different GSTINs added for Nandu's CA with DEC-01.
