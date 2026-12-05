# 11. Risks and technical debt

Each item is seen in the code or the README. Each has a suggested mitigation. None has been tested.

| ID | Risk or debt | Evidence | Suggested mitigation |
|----|--------------|----------|----------------------|
| R-01 | Demo admin credentials are public. Anyone on the landing page can sign in as an admin and change roles or assignments. | `src/routes/pages/demoAccounts.ts` (security note), [README.md](../../README.md), "Demo accounts" | Remove the admin entry, or empty `DEMO_ACCOUNTS` to hide the panel. Change the seeded passwords on the API. |
| R-02 | The API token sits in `localStorage`. Any script that runs on the page can read it. | `src/lib/storage.ts`, `src/hooks/useAuth.tsx` | Add a Content-Security-Policy header in `vercel.json`. Keep dependencies current. Revisit [ADR-0003](../adr/0003-bearer-token-in-local-storage.md) if the API adds cookie support. |
| R-03 | No Content-Security-Policy or other security headers are set. | `vercel.json` | Add headers to `vercel.json`. Test them on the preview deployment first. |
| R-04 | No automated tests exist. Nothing guards the status flow, the URL building or the error mapping. | No test files in the repo. No test script in `package.json`. | Add a unit-test runner and cover `src/domain/`, `src/lib/apiClient.ts` and `src/lib/errorMessages.ts` first. |
| R-05 | The `lint` script calls ESLint, but no ESLint dependency or config is in the repo. | `package.json` `scripts.lint`; no ESLint config file. (Static reading only.) | Add ESLint and its config, or remove the script. |
| R-06 | No CI workflow runs typecheck or build on pull requests. | No `.github/` folder. | Add a CI job that runs `npm run typecheck` and `npm run build`. |
| R-07 | Client copies of the status flow and tracking-code rules can drift from the API. | `src/domain/parcelStatus.ts` and `src/domain/trackingCode.ts` headers. [ADR-0006](../adr/0006-client-mirrors-of-api-rules.md) | Add a test that compares the copies with fixtures from the API. Add a reviewer step that checks both repos when either status table changes. |
| R-08 | The proxy path puts all visitors in one rate-limit bucket. | [README.md](../../README.md), "If blockers ever target more than /health" | Use a custom API domain, so requests stay direct. Or change the API's rate-limit key. |
| R-09 | The code default is `/api`, but the README and `.env.example` set the direct API URL. The comment in `src/lib/config.ts` says the same-origin form is the default. | `src/lib/config.ts`, `.env.example`, [README.md](../../README.md), "Environment" | Align the comment and the code with the deployed setting. Record the chosen default in [ADR-0004](../adr/0004-api-base-url-and-same-origin-proxy.md). |
| R-10 | A build with a missing `VITE_API_BASE_URL` falls back to `/api`, which may not exist on other hosts. | `src/lib/config.ts` | Fail the build when the variable is unset in production. |
| R-11 | The free-tier API sleeps. The first request after idle can take about a minute. | [README.md](../../README.md), "Cold starts" | Accept, or move the API to a paid tier. The client already shows a banner. |
| R-12 | Each customer or staff dashboard load sends five list requests to count statuses. | `src/hooks/useParcels.ts` (`useStatusCounts`) | Ask the API for a status summary in one call. (Inferred cost: five requests per load.) |
| R-13 | One query key is written inline and not in `src/lib/queryKeys.ts`. | `src/hooks/useParcels.ts` | Move the key into `src/lib/queryKeys.ts`. |
| R-14 | Documentation drift on the password rule. The API's README says 8 characters. The client notes say the API code uses a minimum of 1. | [README.md](../../README.md), "Notes on a few decisions"; `src/routes/pages/Login.tsx` (comment) | Fix the API README, or align the client note with the API code, whichever is current. |
