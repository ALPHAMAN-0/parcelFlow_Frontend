# 12. Glossary

This section defines the domain terms and the acronyms used in these docs, sorted alphabetically.

| Term | Meaning in this repository |
|------|----------------------------|
| Admin | The `ADMIN` role. Sees everything, assigns couriers, manages roles and reads statistics. |
| ADR | Architecture Decision Record. See [../04-adr/](../04-adr/README.md). |
| API | The ParcelFlow backend. It is a separate repository and is not included here. |
| `ApiError` | The client error class that carries `status`, `code`, `details` and `requestId` (`src/lib/ApiError.ts`). |
| arc42 | The architecture documentation template used in this folder. |
| Bearer token | The JWT sent in the `Authorization` header. Stored in `localStorage`. |
| C4 model | The diagram method used in [03-c4-model](../03-c4-model/README.md): context, container, component, code and deployment. |
| Cold start | The delay while the free-tier API wakes up. The client retries reads once and shows a banner ([ADR-0007](../04-adr/0007-retry-only-reads-and-cold-start-failures.md)). |
| Customer | The `CUSTOMER` role. Creates parcels and follows its own parcels. |
| Delivery staff | The `DELIVERY_STAFF` role. Sees and advances parcels assigned to it. |
| Envelope | The JSON wrapper the API returns: `success`, then `data` and `meta`, or `error`. |
| Escape hatch | The same-origin `/api` path that can be switched on when blockers target the API host ([ADR-0004](../04-adr/0004-api-base-url-and-same-origin-proxy.md)). |
| MADR | Markdown Architectural Decision Records, the ADR format used here. |
| Mark next | The single button that moves a parcel one status step forward. |
| Parcel | The item being delivered. Identified by a UUID and a tracking code. |
| Parcel statuses | `PENDING`, `PICKED_UP`, `IN_TRANSIT`, `OUT_FOR_DELIVERY`, `DELIVERED`, in that order. `DELIVERED` is final. |
| Pickup area and delivery area | Two text fields on a parcel. |
| Retry | A second attempt at a request. Here: reads only, once, after a cold start or a 502 or 503 ([ADR-0007](../04-adr/0007-retry-only-reads-and-cold-start-failures.md)). |
| Rewrite | A Vercel rule in `vercel.json` that maps one path to another. |
| RBAC | Role-based access control. Roles are `CUSTOMER`, `DELIVERY_STAFF` and `ADMIN`. |
| RTM | Requirements traceability matrix. See [../05-rtm/README.md](../05-rtm/README.md). |
| SPA | Single-page application. One HTML file, with routing in the browser. |
| Status flow | The linear order of parcel statuses. Only one next step is legal from each status. |
| `strictObject` | A Zod object that rejects unknown keys. The API uses it, so the client must not send extra keys. |
| Tracking code | The public code for a parcel, in the form `PF-XXXXX-XXXXX`. It uses an alphabet with no I, L, O, 0 or 1. |
| TanStack Query | The library that caches and retries server requests. |
| Web App | The React single-page app, the container described in [C4 Level 2](../03-c4-model/02-container.md). |
| Zod | The schema library used to validate forms. |
| `VITE_API_BASE_URL` | The build-time variable that sets the API base URL. |

**Evidence:** `src/types/api.ts`, `src/lib/ApiError.ts`, `src/domain/parcelStatus.ts`, `src/domain/trackingCode.ts`,
`src/lib/apiClient.ts`, `vercel.json`, `README.md`
