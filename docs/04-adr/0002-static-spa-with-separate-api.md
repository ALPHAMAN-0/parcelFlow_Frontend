---
status: accepted
date: 2026-08-28
decision-makers: project maintainers
---

# Static single-page app with a separate API

## Context and Problem Statement

The product has an API with its own database, auth and rate limits. That API lives in a separate
repository (ParcelFlowApi, named in the README). This repository needs only a user interface. How
should the web client be built and hosted?

## Decision Drivers

* The API re-checks every role and scopes every query, so the client needs no data access of its own.
* Hosting should stay simple and cheap.

## Considered Options

* Static single-page app with a separate API
* Full-stack framework with server routes
* Backend-for-frontend in front of the API

## Decision Outcome

Chosen option: "Static single-page app with a separate API", because the API already handles
auth and data, and the README describes the app as "a static single-page app" with "no backend of
its own". The build is static files in `dist/` (`vite.config.ts`), hosted on Vercel (`vercel.json`).

### Consequences

* Good, because the client deploys as static files, which is simple and cheap to host.
* Good, because the API can change without a client rebuild, as long as its contract holds.
* Bad, because the client depends on the API's contract, and a contract change breaks the client
  with no compile-time warning.
* Bad, because the token has to live in the browser ([ADR-0003](0003-bearer-token-in-local-storage.md)).

### Confirmation

The repository has no server entry point: `package.json` has no server dependency, and the only
build output is `dist/`. Route guards only decide what to show (`src/routes/guards.tsx`); the API
enforces roles.

## Pros and Cons of the Options

### Full-stack framework with server routes

* Good, because server code could hide the API token and render pages on the server.
* Bad, because a second server must run and be deployed (inferred).
* Bad, because it would duplicate logic that the API already has (inferred).

### Backend-for-frontend in front of the API

* Good, because one place holds the token and adds headers (inferred).
* Bad, because it is another service with its own hosting and failure modes (inferred).

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence: `README.md`
("Architecture / How it Works"), `package.json`, `vite.config.ts`, `vercel.json`. The earliest git
evidence is the first commits that add these files, on 2026-08-28. The original reasoning was not
recorded; points marked (inferred) are reconstructed.
