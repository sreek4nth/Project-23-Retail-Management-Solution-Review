# CI evidence: final W1 `main`, commit 33c14da7868a37cf845c2004c198edbebb6e80a6

| Item | Value |
|---|---|
| Commit | `33c14da7868a37cf845c2004c198edbebb6e80a6` (`main`, merge of PR #20, W1 slice 8b) |
| CI run | https://github.com/sreek4nth/Project-23-Retail-Management-Solution-Code/actions/runs/50356030210 (trigger: push to `main`; status Success; 3m 44s; 4 artifacts) |
| Downloaded and checked | 18 Dec 2026, from the 4 GitHub Actions artifacts of the Code repository |

Sanitized: the Repomix XML itself (full source, 10.8 MB) is **not** included. Its SHA-256 and file lists are.

| Check | Result |
|---|---|
| Repomix SHA-256 recomputed from the downloaded XML | `7da1df3d96277e8ea6cd821e82602b55915156d7579450027c4c45934301a721`: matches `repomix/sha256.txt` |
| Repomix coverage | **1,040** files packed ("Total Files: 1,040") of 1,142 tracked; 102 excluded (`excluded-paths.txt`). `included-paths.corrected.txt` = tracked minus excluded, exactly. Security check: "No suspicious files detected". |
| Backend (`backend-evidence/verify.txt`) | `total=628 executed=628 passed=628 failed=0 error=0 notExecuted=0`. RESULT: PASS (every test executed and passed) |
| Migrations | `migration-count.txt` = **52** on a fresh database; `migrations.log` ends with `Done.`; last migration `20261218165013_W1_SupportAccess` |
| Frontend (`frontend-evidence/vitest-junit.xml`) | `tests="199" failures="0" errors="0"`; production build log ends `built` |
| Images (`images.txt`) | `retail-api:33c14da…` and `retail-migrator:33c14da…`; `image-config-check.txt`: only `appsettings.json` in the image, no Development settings |
| Smoke (`smoke.txt`) | `SMOKE PASS: readiness 200, correlation id echoed, no detail leak, SPA served, API requires auth`; `db port not published (expected)` |
| Credential scan (passwords, `Jwt__Secret`, private keys, GitHub tokens, AWS keys) | Evidence files: only `Password=do-not-leak` in `backend.trx`, the deliberate **fake** value of the A2 test (written to the server log, asserted absent from the HTTP response). Repomix XML: only placeholders/fakes: `SET_VIA_USER_SECRETS_OR_ENV`, `${POSTGRES_PASSWORD}`, `ci-${{…}}` (generated in CI), `$pg`, `unused`, `do-not-leak`. No real credential. |

Toolchain note: `toolchain.txt` shows .NET SDK **11.0.100** on the CI runner although `ci.yml` asks for `10.0.x`. The projects target `net10.0` (build log). The same SDK was used since slice 1 (run 49576653457). Recorded as GAP-W1-030; no change made.

Note: `repomix/included-paths.txt` (as produced by CI) again has the 2 spurious lines (`//;s/`, `[^`) from the manifest regex matching text inside the packed `ci.yml` (same as run 49576653457). The corrected list has 1,040 entries.

`SHA256SUMS.txt` lists the SHA-256 of every file in this folder except this README (so the run link can be added).
