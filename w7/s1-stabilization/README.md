# S1 stabilization: CI triggers, GAP-W7-005, GAP-W7-004

Product Lead review of 31 Dec 2026 authorized three bounded items. All three are merged in one PR, tested locally before the push, and verified by CI.

| Item | Value |
|---|---|
| Baseline | `d9498cb7244abf887075ebcbe789a426fd6c7c53` (P5d round 2, CI #307) |
| Branch | `s1-stabilization`: `8c5041a` CI, `d1f0a0b` GAP-W7-005, `5e4af5f` GAP-W7-004 |
| Pull request | #98 |
| Tested commit (main) | `8dbd8e47ba8ec41ee46e80ae18d1bb584b55c31e` |
| PR run | CI #308, event `pull_request`, Success, 6m 31s |
| Main run | CI #309, event `push` to main, Success, 5m 23s, 4 artifacts |
| Backend | total 790, executed 790, passed 790, failed 0 |
| Migrations | 82 applied |
| Frontend | 513 tests, 0 failures (Node v24.22.3, npm 11.19.1) |
| Cutover scripts | 32, 0 failures |
| Repomix (main) | `5c5f4a3b2350c937204d9057500900b8a9838eb9b44c4ff93f145b4ab560211f`, included 1452 of 1585 tracked |
| Container digest | `sha256:341c3b25be48fcbdee936e560411aa44d731fdd2874cc4a19baceac0b4ae9909` |
| Local before push | backend 790 total, 0 failed, 3 skipped (OCR: Tesseract not installed on the laptop) |

## 1. CI trigger change (approved with conditions)

`.github/workflows/ci.yml` now runs on `pull_request` to main, `push` to main and `workflow_dispatch`. Development-branch pushes no longer start a run. The four jobs (backend regression, frontend, sanitized Repomix, container smoke) and evidence generation are unchanged. No paid usage was enabled.

Verification:
- Push of `s1-stabilization` (31 Dec, 19:30 IST): no run created. The list stayed at 307 runs, newest #307 (`evidence/S1_CI_no_push_run.png`). Before the change, P5d round 2 produced a push run (#305) and a PR run (#306) for the same code.
- PR #98: one run, #308, `on: pull_request` (`evidence/S1_CI308_pull_request.png`).
- Merge: one run, #309, `on: push` to main (`evidence/S1_CI309_main.png`).
- `workflow_dispatch` is present; a manual run has not been needed yet.

## 2. GAP-W7-005: time-dependent backend tests (bounded correction)

Cause: the product resolves the business day in shop time (`BusinessDayResolver`, Asia/Kolkata, cutoff 04:00). Several tests took "today" as the UTC date. From 04:00 to 05:30 IST the two differ, and 10 tests failed in the P5b PR run (that failure record is kept in GAP-W7-005).

Correction (test code only, product code unchanged):
- New `TestBusinessDay` helper: the business day through the same resolver and default shop configuration as the product.
- Shift and report fixtures and assertions use it (DailyReconciliation, TestShifts, GetAndListShifts, RecordCashMovement, CloseShift, W6_0b shop-scope probe). Invoices in the shop-scope test keep the IST calendar date, as `SalePostingService` does.
- Dates the product validates against the UTC date (supplier payment, receipt, bill, return dates) are unchanged.
- Window coverage with fixed instants, no wall clock: resolver theory at 03:59:59, 04:00:00, 04:30:00, 05:29:59 and 05:30:00 IST; a reconciliation test that places a collection at 04:30 IST under business day 31 Dec and one at 03:59:59 IST under 30 Dec.
- No assertion weakened, no test excluded.

Open: a CI run inside the 04:00 to 05:30 IST window has not been observed yet. Until then GAP-W7-005 stays open.

## 3. GAP-W7-004: cross-entity stock transfers (restricted)

`PostStockTransfer_Handler` now refuses a transfer between places whose shops belong to different legal entities (different GSTINs). The answer is HTTP 409 with code `transfer_cross_entity` and a message that names DEC-01. The check runs after the permission check and before the Idempotency-Key is claimed, so a refusal writes nothing. Transfers inside one legal entity are unchanged. No tax or accounting treatment was added.

Tests (`W7_CrossEntityTransfer_Tests`, 3): refusal shop to shop, godown to shop, shop to godown and back, with no transfer, no place stock and no key written; same-entity shop and godown transfers still post; a corrected same-entity request with the key of a refused one posts normally.

Open: the statutory rule (DEC-01) stays with Nandu's CA. Functional check through the screen is pending in the functional validation tracker.

## 4. Found during S1: GAP-W7-006 (BUG-08)

The goods receipt and stock entry validators compare the date with the UTC date. From 00:00 to 05:30 IST, today's India date is refused as a future date. Source-confirmed, not yet reproduced at runtime, not changed in S1.

## Status

| Area | Status |
|---|---|
| CI trigger change | Implemented and verified (#308, #309, no push run) |
| GAP-W7-005 | Correction implemented; in-window run NOT_RUN |
| GAP-W7-004 | Restriction implemented; functional check NOT_RUN; DEC-01 open |
| GAP-W7-006 | Open |
| Customer acceptance | NOT_RUN |
| Production cutover | BLOCKED |
