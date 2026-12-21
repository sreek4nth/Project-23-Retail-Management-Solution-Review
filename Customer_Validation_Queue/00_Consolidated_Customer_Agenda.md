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
