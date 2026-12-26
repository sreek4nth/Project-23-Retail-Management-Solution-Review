# W6 check run (W6-01 .. W6-05, performance, cross-track items) - for the W6 completion review

Project 23 Retail Management Solution. Code repository: https://github.com/sreek4nth/Project-23-Retail-Management-Solution-Code

**Status: ready for the consolidated W6 review, 26 Dec 2026.** Results below are proposed; acceptance is the reviewer's decision. A gate is not closed by an implemented correction alone.

- **Start SHA:** `99ad2175b3574e46ea29d8785c3a65eafb8e1724` (W5.1 final, CI #234).
- **Final tested SHA:** `122d2e9912903ad42e20082e770a3556a11fe46b` (merge of PR #82, W6-5). CI run **#261** on `main` for that commit: green: backend 752/752 passed (0 failed, 0 not executed), 81 migrations; frontend 404 tests, 0 failures; production build; sanitized Repomix (XML SHA-256 `30032f21742a5c65b99b07e601b27d536afe1ee2e02a72c668f31ac9c3646f8b`, 1412 / 1520 files; artifact digest `sha256:c20cf92078b840da39b51dca60f2ce482faba21559bdde6c8be6fcb61d13576c`); container smoke test. AT component table: `W6_AT_COMPONENT_CI261.md`.
- **Manual check:** `manual-check-2026-12-26/` (developer-reported).
- **Slice evidence:** `slice-evidence/` (W6-0a refusal and CI screenshots, W6-0b 35-probe table).

**Fixtures.** Synthetic only. Tests create their own tenants. The manual check used the `c4-walkthrough` demo store (C1 / C2 / S3, godowns G1 / G2, a made-up test GSTIN for the second entity).

**Environment.** CI: GitHub Actions with PostgreSQL. Manual: developer laptop, server / client / database on one machine. No staging or cloud environment is approved; none was used.

**Evidence labels (Set 05):** artifact-verified (CI on the merge commit) · developer-reported (manual) · source-inferred · NOT_RUN · BLOCKED · NOT_VERIFIED.

## Cross-track items (handled first)

| Item | Correction | Evidence | Result (proposed) |
|---|---|---|---|
| F-79 / GAP-W6-001 cashier reaching manager APIs | W6-0a (PR #74): server policies on HSN create / map and supplier list / detail | `W6_0a_Security_HttpTests` (artifact-verified); manual: cashier `/suppliers` refused (slice-evidence) | Correction implemented; independent verification pending. Note: the pages still open by address (N-W6-3) |
| F-48 / GAP-W6-002 switched-off login usable again | W6-0a: per-request check of active user, role and session version (database trigger raises the version) | `W6_0a_Security_HttpTests` (artifact-verified: switched off -> refused; on again -> old token still refused; new sign-in works; role change invalidates) | Correction implemented; **manual NOT_RUN** - no screen exists to switch a user off (new GAP-W6-006) |
| F-01 class / GAP-W6-003 Stock Entry twice | W6-0a: operation key required, replay, row lock | Stock entry key tests (artifact-verified); goods receipt already keyed since W3-1 | Correction implemented; verification pending |
| F-84 / GAP-W6-004 one GSTIN on every bill | F-84 slice (PR #76): invoice identity per legal entity; entity without GSTIN refused (`entity_gstin_missing`); owner edits entity name / GSTIN (audit 135) | `W6_F84_InvoiceIdentity_Tests` (artifact-verified); manual item 2 | Identity correction implemented. **Per-entity invoice series and cross-entity documents: BLOCKED (DEC-01)**; release of a second GSTIN withheld until decided |
| GAP-W5-001 shop-limited users on older screens | W6-0b (PR #75): shifts, collections history and open dues limited to the user's shops | `W6_0b_ShopScope_HttpTests` 35 probes (21 PASS, 7 PASS by refusal, 7 NOT_VERIFIED by marker; mixed 400 / 403 / 404 codes); manual item 1 | Remediation extended; independent verification pending |

## By check

| Check | What was done | Result (proposed) | Blocker / what stays open |
|---|---|---|---|
| **W6-01** opening data | W6-1a (PR #77): customers, suppliers, customer dues, supplier dues - preview (dry run, statuses, entity totals, batch hash), owner-only import of new rows, rejection log, replay by key. W6-1b (PR #78): opening stock by shop / godown with unit cost | **PARTIAL.** Tests (artifact-verified); manual item 3: refusal before customers, import, second run adds nothing, entity totals, stock by place and opening due correct | Real Xenia exports and columns (DEC-10); accountant approval of opening data: **BLOCKED** |
| **W6-02** recovery | W6-2 (#79): backup with SHA-checked second copy and retention, daily scheduled task with a per-user password file, receipt, dashboard "no recent backup" warning (no policy = nothing overdue), restore into an isolated copy with count comparison and isolated service steps; W6-5 fixes | **PARTIAL.** Manual item 4 (one laptop): backup, task result 0, receipt recorded, restore 13 / 14 counts equal (the 14th explained), isolated service ready, restore test recorded. Concurrent posting / export and lost response: by existing automated tests (W5 bulk jobs, operation keys), not re-run by hand | Approved backup policy, frequency, retention, off-machine storage and recovery targets (DEC-10, GAP-W5.1-003 MANDATORY_GATE). Local rehearsal is not a production backup service |
| **W6-03** regression and blockers | Exact-SHA CI on every merge (#237 … #261). W6-4 (#81): AT-01..AT-10 mapped to test classes; CI writes `at-component.md` per run | **PARTIAL.** Cross-track corrections above; AT component evidence per CI run (COMPONENT_PASS rows are not acceptance). Every AT row: **NOT_RUN** as acceptance | Approved customer samples, integrated run, witness, signed disposition (AT-01..AT-10); AT-10 needs the customer representative; DEC-01 for AT-01 cross-entity |
| **W6-04** UX / role journeys | Manual item 6 (short sample, 10 rows) | **PARTIAL.** 6 PASS, 2 PARTIAL (keyboard customer pick, narrow window), 2 NOT_RUN (no switch-off screen) | Operator witnesses; actual printer and scanner (GAP-W5-003, GAP-W5.1-001); full journey list in code `docs/w6/Acceptance_W6-4.md` |
| **W6-05** statutory | Invoice identity per entity (F-84); applicability question recorded (gate G-11) | **BLOCKED** | Owner / accountant decision on GST documents, e-invoice and e-way bill applicability; no paid integration. Release stays withheld where a required capability is missing |
| **Performance** (GAP-W5-002, GAP-W5.1-002) | W6-3 (#80): synthetic volume seed and 15-measure read-load script with proposed (not approved) targets; W6-5 batches | **NOT_RUN.** Laptop attempt stopped (F-W6M-04: one 3000-item import job > 5 min with SQL log on; screens waited) | Shop's real size, shop computer, approved targets (DEC-10). New GAP-W6-005 |

## Release gates

Code `docs/w6/Release_Gates_W6.md` lists G-01..G-16. None is closed. Status after the manual check: G-01 OPEN, G-02 OPEN, G-03 PARTIAL (release candidate SHA not chosen), G-04 OPEN, G-05 PARTIAL, G-06 PARTIAL, G-07 PARTIAL, G-08 BLOCKED, G-09 BLOCKED, G-10 OPEN, G-11 BLOCKED, G-12 OPEN, G-13 BLOCKED, G-14 PARTIAL (privileged MFA NOT_VERIFIED), G-15 OPEN, G-16 OPEN.
