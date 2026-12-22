# W4 completion comment (to post on the W4 phase post)

Template: Set 05 `98_Workstream_Completion_Comment_Template.md`.

**Workstream:** W4 - cross-shop delivery and shop accounts: requirements NR-03, NR-09 (W4 part), NR-10, NR-14 (W4 parts), NR-16, NR-17, NR-18, UX-05; launch additions ADM-11, ADM-12, CTL-02, CTL-03, CTL-04, CTL-06, CTL-07, CTL-09, ENG-15, OPS-07, OPS-08; inherited gaps G-19, G-20; checks W4-01..W4-06.

**Governing revision and post:** Set 05 `W4_GitHub_Phase_Post.md`; W4 phase post https://github.com/Redsky-LLP/Project-23---Retail-Management-Solution/discussions/5. Authorization: W3 consolidated engineering review, 22 Dec 2026 (discussions/4): "W3 DEVELOPMENT MILESTONE ACKNOWLEDGED - INDEPENDENT W4 PROGRESSION AUTHORIZED"; one consolidated W4 completion review, no intermediate approvals.

**Repositories:**
- Code: https://github.com/sreek4nth/Project-23-Retail-Management-Solution-Code (branch `main`)
- Review: https://github.com/sreek4nth/Project-23-Retail-Management-Solution-Review

**SHAs:** start (W3 submitted) `e3f73a9` (PR #46). Final tested W4 SHA **`1285026d64388ea65a0504b499fcc66b61974ea9`** (PR #56: fixes from the manual check; last feature merge `4f13534`, PR #55). Instructions repository URL / commit SHA: unresolved maintainer item; the Set 05 archive checksum is provenance only, not a commit SHA.

**AS WRITTEN or approved change:** AS WRITTEN, internal slices W4-0..W4-9 (execution order only). Disclosed choices: everything that depends on DEC-01 or DEC-07 is either C4 behaviour kept by the settings rule or a refusal (cross-entity delivery/return refused; supplier payment above the owed amount refused; unapplied customer money stays unapplied; neutral expense label posting to no ledger). One inherited defect found and fixed: the over-limit credit sale accepted any unexpired token of that purpose (GAP-W4-003). Fixes from the manual check in PR #56 (F-01..F-09, F-12); no rule, posting or schema change.

**Deliverable:** W4-0 .. W4-8 (PRs #47 - #55) and the manual-check fixes (PR #56); slice log with merges and CI per slice in `w4/W4_ENTRY_RECORD.md`:
per-entity books (shop and legal entity on every money record, reports per entity and consolidated); receivables with chosen dues, over-allocation refused, reference used once, G-20 fixed; payables with bill allocation, non-cash reversal once, G-19 fixed; expenses and a printable DayBook per shop and business day with drawer / non-cash / credit apart and close versions; cashier close with note count, UPI payee display and UPI/card statement checks; cross-shop delivery within one entity (no prices for delivery staff, failed attempts, stock leaves the supplying place once); returns linked to a delivery and over-limit credit bound to a second approver; exception list; operation IDs with "Result not confirmed" / "Check status" on all W4 postings. Synthetic fixtures only. Roles exercised: owner, manager, cashier (denied where required).

**Validation:** per check in `w4/W4_CHECK_RUN.md` (proposed results): W4-02 PASS with limits (advances not built, DEC-07a/b); UX-05 PASS with limits (developer laptop, no accessibility certification); W4-01, W4-03, W4-04, W4-05, W4-06 PARTIAL (cross-entity counterpart waits for DEC-01; DEC-07 rules not approved; UPI QR picture not built, GAP-W4-001). CI run #182 on the final SHA: backend 718/718 (0 failed, 0 skipped), 74 migrations, frontend 314/314, production build, sanitized Repomix, container smoke test, all green. Requirement trace in `w4/W4_REQUIREMENT_TRACE.md`.

**UI evidence:** manual check 22/23 Dec 2026 in `w4/manual-check-2026-12-23/` (README, evidence PDF, 87 screenshots including CI #179 and #182). Parts 0-13 on `4f13534`: shifts, mixed tender with UPI payee, customer dues, supplier payments (G-19 refusal, reversal once), expenses, cross-shop delivery and linked return, note-count close with reopen, DayBook close / late posting / re-close / print, payment checks, exception list, lost answer with the same operation ID, narrow width, cashier "No access". Part 3 (over-limit credit) **failed** on `4f13534` because the screen blocked the sale before the approval (F-01); after PR #56 it **passed** on `1285026` (wrong PIN refused, right PIN finished bill `INV/26-27/0016`), together with the exception-link fix. Developer-reported, synthetic data only; one phone notification and a test customer phone number blurred.

**Reviewer decisions requested:**
1. Supplier "oldest first": posting date (as built) or the supplier's bill date (DEC-07c, GAP-W4-005).
2. A delivery from a place with no stock: block, or allow with the red stock-below-zero and exception line (as built) (DEC-07i, GAP-W4-006).
3. Should outgoing UPI/card/bank payments also be checked against the statement (DEC-07j, GAP-W4-007).
4. UPI QR picture: approve a QR package or a bank-issued static QR image setting (GAP-W4-001).

**PHASE ACCEPTANCE:** W4 is ready for the consolidated independent review. Acceptance and any scope-limited limitations are the reviewer's decision.

**GAP-ANALYSIS RECORDS:** closed in W4: G-19 and G-20 (W4-3, W4-2), GAP-W4-003 (unbound credit approval, fixed W4-7, retested). GAP-W3-001 handled as directed (PDF text reading off by default, W4-0). New and open: GAP-W4-001 UPI QR picture (dependency approval), GAP-W4-002 cross-entity counterpart (DEC-01), GAP-W4-004 DEC-07 defaults, GAP-W4-005..007 questions from the manual check, GAP-W4-008 C4 screen cleanup (refund audit name/reason, supplier cards).

**CUSTOMER VALIDATION QUEUE:** open with development defaults, none treated as customer rules: DEC-01, DEC-07a..j, DEC-04a..h (continuing), plus the items retained from earlier phases. See `Customer_Validation_Queue/00_Consolidated_Customer_Agenda.md`.

**PROJECT 24:** applicable W4 findings shared for independent assessment in `shared/P23_to_P24_W4_findings.md` (bound approvals, screen-vs-server approval path, operation IDs, business day, recorded vs verified tender, versioned day close, cross-entity refusal, G-19/G-20).

**CONTINUITY:** sanitized code-only Repomix produced by CI run #182 from the final SHA; artifact `repomix-1285026d64388ea65a0504b499fcc66b61974ea9`, artifact digest `sha256:54699b53123f433b004db192b27bb75d36cdeacbbc48c7ed85044347bf45f562`; extracted XML SHA-256 `76c56571af83b7a72035a9c0d9e545af6f5d6398809113dc4917575b2826297f` (1276 of 1379 tracked files included; exclusions listed in the artifact). Values read by the developer from the run page; independent checksum and runtime verification not yet performed. Next work: per the reviewer's decision on W4. No cloud deployment, live customer data, live financial transactions, autonomous financial posting, paid AI or commercial use is authorized; those gates remain separate.
