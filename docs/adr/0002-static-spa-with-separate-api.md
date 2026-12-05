# ADR-0002: Static single-page app with a separate API

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown; the date is `unknown` because no dated file in the repo shows it.

## Context

The product has an API with its own database, auth and rate limits. That API lives in a separate repository (`ParcelFlowApi`, linked from the README). This repo needs only a user interface. The README says the app is "a static single-page app" with "no backend of its own". The API re-checks every role and scopes every query, so the client does not need its own data access.

## Decision

We build the web client as a static single-page app with Vite. It calls the ParcelFlow API over HTTPS. It has no server-side code of its own.

## Alternatives Considered

### Alternative 1: Full-stack framework with server routes
- **Pros**: Server code could hide the API token and render pages on the server.
- **Cons**: A second server to run and deploy. Duplicates logic that the API already has.
- **Why not**: The repo does not say. (inferred) The API already handles auth and data, so a second server adds cost without a clear gain.

### Alternative 2: Backend-for-frontend in front of the API
- **Pros**: One place to hold the token and add headers.
- **Cons**: Another service with its own hosting and failure modes.
- **Why not**: Not mentioned in the repo. (inferred) The README states the client talks to the API "with a Bearer token" and needs no backend of its own.

## Consequences

### Positive
- Deploys as static files. The hosting is simple and cheap (the README uses Vercel).
- One repo per concern. The API can change without a client rebuild, as long as its contract holds.

### Negative
- The client depends on the API's contract. The copies of rules in `src/domain/` must be kept in step ([ADR-0006](0006-client-mirrors-of-api-rules.md)).
- The token has to live in the browser ([ADR-0003](0003-bearer-token-in-local-storage.md)).

### Risks
- A change to the API contract breaks the client with no compile-time warning. The client has no contract tests (see [risks](../architecture/11-risks-and-technical-debt.md)).
