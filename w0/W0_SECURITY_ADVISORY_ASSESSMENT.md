# GAP-W0-003: dependency advisory assessment (no upgrades performed)

Scope: frontend `package-lock.json` (SHA-256 `7853ba59…f040b3fa`), as shipped in tested commit `dc3319ed…`. Source: `npm audit` (14 Dec 2026). Backend: `dotnet list package --vulnerable --include-transitive` (engineer machine, 14 Dec 2026, source api.nuget.org) reports **no vulnerable packages** in all 5 projects (`capture/nuget_vulnerable.txt`). This is an assessment only. **No dependency was changed** (`npm audit fix` not run).

Runtime dependencies (`dependencies` in package.json): `axios ^1.7.0` (resolved 1.17.0, with `follow-redirects` 1.16.0), `react-router-dom ^7.0.0` (resolved 7.17.0, with `react-router` 7.17.0), `react`, `react-dom`. Everything else flagged is development or build tooling and is **not shipped** in the production bundle.

| Package | Advisories | Shipped to browser? | Applicability to C4 SPA (source-inferred) | Recommended disposition |
|---|---|---|---|---|
| **axios** 1.17.0 | 21 high (fixed ≥ 1.20.0) | **Yes** | Most concern the Node HTTP/HTTP2 adapter, proxy handling, `formDataToJSON` / `toFormData` serializers, or need a separate prototype-pollution primitive. The SPA uses the browser XHR adapter via one `apiClient` (`baseURL` + JSON). No FormData serializer use was found. Residual: prototype-pollution gadgets and header-injection classes if any pollution primitive exists. | **Release-gating.** Controlled upgrade to ≥ 1.20.0 in an approved change with full regression. Low immediate exploitability |
| follow-redirects 1.16.0 | 3 high | Bundled with axios, Node path only | Not used by the browser adapter | Resolved with the axios upgrade |
| **react-router** / react-router-dom 7.17.0 | 11 high / 1 moderate (fixed ≥ 7.18.5) | **Yes** | SSR/RSC/`deserializeErrors`/meta-refresh items: **not applicable** (client-side SPA, no SSR). Open-redirect (backslash, tab) items: low, because no user-controlled navigation targets were found (only `reprint` and `type` query flags read). Route-matching ReDoS/DoS: client-side, self-inflicted only | **Release-gating.** Controlled upgrade to ≥ 7.18.5 with routing regression |
| vitest 2.1.9, @vitest/mocker, tinypool, vite-node | 2 critical + moderates | No (test only) | Affects developer/CI machines when the test or UI server is exposed | Track. Upgrade with test-toolchain change (major: vitest 5) |
| vite 8.0.16, esbuild, launch-editor (Windows items) | high/moderate | No (dev server/build) | Dev server only: path traversal, cross-origin dev requests. Never expose the dev server beyond localhost. W0 ran on localhost only | Track. Upgrade in an approved toolchain change |
| postcss, nanoid, browserslist, source-map-js, baseline-browser-mapping | high/moderate | No (build only) | Build-time inputs are repository-controlled | Track, then upgrade with the toolchain |

Conclusion: two runtime packages (axios, react-router) need a controlled, approved upgrade before the affected release gate. Current exploitability is assessed as low for this SPA. All other advisories are development and build tooling. This is a developer-prepared assessment for reviewer confirmation, not an acceptance.
