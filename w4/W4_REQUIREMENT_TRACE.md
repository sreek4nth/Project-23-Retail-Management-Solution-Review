# W4 requirement trace - draft (22 Dec 2026)

**Governing documents:** Set 05 `W4_GitHub_Phase_Post.md` and Set 01 `08_Launch_Additions_Traceability.md`.
- Owning requirements: NR-03, NR-09, NR-10, NR-14, NR-16, NR-17, NR-18 and UX-05.
- Owning Part A IDs: ADM-11, ADM-12, CTL-02, CTL-03, CTL-04, CTL-06, CTL-07, CTL-09, ENG-15, OPS-07 and OPS-08.

**Code.** `main` after W4-8; the final SHA goes in the completion comment. Paths are relative to `backend/` or `frontend/boutiquepos-web/src/`.

**Status words** are the developer's proposals; acceptance is the reviewer's decision. "PARTIAL (DEC-x)" means the mechanism is built and tested on synthetic data, but the customer rule is not approved.

## Customer requirements (NR / UX)

| ID | Where in code | Tests / evidence | Status (proposed) |
|---|---|---|---|
| NR-03 Shop 1 invoice delivered from Shop 2, controlled access, linked B2B records | `Features/Deliveries/Deliveries.cs`, `Controllers/DeliveriesController.cs`, `pages/deliveries/DeliveriesPage.tsx` | `W4_Deliveries_Tests`, `DeliveriesPage.test`; manual step 7 | PARTIAL (DEC-01): same-entity delivery done; B2B counterpart between entities refused until DEC-01 |
| NR-09 (W4 part) converted estimate / invoice delivered with separate tender effects | a delivery takes any posted bill, a converted estimate included (W2 conversion); tender effects per mode in DayBook and payment checks | `W4_DayBook_Tests`, `W4_CashierClose_Tests` | Done (W4 part) |
| NR-10 cross-shop returns and linked financial corrections | `Features/Deliveries/DeliveryReturnRules.cs`, `ProcessReturn_Handler` / `ProcessExchange_Handler` (pending-delivery rule), `StockPlacementService` (return place) | `W4_ReturnsApprovals_Tests`, `W4ReturnsApprovals.test`; manual step 8 | PARTIAL (DEC-01): within one entity; the refund is made once by the billing shop |
| NR-14 (fulfilment part) which place owns and moves stock | `LocationStockMovement` rows "CrossShopDelivery" and return place | `W4_Deliveries_Tests`, `W4_ReturnsApprovals_Tests` (places and company stock balanced) | Done (fulfilment part) |
| NR-16 receivables, credit limits, receipts, allocation, ageing, reversals | `Common/Finance/FinanceBooks.cs`, `Collections/RecordCollection`, `GetOpenDues`, `CustomerOpeningBalance`, `Approvals/RequestCreditLimitToken`, `CompleteSale` credit check | `W4_EntityBooks_Tests`, `W4_Receivables_Tests` (**G-20**), `W4_ReturnsApprovals_Tests` (credit) | Done; advances PARTIAL (DEC-07a), limits synthetic (DEC-07h) |
| NR-17 payables, allocation, reversals | `SupplierPayments/*`, `Common/Finance/SupplierBillsOpen.cs` | `W4_Payables_Tests` (**G-19**), `W4_EntityBooks_Tests` | Done; advances refused (DEC-07b) |
| NR-18 expenses and printable DayBook reconciled to physical cash | `Features/DayBook/*`, `pages/reconciliation/DayBookPage.tsx` | `W4_DayBook_Tests`, `W4_CashierClose_Tests`, `DayBookPage.test`; manual steps 6, 9, 10 | Done; categories and variance policy PARTIAL (DEC-07d/e) |
| UX-05 delivery, accounts and cashier workspaces | `components/common/StateNotices.tsx`, `services/operations/operationKey.ts`, W4 pages | `W4Workspaces.test`, `W4_OperationKeys_Tests`; manual steps 12, 13 | PASS with limits (design probes only) |

## Launch additions owned by W4

| ID | Where in code | Tests / evidence | Status (proposed) |
|---|---|---|---|
| ADM-11 UPI settings (approved merchant/QR only; no auto confirmation) | settings `payments.upi_payee_vpa` / `payments.upi_payee_name` (`SettingDefinitions.cs`, form check); `PaymentCapturePanel.tsx` | `W4_CashierClose_Tests` (settings), `CashierClose.test` | PARTIAL: empty by default; text only (GAP-W4-001); no auto confirmation; value not approved (DEC-07g) |
| ADM-12 Credit settings | C4 credit limit approvals + W4 over-limit approval bound to the sale | `W4_ReturnsApprovals_Tests` | PARTIAL (DEC-07h) |
| CTL-02 Cashier session management | C4 shifts + W4-5 close with count; DayBook shift table | `W4_CashierClose_Tests`, `W4_DayBook_Tests` | Done |
| CTL-03 Cash denomination counting | `Common/Shifts/CashCount.cs`, `CloseShift_Handler`, `DenominationCount.tsx` | `W4_CashierClose_Tests`, `CashierClose.test` | Done; values not approved (DEC-07f) |
| CTL-04 Cash movement management | C4 cash movements; cash expenses as linked paid-outs; DayBook other paid in/out | `W4_DayBook_Tests` (not counted twice) | Done |
| CTL-06 Payment reconciliation | `Features/DayBook/TenderChecks.cs`, `TenderChecksPanel.tsx` | `W4_CashierClose_Tests`, `W4_OperationKeys_Tests` | Done (manual statement matching; no provider import) |
| CTL-07 Supervisor approvals bound to action and amount | C4 return-limit, discount, void and collection-reversal tokens; W4 credit-limit token (`ApprovalPayloadHasher.ComputeCreditLimitExceptionHash`) | C4 suites; `W4_ReturnsApprovals_Tests` | Done; **gap fixed in W4-7** (credit token was not bound) |
| CTL-09 Credit controls | `CompleteSale_Handler` credit check; exception list "customer over credit limit" | `W4_ReturnsApprovals_Tests` | PARTIAL (DEC-07h) |
| ENG-15 Independent financial and inventory reconciliation | DayBook expected cash = C4 shift close figure; places sum = company stock; per-entity + consolidated reports | `W4_DayBook_Tests`, `W4_Deliveries_Tests`, `W4_ReturnsApprovals_Tests`, `W4_EntityBooks_Tests` | Done (synthetic); an independent accountant reconciliation is NOT_RUN |
| OPS-07 Payment recording and reconciliation exceptions | tender Exception state; exception list; operation ID and "Check status" | `W4_CashierClose_Tests`, `W4_OperationKeys_Tests`, `W4Workspaces.test` | Done |
| OPS-08 Inventory movement and reconciliation exceptions | `Features/ExceptionList/ExceptionList.cs` (failed or old deliveries, stock below zero, counts to approve, refunds unknown/failed) | `W4_ReturnsApprovals_Tests`, `W4ReturnsApprovals.test` | Done |

## Inherited gaps retested in W4

| Gap | Fix | Test |
|---|---|---|
| G-19 supplier overpayment accepted, no reversal | W4-3: payment above what is owed refused (DEC-07b); non-cash reversal once with reason | `W4_Payables_Tests`, updated `RecordSupplierPayment_Tests` |
| G-20 collection reversal counted as a new charge | W4-2: reversal rows excluded from dues | `W4_Receivables_Tests` |
