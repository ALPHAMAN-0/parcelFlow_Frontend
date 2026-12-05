# 6. Runtime view

Four scenarios cover the main paths. Each one uses the code paths named in its diagram.

## Scenario 1: sign in

The user submits the sign-in form. The session is stored and the user is sent on.

```mermaid
sequenceDiagram
  actor User
  participant Login as Login page
  participant Auth as useAuth
  participant AuthApi as api/auth.ts
  participant Client as lib/apiClient.ts
  participant API as ParcelFlow API
  User->>Login: submit email and password
  Login->>Auth: login(payload)
  Auth->>AuthApi: login(payload)
  AuthApi->>Client: POST /auth/login without retry
  Client->>API: POST /auth/login
  API-->>Client: envelope with token and user
  Client-->>Auth: AuthResult
  Auth->>Auth: write session to localStorage
  Auth-->>Login: user
  Login-->>User: redirect to the page it was sent from or dashboard
```

Source: `src/routes/pages/Login.tsx`, `src/hooks/useAuth.tsx`, `src/api/auth.ts`,
`src/lib/apiClient.ts`. The login request is not retried, because a retry would use a second
attempt from the API's login limit (see the comment in `src/api/auth.ts`).

## Scenario 2: advance a parcel's status

Delivery staff or an admin presses the single "Mark <next>" button. The status moves one step.

```mermaid
sequenceDiagram
  actor Staff as Delivery staff or admin
  participant Button as AdvanceStatusButton
  participant Hook as useUpdateParcelStatus
  participant Api as api/parcels.ts
  participant API as ParcelFlow API
  participant Cache as TanStack Query cache
  Staff->>Button: press Mark next
  Note over Button: DELIVERED asks for confirmation first
  Button->>Hook: mutate with id and next status
  Hook->>Api: updateParcelStatus
  Api->>API: PATCH /parcels/id/status without retry
  API-->>Api: 200 updated parcel or 409 transition error
  Api-->>Hook: parcel
  Hook->>Cache: remove detail and invalidate parcel caches
```

Source: `src/components/parcels/AdvanceStatusButton.tsx`, `src/hooks/useParcels.ts`,
`src/api/parcels.ts`, `src/domain/parcelStatus.ts`. A 409 with `INVALID_STATUS_TRANSITION`
is shown with the one legal next step (`src/lib/errorMessages.ts`).

## Scenario 3: the API is asleep (cold start)

The free-tier API has gone to sleep. The first GET is retried once with a longer timeout.

```mermaid
sequenceDiagram
  participant Page as Page query
  participant Client as lib/apiClient.ts
  participant API as ParcelFlow API
  participant Banner as ColdStartBanner
  Page->>Client: GET request
  Client->>API: GET with 15 second timeout
  API-->>Client: no reply or 502 or 503
  Client->>Banner: emit waking true
  Client->>API: GET retry with 70 second timeout
  API-->>Client: 200 response
  Client->>Banner: emit waking false
  Client-->>Page: data
```

Source: `src/lib/apiClient.ts` (`requestEnvelope`), `src/lib/config.ts` (timeouts),
`src/components/ui/ColdStartBanner.tsx`. POST and PATCH requests are not retried on cold start.

## Scenario 4: the session ends

A request returns a session error code. The client clears the session and the query cache, and
sends the user to the sign-in page with a notice.

```mermaid
sequenceDiagram
  participant Client as lib/apiClient.ts
  participant Auth as useAuth
  participant Cache as TanStack Query cache
  participant Router as Router
  Client->>Client: error code TOKEN_EXPIRED or TOKEN_INVALID or TOKEN_MISSING or USER_NOT_FOUND
  Client->>Auth: unauthorized handler
  Auth->>Auth: remove stored session
  Auth->>Cache: clear all cached responses
  Auth->>Router: guard sends user to /login with notice
```

Source: `src/lib/ApiError.ts` (`isSessionExpired`), `src/lib/apiClient.ts`, `src/hooks/useAuth.tsx`.
`INVALID_CREDENTIALS` is a 401 too, but it does not end the session. The user stays on the form.
