# ADR-0004: Direct API base URL with a same-origin proxy as escape hatch

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown; the date is `unknown` because no dated file in the repo shows it.

## Context

Some browser blockers and corporate URL blocklists match the API's host. The README records that EasyPrivacy has a rule, `||onrender.com/health`, and that such blockers stop the whole app when the client calls the host directly. A same-origin path, such as `/api`, cannot be singled out this way. The README also says that proxying through Vercel makes every visitor share one rate-limit bucket on the API, because the API keys its limiter on the connecting IP.

## Decision

The deployed client calls the API directly. `VITE_API_BASE_URL` is set to the API's public URL in `.env.example` and in the Vercel settings described in the README. The same-origin `/api` path stays available as a documented escape hatch. It works through the `/api/:path*` rewrite in `vercel.json` and the dev proxy in `vite.config.ts`. It is switched on by setting `VITE_API_BASE_URL=/api` and redeploying.

## Alternatives Considered

### Alternative 1: Always use the same-origin proxy
- **Pros**: Blockers cannot match the path. CORS does not apply.
- **Cons**: All visitors share one rate-limit bucket on the API. Login allows 10 attempts per 15 minutes in total, according to the README.
- **Why not**: The README gives the rate-limit cost as the reason it is not the default.

### Alternative 2: Custom domain for the API
- **Pros**: Filter rules scoped to `onrender.com` do not match. Requests stay direct, so per-visitor limits survive.
- **Cons**: Needs a domain and DNS work. Not in place in the repo.
- **Why not**: The README names this as "the clean alternative". It is not yet set up. (inferred from the README wording)

## Consequences

### Positive
- Per-visitor rate limits on the API are kept.
- The escape hatch is one environment variable and a redeploy away.

### Negative
- Blockers that target the API host can break the app until the escape hatch is switched on.
- The code default (`/api`, in `src/lib/config.ts`) differs from the deployed setting. A reader may be confused. See [risks](../architecture/11-risks-and-technical-debt.md), R-09.

### Risks
- Switching to the proxy moves all visitors into one rate-limit bucket. The limit can then be hit by everyone at once.
