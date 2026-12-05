# 10. Quality requirements

The quality tree below sets out the goals. The scenarios give concrete targets taken from the code.
No measured results exist in the repository. Every number is a configured value, not a benchmark.

## Quality tree

```mermaid
flowchart TD
  Q["Quality"] --> A["Correctness"]
  Q --> B["Resilience"]
  Q --> C["Reachability"]
  Q --> D["Usability"]
  Q --> E["Maintainability"]
  A --> A1["Role rules shown in UI"]
  A --> A2["Legal status moves only"]
  B --> B1["Cold start handled"]
  B --> B2["No retry of writes"]
  C --> C1["Ad-blocker safe probe"]
  C --> C2["Same-origin escape hatch"]
  D --> D1["Clear error copy"]
  D --> D2["Theme without flash"]
  E --> E1["Typed API layer"]
  E --> E2["Build splits vendor code"]
```

## Quality scenarios

| ID | Quality | Scenario | Target from code | Evidence |
|----|---------|----------|------------------|----------|
| QS-01 | Resilience | The API is asleep and a customer opens the dashboard. | First request waits up to 15 seconds. One retry waits up to 70 seconds. A banner shows while it waits. | `src/lib/config.ts`, `src/lib/apiClient.ts`, `src/components/ui/ColdStartBanner.tsx` |
| QS-02 | Resilience | A create or status write fails with no reply. | No automatic retry, so the parcel is not created twice. | `src/api/parcels.ts` (`retryOnColdStart: false`), `src/lib/apiClient.ts` |
| QS-03 | Correctness | A staff member tries to advance a parcel that is already delivered. | No advance button is shown. A label reads "Delivered is a final status" instead. If the API still answers 409, the user sees the one legal next step. | `src/domain/parcelStatus.ts`, `src/lib/errorMessages.ts` |
| QS-04 | Correctness | A session token expires while the user is on a page. | The next request ends the session, clears cached data and sends the user to sign in with a notice. | `src/hooks/useAuth.tsx`, `src/lib/apiClient.ts` |
| QS-05 | Reachability | A browser blocker stops requests to `/health` on the API host. | The footer probe uses `GET /`, which the rule does not match. | `src/api/health.ts`, [README.md](../../README.md), "Client-side blocking" |
| QS-06 | Reachability | A blocker stops more of the API host. | Set `VITE_API_BASE_URL` to `/api` and redeploy. The request then goes through the same-origin rewrite. | `vercel.json`, `src/lib/config.ts` |
| QS-07 | Usability | The API is down and the footer is red. | Polls every 8 seconds while down, every 120 seconds while up, and pauses in background tabs. | `src/hooks/useApiHealth.ts` |
| QS-08 | Usability | A 422 comes back for a form field. | The message appears beside that field. | `src/lib/errorMessages.ts` (`fieldErrorsFrom`) |
| QS-09 | Performance | A returning user opens the app. | Vendor code is split into its own chunk, which is cached for a year. | `vite.config.ts`, `vercel.json` |
| QS-10 | Maintainability | A new endpoint is added. | Add a typed function in `src/api/`, a hook in `src/hooks/`, and use it in a page. | `src/lib/apiClient.ts` (header), [ARCHITECTURE.md](../../ARCHITECTURE.md), "Where things go" |

## Not measured

No performance tests, load tests or accessibility audits are in the repository. No targets are set
for them here.
