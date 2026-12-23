# W4 consolidated engineering review - record (23 Dec 2026)

Source: reviewer comment on https://github.com/Redsky-LLP/Project-23---Retail-Management-Solution/discussions/5 ("W4 - Consolidated Engineering Review").

## Decision (as written by the reviewer)

**W4 DEVELOPMENT MILESTONE ACKNOWLEDGED - INDEPENDENT W5 PROGRESSION AUTHORIZED.** Proceed with independent approved W5 development without another broad W4 correction cycle. Outstanding mandatory qualification checks stay with their actual verification status. Formal W4 closure remains subject to independent source and evidence verification and the applicable authorized limitation dispositions.

Submitted W4 final tested commit: `1285026d64388ea65a0504b499fcc66b61974ea9` (PR #56, CI #182). Authorized W3 progression baseline: `e3f73a9af08379b75f7d1d557cf402bcde01a52f`. Repomix artifact digest `sha256:54699b53123f433b004db192b27bb75d36cdeacbbc48c7ed85044347bf45f562`, extracted XML SHA-256 `76c56571af83b7a72035a9c0d9e545af6f5d6398809113dc4917575b2826297f`, 1,276 of 1,379 tracked files. The evidence is acknowledged as **developer-reported pending independent verification**; it must not be described as independently verified.

## Acceptance matrix (reviewer)

| Check | Status | Required disposition |
|---|---|---|
| W4-01 | PARTIAL | Retain exact unresolved customer dependencies and qualification scenarios |
| W4-02 | PASS WITH LIMITATIONS | Retain outstanding advance and allocation policies under DEC-07a/b |
| W4-03 | PARTIAL | Complete applicable approved financial policy validation |
| W4-04 | PARTIAL | Retain unresolved cross-shop and accounting qualification |
| W4-05 | PARTIAL | Complete applicable payment and closing policy validation |
| W4-06 | PARTIAL | Retain outstanding documented operational scenarios |
| UX-05 | PASS WITH LIMITATIONS | Retain actual tested environment and applicable outstanding UX evidence |

Keep: the negative-path evidence that an unrelated, invalid or unauthorized approval cannot authorize a credit sale (GAP-W4-003; `W4_ReturnsApprovals_Tests`, manual screenshots 84-85); the original failed manual Part 3 (`4f13534`, screenshot 15) and the passing retest (`1285026`, screenshots 82-87) stay separate in `w4/manual-check-2026-12-23/`. Cross-entity financial posting stays disabled until DEC-01 is approved and qualified.

## Reviewer decisions and actions taken

| Item | Reviewer decision | Action (W5-0 unless stated) |
|---|---|---|
| 5.1 Supplier oldest first (DEC-07c, GAP-W4-005) | Keep posting-date order as the synthetic default; final rule is the accountant's; no correction cycle | No code change. Agenda and gap updated |
| 5.2 Delivery without stock (DEC-07i, GAP-W4-006) | Safe default: refuse delivery posting when the supplying place lacks stock; the warning is not authorization; server must enforce; focused negative-path regression | **Done in W5-0**: `ChangeDelivery` refuses Delivered with `delivery_stock_short` when the supplying place holds less than the delivery (rows of both places locked in one order before the check; nothing moves; same rule for every role). Test `W5_0_a_delivery_from_a_place_without_enough_stock_is_refused_and_moves_nothing`. No exception policy built |
| 5.3 Outgoing statement checks (DEC-07j, GAP-W4-007) | Keep in the customer queue; reconcile with approved requirements; implement only if already mandatory at its gate; else needs approval | No code change. Reconciliation against CTL-06 / ENG-15 recorded for the payment qualification gate |
| 5.4 UPI QR picture (GAP-W4-001) | Approved: configurable bank-issued static QR image within the existing UPI contract; authorized change, shop and entity association, visible payee details, bounded and validated image, no verification implied; no gateway; no new dependency | **Done in W5-0**: `upi_qr_images` (one current per shop, history kept, shop + legal entity); owner only; PNG/JPEG up to 300 KB, 150-2500 px, type and size read from the bytes; the owner must type the UPI ID printed on the picture and it must equal the shop's UPI ID setting; the counter shows the picture only while the setting is still that UPI ID, always with the UPI ID, payee name and the "not a bank check" note. Tests `W5_UpiQr_Tests`, `UpiQrPanel.test` |
| 11 Maintainer actions | Record the W4 phase-post URL | Done (review `06afa35`) |

## Gap dispositions (reviewer table)

| Gap | Disposition | Target |
|---|---|---|
| GAP-W4-001 | Static UPI QR configuration approved within existing scope (built in W5-0) | Payment qualification |
| GAP-W4-002 | Cross-entity counterpart remains restricted | DEC-01 / financial qualification |
| GAP-W4-003 | Correction acknowledged; verify transaction-bound approval | Independent verification |
| GAP-W4-004 | Retain unresolved DEC-07 defaults | Accountant validation |
| GAP-W4-005 | Retain posting-date synthetic default | DEC-07c |
| GAP-W4-006 | Restrict insufficient-stock delivery unless explicitly approved (enforced in W5-0) | Before affected workflow qualification |
| GAP-W4-007 | Reconcile outgoing statement checks against approved requirements | DEC-07j |
| GAP-W4-008 | Retain non-blocking inherited screen cleanup | W6 / final review |

G-19 and G-20 closure evidence retained. W1-W3 records retained, in particular: PdfPig and OCR disabled pending security qualification (contained, not closed); DEC-04 costing open; actual supplier document qualification open; anonymous tenant provisioning is a mandatory external deployment gate; staff administration, MFA, database efficiency, hosting and recovery qualification remain applicable. A gap is never closed only because the feature is disabled; containment is recorded apart from permanent remediation.

## Carried into W5

Reports from posted records only, keeping shop and legal entity scope, bounded queries, no unbounded in-memory financial aggregation; no invented commission policy, report formula or customer financial rule (DEC-08, DEC-09); one consolidated W5 completion review; no production deployment, live data, commercial transactions, autonomous financial posting or paid AI.
