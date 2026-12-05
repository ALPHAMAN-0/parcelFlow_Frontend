# 1. Introduction and goals

## Purpose

ParcelFlow Frontend is the web client for the ParcelFlow parcel delivery API. It lets customers
create and track parcels, lets delivery staff move their assigned parcels forward, and lets admins
assign couriers, see statistics and change user roles.

Source: [README.md](../../README.md), "Architecture / How it Works".

## Key features

- Sign in, register and sign out with email and password.
- Create a parcel (customer or admin). A new parcel starts in `PENDING`.
- List parcels by role, with filters and pagination.
- Open a parcel by tracking code and see its full history.
- Advance a parcel one step along the linear status flow.
- Assign delivery staff to a parcel (admin).
- View statistics and manage user roles (admin).
- Demo accounts shown on the landing and sign-in pages.

Details and the role matrix are in the [Requirements traceability matrix](../requirements/traceability-matrix.md).

## Quality goals

| Priority | Goal | Why, from the code |
|----------|------|--------------------|
| 1 | Correct, role-scoped behaviour | The API scopes every query and re-checks roles. The client shows only actions that are allowed. |
| 2 | Survives a slow or sleeping backend | The API runs on a free-tier host that sleeps. The client retries once with a longer timeout and shows a banner. |
| 3 | Reachable behind browser blockers | Some ad blockers block the API host. The client probes a path those lists do not match, and offers a same-origin proxy. |
| 4 | Clear error messages | Every API error code maps to copy a user can act on. |

## Stakeholders

| Role | Interest |
|------|----------|
| Repository maintainers | Owners of this repo and its deployment (named in the ADR "Deciders" field). |
| Customers | Create parcels and follow their status. |
| Delivery staff | See assigned parcels and advance them. |
| Admins | Assign couriers, manage roles and read statistics. |
| Portfolio reviewers | The README says the demo accounts suit a portfolio demo (inferred from the README wording). |

No team names, SLAs or contact details are recorded in the repository.
