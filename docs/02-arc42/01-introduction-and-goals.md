# 1. Introduction and goals

This section says what the web client is for, which features it offers, its quality goals in priority
order, and the people who depend on it.

## Purpose

ParcelFlow Frontend is the web client for the ParcelFlow parcel delivery API. It lets customers create
and track parcels, lets delivery staff move their assigned parcels forward, and lets admins assign
couriers, see statistics and change user roles.

Source: [README.md](../../README.md), "Architecture / How it Works".

## Requirements overview

Key features (each one is a requirement in the [RTM](../05-rtm/README.md)):

- Sign in, register and sign out with email and password (FR-01, FR-02, FR-16).
- Create a parcel as customer or admin. A new parcel starts in `PENDING` (FR-05).
- List parcels for the signed-in role, with filters and pagination (FR-06).
- Open a parcel by its tracking code and see its full history (FR-07, FR-08).
- Advance a parcel one step along the linear status flow (FR-09).
- Assign delivery staff to a parcel, as admin (FR-10).
- View statistics and manage user roles, as admin (FR-11, FR-12).
- Show the count of parcels in each status on the dashboards (FR-13).
- Show demo accounts on the landing and sign-in pages (FR-14).

The full list, with design, code and test links, is in the [Requirements traceability matrix](../05-rtm/README.md).

## Quality goals

| Priority | Quality goal (ISO 25010) | Motivation | Requirement |
|----------|--------------------------|------------|-------------|
| 1 | Functional correctness: role-scoped behaviour | The API scopes every query and re-checks roles. The client shows only the actions a role may use. | FR-04, [NFR-08](../05-rtm/README.md#non-functional-requirements) |
| 2 | Reliability: survives a slow or sleeping backend | The API runs on a free-tier host that sleeps. The client retries reads once with a longer timeout, shows a banner, and never retries writes. | [NFR-01](../05-rtm/README.md#non-functional-requirements), [NFR-02](../05-rtm/README.md#non-functional-requirements) |
| 3 | Compatibility: reachable behind browser blockers | Some ad blockers block the API host. The client probes a path those lists do not match, and offers a same-origin proxy. | [NFR-03](../05-rtm/README.md#non-functional-requirements) |
| 4 | Usability: clear error messages | Every API error code maps to copy a user can act on. Field errors appear beside their fields (inferred from the code). | FR-15 |

## Stakeholders

| Role | Interest |
|------|----------|
| Repository maintainers | Own the repository and its deployment. Named in the ADR "decision-makers" field. |
| Customer | Creates parcels and follows their status. |
| Delivery staff | Sees assigned parcels and advances them. |
| Admin | Assigns couriers, manages roles and reads statistics. |
| Portfolio reviewers | The README says the demo accounts suit a portfolio demo (inferred from the README wording). |

The repository records no team names, SLAs or contact details.

**Evidence:** `README.md`, `src/App.tsx`, `src/types/api.ts`, `src/routes/pages/Landing.tsx`,
`src/routes/pages/demoAccounts.ts`, `src/lib/apiClient.ts`, `src/lib/errorMessages.ts`
