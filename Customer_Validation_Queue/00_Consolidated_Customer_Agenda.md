# Consolidated Customer Validation Agenda

Project: Retail Management Solution v1.2.0  
Maintained by: UNASSIGNED  
Validation milestone: [existing approved customer gate or date; leave unapproved items open]

Only list unresolved actionable customer questions here. Preserve resolved decisions and full history in their phase files and approved decision register.

| CQ-ID | Discovered phase | Responsible business function | Decision required | Current **approved** fallback (source) | Business impact | Acceptance/release dependency | Status | Phase-file link |
|---|---|---|---|---|---|---|---|---|

## Customer review decisions

After an authorized customer discussion, link recorded answers to their stable CQ IDs, identify the accountable decision owner and effective date, update affected source docs through change control, and list regression/acceptance actions.

**Reminder:** Do not let this agenda become an extra routine phase gate. Mandatory policy/security/production approvals cannot be waived.


## W0 (14 Dec 2026)

NO_NEW_CUSTOMER_QUESTIONS. W0 findings that need customer input are already covered by existing decision IDs (DEC-01 shops/series, DEC-03 rates, DEC-06 units/godowns, DEC-09 print/device samples, DEC-10 volumes) and are not duplicated here.

## Open decisions touched by W0 (owner, classification, dependent gate, approved fallback)

| Decision | Question owner | Classification | Dependent gate | W0 finding | Approved fallback |
|---|---|---|---|---|---|
| DEC-01 Shops/GST | Owner + accountant | Blocking for cross-entity posting | Before affected cross-entity posting (W1/W2) | C4 has one pinned store per tenant | NONE |
| DEC-03 Pricing | Owner | Blocking for price precedence | Before estimate conversion / price precedence (W1/W2) | C4 has one selling price per variant | NONE |
| DEC-06 Stock/classification | Owner/operator | Blocking for stock conversion | Before actual stock conversion | C4 has no units/godowns | NONE |
| DEC-09 Reports/print/share | Operator | Blocking for report/print sign-off | Before reports/printing/share sign-off (W5) | C4 print path has no automated tests; device models needed for HW qualification | NONE |
| DEC-10 Cloud/migration | Owner + accountant | Blocking for hosting/migration | Before approved hosting or migration | Catalogue size/volume needed for NR-04 search performance (GAP-W0-002) | NONE |

Status: all open; none treated as approved. NO_NEW_CUSTOMER_QUESTIONS for W0.

## W2 (20 Dec 2026): decisions W2 depends on, with development defaults

Development continues without waiting (reviewer W2 decision item 7). Defaults are for development and synthetic tests only; they are not customer rules.

| Decision | Owner | Classification | Dependent gate | Development default (fallback) |
|---|---|---|---|---|
| DEC-01 Shops/GST entities | Owner + accountant | Blocking for cross-entity posting | Cross-entity transactions | Each shop posts under its one legal entity; cross-entity excluded |
| DEC-02 Estimates (selected lines, repeats) | Owner | Blocking for final estimate rules | W2-01 acceptance with customer data | Any subset of lines may be converted; each estimate line converts at most once |
| DEC-03 Rate names/precedence | Owner | Blocking for price precedence | W2-07 | W1 settings (`catalog.rate_name_1..5`); cashier cannot choose rate by default |
| DEC-04 Purchase costing | Owner + accountant | Blocking for costing rules | W3 | Unchanged C4 costing |
| DEC-06 Stock/units/minimums | Owner/operator | Blocking for real stock conversion | W2-03/04 | Exact unit conversion; existing stock moved to a default godown per shop |
| DEC-07 FY invoice numbering | Owner + accountant | Blocking for numbering change | W2-07 year rollover | **No numbering change**: existing C4 series kept; invoices record shop and counter |
| DEC-09 Print/receipt layout | Operator | Blocking for print sign-off | W5 | Basic PDF/print preview; approved store identity from configuration |
| DEC-10 Hosting/migration | Owner + accountant | Blocking for hosting | B5 / W6 | Isolated compose only |
| Cost-price visibility (GAP-W1-024) | Owner | Needs confirmation | W2-3 | Hidden server-side unless explicitly permitted |
| MFA mechanism (GAP-W1-028) | Owner | Production gate | W6/W7 | Not built; gate retained |

W2-8 (21 Dec 2026) adds these questions under DEC-06 (development defaults, not customer rules):

| Question | Owner | Classification | Dependent gate | Development default (fallback) |
|---|---|---|---|---|
| DEC-06a Where existing stock starts | Owner/operator | Blocking for real stock conversion | W2-03 acceptance | At the main place (first shop by code); move to godowns with a stock transfer. (The W2 entry default said a default godown per shop.) |
| DEC-06b Selling with no stock at the shop | Owner | Blocking for shop stock rule | W2-03 | Allowed: the sale is checked against the business stock; the shop shows below zero in red |
| DEC-06c Who approves a stock count | Owner | Needs confirmation | W2-03 | Owner or manager with stock permission; not the person who counted (owner may) |
| DEC-06d Receiving at a godown | Operator | Needs confirmation | GAP-W2-009 | Receive at the main place, then transfer |

## W2 review decision (21 Dec 2026): retained

Reviewer: retain DEC-01, DEC-02, DEC-03, DEC-04, DEC-06 (including the supplementary unit questions DEC-06a..06d), DEC-07, DEC-09 and DEC-10, plus cost-price visibility and MFA mechanism confirmation. Development defaults remain acceptable for isolated synthetic testing only; they are **not** approved commercial policies. All rows above stay open.

## W3 entry (21 Dec 2026): questions W3 depends on, with development defaults

W3 post: "Implement approved DEC-04/05/06 ... do not guess whether discounts stack or which tax is recoverable." None is approved. Development continues on synthetic data; each rule below is built as a setting with no assumed customer value, and every W3 check depending on it stays PARTIAL until the answer and an accountant-approved worksheet are recorded.

| Question | Owner | Classification | Dependent gate | Development default (fallback) |
|---|---|---|---|---|
| DEC-04a Free quantity: cost basis of free units (spread over paid + free, or zero cost) | Accountant | Blocking for costing | W3-01 | Setting; synthetic worksheet marked "not approved" |
| DEC-04b Bill (trade) discount and scheme discount: do they stack, and in which order | Accountant | Blocking for costing | W3-01 | Setting; no stacking assumed |
| DEC-04c Freight and other charges: allocated by value or by quantity; part of stock cost or expense | Accountant | Blocking for costing | W3-01 | Setting; synthetic worksheet |
| DEC-04d Recoverable tax (GST input credit): which tax is excluded from stock cost | Accountant | Blocking for costing | W3-01 | Setting; C4 behaviour unchanged until answered |
| DEC-04e Rounding remainder: which line or account takes it | Accountant | Blocking for costing | W3-01 | Setting; remainder recorded separately, never lost |
| DEC-04f Later cash discount: credit note, payment discount or cost reduction; time limit | Accountant | Blocking for settlement | W3-02 | Recorded once on the supplier ledger only; no stock cost change |
| DEC-04g Purchase return cost: original bill cost or current average | Accountant | Blocking for costing | W3-01 | C4 behaviour unchanged |
| DEC-04h Does a supplier bill change stock cost after the goods receipt | Accountant | Blocking for costing | W3-01 | Setting; C4 behaviour unchanged (receipt cost) |
| DEC-05a Approved supplier templates: which suppliers and layouts, with sample documents | Operator | Blocking for agreed template posting | W3-03 / W3-05 | Synthetic sample suppliers and documents only |
| DEC-05b Scan quality accepted for conventional OCR (resolution, pages, file types, size) | Operator | Blocking for scan posting | W3-05 | Limits as settings; synthetic scans |
| DEC-05c Required fields and mappings; supplier item aliases | Operator | Blocking for template activation | W3-05 | Synthetic mapping per sample |
| DEC-05d Duplicate and unclear documents: what counts as the same bill; who corrects | Operator | Blocking for intake rules | W3-03 | Same supplier + bill number, or same file checksum, is a duplicate; owner/manager corrects |
| DEC-05e Paid AI provider: needed or not | Owner | Commercial decision | W3-06 | OFF; fake test provider only; no paid calls |
| DEC-06d (update) Receiving at a godown | Operator | Needs confirmation | GAP-W2-009 (W3-1) | Receipt place can be chosen where the user has stock permission; default remains the main place |
| Colourant charge rule (GAP-W2-011) | Owner | Needs decision | W2-01 dependent acceptance | Not built |

NO_NEW_CUSTOMER_QUESTIONS does not apply: the rows above are new for W3.

## W3 review (22 Dec 2026): retained

Reviewer (discussions/4, section 7): retain DEC-04a..h, DEC-05a..e, DEC-06d and the W1/W2 items. Development fixtures and configurable mechanisms are acceptable for authorized synthetic testing only; they are not approved customer accounting policies. Customer and accountant decisions are Product Owner / project lead responsibilities.

## W4 entry (22 Dec 2026): questions W4 depends on, with development defaults

| Question | Owner | Classification | Dependent gate | Approved fallback (development default) |
|---|---|---|---|---|
| DEC-01a Legal/GST structure of each shop and who owns the stock at each step of a cross-shop delivery | Owner + accountant | Blocking for cross-entity posting | W4-01, W4-06 | Same-entity delivery only in synthetic tests; cross-entity delivery blocked ("waiting for DEC-01") |
| DEC-01b Worked example: Shop 1 invoice delivered by Shop 2, with the B2B counterpart documents (series, tax, timing) and a return of one unit | Owner + accountant | Blocking for cross-entity posting | W4-01, W4-04, W4-06 | Synthetic example marked NOT APPROVED, tests only |
| DEC-01c What Shop 2 staff may see of the Shop 1 customer (name, phone, address) | Owner | Needs decision | W4-04 | Minimum: invoice number, items, quantities, delivery place; customer phone/address hidden |
| DEC-01d Group report: how counterpart (inter-shop) sales are removed from group totals | Accountant | Blocking for group totals | W4-01 | Group totals count the retail invoice only; counterpart rows listed separately, not added |
| DEC-07a Customer overpayment / advance: keep as advance, refund, or refuse | Owner + accountant | Blocking for advances | W4-02 | As in C4 (ADR-004 D7, existing behaviour kept per the settings rule): money not put against a due is kept **unapplied** on the collection, shown, never spread to other dues or entities; no advance or refund workflow |
| DEC-07b Supplier overpayment / advance (G-19) | Owner + accountant | Blocking for advances | W4-02 | Refused (payment above the amount owed is rejected) |
| DEC-07c Which invoices a receipt pays when the customer does not say (oldest first?); for supplier bills, is "oldest" the posting date or the supplier's bill date? (W4 manual check Q-1, GAP-W4-005) | Owner + accountant | Needs confirmation | W4-02 | Oldest first (FIFO), as in C4; staff can choose invoices. Supplier bills: oldest by posting date (as built; reviewer 23 Dec 2026: keep as synthetic default, final rule the accountant's) |
| DEC-07d Expense categories and who may record cash expenses | Owner + accountant | Needs decision | W4-03 | As built in W4-4: the category is a free label (not an account, nothing posted to a ledger); a cash expense is paid from the recorder's own open shift (a cashier may, as with the C4 petty paid-out); UPI/card expenses owner/manager only |
| DEC-07e Cash variance limit needing approval, and how a late posting after day close is handled | Owner + accountant | Needs decision | W4-03, W4-05 | As built in W4-4/W4-5: C4 cashier variance limit (default 100) kept; a posting after the day close is listed as a late posting and a change against the closed version; closing again needs a note and makes a new version; a cash supplier payment is not reversed in the system (a cash correction is a cash movement) |
| DEC-07f Denominations counted at close (notes and coins) | Owner | Needs confirmation | W4-05 | As built in W4-5: ₹2000, 500, 200, 100, 50, 20, 10, 5, 2, 1 counted one by one; the count must equal the counted cash; optional by default (setting `cash.denomination_count`, can be made "required" per shop) |
| DEC-07g UPI merchant ID / QR to show per shop or counter | Owner | Needs decision | W4-05 | As built in W4-5: setting `payments.upi_payee_vpa` / `payments.upi_payee_name` per group, entity or shop; empty = nothing shown; shown as text; W5-0 (reviewer-approved, GAP-W4-001): the owner may add the bank-issued static QR picture per shop, shown only with the matching UPI ID; a recorded UPI/card amount stays "not checked" until an owner/manager matches it to the statement. The actual UPI ID and QR of each shop remain the customer's to confirm |
| DEC-07h Credit limit rules (per customer, per entity, approval) | Owner + accountant | Needs confirmation | W4-06 | As built in W4-7: C4 credit limit per customer for the whole group; a credit sale above it needs a second owner/manager PIN approval bound to the customer, credit amount, balance and limit; per-entity limits wait for DEC-01 |
| DEC-07i A delivery from a shop or godown that has no stock of the item: block it, or allow with a warning? (W4 manual check Q-2, GAP-W4-006) | Owner | Needs decision | W4-01, W4-04 | Reviewer 23 Dec 2026: safe default is to **refuse**. Enforced in W5-0: the server refuses Delivered when the supplying place lacks stock; nothing moves. An exception policy (allow with controls) needs explicit approval |
| DEC-07j Should UPI/card/bank money going **out** (expenses, supplier payments) also be checked against the statement? (W4 manual check Q-3, GAP-W4-007) | Owner + accountant | Needs decision | W4-05 | As built in W4-5: only money coming in (bills, customer dues) is listed for checking. Reviewer 23 Dec 2026: retain; reconcile with approved payment reconciliation requirements; expand only with approval |
| DEC-08 Painter commission: who is a painter, basis (amount / margin / item), eligible items, earned event (sale, collection), return adjustment, payout rule, worked sample | Owner + accountant | Blocking for commission sign-off | W5-01 | W5 builds the mechanism only: rules stay **not set** (no commission is earned on real data) until approved; tests use a synthetic rule marked NOT APPROVED; payout is manual only |
| DEC-09a Essential reports, ranking metric for fast movers, posted date vs business date, cost basis shown | Owner + accountant | Blocking for report sign-off | W5-02 | W5 reports read posted records with the existing C4 cost snapshot; the date basis is shown on each report; no new formula without approval |

## W5 (23 Dec 2026): questions W5 depends on, with development defaults

Development continued without waiting (W4 review: one consolidated W5 completion review, no intermediate approvals). Defaults are for development and synthetic tests only; they are not customer rules. DEC-08 and DEC-09a were recorded at W5 entry (table above) and are updated here.

| Question | Owner | Classification | Dependent gate | Approved fallback (development default) |
|---|---|---|---|---|
| DEC-08 Painter commission (see W5 entry row): who is a painter, basis, eligible items, earned event, return rule, payout rule, worked sample | Owner + accountant | Blocking for commission sign-off | W5-01, W5-06 | As built in W5-1: rule **not set** by default (nothing earned); a rule is a new version from the time it is saved; choices built: percent of the bill value before GST or of the total with GST; earned on the posted bill, taken back by a posted return or void at the bill's rule; payout manual (cash from the open shift, UPI/bank with a reference), never above the balance. The test rule (2%) is synthetic and NOT APPROVED |
| DEC-09a Essential reports and fast-mover ranking (see W5 entry row); should the C4 reports (/reports/*, whole tenant) be scoped or replaced (GAP-W5-001)? | Owner + accountant | Blocking for report sign-off | W5-02 | As built in W5-2: Business Reports by shop / entity / group (sales, returns, purchases, brand, category, fast movers by net value, quantity or margin, stock now); sales by invoice date, returns by return date (India time), purchases by the supplier's bill date; margin from the cost saved on each bill line; C4 reports unchanged |
| DEC-09b Receipt printer model, paper (58/80 mm or A4) and layout for each counter; labels (HW-14) needed? | Owner / operator | Blocking for print sign-off (HW qualification) | W5-03, W5-06 | As built in W5-3: thermal 80 mm by default (today's behaviour), 58 mm and A4 selectable per counter, shop, entity or group; test print posts nothing; labels not built (GAP-W5-003) |
| DEC-09c Reprint rule: is a reason required, and who may reprint? | Owner | Needs decision | W5-03, W5-06 | As built in W5-3: every print after the first is a numbered Reprint of the same invoice; reason optional (setting `print.reprint_reason_required` off by default); anyone who can see the bill's shop may print |
| DEC-09d Share content: the message text, whether the PDF is sent, and to which number | Owner | Needs decision | W5-03 | As built in W5-3: text with invoice number, date, seller and total; the user opens WhatsApp on their own device or copies the text and sends it; the bill's 10-digit mobile is filled in if present; no API, no delivery status; the PDF is saved from the A4 invoice and attached by the user |
| DEC-09e Receipt footer text (return policy wording, GAP-W2-004) | Owner | Needs decision | W5 print sign-off | As built in W5-3: setting `receipt.footer_text`, when set, replaces the fixed C4 line "Goods once sold will not be returned"; empty keeps today's text |
| DEC-10a Backup policy: how often, how long to keep, who takes the backup and where (platform), who tests a restore | Owner + delivery owner | Blocking for continuity sign-off | W5-07, hosting (B5 / W6) | As built in W5-6: `backup.frequency` = not set and `backup.retention_days` = 0 by default; the owner records backups and restore tests from the scripts' output; nothing is called overdue without a policy; recovery is "verified" only by a recorded restore test of the latest backup |

NO_NEW_CUSTOMER_QUESTIONS does not apply: DEC-09b..e and DEC-10a are new for W5 (DEC-09b/e refine the W0/W2 DEC-09 rows; DEC-10a refines DEC-10).

## W6 (26 Dec 2026): questions W6 depends on, with development defaults

Development continued without waiting (W5.1 review: one consolidated W6 completion review). Defaults are for development and synthetic tests only; they are not customer rules.

| Question | Owner | Classification | Dependent gate | Approved fallback (development default) |
|---|---|---|---|---|
| DEC-10b Shop size for performance: number of items, customers, bills per day and counters; the shop computer and network | Owner + delivery owner | Blocking for performance qualification | W6-03 performance, gate G-10 (GAP-W5-002, GAP-W6-005) | Scripts ready (W6-3); placeholders 3000 items / 2000 customers are not customer numbers; proposed targets not approved |
| DEC-10c Old-system (Xenia) export: files, columns, opening date, and who approves the opening balances | Owner + accountant | Blocking for migration | W6-01, gate G-05 | Opening import (W6-1a/1b) takes customers, suppliers, customer / supplier dues and opening stock by shop / godown from CSV with preview and replay; synthetic files only |
| DEC-10d Backup off the shop PC: where the second copy goes (other disk, USB, cloud), how often, how long kept, who tests a restore | Owner + delivery owner | Blocking for continuity sign-off | W6-02, gate G-06 (GAP-W5.1-003) | Daily scheduled backup with a SHA-checked second copy to a folder the owner chooses; retention by days; nothing overdue without a policy |
| DEC-11 Statutory documents: are GST e-invoice and e-way bill required for these entities; any other required document | Owner + accountant (Nandu's CA) | Blocking for affected live invoicing | W6-05, gate G-11 | Each entity's own name and GSTIN on its invoices (F-84); no e-invoice / e-way bill integration |
| DEC-12 Staff switch-off: does the owner need a screen to switch staff logins off and change roles before go-live | Owner | Needs decision | W6-04, GAP-W6-006 | Server already refuses a switched-off user (F-48); no screen; removing all shop grants hides shop data |
| DEC-13 Selling below zero at a shop: allowed (today: yes, shown in red on Stock by place) or refused | Owner | Needs decision | AT-06 | Allowed; stock by place shows negative with a note; whole-business stock unchanged |
| DEC-01e Second entity GSTIN and invoice series: confirm the GSTIN of each entity and whether each entity needs its own invoice number series | Owner + accountant | Blocking for second-entity billing | W6-05, GAP-W6-004 | One series for the business; an entity without a GSTIN cannot bill (refused) |

NO_NEW_CUSTOMER_QUESTIONS does not apply: DEC-10b..d refine DEC-10; DEC-11..13 are new; DEC-01e refines DEC-01.

## W6 corrections (27 Dec 2026): reconciliation of the W6 decision rows

After the W6 review (26 Dec) and the bounded corrections on `450bc55` (CI #264). No customer rule was inferred; defaults stay development defaults.

| Row | What changed | Still needed from the customer / accountant | Gate |
|---|---|---|---|
| DEC-01e Second entity GSTIN and series | W6-C05: an unknown or unresolved shop / entity is refused; an entity without GSTIN cannot bill; no fallback to another GSTIN | Each entity's GSTIN; one series or one per entity | G-11 / multi-entity billing (GAP-W6-004) |
| DEC-10b Shop size for performance | W6-C01 measured on the developer laptop (synthetic): 1000-item import 13.7 s; screens unaffected | Items, customers, bills per day, counters; the shop computer and network; approval of targets | G-10 (GAP-W5-002, GAP-W6-005) |
| DEC-10c Xenia export and opening balances | W6-C03 opening stock re-checked under lock; W6-C04 opening supplier dues are payables only, not purchases, no tax | Export files and columns, opening date; **accountant: classification and approval of opening customer / supplier balances and opening stock value** | G-05 (GAP-W6-008, GAP-W6-009) |
| DEC-10d Backup off the shop PC | No change | Where, how often, how long, who tests a restore | G-06 |
| DEC-11 Statutory documents | No change | e-invoice / e-way bill applicability (Nandu's CA) | G-11 |
| DEC-12 Staff switch-off | **Screen built (W6-C06):** owner switches logins off / on and changes Manager / Cashier with a reason and audit; the question "is a screen needed" is answered by the review | Who may hold which role, and who switches staff off (operational policy) | G-02 (GAP-W6-002, GAP-W6-006) |
| DEC-13 Selling below zero | No change | Allowed or refused | AT-06 |

NO_NEW_CUSTOMER_QUESTIONS: the accountant classification for W6-C04 is part of DEC-10c; nothing new is asked.

## W7 preparation (27 Dec 2026): what the cutover and handover need

| Question | Owner | Classification | Dependent gate | Approved fallback (development default) |
|---|---|---|---|---|
| DEC-14 Cutover and support: the cutover date and freeze time; the one person who decides pause or rollback on the day; support owner and contacts; support hours, response times and warranty start (commercial terms); who attends training and when | Owner + Product Lead | Blocking for cutover (W7-01, W7-02) | W7-01, W7-02, G-15, G-16 | NONE - no cutover; documents carry UNRESOLVED placeholders (`docs/w7/`) |

NO_NEW_CUSTOMER_QUESTIONS does not apply: DEC-14 is new for W7. All W6 rows (DEC-01e, DEC-10b..d, DEC-11..13) stay open and are inputs to the Go / No-Go list.
