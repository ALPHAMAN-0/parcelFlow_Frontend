# 12. Glossary

| Term | Meaning in this repo |
|------|----------------------|
| API | The ParcelFlow backend. It is a separate repository and is not included here. |
| arc42 | The architecture documentation template used in this folder. |
| ADR | Architecture Decision Record. See [../adr/](../adr/README.md). |
| Bearer token | The JWT sent in the `Authorization` header. Stored in `localStorage`. |
| Cold start | The delay while the free-tier API wakes up. The client retries and shows a banner. |
| Delivery staff | A user with role `DELIVERY_STAFF`. Sees and advances parcels assigned to them. |
| Envelope | The JSON wrapper the API returns: `success`, `data`, `meta` or `error`. |
| `ApiError` | The client error class that carries `status`, `code`, `details` and `requestId`. |
| Mark next | The single button that moves a parcel one status step forward. |
| Parcel | The item being delivered. Identified by a UUID and a tracking code. |
| Pickup area and delivery area | Two text fields on a parcel. |
| PENDING, PICKED_UP, IN_TRANSIT, OUT_FOR_DELIVERY, DELIVERED | The five parcel statuses, in order. `DELIVERED` is final. |
| RBAC | Role-based access control. Roles are `CUSTOMER`, `DELIVERY_STAFF` and `ADMIN`. |
| Rewrite | A Vercel rule in `vercel.json` that maps one path to another. |
| RTM | Requirements traceability matrix. See [../requirements/traceability-matrix.md](../requirements/traceability-matrix.md). |
| SPA | Single-page application. One HTML file, with routing in the browser. |
| Status flow | The linear order of parcel statuses. Only one next step is legal from each status. |
| Tracking code | The public code for a parcel, in the form `PF-XXXXX-XXXXX`. Uses a restricted alphabet. |
| TanStack Query | The library that caches and retries server requests. |
| Zod | The schema library used to validate forms. |
| `VITE_API_BASE_URL` | The build-time variable that sets the API base URL. |
| `strictObject` | A Zod object that rejects unknown keys. The API uses it, so the client must not send extra keys. |
