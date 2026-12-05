# ADR-0006: Client copies of the status flow and tracking-code rules

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown; the date is `unknown` because no dated file in the repo shows it.

## Context

The status flow is strictly linear, and `DELIVERED` is final. The API answers an illegal move with 409 `INVALID_STATUS_TRANSITION`. A dropdown with five statuses would send four guaranteed errors, so the UI offers one next step. Tracking codes have a fixed format and alphabet, and `GET /parcels/:trackingCode` is rate limited to 60 requests per minute per IP. A mistyped code should not spend a request. The file headers in `src/domain/` say these are copies of API files.

## Decision

The client keeps small copies of the API's transition table (`src/domain/parcelStatus.ts`) and tracking-code format (`src/domain/trackingCode.ts`). The API stays the authority. It re-validates every move and every code.

## Alternatives Considered

### Alternative 1: Ask the API for the rules at run time
- **Pros**: One source of truth. No copies to update.
- **Cons**: Adds a request before the UI can render. Adds latency on every page that shows an action.
- **Why not**: Not discussed in the repo. (inferred) The file header explains the aim is to avoid a round trip.

### Alternative 2: Shared package between the two repos
- **Pros**: One definition, versioned and imported by both.
- **Cons**: Needs a package registry or a monorepo. Two separate repos make this harder.
- **Why not**: Not discussed in the repo. (inferred)

## Consequences

### Positive
- The UI shows one legal action and renders a final parcel as final, with no request.
- A mistyped tracking code is rejected before a request is sent.

### Negative
- The copies can drift from the API. The file headers say: "If the API's table ever changes, this file has to change with it."
- Nothing in the repo checks that the copies match.

### Risks
- A status change in the API that this copy misses produces wrong buttons or a rejected valid code. The risk is listed as R-07 in [the risks section](../architecture/11-risks-and-technical-debt.md).
