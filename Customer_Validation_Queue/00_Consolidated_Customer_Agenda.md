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
