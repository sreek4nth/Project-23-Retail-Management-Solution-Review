# W6 completion comment (to post on the W6 phase post)

Template: Set 05 `98_Workstream_Completion_Comment_Template.md`.

**Workstream:** W6 - migration, UAT and cloud qualification: requirements NR-22, NR-23, NR-24, NR-25, UX-07, NR-09, NR-21; Part A CTL-14; checks W6-01..W6-05 and the W6 performance qualification; W5.1 review follow-ups (GAP-W5-001 validation, GAP-W5-002 / W5.1-002 performance, GAP-W5.1-003 backup); cross-track F-79, F-48, F-01 class, F-84 (GAP-W6-001..004).

**Governing revision and post:** Set 05 `W6_GitHub_Phase_Post.md`; W6 phase post: **UNRESOLVED** (URL to be recorded when published). Authorization: W5.1 consolidated engineering review, 24 Dec 2026 (https://github.com/Redsky-LLP/Project-23---Retail-Management-Solution/discussions/7): "W5.1 DEVELOPMENT MILESTONE ACKNOWLEDGED — INDEPENDENT W6 PROGRESSION AUTHORIZED"; W5.1 acknowledged, not formally closed.

**Repositories:**
- Code: https://github.com/sreek4nth/Project-23-Retail-Management-Solution-Code (branch `main`)
- Review: https://github.com/sreek4nth/Project-23-Retail-Management-Solution-Review (W6 records in `w6/`; W5.1 records: commits `9e8f06457e027a2d672dadff95e041b4ea1b1a1d` and `836f0795da0063086a393c403bc631e79d647057`; W6 entry `b97ec5681a93cce3821f8252ffd83a999d20f43a`)

**SHAs:** start (W5.1 final) `99ad2175b3574e46ea29d8785c3a65eafb8e1724` (PR #73). Final tested W6 SHA **`122d2e9912903ad42e20082e770a3556a11fe46b`** (PR #82). Instructions repository URL / commit SHA: unresolved maintainer item; the Set 05 archive checksum is provenance only, not a commit SHA.

**AS WRITTEN or approved change:** AS WRITTEN, internal slices (execution order only). Disclosed choices:
- F-84 was done as its own slice after W6-0b (W6-0a carried F-79, F-48 and the Stock Entry key). W6-1 was split into 1a (parties and dues) and 1b (opening stock). W6-5 holds the fixes found in the manual check.
- F-84: the main entity keeps today's GST Settings identity; another entity bills with its own name and GSTIN; an entity without GSTIN is refused (`entity_gstin_missing`). One invoice series stays (per-entity series and cross-entity documents wait for DEC-01). Original invoices unchanged.
- Opening supplier dues are stored as an `OPENING-<shop>` supplier bill so existing payment allocation applies. Opening stock only for items with no other stock history; one opening per item and place.
- New settings default to today's behaviour: no backup policy = nothing called overdue; the warning shows only for the owner.
- Performance: scripts and *proposed* targets only; no target applied; the laptop run was stopped (see Validation).

**Deliverable:** slices W6-0a, W6-0b, W6-F84, W6-1a, W6-1b, W6-2, W6-3, W6-4, W6-5 (PRs #74-#82); merges and CI in `w6/W6_ENTRY_RECORD.md`:
server checks on HSN / supplier endpoints; switched-off or changed users refused on the next request (session version, migration 81); keyed, replay-safe Stock Entry; shifts, collections history and open dues limited to the user's shops; invoice identity per legal entity and owner edit of entity name / GSTIN; opening import (customers, suppliers, customer and supplier dues, opening stock by shop / godown with cost) with preview, batch hash, owner-only import, rejection log and replay; daily scheduled backup with a per-user password file, SHA-checked second copy, retention and receipt, dashboard warning, receipt fill, isolated restore with count comparison and service steps, runbook; synthetic volume and read-load scripts; AT-01..AT-10 component evidence in CI, acceptance rehearsal sheet, release gate list (G-01..G-16); manual-check fixes. Synthetic fixtures only. Roles exercised: owner, manager, shop-limited manager, cashier.

**Validation:** per check in `w6/W6_CHECK_RUN.md` (proposed results):
- W6-01 **PARTIAL** (tool proven on synthetic files; Xenia data and accountant approval BLOCKED, DEC-10).
- W6-02 **PARTIAL** (laptop rehearsal: backup, task, receipt, restore 13 / 14 counts equal with the 14th explained, isolated service ready; policy, off-machine storage and targets DEC-10; not a production backup service).
- W6-03 **PARTIAL** (cross-track corrections with tests; AT component evidence per CI run; every AT row NOT_RUN as acceptance).
- W6-04 **PARTIAL** (short role sample: 6 PASS, 2 PARTIAL, 2 NOT_RUN - no switch-off screen).
- W6-05 **BLOCKED** (owner / accountant applicability decision).
- Performance **NOT_RUN** (one 3000-item import job > 5 minutes on the laptop with the SQL log on; other screens waited; stopped by choice).
- CI run **#261** on the final SHA (`main`, PR #82 merge): backend 752/752 passed (0 failed, 0 error, 0 not executed), 81 migrations applied; frontend 404 tests, 0 failures (Node v24.22.3, npm 11.19.1); production build; sanitized Repomix (see CONTINUITY); container smoke test green. Laptop: frontend 404 / 404.

**AT component evidence (CI #261, `at-component.md`):** AT-01..AT-09 COMPONENT_PASS (passed 44 / 66 / 101 / 47 / 29 / 18 / 90 / 18 / 67, 0 failed, 0 not run; classes overlap between rows); AT-10 NO_AUTOMATED_TEST. Copied in `w6/W6_AT_COMPONENT_CI261.md` with the uncovered items. Component status is not acceptance; all AT rows remain NOT_RUN.

**UI evidence:** manual check 26 Dec 2026 in `w6/manual-check-2026-12-26/` (README, 36 screenshots, script output, the three CSV files): shop-B bill refused for a shop-A manager; second entity bill with its own (test) GSTIN; opening import refused before customers, imported, second run adds nothing, stock by place and opening due correct; backup / task / receipt / restore / isolated service; cashier and manager refusals by address, estimate conversion, owner reports, reprint marking, keyboard counter and narrow window. Findings F-W6M-01..05 and notes N-W6-1..7 with dispositions in the README (F-W6M-01..03 and N-W6-1..2 fixed in W6-5; re-walk NOT_RUN). Not done by hand and not claimed: physical printer or scanner, switched-off user by screen, full AT run, operator witnesses. Developer-reported, synthetic data, no password on screen.

**Reviewer decisions requested:**
1. GAP-W6-001..004 and GAP-W5-001: verify the corrections.
2. GAP-W6-006 / DEC-12: add a staff switch-off and role screen before go-live, or retain as a limitation.
3. DEC-01 / DEC-01e: second-entity GSTIN confirmation and per-entity invoice series; cross-entity documents.
4. DEC-10b..d: shop size and hardware for performance; Xenia export; backup off the shop PC and policy.
5. DEC-11: statutory applicability (e-invoice, e-way bill) with Nandu's CA.
6. Who arranges the customer AT session (samples, witness, signature) and the Nandu printer / scanner (GAP-W5-003, GAP-W5.1-001).

**PHASE ACCEPTANCE:** W6 engineering is ready for the consolidated independent review. No release gate is closed by this package; acceptance and any scope-limited limitations are the reviewer's decision.

**GAP-ANALYSIS RECORDS:** updated in `gap-analysis/GAP_REGISTER.csv`: GAP-W5-001 (remediation extended, verification pending); GAP-W5-002 and GAP-W5.1-002 (performance NOT_RUN); GAP-W5-003 and GAP-W5.1-001 (hardware gates open); GAP-W5.1-003 (mechanism built, policy open); GAP-W5.1-004 (unchanged); GAP-W6-001..004 (corrections implemented, verification pending; W6-004 series BLOCKED by DEC-01). New: GAP-W6-005 bulk import / performance; GAP-W6-006 no staff switch-off screen; GAP-W6-007 screen notes N-W6-3..7.

**CUSTOMER VALIDATION QUEUE:** new W6 rows DEC-10b, DEC-10c, DEC-10d, DEC-11, DEC-12, DEC-13, DEC-01e; earlier decisions retained.

**PROJECT 24:** applicable W6 findings shared for independent assessment in `shared/P23_to_P24_W6_findings.md`.

**CONTINUITY:** sanitized code-only Repomix produced by CI #261 on the final SHA; artifact `repomix-122d2e9912903ad42e20082e770a3556a11fe46b`; artifact digest `sha256:c20cf92078b840da39b51dca60f2ce482faba21559bdde6c8be6fcb61d13576c` (an artifact checksum, not a commit SHA); extracted XML `code-repomix-122d2e9912903ad42e20082e770a3556a11fe46b.xml` SHA-256 `30032f21742a5c65b99b07e601b27d536afe1ee2e02a72c668f31ac9c3646f8b` (1412 of 1520 tracked files included; exclusions listed in the artifact). Values read by the developer from the run page; independent checksum and runtime verification not yet performed. Next work: per the reviewer's decision on W6. No cloud deployment, live customer data, live financial transactions, autonomous financial posting, automated payouts, WhatsApp API, paid AI or commercial use is authorized; those gates remain separate.
