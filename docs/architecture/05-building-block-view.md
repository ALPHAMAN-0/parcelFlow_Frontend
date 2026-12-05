# 5. Building block view

## Level 1: layers

```mermaid
flowchart TD
  Main["src/main.tsx bootstrap and providers"] --> App["src/App.tsx route table"]
  Main --> Hooks["src/hooks providers and data hooks"]
  App --> Guards["src/routes/guards.tsx"]
  App --> Pages["src/routes/pages page components"]
  Pages --> Features["src/components parcels and admin"]
  Pages --> Hooks
  App --> Layout["src/components/layout AppShell and chrome"]
  Features --> UI["src/components/ui primitives"]
  Layout --> UI
  Hooks --> Api["src/api typed endpoint wrappers"]
  Hooks --> Domain["src/domain status and tracking rules"]
  Api --> ApiClient["src/lib/apiClient.ts HTTP client"]
  ApiClient --> Config["src/lib/config.ts base URL and timeouts"]
  ApiClient --> Errors["src/lib/ApiError.ts and errorMessages.ts"]
  Api --> Types["src/types/api.ts"]
```

| Block | Responsibility | Source path |
|-------|----------------|-------------|
| Bootstrap | Creates the query client, mounts providers and the root `ErrorBoundary`. | `src/main.tsx` |
| Route table | Maps URLs to pages and wraps protected routes with guards. | `src/App.tsx` |
| Guards | `RequireAuth`, `RequireRole` and `RedirectIfAuthed`. Navigation only. | `src/routes/guards.tsx` |
| Pages | One component per route. | `src/routes/pages/` |
| Feature components | Parcel and admin UI pieces. | `src/components/parcels/`, `src/components/admin/` |
| Layout | Signed-in shell, sidebar, header, user menu, theme toggle, API status footer. | `src/components/layout/` |
| UI primitives | Button, Input, Table, Modal, Toast, Skeleton and similar. | `src/components/ui/` |
| Hooks | Session (`useAuth`), theme, toasts, parcel and admin queries, API health. | `src/hooks/` |
| API wrappers | One typed function per endpoint, grouped by resource. | `src/api/` |
| HTTP client | Builds URLs, sends headers, applies timeouts, retries and error mapping. | `src/lib/apiClient.ts` |
| Config | Reads `VITE_API_BASE_URL` and sets timeouts. | `src/lib/config.ts` |
| Errors | `ApiError` class and user-facing copy for each error code. | `src/lib/ApiError.ts`, `src/lib/errorMessages.ts` |
| Domain rules | Client copies of the status transitions and tracking-code format. | `src/domain/` |
| Types | Response types transcribed from the API's Prisma selects. | `src/types/api.ts` |
| Storage | Safe `localStorage` access. | `src/lib/storage.ts` |
| Query keys | One place for TanStack Query keys. | `src/lib/queryKeys.ts` |
| Static assets | HTML shell with the pre-paint theme script, and favicon. | `index.html`, `public/favicon.svg` |

## Level 2: routes and pages

| Route | Page | Access | Source |
|-------|------|--------|--------|
| `/` | Landing (lists demo accounts) | Public | `src/routes/pages/Landing.tsx` |
| `/login` | Sign in | Signed out only | `src/routes/pages/Login.tsx` |
| `/register` | Register | Signed out only | `src/routes/pages/Register.tsx` |
| `/dashboard` | Dashboard with status counts | Signed in | `src/routes/pages/Dashboard.tsx` |
| `/parcels` | Parcel list with filters | Signed in | `src/routes/pages/Parcels.tsx` |
| `/parcels/new` | Create parcel | Customer, Admin | `src/routes/pages/NewParcel.tsx` |
| `/parcels/:trackingCode` | Parcel detail and history | Signed in | `src/routes/pages/ParcelDetail.tsx` |
| `/track` | Look up a tracking code | Signed in | `src/routes/pages/Track.tsx` |
| `/admin/stats` | Statistics | Admin | `src/routes/pages/AdminStats.tsx` |
| `/admin/users` | User and role management | Admin | `src/routes/pages/AdminUsers.tsx` |
| `/admin` | Redirects to `/admin/stats` | Admin | `src/App.tsx` |
| `/forbidden` | Forbidden notice | Signed in | `src/routes/pages/Forbidden.tsx` |
| `*` | Not found | Any | `src/routes/pages/NotFound.tsx` |

Layout pieces used by the pages: `src/routes/pages/AuthLayout.tsx` wraps the sign-in and register
pages. `src/components/layout/AppShell.tsx` wraps all signed-in pages.

Demo account data is in `src/routes/pages/demoAccounts.ts`.
