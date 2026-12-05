---
status: accepted
date: 2026-08-28
decision-makers: project maintainers
---

# Client copies of the status flow and tracking-code rules

## Context and Problem Statement

The parcel status flow is strictly linear, and `DELIVERED` is final. The API answers an illegal move
with 409 `INVALID_STATUS_TRANSITION`, so a dropdown of five statuses would send guaranteed errors.
Tracking codes have a fixed format, and `GET /parcels/:trackingCode` is rate limited to 60 requests per
minute per IP, so a mistyped code should not spend a request. Should the client read these rules from
the API at run time, or keep its own copy?

## Decision Drivers

* The UI should offer only the legal next step, without a request.
* A mistyped tracking code should be rejected before a request is sent.
* The API must remain the authority for every move and every code.

## Considered Options

* Client copies of the transition table and tracking-code format, with the API as authority
* Ask the API for the rules at run time
* A shared package between the two repositories

## Decision Outcome

Chosen option: "Client copies of the transition table and tracking-code format, with the API as
authority", because the copies let the UI show one legal action and render a final parcel as final
with no round trip, and the API still re-validates every move and every code. The copies are
`src/domain/parcelStatus.ts` and `src/domain/trackingCode.ts`, and each file header names its API
counterpart.

### Consequences

* Good, because the UI shows one legal action, and a final parcel renders as final, with no request.
* Good, because a mistyped tracking code is rejected before a request is sent.
* Bad, because the copies can drift from the API. The file headers say: "If the API's table ever
  changes, this file has to change with it."
* Bad, because nothing in the repository checks that the copies match (risk R-07).

### Confirmation

Compliance is checked by review: a change to the API's status table or code format must come with a
change to the matching `src/domain/` file. No automated check exists yet.

## Pros and Cons of the Options

### Ask the API for the rules at run time

* Good, because there is one source of truth and no copies to update.
* Bad, because it adds a request before the UI can render actions, which adds latency on every page
  that shows an action (inferred from the file header's aim to avoid a round trip).

### A shared package between the two repositories

* Good, because one definition is versioned and imported by both.
* Bad, because it needs a package registry or a monorepo, and two separate repositories make this
  harder (inferred).

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence:
`src/domain/parcelStatus.ts`, `src/domain/trackingCode.ts`, `src/lib/errorMessages.ts`. The earliest
git evidence is the first commit that adds `src/domain/parcelStatus.ts`, on 2026-08-28. The original
reasoning was not recorded; points marked (inferred) are reconstructed.
