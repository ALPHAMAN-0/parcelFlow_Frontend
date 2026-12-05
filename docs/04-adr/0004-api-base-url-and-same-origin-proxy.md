---
status: accepted
date: 2026-08-28
decision-makers: project maintainers
---

# Direct API base URL with a same-origin proxy as escape hatch

## Context and Problem Statement

Some browser blockers and corporate URL blocklists match the API's host. The README records that
EasyPrivacy has a rule for the API's `/health` path, and that such blockers stop the whole app when
the client calls the host directly. A same-origin path such as `/api` cannot be singled out this way.
Proxying through Vercel, however, makes every visitor share one rate-limit bucket on the API. How
should the client address the API?

## Decision Drivers

* The app must keep working when a blocker targets the API host.
* Per-visitor rate limits on the API should survive for normal use.
* Switching the approach should need configuration only, not a code change.

## Considered Options

* Direct API base URL, with a same-origin `/api` proxy kept as an escape hatch
* Always use the same-origin proxy
* A custom domain for the API

## Decision Outcome

Chosen option: "Direct API base URL, with a same-origin `/api` proxy kept as an escape hatch",
because the README gives the rate-limit cost of the proxy as the reason it is not the default, and
it names a custom domain as "the clean alternative" that is not yet set up. The deployed client
calls the API directly through `VITE_API_BASE_URL`. The same-origin `/api` path works through the
`/api/:path*` rewrite in `vercel.json` and the dev proxy in `vite.config.ts`. It is switched on by
setting `VITE_API_BASE_URL=/api` and redeploying.

### Consequences

* Good, because per-visitor rate limits on the API are kept.
* Good, because the escape hatch is one environment variable and a redeploy away.
* Bad, because blockers that target the API host can break the app until the escape hatch is switched on.
* Bad, because the code default (`/api`, in `src/lib/config.ts`) differs from the deployed setting,
  which can confuse a reader (risk R-09 in [arc42 §11](../02-arc42/11-risks-and-technical-debt.md)).

### Confirmation

`src/lib/config.ts` reads `VITE_API_BASE_URL` at build time. `vercel.json` and `vite.config.ts`
both carry the `/api` rewrite. A change to the deployed value is checked by the footer, which shows
the API host the build resolved.

## Pros and Cons of the Options

### Always use the same-origin proxy

* Good, because blockers cannot match the path, and CORS does not apply.
* Bad, because all visitors share one rate-limit bucket on the API. Login allows 10 attempts per
  15 minutes in total, according to the README.

### A custom domain for the API

* Good, because filter rules scoped to `onrender.com` do not match, and requests stay direct, so
  per-visitor limits survive.
* Bad, because it needs a domain and DNS work, which are not in place in the repository (inferred
  from the README wording).

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence:
`src/lib/config.ts`, `vercel.json`, `vite.config.ts`, `.env.example`, `README.md` ("Client-side
blocking"). The earliest git evidence is the commit `01daee8` on 2026-08-28, which changes the API
base URL handling. The original reasoning was not recorded; points marked (inferred) are reconstructed.
