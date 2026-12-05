# 3. Context and scope

## Business context

The client is the user-facing part of the ParcelFlow system. It is used by three roles:

| Role (API value) | Label in the UI | What it does |
|------------------|-----------------|--------------|
| `CUSTOMER` | Customer | Creates parcels and follows its own parcels. |
| `DELIVERY_STAFF` | Delivery staff | Sees assigned parcels and advances them. |
| `ADMIN` | Admin | Sees everything, assigns couriers, manages roles and statistics. |

Source: `src/types/api.ts` (`ROLES`, `ROLE_LABELS`) and [README.md](../../README.md), "What each role can do".

## Technical context

```mermaid
flowchart LR
  Visitor["Visitor or signed-in user"] -->|"HTTPS in a browser"| Client["ParcelFlow web client"]
  Client -->|"JSON over HTTPS with Bearer token"| API["ParcelFlow API on Render"]
  Client -->|"same-origin /api path via Vercel rewrite"| Rewrite["Vercel rewrite for /api"]
  Rewrite -->|"proxied request"| API
  Vercel["Vercel static hosting"] -->|"serves dist build"| Client
  Dev["Developer"] -->|"pushes code and deploys"| Vercel
```

| Neighbour | Direction | Channel | Notes |
|-----------|-----------|---------|-------|
| ParcelFlow API (`https://parcelflowapi.onrender.com` in the repo config) | Client calls API | HTTPS, JSON, `Authorization: Bearer` | Separate repository. The host is set by `VITE_API_BASE_URL`. |
| Vercel | Hosts the build | Static files and rewrites from `vercel.json` | Rewrites `/api/*` to the Render host and serves `index.html` for other paths. |
| Browser `localStorage` | Client stores session and theme | Browser storage | Keys `parcelflow.auth.v1` and `parcelflow.theme.v1`. |

Source: `src/lib/config.ts`, `vercel.json`, `src/lib/storage.ts`.

## Scope

In scope: the React client in this repository, its build and its hosting config.

Out of scope: the API, its database, its rate limits and its seed data. The client
depends on them, but this repository does not contain them. See the
[Risks section](11-risks-and-technical-debt.md) for the effects of that boundary.
