# CI evidence: run 49576653457 (run #2), commit 9fd6c360adec107f3a9e03fee753f31118d428d7

Downloaded from the GitHub Actions artifacts of the private Code repository and checked on 15 Dec 2026.
Sanitized: the Repomix XML itself (full source, 8.6 MB) is **not** included; its SHA-256 and file manifest are. No credential is present (scan below).

| Check | Result |
|---|---|
| Repomix SHA-256 recomputed from the downloaded XML | `5f5a8dad8cc3b0c194b7f2c717babc213054276769e427b91ba3c169e27df99e`: matches `repomix/sha256.txt` and the CI summary |
| Repomix coverage | **913** files packed (Repomix pack summary "Total Files: 913"; `included-paths.corrected.txt`) of 1015 tracked; 102 excluded (`excluded-paths.txt`). Security check: no suspicious files. |
| Backend TRX re-verified with `scripts/verify-trx.py` | total=512 executed=512 passed=512 failed=0 error=0 notExecuted=0 |
| Migrations (backend job) | `migration-count.txt` = 43; `migrations.log` ends with `Done.`; last migration `20261204120000_C4_A03_RefundReservationAllocationKind` |
| Controlled migration execution (container job) | `compose.log`: the `migrate` service applies the migrations and ends with `Done.`; all `api` log lines come after it (compose `service_completed_successfully`) |
| Image | `retail-api:9fd6c36…` and `retail-migrator:9fd6c36…` (`images.txt`); `image-config-check.txt`: only `appsettings.json` in the image (placeholder values only, rejected at startup by A1), no `appsettings.Development.json` |
| Smoke | `SMOKE PASS: readiness 200, correlation id echoed, no detail leak, SPA served, API requires auth`; `db port not published (expected)` |
| Frontend | `vitest-junit.xml`: 128 tests, 0 failures, 0 errors; production build log |
| Credential scan (password=, Jwt__Secret=, private keys, GitHub tokens) | Only hit: `Password=do-not-leak` in `backend.trx`. This is the deliberate **fake** value from the A2 test fixture, written to the server log (expected), and asserted absent from the HTTP response. |

`SHA256SUMS.txt` lists the SHA-256 of every file in this folder.

Note: `repomix/included-paths.txt` (as produced by CI) has 2 spurious lines (`//;s/`, `[^`) because the manifest regex also matched text inside the packed `ci.yml`. The corrected list has 913 entries. The earlier report of "915 included" is corrected to **913**.
