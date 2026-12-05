# ADR-0003: Bearer token in localStorage, no cookies

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown; the date is `unknown` because no dated file in the repo shows it.

## Context

The API authenticates each request with an `Authorization: Bearer <jwt>` header. The API answers `Access-Control-Allow-Origin: *`. Browsers refuse credentialed requests in that case, so cookies cannot be sent cross-origin. The README says a cookie-based client "would have needed an API change". The client sends `credentials: 'omit'`. The session must survive a page reload, so something has to persist the token.

## Decision

We keep the bearer token and a cached user in `localStorage` under `parcelflow.auth.v1`. We send the token in the `Authorization` header and send no cookies.

## Alternatives Considered

### Alternative 1: HttpOnly cookie set by the API
- **Pros**: Scripts on the page cannot read the token.
- **Cons**: The API would need credentialed CORS with a specific origin instead of `*`. It would also need CSRF protection.
- **Why not**: The README says this "would have needed an API change". The API is out of scope for this repo.

### Alternative 2: Token kept in memory only
- **Pros**: The token is gone when the tab closes, and nothing persists.
- **Cons**: Every reload needs a new sign-in.
- **Why not**: Not mentioned in the repo. (inferred) The client stores the session so it paints at once on reload.

## Consequences

### Positive
- No CORS credential rules to manage. The API's wildcard CORS policy works as is.
- The session survives a reload, and the app paints at once. `GET /auth/me` then confirms it.

### Negative
- Any script running on the page can read the token. A cross-site scripting bug would expose it.
- No Content-Security-Policy header is set in `vercel.json`, which would limit that risk.

### Risks
- A stolen token stays valid until it expires. The client cannot revoke it. The API's token lifetime is set in the API repo (`JWT_EXPIRES_IN`).
