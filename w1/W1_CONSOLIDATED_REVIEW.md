# W1 consolidated review submission

Prepared 18 Dec 2026 by the FDE engineer (Sreekanth) with the AI developer. This is a developer submission for the one consolidated W1 review the reviewer asked for. **It is not an acceptance.** The reviewer decides.

## 1. Summary

| Field | Value |
|---|---|
| Code repository | `sreek4nth/Project-23-Retail-Management-Solution-Code` |
| W1 start | `d134166` "Import accepted C4 baseline unchanged" (old ID `dc3319e`, see `CREDENTIAL_REMOVAL_COMMIT_MAP.md`) |
| **Final tested commit** | `33c14da7868a37cf845c2004c198edbebb6e80a6` (`main`, merge of PR #20) |
| Final CI run | https://github.com/sreek4nth/Project-23-Retail-Management-Solution-Code/actions/runs/50356030210 (push to `main`, Success) |
| Evidence | `w1/ci-evidence/main-33c14da/` (backend TRX, migrations log, frontend JUnit, container smoke, Repomix hash and file lists); `w1/manual-check-2026-12-19/` (manual check of the complete application, 24 screenshots) |
| Repomix | `code-repomix-33c14da….xml`, SHA-256 `7da1df3d96277e8ea6cd821e82602b55915156d7579450027c4c45934301a721`, 1,040 of 1,142 tracked files, security check clean |
| Backend tests | **628 / 628** passed, none skipped (W0 baseline 491; slice 1 512) |
| Migrations | **52** on a fresh database (C4 43 + 9 W1) |
| Frontend tests | **199 / 199** (W0 baseline 128) |
| Container | API and migrator images built from the commit; `SMOKE PASS`; DB port not published |
| Change since C4 | 219 files, +57,237 / −2,054 lines (most added lines are EF migration designer files) |
| Data | Synthetic only. No deployment. No customer data. |
| Instructions SHA / W1 post / reviewer | **UNRESOLVED** (as in `W1_ENTRY_RECORD.md` §1) |

Way of working (as approved): small vertical slices; scope list before each slice; only approved scope built; each slice merged only with a green CI full regression; no intermediate reviews (reviewer instruction); non-blocking items to the gap register.

## 2. Slices delivered (in `main` order)

PR numbers restarted when the repository was re-created on 16 Dec (credential removal). Slices 1–3 were PR #1–#4 of the old repository; their content is in the new history (map in `CREDENTIAL_REMOVAL_COMMIT_MAP.md`).

| Slice | Merge | What it adds | Requirement | Migration |
|---|---|---|---|---|
| 1 | `fd640a6` | Cloud readiness A1–A4, B1–B4: JWT secret policy, safe readiness, correlation ID, forwarded headers, Dockerfile, migrator, CI, compose | ENG-08, OPS | – |
| – | `56aeed5` | Remove hard-coded DB password from backup/restore scripts (history rewritten) | Security | – |
| 2a | `b4510d6` | Organisation scope: legal entity, shop, godown, counter | NR-01 | W1_OrganizationScope |
| 2b | `1075bfa` | Per-shop access grants, server-resolved | NR-02, ENG-07 | W1_ShopGrants |
| 3 | `8294493` | Versioned settings with inheritance and audit | NR-22, ENG-01–06/09, CTL-13, OPS-15 | W1_Settings |
| 4a | `55a3c1f` (#1) | Application shell, shop context, Retail identity | UX-02, ENG-12 | – |
| 4b | `d2e2f64` (#2) | Organisation admin page (shops, godowns, counters) | NR-01 | – |
| 4c | `56221a7` (#3) | Staff access page and staff list API | NR-02 | – |
| 4d | `47442a7` (#4) | Settings page (personal and owner levels) | NR-22 | – |
| 4e | `2b52d57` (#5) | npm security updates (GAP-W0-003) and small-screen table fixes | GAP-W0-003, UX-02 | – |
| 4f | `12be9e3` (#6) | Shop switcher locked while a bill is open | NR-01, UX-02 | – |
| 5a | `eb8a82a` (#7) | Limited product search, exact match first | NR-04, GAP-W0-002 | – |
| 5b-1 | `dc1a0b4` (#8) | Products page paging and search; **fix: tax-inclusive flag kept on edit** (GAP-W1-022) | NR-04 | – |
| 5b-2 | `e5ef63b` (#9) | Item search on Stock Entry and PO pages | NR-04 | – |
| 5c | `60e325b` (#10) | Company setting: brand required | NR-04 | – |
| 5d | `3deb8a6` (#11) | Add category or brand inside the product form | NR-04 | – |
| 6a | `402301e` (#12) | Units list (test units only) | NR-05 | W1_Units |
| 6b | `f54fc64` (#13) | Units per item with exact conversion | NR-05 | W1_ItemUnits |
| 6c | `de0bde8` (#14) | Unit on Stock Entry and PO lines; cost stays per base unit | NR-05 | W1_LineUnits |
| 7a | `bfcf752` (#15) | Five selling rates per item with change history | NR-06 | W1_Rates |
| 7b | `55be013` (#16) | Price history (sold and bought, read only, Owner/Manager) | NR-07 | – |
| 7c-1 | `b642127` (#17) | Rates on bill lines (server); cashier choice off by default | NR-06 | W1_SaleLineRate |
| 7c-2 | `c41ea0c` (#18) | Rate choice on POS bill lines | NR-06 | – |
| 8a | `a1fc0d6` (#19) | Login events in the audit log; **audit-log API limited to Owner/Manager** (GAP-W1-029) | CTL-15, OPS-14 | – |
| 8b | `33c14da` (#20) | Time-limited support access (Owner grant, reason, 1–72 h, stop, audited) | ADM-20, OPS-21/22 | W1_SupportAccess |

## 3. Requirement status

| Requirement | Status at `33c14da` | Still open |
|---|---|---|
| NR-01 organisation scope | Model, admin page, shop context and switch rules built | Transactions are not yet posted per shop (GAP-W1-021, W2); real structure DEC-01 |
| NR-02 / ENG-07 per-scope access | Server-resolved shop grants and staff access page | Cost visibility by role (GAP-W1-024, needs decision) |
| NR-04 search and classification | Bounded search, exact match first, paging, brand-required setting, inline create | Performance at the agreed catalogue size not measured (GAP-W0-002 criteria) |
| NR-05 units | Units, item units with exact conversion, units on Stock Entry/PO lines | Other transactions (GAP-W1-026, W2/W3); real units and rounding DEC-06/DEC-04 |
| NR-06 five rates | Five rates per item, history, rate on bill lines; cashier choice setting (default off) | Rate names and precedence DEC-03 |
| NR-07 price history | Read-only history from posted documents | Imported opening history, returns (GAP-W1-027) |
| NR-22 configuration | Versioned, levelled settings with audit and admin page | – |
| UX-02 / ENG-12 shell | New shell, identity, shop context; small-screen table fixes | Page-by-page migration W2–W5 (as planned) |
| CTL-15 / ADM-20 / OPS-14/21/22 | Login events, lockout events, audit-log access fixed, time-limited support access | **MFA not built: GAP-W1-028, release gate, mechanism to be agreed** |
| Cloud readiness A1–A4, B1–B4 | Built (slice 1); in every CI run since | B5 hosting decision DEC-10 (GAP-W1-018) |

## 4. Items the reviewer asked for

| Reviewer instruction | Where |
|---|---|
| Record the tax-inclusive defect, root cause, correction and regression coverage | GAP-W1-022 (FIXED, PR #8); regression test on edit (frontend `ProductsPage.test.tsx` "keeps price includes GST when a product is edited") |
| Cross-reference GAP-W0-005; verify both scenarios in billing qualification | GAP-W1-022 cross-reference; planned for the W2 billing qualification |
| Existing product tax configuration check as pre-production data qualification | GAP-W1-023 |
| Share with Aliya for Project 24 | Done. P24 reply: same issue, fixed as P02-G04 (`3e49835`); ₹2,400 case P01-G12; old products not repaired, CVQ-P02-12. Recorded in the GAP-W1-022/023 cross-reference |
| MFA as an open decision, not built | GAP-W1-028 |
| Continue the approved plan; one consolidated review | This document |

## 5. Security and integrity findings in W1

| Gap | Finding | Status |
|---|---|---|
| GAP-W1-010 | API started with a known JWT signing key | Built in slice 1 (A1) |
| GAP-W1-022 | Tax-inclusive flag lost on product edit (financial integrity) | FIXED, PR #8 |
| GAP-W1-024 | Variant API returns CostPrice to every role | OPEN, needs decision |
| GAP-W1-028 | No MFA | OPEN, release gate |
| GAP-W1-029 | Audit-log API open to every role | FIXED, PR #19 |
| (slice 1) | Hard-coded DB password in C4 scripts | Removed from all history (`CREDENTIAL_REMOVAL_COMMIT_MAP.md`) |

## 6. Gap register

`gap-analysis/GAP_REGISTER.csv`: GAP-W1-001 to GAP-W1-036. Fixed in W1: 022, 029. Open decisions: 018 (hosting), 024 (cost visibility), 028 (MFA). Planned later: 021, 026, 027 and the W2/W3/W5 items. New with this submission: **GAP-W1-030** (CI uses .NET SDK 11.0.100 although `10.0.x` is requested; no `global.json`) and **GAP-W1-031 to 036** from the manual check (menu icon, page padding, stale Rates help text, receipt name, no return to login on 401, UTC times in support audit text). All non-blocking; no fix made.

Status note for the reviewer: GAP-W1-008 to 017 still say "implemented on branch w1/slice-1-cloud-readiness … not closed". That branch was merged (`fd640a6`), and the same checks pass in the final run. The statuses are left unchanged for the reviewer to decide.

## 7. What is not verified

1. All test results are CI (GitHub-hosted runner) and the engineer laptop. No independent reviewer run yet.
2. Manual run of the complete application (real API and local PostgreSQL) on the engineer laptop for `33c14da`: **DONE 19 Dec 2026**, `w1/manual-check-2026-12-19/W1_MANUAL_CHECK.md` (16 workflow steps passed; 6 non-blocking findings GAP-W1-031 to 036; one rule, brand-required refusal, not tried manually). Before that, screens were checked per slice in a browser against a mocked API.
3. Search performance at the agreed catalogue size (GAP-W0-002) is not measured.
4. All values that depend on DEC-01/03/04/06/10 are configuration or test data only.

## 8. Continuity

1. Reviewer: consolidated W1 review of `33c14da` and this record.
2. Decisions needed: MFA mechanism (GAP-W1-028), cost visibility by role (GAP-W1-024), hosting (GAP-W1-018 / DEC-10), and DEC-01/03/04/06 values.
3. W2 entry after the reviewer decision: per-shop transactions (GAP-W1-021), units in billing/returns (GAP-W1-026), billing qualification incl. GAP-W0-005 / GAP-W1-022 scenarios.
