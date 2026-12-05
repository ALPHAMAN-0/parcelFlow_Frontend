# 8. Crosscutting concepts

This section covers the concepts that run through the whole client: session, authorisation, validation,
errors, caching, logging, persistence, styling and security.

## Authentication and session

- The API issues a JWT. The client stores `{ token, user }` under `parcelflow.auth.v1` in `localStorage`
  (`src/lib/storage.ts`, `src/hooks/useAuth.tsx`).
- Every protected request sends `Authorization: Bearer <token>` (`src/lib/apiClient.ts`).
- On reload, the stored session paints the app at once. `GET /auth/me` then confirms it. A network
  failure keeps the cached session. A 401 from `/auth/me` ends it (`src/hooks/useAuth.tsx`).
- The client ends the session only for `TOKEN_MISSING`, `TOKEN_EXPIRED`, `TOKEN_INVALID` and
  `USER_NOT_FOUND`. `INVALID_CREDENTIALS` stays on the form (`src/lib/apiClient.ts`, `src/lib/ApiError.ts`).
- Route guards `RequireAuth`, `RequireRole` and `RedirectIfAuthed` control navigation
  (`src/routes/guards.tsx`). They are not a security boundary. The API re-checks each request.

## Authorisation

- Roles are `CUSTOMER`, `DELIVERY_STAFF` and `ADMIN` (`src/types/api.ts`).
- Route access is set in `src/App.tsx` with `RequireRole`.
- A parcel the user cannot see returns 404, not 403, so that a 403 does not confirm that it exists. The UI
  says "not found, or not visible to your account" (`src/lib/errorMessages.ts`).
- The sidebar shows only the links a role may use (`src/components/layout/Sidebar.tsx`).

## Validation

- Forms validate with Zod 3 schemas: `src/routes/pages/Login.tsx`, `src/routes/pages/Register.tsx`,
  `src/components/parcels/CreateParcelForm.tsx`.
- Empty query parameters are dropped before sending, because the API rejects an empty value with 422
  (`buildQueryString` in `src/lib/apiClient.ts`).
- Tracking codes are checked against the API's format before a request is sent (`src/domain/trackingCode.ts`).
- The API's 422 field issues are mapped to form fields (`fieldErrorsFrom` in `src/lib/errorMessages.ts`).
- Trimming of text fields happens in `src/api/parcels.ts` as well as in the API.

## Error handling

- All failures become an `ApiError` with `status`, `code`, `details` and `requestId` (`src/lib/ApiError.ts`).
- Network and timeout failures get client-made codes (`NETWORK_ERROR`, `REQUEST_TIMEOUT`,
  `REQUEST_ABORTED`, `MALFORMED_RESPONSE`).
- User-facing copy for each code is in `src/lib/errorMessages.ts`. An unknown code shows the API's own message.
- A React `ErrorBoundary` wraps the whole app (`src/main.tsx`, `src/components/ui/ErrorBoundary.tsx`).
- Retries are limited, as [ADR-0007](../04-adr/0007-retry-only-reads-and-cold-start-failures.md) records.
  Only GET requests and network or 502/503 failures are retried. A 4xx is not retried
  (`src/lib/apiClient.ts`, `src/hooks/useParcels.ts`).

## Caching and server state

- TanStack Query holds server data. Defaults: `retry: 1`, `staleTime: 15000`, no refetch on window focus,
  and mutations are not retried (`src/main.tsx`).
- The whole cache is cleared on sign-out, so one user's data is never shown to the next user (`src/hooks/useAuth.tsx`).
- Query keys are in `src/lib/queryKeys.ts`. One key is written inline (`['parcels', 'status-counts']` in
  `src/hooks/useParcels.ts`), and it is invalidated with the same inline string (risk R-13).

## Logging and monitoring

- No analytics, logging service or error reporting SDK is in `package.json`.
- The only log call in source is a `console.error` when `VITE_API_BASE_URL` is unset in a production build
  (`src/lib/config.ts`).
- The footer shows the API host and a live health dot (`src/components/layout/ApiStatusFooter.tsx`,
  `src/hooks/useApiHealth.ts`). The health probe is `GET /`, not `/health`, because an ad-block rule
  matches `/health` (`src/api/health.ts`).

## Persistence

| Store | Key or table | Content | Source |
|-------|--------------|---------|--------|
| `localStorage` | `parcelflow.auth.v1` | Token and user | `src/lib/storage.ts` |
| `localStorage` | `parcelflow.theme.v1` | Theme choice | `src/lib/storage.ts`, `src/hooks/useTheme.tsx` |
| Memory | TanStack Query cache | Server responses | `src/main.tsx` |

The client has no database. The API owns all data.

## UI and styling

- Tailwind CSS 4 through the `@tailwindcss/vite` plugin (`vite.config.ts`, `src/index.css`).
- Light and dark themes. The theme is applied by an inline script before first paint, to avoid a flash
  (`index.html`).
- Shared primitives live in `src/components/ui/`. Status colours are defined once in `src/domain/parcelStatus.ts`.
- The file comment in `src/domain/parcelStatus.ts` says each status colour pair was checked for contrast in
  both themes. This repository does not contain that check.

## Testing approach

Not applicable: there is no test runner, no test script in `package.json` and no test file in the
repository. The requirements therefore have no automated verification (see the [RTM](../05-rtm/README.md)).

## Internationalisation

Not applicable: no i18n library is in `package.json`, and all UI copy is inline English. The HTML
declares `lang="en"` (`index.html`).

## Security notes

- No credentials are sent in cookies. `credentials: 'omit'` is set on every request (`src/lib/apiClient.ts`).
- The token is readable by any script on the page, because it sits in `localStorage` (see
  [ADR-0003](../04-adr/0003-bearer-token-in-local-storage.md)).
- No Content-Security-Policy header is set in `vercel.json`.
- Demo accounts are shown on public pages (`src/routes/pages/demoAccounts.ts`, `src/routes/pages/Landing.tsx`).
  The admin account on them can change roles. See [risks](11-risks-and-technical-debt.md), R-01.

**Evidence:** `src/lib/apiClient.ts`, `src/lib/ApiError.ts`, `src/hooks/useAuth.tsx`, `src/hooks/useParcels.ts`,
`src/lib/errorMessages.ts`, `src/main.tsx`, `src/lib/storage.ts`, `src/lib/config.ts`, `src/hooks/useApiHealth.ts`,
`src/api/health.ts`, `src/domain/parcelStatus.ts`, `src/domain/trackingCode.ts`, `src/types/api.ts`, `index.html`,
`vercel.json`, `src/routes/pages/demoAccounts.ts`, `src/routes/pages/Landing.tsx`
