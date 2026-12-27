**W6 — Bounded Corrections and Qualification Completion** (reply to the W6 review of 26 Dec 2026)

- **Revisions:** start `122d2e9912903ad42e20082e770a3556a11fe46b` (CI #261) → final **`450bc55195be4c93bd8bb36383100daf04e11636`** (PR #83, CI #264 green: backend 762/762, 81 migrations; frontend 406/406; Repomix SHA-256 `b56cfa22e23b48a33840d66bb7132934e3eb401bf5c3f67d43ba2417239e350f`, 1421/1529 files; artifact digest `sha256:ed9afef20eeee61d6bda10311fb2083dcc04635bc5ccd5b9118682132e140e2a`).
- **W6-C01 PARTIAL:** cause found (up to three saves per row, growing change tracker) and corrected; laptop on an isolated copy, SQL log off: 1000 items 13.7 s, reads during import p95 ≤ 36 ms, 0 errors. Billing during import NOT_RUN; no approved targets; large imports stay outside billing hours.
- **W6-C02 PASS (component):** the 7 probes now prove the owner sees shop B's marker and the shop-A manager does not; no disclosure found.
- **W6-C03 PASS (component):** unsafe path confirmed in source; opening stock re-checked under the row lock (GAP-W6-009).
- **W6-C04 PASS (engineering):** defect found and corrected — opening supplier dues were counted as purchases (GAP-W6-008); accountant classification pending (DEC-10c).
- **W6-C05 PASS (component):** unresolved shop / entity refused, no GSTIN fallback; series and statutory documents BLOCKED (DEC-01e, DEC-11).
- **W6-C06 PASS (component + manual):** Staff Access → Staff logins (switch off / on, Manager ↔ Cashier, reason and audit); manual switch-off / on walked 27 Dec.
- AT acceptance NOT_RUN for all ten (component evidence only). Gates: G-10 now PARTIAL; others as listed. Cloud qualification (NR-22) BLOCKED.

Full submission: `w6/corrections/W6_CORRECTIONS_SUBMISSION.md` in the review repository (disposition matrix, measurements, probes, cross-track reconciliation F-79 / F-48 / F-01 class / F-84 / F-47 / F-68 / F-69 / F-73, gate status, blockers). Gap register and customer agenda updated.
