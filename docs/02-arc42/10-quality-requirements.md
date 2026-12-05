# 10. Quality requirements

This section gives the quality tree and the quality scenarios. The numbers below are configured values
taken from the code, not measured results. The repository has no performance, load or accessibility
tests.

## Quality tree

```mermaid
flowchart LR
  Q["Quality"] --> A["Correctness"]
  Q --> B["Resilience"]
  Q --> C["Reachability"]
  Q --> D["Usability"]
  Q --> E["Maintainability"]
  Q --> F["Performance"]
  A --> A1["QS-03 Legal status moves only"]
  A --> A2["QS-04 Session end is clean"]
  B --> B1["QS-01 Cold start handled"]
  B --> B2["QS-02 No retry of writes"]
  C --> C1["QS-05 Ad-blocker safe probe"]
  C --> C2["QS-06 Same-origin escape hatch"]
  D --> D1["QS-07 Footer health indicator"]
  D --> D2["QS-08 Field errors beside fields"]
  E --> E1["QS-10 Typed API layer"]
  F --> F1["QS-09 Vendor bundle cached"]
```

## Quality scenarios

| ID | Quality | Scenario | Measure | Related requirement |
|----|---------|----------|---------|---------------------|
| QS-01 | Resilience | Source: a customer. Stimulus: the API is asleep and the dashboard loads. Response: the first read waits. | First request waits up to 15 s. One retry waits up to 70 s. A banner shows while it waits. | [NFR-01](../05-rtm/README.md#non-functional-requirements) |
| QS-02 | Resilience | Source: a customer or staff member. Stimulus: a create or status write gets no reply. Response: the client does not send it again. | No automatic retry, so a parcel is not created twice. `retryOnColdStart` is `false` for writes. | [NFR-02](../05-rtm/README.md#non-functional-requirements) |
| QS-03 | Correctness | Source: a staff member. Stimulus: the parcel is already delivered. Response: no advance button, and a label says the status is final. If the API still answers 409, the user sees the one legal next step. | Target from code: one legal next status, none after `DELIVERED`. | [NFR-08](../05-rtm/README.md#non-functional-requirements), [FR-09](../05-rtm/README.md#functional-requirements) |
| QS-04 | Correctness | Source: a signed-in user. Stimulus: the session token expires while a page is open. Response: the next request ends the session, clears cached data and sends the user to sign in with a notice. | Target not defined. The rule is a fixed set of four error codes. | [FR-17](../05-rtm/README.md#functional-requirements) |
| QS-05 | Reachability | Source: a browser blocker. Stimulus: it blocks `/health` on the API host. Response: the footer probe still works. | The footer probe uses `GET /`, which the rule does not match. | [NFR-03](../05-rtm/README.md#non-functional-requirements) |
| QS-06 | Reachability | Source: a site owner. Stimulus: blockers start to block more of the API host. Response: the site switches to the same-origin path. | Set `VITE_API_BASE_URL` to `/api`, then redeploy. The request goes through the same-origin rewrite. | [NFR-03](../05-rtm/README.md#non-functional-requirements) |
| QS-07 | Usability | Source: a visitor. Stimulus: the API is down. Response: the footer shows it. | Polls every 8 s while down and every 120 s while up. Polling pauses in background tabs. | [NFR-04](../05-rtm/README.md#non-functional-requirements) |
| QS-08 | Usability | Source: a user. Stimulus: the API returns a 422 for a form field. Response: the message appears beside that field. | Target not defined. The mapping is `fieldErrorsFrom`. | [FR-15](../05-rtm/README.md#functional-requirements) |
| QS-09 | Performance | Source: a returning visitor. Stimulus: the app is opened again after a release. Response: the vendor code is not downloaded again. | Vendor code (`react`, `react-dom`, `react-router-dom`, `@tanstack/react-query`) is a separate chunk, cached for one year. | [NFR-07](../05-rtm/README.md#non-functional-requirements) |
| QS-10 | Maintainability | Source: a developer. Stimulus: a new endpoint is added. Response: the change follows the layers. | Add a typed function in `src/api/`, a hook in `src/hooks/`, and use it in a page. | Not applicable (a development practice, not a stated requirement). |

## Not measured

No performance tests, load tests or accessibility audits are in the repository. No targets are set for
them here.

**Evidence:** `src/lib/config.ts`, `src/lib/apiClient.ts`, `src/components/ui/ColdStartBanner.tsx`,
`src/api/parcels.ts`, `src/domain/parcelStatus.ts`, `src/lib/errorMessages.ts`, `src/hooks/useAuth.tsx`,
`src/hooks/useApiHealth.ts`, `src/api/health.ts`, `vite.config.ts`, `vercel.json`, `src/api/`, `src/hooks/`
