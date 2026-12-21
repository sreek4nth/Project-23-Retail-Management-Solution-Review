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
