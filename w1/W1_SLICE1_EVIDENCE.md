# W1 slice 1: cloud readiness (A1–A4, B1–B4) evidence

| Item | Value |
|---|---|
| Code repository | `sreek4nth/Project-23-Retail-Management-Solution-Code` (private) |
| Branch | `w1/slice-1-cloud-readiness` (not merged; `main` remains the accepted C4 `dc3319e`) |
| Commits | `b51c71c` W1 slice 1: cloud readiness A1-A4 and B1-B4 (14 files, +812 / −56) · `9fd6c36` CI check fix (1 file) |
| Tested commit | `9fd6c360adec107f3a9e03fee753f31118d428d7` |
| CI run | https://github.com/sreek4nth/Project-23-Retail-Management-Solution-Code/actions/runs/49576653457 (run #2, Success, 5m 33s, 4 artifacts, retention 90 days) |
| Repomix | `code-repomix-9fd6c36….xml`, SHA-256 `5f5a8dad8cc3b0c194b7f2c717babc213054276769e427b91ba3c169e27df99e` (**913** of 1015 tracked files packed; security check on. Earlier figure 915 corrected: see `w1/ci-evidence/run-49576653457/README.md`) |
| Authority | Senior W1 entry review: A1–A4 acknowledged, B1–B4 approved. B5 pending DEC-10. |
| Data | Synthetic only. No deployment step exists. |

## 1. Results (CI run #2, commit 9fd6c36)

| Job | Result |
|---|---|
| Backend build, migrations, full regression | `total=512 executed=512 passed=512 failed=0 error=0 notExecuted=0`. RESULT: PASS (every test executed and passed). Migrations applied: **43** on a fresh `boutiquepos_c1` (PostgreSQL 16). |
| Frontend | Node 24.22.3, npm 11.19.1. `tsc -b` clean. vitest `tests=128 failures=0 errors=0`. Production build with `VITE_API_URL=/api`. |
| Container | Images `retail-api:<sha>` and `retail-migrator:<sha>` built. No `appsettings.Development.json` in the image. Isolated compose with generated secrets. Smoke: `SMOKE PASS: readiness 200, correlation id echoed, no detail leak, SPA served, API requires auth`. `db port not published (expected)`. |
| Repomix | As above. |

512 = 491 (same suite as the W0 run 2 baseline, 491/491) + 21 new W1 tests. No test was skipped: `scripts/verify-trx.py` fails the job if any test is not executed, which closes the W0 "silently skipped" risk for CI.

Run #1 (commit `b51c71c`) failed only at the step "Database port is not published": `docker compose port` printed `:0`, meaning the port is **not** published, but the check treated any output as published. The check was corrected in `9fd6c36`; no application code changed between the two runs.

## 2. Changes, mapped to approval and finding

| Approved item | Finding | Change | Test evidence |
|---|---|---|---|
| A1 (ENG-08) | CR-3 / GAP-W1-010 | `JwtSecretPolicy`: API refuses to start if `Jwt:Secret` is missing, a known placeholder (case/padding-insensitive) or under 32 bytes. **All environments.** Message never echoes the value. | `W1_JwtSecretPolicy_Tests` (10) |
| A2 | CR-4 / GAP-W1-011 | `/health/ready` returns 503 `{status:"degraded", database:"disconnected"}` without exception text; detail logged server-side. Injectable `IReadinessProbe`. | HTTP test with a probe failing with a fake connection string; body checked for no leak |
| A3 (OPS) | CR-6 / GAP-W1-013 | `X-Correlation-ID` middleware (reuse safe ID `^[A-Za-z0-9._-]{1,64}$`, else issue new); on every response including errors; in the log scope. JSON console logs set in the image. | `W1_CorrelationId_Tests` (8), HTTP tests (2), smoke |
| A4 | CR-5 / GAP-W1-012 | Forwarded headers only when `ForwardedHeaders:KnownProxies` is set; `ForwardLimit=1`; invalid IP fails startup. Off by default. | Configuration only; behaviour behind a real proxy to be verified in B5 |
| B1 | CR-1, CR-2, CR-8 | Root `Dockerfile` (.NET 10, frontend built in, non-root `$APP_UID`); `.dockerignore`; old `backend/Dockerfile` removed | CI image build + image config check + smoke "SPA served" |
| B2 | CR-10 | `migrator` target: EF Core migrations bundle run once as a separate job; app never auto-migrates | Compose `migrate` completes before `api` starts; smoke "database connected" |
| B3 | CR-9 | `.github/workflows/ci.yml`: `permissions: contents: read`, no deploy, masked ephemeral secrets, evidence artifacts 90 days | This run |
| B4 | CR-7 | `docker-compose.yml`: DB not published, required secrets with no defaults, API on `127.0.0.1`, images pinned by commit SHA | CI "db port not published" |

## 3. Security notes
- No real secret is in the repository, images, logs or artifacts. CI secrets are generated per run and masked; compose logs are redacted before upload.
- The migrations-bundle build uses a throwaway JWT value inside one `RUN` step only (needed because A1 also applies at design time); it is not stored in a layer or environment variable.
- The engineer's local `appsettings.json` override (real DB password and secret) was never committed.

## 4. Deviations and open points (for reviewer decision)
1. **A1 scope is stricter than proposed:** the assessment proposed "non-Development"; it was implemented for **all environments**, matching the reviewer's instruction that the placeholder "must not remain enabled in any remotely accessible environment". Local development needs a real secret (the engineer's laptop already has one).
2. **A1 connection-string placeholder check not implemented** (proposed in the assessment). Recorded as GAP-W1-020 for reviewer decision.
3. **CI hardening:** actions use major-version tags, not commit SHAs; run #2 shows 14 Node.js 20 deprecation warnings from these actions. GAP-W1-019.
4. **B5** remains pending the Product Owner hosting decision (GAP-W1-018 / DEC-10). No hosted environment exists.
5. Code was authored with AI assistance and typed into the repository by the engineer; the pushed diff (14 files, +812/−56) was checked against the prepared version by Git blob IDs.

## 5. Gap register
CR-1..CR-11 recorded as GAP-W1-008..GAP-W1-018; residuals GAP-W1-019, GAP-W1-020. See `gap-analysis/GAP_REGISTER.csv`.

## 6. Requested
Reviewer acceptance of W1 slice 1 on commit `9fd6c36`, and approval to merge `w1/slice-1-cloud-readiness` into `main` by pull request.

## 7. Senior review (15 Dec 2026) and pre-merge record
Disposition: technical objective **substantially achieved as reported**; results remain developer-reported until independent verification. PR preparation authorized; merge subject to targeted independent review.

| Pre-merge requirement | Record |
|---|---|
| Complete tested commit SHA | `9fd6c360adec107f3a9e03fee753f31118d428d7` (table at top) |
| PR corresponds to the successful CI run | PR #1 (`w1/slice-1-cloud-readiness` → `main`, 2 commits, 14 files, +817/−56), head `9fd6c36`. All 8 checks green: the 4 `push` jobs (run #2 above) and the 4 `pull_request` jobs on the merge result. No conflicts with base. **Not merged.** |
| Exact implementation diff and approved scope | `dc3319e..9fd6c36`: 14 files in `b51c71c` + `ci.yml` in `9fd6c36`; mapping in §2. No change outside A1–A4/B1–B4. |
| Repomix coverage manifest | `w1/ci-evidence/run-49576653457/repomix/`: `included-paths.corrected.txt` (913), `tracked-paths.txt` (1015), `excluded-paths.txt` (102), `sha256.txt`; SHA-256 recomputed from the downloaded XML and matching |
| Trusted-proxy configuration evidence | Configuration path only (`Program.cs`, `ForwardedHeaders:KnownProxies`). Default **off**; enabled only for listed IPs; `ForwardLimit=1`. **No automated behaviour test exists**; behaviour behind a real proxy is verified in B5. Not further implemented without approval. |
| Controlled migration execution evidence | Backend job: `migrations.log` + `migration-count.txt` (43). Container job: `compose.log` (migrate service applies the migrations, ends `Done.`, and all API log lines follow it; no credential present). Files in `w1/ci-evidence/run-49576653457/`. |
| Targeted independent review | Repository access still outstanding (reviewer GitHub username). **Sanitized evidence submission prepared:** `w1/ci-evidence/run-49576653457/` (all CI artifacts except the Repomix XML, with `SHA256SUMS.txt` and a verification README), also provided as a zip for the discussion. |
| After merge | Record resulting `main` commit and its CI status: _pending_ |

Gap statuses updated per the review: GAP-W1-008..018 remain OPEN with implementation status (not closed); GAP-W1-019 and GAP-W1-020 retained, no implementation authorized. W0 mandatory corrections (GAP-W0-001, -005, -006) unchanged at their approved gates.

## 8. Observations from the artifacts (non-blocking, for B5)
- The API logs that ASP.NET Core Data Protection keys are stored in the container file system without encryption. In a hosted environment, keys would be lost on restart. Relevant to B5 hosting design; no current functional impact identified, because authentication uses JWT. To be assessed with GAP-W1-018.
- Backend build: 21 warnings, 0 errors (inherited; includes the EF warning in GAP-W1-006).
