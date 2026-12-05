# 3. Context and scope

This section says who uses the client, which systems it talks to, and where its boundary lies. The
system diagram is in [C4 Level 1: System Context](../03-c4-model/01-system-context.md).

## Business context

The client is the user-facing part of the ParcelFlow system. It is used by three roles:

| Actor (API value) | Label in the UI | What it sends to the system | What it gets back |
|-------------------|-----------------|-----------------------------|-------------------|
| `CUSTOMER` | Customer | New parcels, tracking-code lookups, sign-in and registration | Its own parcels, with status history |
| `DELIVERY_STAFF` | Delivery staff | Status changes for its assigned parcels | The assigned parcels and their history |
| `ADMIN` | Admin | Courier assignments, role changes, statistics requests | Every parcel, the statistics and the user list |

Source: `src/types/api.ts` (`ROLES`, `ROLE_LABELS`) and [README.md](../../README.md), "What each role can do".

## Technical context

| Interface | Protocol / format | Channel | Notes |
|-----------|-------------------|---------|-------|
| ParcelFlow API | JSON over HTTPS, `Authorization: Bearer` | Browser `fetch` to `VITE_API_BASE_URL` | Separate repository, hosted on Render. The host is set by `VITE_API_BASE_URL`. |
| Same-origin `/api` path | JSON over HTTPS | Vercel rewrite from `vercel.json` | Escape hatch when `VITE_API_BASE_URL` is `/api` (ADR-0004). |
| Vercel static hosting | HTTPS | Serves the `dist/` build | Serves `index.html` for any path that is not `/api/*`. |
| Browser `localStorage` | Web Storage API | Keys `parcelflow.auth.v1` and `parcelflow.theme.v1` | Session and theme choice. |
| Google Fonts | HTTPS | Stylesheet link in `index.html` | Loads the Inter and JetBrains Mono fonts. |

Source: `src/lib/config.ts`, `src/lib/apiClient.ts`, `vercel.json`, `src/lib/storage.ts`, `index.html`.
The env variable name is recorded here, never its value.

## Scope

In scope: the React client in this repository, its build, its hosting config and its tests (there are none).

Out of scope: the API, its database, its rate limits and its seed data. The client depends on them, but
this repository does not contain them. The effects of that boundary are in
[§11 Risks and technical debt](11-risks-and-technical-debt.md).

**Evidence:** `src/types/api.ts`, `src/lib/config.ts`, `src/lib/apiClient.ts`, `src/lib/storage.ts`,
`vercel.json`, `index.html`, `README.md`
