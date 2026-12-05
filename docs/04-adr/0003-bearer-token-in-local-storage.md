---
status: accepted
date: 2026-08-28
decision-makers: project maintainers
---

# Bearer token in localStorage, no cookies

## Context and Problem Statement

The API authenticates each request with an `Authorization: Bearer <jwt>` header, and it answers
`Access-Control-Allow-Origin: *`. Browsers refuse credentialed cross-origin requests in that case,
so cookies cannot be sent to the API. The session must also survive a page reload. How should the
client keep and send the token?

## Decision Drivers

* The API's wildcard CORS policy should work without change.
* The session should paint at once after a reload.
* The API is out of scope for this repository.

## Considered Options

* Bearer token and cached user in `localStorage`, no cookies
* HttpOnly cookie set by the API
* Token kept in memory only

## Decision Outcome

Chosen option: "Bearer token and cached user in `localStorage`, no cookies", because the README says
a cookie-based client "would have needed an API change", and the API is out of scope here. The
client keeps the token and a cached user under `parcelflow.auth.v1` and sends the token in the
`Authorization` header. Every request uses `credentials: 'omit'`.

### Consequences

* Good, because no CORS credential rules apply, so the API's wildcard CORS policy works as it is.
* Good, because the session survives a reload, and the app paints at once. `GET /auth/me` then
  confirms it.
* Bad, because any script running on the page can read the token. A cross-site scripting bug
  would expose it.
* Bad, because no Content-Security-Policy header is set in `vercel.json`, which would limit that risk.

### Confirmation

`src/lib/apiClient.ts` sets the `Authorization` header and `credentials: 'omit'`. The storage key
is defined in `src/lib/storage.ts`. The check is a review of any change to those files.

## Pros and Cons of the Options

### HttpOnly cookie set by the API

* Good, because scripts on the page cannot read the token.
* Bad, because the API would need credentialed CORS with a specific origin instead of `*`.
* Bad, because it would need CSRF protection (inferred).

### Token kept in memory only

* Good, because the token is gone when the tab closes, and nothing persists.
* Bad, because every reload needs a new sign-in.

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence:
`src/lib/apiClient.ts`, `src/lib/storage.ts`, `src/hooks/useAuth.tsx`, `README.md`
("Connecting to the Render backend"). The earliest git evidence is the first commit that adds
`src/lib/storage.ts`, on 2026-08-28. A stolen token stays valid until it expires, and the client
cannot revoke it; the token lifetime is set in the API repository (`JWT_EXPIRES_IN`). The original
reasoning was not recorded; points marked (inferred) are reconstructed.
