# W1 · Early cloud deployment readiness assessment

Requested in the W0 senior decision §4. Assessed against Code repo `dc3319edeae8ee606082e0044d0a70c80eecc1a0` (accepted C4, unchanged). Source-inferred unless stated. No deployment has been performed, and no live data or commercial deployment is involved.

## 1. What C4 already has (reuse)

| Capability | Evidence | Reuse |
|---|---|---|
| Container definition for the API | `backend/Dockerfile` (multi-stage SDK → aspnet runtime, port 5210, `ASPNETCORE_ENVIRONMENT=Production`) | Adapt (see blockers) |
| API + PostgreSQL compose | `docker-compose.yml` (postgres:16-alpine with `pg_isready` healthcheck, API `depends_on: service_healthy`, required `POSTGRES_PASSWORD`) | Adapt |
| Environment-based configuration | ASP.NET configuration: env vars override `appsettings.json` (`ConnectionStrings__DefaultConnection`, `Jwt__Secret`, `AllowedOrigins`); committed file holds placeholders only | Reuse |
| Health endpoints | `/health/live` (process) and `/health/ready` (`SELECT 1` against the DB, 503 when down), both anonymous | Reuse with one fix |
| Controlled migrations | 43 EF Core migrations; **not** auto-applied at startup (good: explicit, controlled step) | Reuse via a migration job |
| Single-origin serving | API serves the built SPA from `frontend/boutiquepos-web/dist` when present, with SPA fallback (`Program.cs` C2 block); avoids cross-origin setup | Reuse |
| Synthetic data | `docs/c4/c4_walkthrough_seed.sql` (fictional tenant and users) + W0 `W0_synthetic_catalog.csv` | Reuse |
| Swagger only in Development | `Program.cs` | Reuse |

## 2. Blockers and gaps found

| # | Finding | Severity | Where |
|---|---|---|---|
| CR-1 | **Container build fails as written.** Dockerfile uses `dotnet/sdk:8.0` / `aspnet:8.0`, but all projects target `net10.0` (and EF Core 10.0.14) | Blocker | `backend/Dockerfile` |
| CR-2 | **Image contains no frontend.** Build context is `./backend`; the SPA is only served if `../../frontend/boutiquepos-web/dist` exists next to the app, which it doesn't in the image | Blocker for a usable test env | `backend/Dockerfile`, `docker-compose.yml` |
| CR-3 | **Known-secret start risk.** `Jwt:Secret` only fails when *missing*. The committed placeholder `SET_VIA_USER_SECRETS_OR_ENV` (and compose default `CHANGE_THIS_TO_A_SECURE_32_CHAR_KEY`) would let the API start with a publicly known signing key if the env var is not supplied | Security (ENG-08) | `DependencyInjection.cs:49`, `appsettings.json`, `docker-compose.yml` |
| CR-4 | `/health/ready` returns `ex.Message` to anonymous callers when the DB is down (may reveal host and connection details) | Security (minor) | `Program.cs` |
| CR-5 | No forwarded-headers handling. Behind a cloud load balancer, request scheme and client IP (used in audit logs) would be the proxy's | Correctness of audit | `Program.cs` |
| CR-6 | Plain-text console logging, no correlation ID. The operations contract requires a correlation ID per command | Operability (OPS) | `Program.cs` |
| CR-7 | Compose publishes PostgreSQL on host port 5432 | Exposure | `docker-compose.yml` |
| CR-8 | No `.dockerignore`. `bin/`, `obj/`, local `appsettings` overrides and test results can leak into the build context, which hurts reproducibility | Reproducibility | repo root / backend |
| CR-9 | No pipeline builds and tests an exact commit. Images are not tagged by commit SHA, so a deployed build can't be tied to a tested SHA | Traceability | — |
| CR-10 | No migration runner artifact for a hosted DB (only developer `dotnet ef`) | Deployability | — |
| CR-11 | Hosting provider, region, backup and recovery targets, and access control for a test environment are undecided (DEC-10) | Decision | — |

## 3. Minimum work, split by authority

**A. Inside the approved W1 contract** (NR-22, ENG-08, OPS-14/21): proceed in W1 with tests.

| Item | Change |
|---|---|
| A1 (CR-3) | Startup validation: refuse to start in non-Development if `Jwt:Secret` is a known placeholder or under 32 bytes, or if the connection string still has a placeholder password. Unit-tested |
| A2 (CR-4) | `/health/ready` returns a fixed `database: disconnected` without exception text; details go to the server log |
| A3 (CR-6) | Correlation ID middleware (accept or issue `X-Correlation-ID`, add to log scope and responses); JSON console logging selectable by configuration |
| A4 (CR-5) | Forwarded-headers support enabled by configuration, with a known-proxy list |

**B. Outside the W1 contract: proposal for approval** (no work until approved)

| Item | Proposal | Why |
|---|---|---|
| B1 (CR-1, CR-2, CR-8) | Fix the Dockerfile to .NET 10; one image that builds the frontend (`npm ci`, `vite build`) and the API and copies `dist` to the path the API already serves; add `.dockerignore`. No application code change | Reproducible container build |
| B2 (CR-10) | Add an EF Core *migrations bundle* (`dotnet ef migrations bundle`) as a separate image stage/artifact, run as a one-off job against the target DB before the app starts; never auto-migrate on app start | Controlled migrations |
| B3 (CR-9) | **CI on the private Code repo (GitHub Actions)** for every push and PR: backend build + full test suite against a PostgreSQL 16 service DB named `boutiquepos_c1` (the C4 guard), frontend `tsc`/vitest/`vite build`, Docker image build tagged with the commit SHA, scoped Repomix + SHA-256 as an artifact. Private by default; no deploy step | Exact-commit evidence the reviewer can see; removes dependence on one laptop |
| B4 (CR-7) | Test-environment compose: DB not published, required secrets with no defaults, image pinned by commit SHA | Isolated test DB |
| B5 (CR-11) | Hosted test environment: **provider to be chosen by the Product Owner under DEC-10.** Minimum shape, provider-agnostic: one private container app + managed PostgreSQL (test DB only, synthetic data), secrets in the provider's secret store, access restricted (provider auth / IP allow-list / VPN), HTTPS, deployment only of a CI-built image whose SHA passed CI, migrations via B2, seed via synthetic scripts | Secure, access-controlled test environment |

Effort (estimate): A1–A4 about 1–2 days within W1. B1, B2 and B4 about 1 day. B3 about 1 day. B5 depends on the provider (about 1–2 days once access exists).

## 4. Decisions requested

1. Approve B1–B4 (container, migration bundle, CI, test compose) as a targeted engineering addition to W1, or name the workstream they belong to.
2. Product Owner: hosting provider/region and the access model for the test environment (DEC-10), and who holds cloud credentials. Until then, B5 is not started and no provider is contacted.
3. Confirm CI minutes and secrets will live in the private Code repo (`sreek4nth/Project-23-Retail-Management-Solution-Code`).
