---
status: accepted
date: 2026-08-28
decision-makers: project maintainers
---

# Retry only reads and cold-start network failures, never writes

## Context and Problem Statement

The API runs on a free-tier host that sleeps after idle time, so the first request can wait 30 to 60
seconds. A failed request can be retried, but a retry of a write can apply it twice: `POST /parcels`
would create a second parcel. A 4xx answer is a definite reply, not a blip. Login also has a rate
limit of 10 attempts per 15 minutes per IP. When should the client retry a request?

## Decision Drivers

* A write must never be applied twice.
* A cold start should not fail a user's first page load.
* Retries must not spend the API's rate-limit budget.

## Considered Options

* Retry every request once on a cold start
* Retry GET requests only, once, with a longer timeout (chosen)
* No automatic retry

## Decision Outcome

Chosen option: "Retry GET requests only, once, with a longer timeout", because a retry is safe for a
read, and a write is never retried. `requestEnvelope` in `src/lib/apiClient.ts` retries once, with a
70-second timeout, when a GET gets no reply or a 502 or 503. Writes (POST and PATCH) and the login
request pass `retryOnColdStart: false`, and a 4xx is never retried. Query retries in
`src/hooks/useParcels.ts` do not retry a 4xx, and mutations do not retry (`src/main.tsx`).

### Consequences

* Good, because a parcel cannot be created twice by a retry.
* Good, because a login attempt is not spent twice, and a 4xx answer is shown at once.
* Good, because a cold start is handled for reads, with a banner while the API wakes.
* Bad, because a write that gets no reply during a cold start fails, and the user must submit it
  again. The user may not know whether the first attempt was applied (inferred from the code).

### Confirmation

Review checks that every write call sets `retryOnColdStart: false`. In `src/api/parcels.ts` and
`src/api/auth.ts`, each POST and PATCH call does. The default in `src/lib/apiClient.ts` retries only
when the method is GET.

## Pros and Cons of the Options

### Retry every request once on a cold start

* Good, because every request benefits from the wake-up time.
* Bad, because a retried write can create a second record, as `POST /parcels` would.
* Bad, because a retried login spends a second attempt from the rate-limit budget.

### No automatic retry

* Good, because the client never repeats an action, so it cannot apply one twice.
* Bad, because every cold start fails the first page load, and the user has to act (inferred).

## More Information

Backfilled on 2026-12-06 from the code. Evidence: `src/lib/apiClient.ts` (`requestEnvelope`),
`src/api/parcels.ts`, `src/api/auth.ts`, `src/hooks/useParcels.ts`, `src/main.tsx`,
`src/components/ui/ColdStartBanner.tsx`. The earliest git evidence is the first commit that adds the
retry code, on 2026-08-28 (`4c13eda`). The original reasoning was not recorded; points marked
(inferred) are reconstructed. The rule is also stated in the root `README.md` ("Cold starts").
