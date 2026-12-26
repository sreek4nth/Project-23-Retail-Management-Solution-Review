# AT-01..AT-10 component evidence - CI run #261 (final W6 SHA `122d2e9912903ad42e20082e770a3556a11fe46b`)

Copied by the developer from the run summary (`at-component.md` in the backend evidence artifact); screenshot `manual-check-2026-12-26/screenshots/ci_261_summary_backend_and_at.png`. Component evidence only: AT acceptance stays NOT_RUN until the integrated run with approved customer samples, witnesses and signed disposition. A test class can serve more than one AT row, so the row totals overlap and do not add up to the 752 backend tests.

| AT | Mapped classes | Passed | Failed | Not run | Component status | AT acceptance |
|---|---|---|---|---|---|---|
| AT-01 | 10 | 44 | 0 | 0 | COMPONENT_PASS | NOT_RUN |
| AT-02 | 10 | 66 | 0 | 0 | COMPONENT_PASS | NOT_RUN |
| AT-03 | 12 | 101 | 0 | 0 | COMPONENT_PASS | NOT_RUN |
| AT-04 | 12 | 47 | 0 | 0 | COMPONENT_PASS | NOT_RUN |
| AT-05 | 5 | 29 | 0 | 0 | COMPONENT_PASS | NOT_RUN |
| AT-06 | 7 | 18 | 0 | 0 | COMPONENT_PASS | NOT_RUN |
| AT-07 | 12 | 90 | 0 | 0 | COMPONENT_PASS | NOT_RUN |
| AT-08 | 7 | 18 | 0 | 0 | COMPONENT_PASS | NOT_RUN |
| AT-09 | 14 | 67 | 0 | 0 | COMPONENT_PASS | NOT_RUN |
| AT-10 | 0 | 0 | 0 | 0 | NO_AUTOMATED_TEST | NOT_RUN |

## Not covered by automated tests (from the same report)

- AT-01: Cross-entity B2B billing and delivery waits for DEC-01 (refused today, by design)
- AT-01: B2B invoice to a registered customer GSTIN is not separately evidenced
- AT-01: Approved owner/accountant sample and witness
- AT-02: Which classification is mandatory is a customer rule (not inferred; brand rule defaults to optional)
- AT-02: Approved sample items, units and rates
- AT-03: UPI/card are recorded tenders only; no payment confirmation (out of scope)
- AT-03: Approved sample bills
- AT-04: Approved supplier sample bills and the accountant's costing rule set
- AT-05: Actual agreed supplier PDFs/scans
- AT-05: External AI stays disabled (not approved)
- AT-06: Minimum stock / replenishment list has a frontend test only (MinimumStockPage.test.tsx), no backend test
- AT-06: Shortage policy is a customer rule
- AT-06: Approved stock sample
- AT-07: Approved opening balances from Xenia (DEC-10)
- AT-07: Physical cash count witnessed on site
- AT-08: Actual printer paper and alignment (GAP-W5.1-001)
- AT-08: Manual sharing demo on the customer's phone
- AT-08: No automated payout and no WhatsApp API (not authorized)
- AT-09: Backup restore into an isolated copy is a manual check (W6-2 runbook), not an automated test
- AT-09: Export during billing timing (W6-3 run, targets not approved)
- AT-09: Real migration of approved Xenia data (DEC-10)
- AT-10: Needs the customer representative, actual hardware, defect disposition and signed readiness; nothing automated can stand in
