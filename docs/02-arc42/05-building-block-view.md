# 5. Building block view

This section lists the source blocks of the client and what each one is responsible for. The component
diagram is in [C4 Level 3](../03-c4-model/03-component.md), and the containers are in
[C4 Level 2](../03-c4-model/02-container.md).

## Level 1: the whole client

The client is one container, the Web App. Its building blocks are the source folders below, and the
arrows between them are in C4 Level 3. A short rule: pages call hooks, hooks call the API wrappers,
and the wrappers call the one HTTP client.

| Building block | Responsibility | Source path |
|----------------|----------------|-------------|
| Bootstrap | Creates the query client, mounts the providers and the root `ErrorBoundary`. | `src/main.tsx` |
| Route table | Maps URLs to pages and wraps protected routes with guards. | `src/App.tsx` |
| Guards | `RequireAuth`, `RequireRole` and `RedirectIfAuthed`. Navigation only. | `src/routes/guards.tsx` |
| Pages | One component per route. | `src/routes/pages/` |
| Feature components | Parcel and admin UI pieces. | `src/components/parcels/`, `src/components/admin/` |
| Layout | Signed-in shell, sidebar, header, user menu, theme toggle, API status footer. | `src/components/layout/` |
| UI primitives | Button, Input, Table, Modal, Toast, Skeleton, the cold-start banner and similar. | `src/components/ui/` |
| Hooks | Session (`useAuth`), theme, toasts, parcel and admin queries, API health. | `src/hooks/` |
| API wrappers | One typed function per endpoint, grouped by resource. | `src/api/` |
| HTTP client | Builds URLs, sends headers, applies timeouts, the cold-start retry and error mapping. | `src/lib/apiClient.ts` |
| Config | Reads `VITE_API_BASE_URL` and sets the timeouts. | `src/lib/config.ts` |
| Errors | The `ApiError` class and the user-facing copy for each error code. | `src/lib/ApiError.ts`, `src/lib/errorMessages.ts` |
| Domain rules | Client copies of the status transitions and the tracking-code format. | `src/domain/` |
| Types | Response types transcribed from the API's selects. | `src/types/api.ts` |
| Storage | Safe `localStorage` access. | `src/lib/storage.ts` |
| Query keys | One place for TanStack Query keys. | `src/lib/queryKeys.ts` |
| Static assets | HTML shell with the pre-paint theme script, and the favicon. | `index.html`, `public/favicon.svg` |

### Important interfaces between blocks

- `setUnauthorizedHandler` (`src/lib/apiClient.ts`): `useAuth` registers a handler that ends the session
  when the API reports a session error code.
- `onColdStart` (`src/lib/apiClient.ts`): the cold-start banner subscribes to the retry state.
- `queryKeys` (`src/lib/queryKeys.ts`): every cache key that invalidation uses.

## Level 2: routes and pages

| Route | Page | Access | Source |
|-------|------|--------|--------|
| `/` | Landing (lists demo accounts) | Public | `src/routes/pages/Landing.tsx` |
| `/login` | Sign in | Signed out only | `src/routes/pages/Login.tsx` |
| `/register` | Register | Signed out only | `src/routes/pages/Register.tsx` |
| `/dashboard` | Dashboard with status counts (customer and staff) or system snapshot (admin) | Signed in | `src/routes/pages/Dashboard.tsx` |
| `/parcels` | Parcel list with filters | Signed in | `src/routes/pages/Parcels.tsx` |
| `/parcels/new` | Create parcel | Customer, Admin | `src/routes/pages/NewParcel.tsx` |
| `/parcels/:trackingCode` | Parcel detail and history | Signed in | `src/routes/pages/ParcelDetail.tsx` |
| `/track` | Look up a tracking code | Signed in | `src/routes/pages/Track.tsx` |
| `/admin/stats` | Statistics | Admin | `src/routes/pages/AdminStats.tsx` |
| `/admin/users` | User and role management | Admin | `src/routes/pages/AdminUsers.tsx` |
| `/admin` | Redirects to `/admin/stats`, which is the Admin page | Admin (through the target) | `src/App.tsx` |
| `/forbidden` | Forbidden notice | Signed in | `src/routes/pages/Forbidden.tsx` |
| `*` | Not found | Any | `src/routes/pages/NotFound.tsx` |

Layout pieces used by the pages: `src/routes/pages/AuthLayout.tsx` wraps the sign-in and register pages.
`src/components/layout/AppShell.tsx` wraps all signed-in pages. Demo account data is in
`src/routes/pages/demoAccounts.ts`.

**Evidence:** `src/App.tsx`, `src/main.tsx`, `src/routes/guards.tsx`, `src/lib/apiClient.ts`,
`src/hooks/useAuth.tsx`, `src/routes/pages/`, `src/components/`
