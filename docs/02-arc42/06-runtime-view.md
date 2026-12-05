# 6. Runtime view

This section shows four scenarios that matter most: sign-in, advancing a parcel's status, a cold start
of the API, and a session that ends. Participant names are the C4 Level 3 component names.

## Scenario 1: sign in

The user submits the sign-in form. The session is stored and the user is sent on.

```mermaid
sequenceDiagram
  actor User
  participant Pages
  participant Hooks as Session and data hooks
  participant Api as API wrappers
  participant Client as HTTP client
  participant API as ParcelFlow API
  participant Store as Browser storage
  User->>Pages: submit email and password
  Pages->>Hooks: login(payload)
  Hooks->>Api: login(payload)
  Api->>Client: POST /auth/login, without retry
  Client->>API: POST /auth/login
  API-->>Client: envelope with token and user
  Client-->>Api: AuthResult
  Api-->>Hooks: AuthResult
  Hooks->>Store: write session
  Hooks-->>Pages: user
  Pages-->>User: go to the page the user came from, or the dashboard
```

Source: `src/routes/pages/Login.tsx`, `src/hooks/useAuth.tsx`, `src/api/auth.ts`, `src/lib/apiClient.ts`.
The login request is not retried, because a retry would use a second attempt from the API's login limit
(see the comment in `src/api/auth.ts`, and [ADR-0007](../04-adr/0007-retry-only-reads-and-cold-start-failures.md)).

## Scenario 2: advance a parcel's status

Delivery staff or an admin presses the single "Mark next" button. The status moves one step.

```mermaid
sequenceDiagram
  actor Staff as Delivery staff or admin
  participant Pages
  participant Hooks as Session and data hooks
  participant Domain as Domain rules
  participant Api as API wrappers
  participant Client as HTTP client
  participant API as ParcelFlow API
  Staff->>Pages: press Mark next
  Note over Pages: DELIVERED asks for confirmation first
  Pages->>Domain: next status from the current one
  Pages->>Hooks: update status with id and next status
  Hooks->>Api: updateParcelStatus
  Api->>Client: PATCH /parcels/id/status, without retry
  Client->>API: PATCH
  API-->>Client: 200 updated parcel, or 409 transition error
  Client-->>Api: parcel, or ApiError
  Api-->>Hooks: parcel
  Hooks->>Hooks: remove the detail cache and invalidate parcel caches
```

Source: `src/components/parcels/AdvanceStatusButton.tsx`, `src/hooks/useParcels.ts`, `src/api/parcels.ts`,
`src/domain/parcelStatus.ts`. A 409 with `INVALID_STATUS_TRANSITION` is shown with the one legal next
step, because the API returns `allowedNext` (`src/lib/errorMessages.ts`). A write is never retried
(`retryOnColdStart: false`).

## Scenario 3: the API is asleep (cold start)

The free-tier API has gone to sleep. The first read is retried once with a longer timeout.

```mermaid
sequenceDiagram
  participant Pages
  participant Client as HTTP client
  participant API as ParcelFlow API
  participant Banner as Cold-start banner
  Pages->>Client: GET request
  Client->>API: GET with a 15 second timeout
  API-->>Client: no reply, or 502, or 503
  Client->>Banner: waking is true
  Client->>API: GET retry with a 70 second timeout
  API-->>Client: 200 response
  Client->>Banner: waking is false
  Client-->>Pages: data
```

Source: `src/lib/apiClient.ts` (`requestEnvelope`), `src/lib/config.ts` (timeouts),
`src/components/ui/ColdStartBanner.tsx`. POST and PATCH requests are not retried on a cold start.

## Scenario 4: the session ends

A request returns a session error code. The client clears the session and the query cache, and the
user is sent to the sign-in page with a notice.

```mermaid
sequenceDiagram
  participant Client as HTTP client
  participant Hooks as Session and data hooks
  participant Store as Browser storage
  participant Routes as Routes and guards
  Client->>Client: error code is TOKEN_EXPIRED, TOKEN_INVALID, TOKEN_MISSING or USER_NOT_FOUND
  Client->>Hooks: unauthorized handler
  Hooks->>Store: remove the stored session
  Hooks->>Hooks: clear all cached responses
  Hooks->>Routes: session is empty, so RequireAuth redirects
  Routes->>Routes: go to /login with the expiry notice
```

Source: `src/lib/ApiError.ts` (`isSessionExpired`), `src/lib/apiClient.ts`, `src/hooks/useAuth.tsx`,
`src/routes/guards.tsx`. `INVALID_CREDENTIALS` is a 401 too, but it does not end the session. The user
stays on the form.

**Evidence:** `src/routes/pages/Login.tsx`, `src/hooks/useAuth.tsx`, `src/api/auth.ts`,
`src/lib/apiClient.ts`, `src/components/parcels/AdvanceStatusButton.tsx`, `src/hooks/useParcels.ts`,
`src/api/parcels.ts`, `src/domain/parcelStatus.ts`, `src/lib/errorMessages.ts`, `src/lib/ApiError.ts`,
`src/routes/guards.tsx`, `src/components/ui/ColdStartBanner.tsx`
