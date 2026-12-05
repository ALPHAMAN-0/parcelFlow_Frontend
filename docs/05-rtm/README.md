# Requirements Traceability Matrix

Last updated: 2026-12-06, traced against commit `131e159`. Most requirements come from the repository
[README.md](../../README.md): the role table, the status flow, and the cold-start, blocker and session
notes. Requirements marked `Inferred from code` have no written statement in the repository. They are
read from the source files named in their row. The repository has no issues, issue templates or
separate requirements document.

**Status legend:** `Implemented` (code exists and does what the requirement says) ·
`Partial` (some of it exists) · `Not implemented` (stated but missing in code) ·
`Unverified` (code exists, but reading it cannot tell whether it works) · `Removed`
(dropped, kept for history).

**Verification:** every row says `None (no automated test)`, because the repository has no test files
and no test script. A row marked `None` means no test covers it, not that the behaviour is wrong.

## Functional requirements

| ID | Requirement | Source | Design | Implementation | Verification | Status |
|----|-------------|--------|--------|----------------|--------------|--------|
| FR-01 | A user signs in with email and password and gets a session. | `README.md` (demo accounts and sign-in) | [§6 Scenario 1](../02-arc42/06-runtime-view.md#scenario-1-sign-in), [ADR-0003](../04-adr/0003-bearer-token-in-local-storage.md) | `src/routes/pages/Login.tsx`, `src/hooks/useAuth.tsx`, `src/api/auth.ts` | None (no automated test) | Implemented |
| FR-02 | A new user registers an account, which is created with the customer role. | Inferred from code | [§5](../02-arc42/05-building-block-view.md#level-2-routes-and-pages), [ADR-0003](../04-adr/0003-bearer-token-in-local-storage.md) | `src/routes/pages/Register.tsx`, `src/api/auth.ts` | None (no automated test) | Implemented |
| FR-03 | A signed-out user is sent to sign-in and returned to the page they wanted. | Inferred from code | [§5](../02-arc42/05-building-block-view.md#level-1-the-whole-client) | `src/routes/guards.tsx`, `src/routes/pages/Login.tsx` | None (no automated test) | Implemented |
| FR-04 | Pages are limited by role. Customers and admins can open the new-parcel page. Only admins can open statistics and users. | `README.md` ("What each role can do") | [§5](../02-arc42/05-building-block-view.md#level-2-routes-and-pages), [ADR-0002](../04-adr/0002-static-spa-with-separate-api.md) | `src/App.tsx`, `src/routes/guards.tsx`, `src/components/layout/Sidebar.tsx` | None (no automated test) | Implemented |
| FR-05 | A customer or admin creates a parcel, which starts in `PENDING`. | `README.md` ("What each role can do") | [§6](../02-arc42/06-runtime-view.md), [ADR-0002](../04-adr/0002-static-spa-with-separate-api.md) | `src/routes/pages/NewParcel.tsx`, `src/components/parcels/CreateParcelForm.tsx`, `src/api/parcels.ts` | None (no automated test) | Implemented |
| FR-06 | Parcel lists show only the parcels the role may see, with filters and pagination. | `README.md` ("Sees" row, "Counts come from meta.total") | [§5](../02-arc42/05-building-block-view.md#level-2-routes-and-pages) | `src/routes/pages/Parcels.tsx`, `src/components/parcels/ParcelFilters.tsx`, `src/components/parcels/ParcelTable.tsx`, `src/api/parcels.ts` | None (no automated test) | Unverified |
| FR-07 | A parcel opens by its tracking code and shows its full status history. | `README.md` ("Detail pages are keyed by tracking code") | [§6](../02-arc42/06-runtime-view.md), [§5](../02-arc42/05-building-block-view.md#level-2-routes-and-pages) | `src/routes/pages/ParcelDetail.tsx`, `src/components/parcels/StatusTimeline.tsx`, `src/api/parcels.ts` | None (no automated test) | Implemented |
| FR-08 | A signed-in user looks up a parcel by tracking code. The code is checked before any request is sent. | `README.md` (rate limit on tracking lookup) | [§5](../02-arc42/05-building-block-view.md#level-2-routes-and-pages), [ADR-0006](../04-adr/0006-client-mirrors-of-api-rules.md) | `src/routes/pages/Track.tsx`, `src/components/parcels/TrackingCodeInput.tsx`, `src/domain/trackingCode.ts` | None (no automated test) | Implemented |
| FR-09 | Delivery staff advance their own parcels one step. Admins advance any parcel. The final step asks for confirmation. | `README.md` ("Advance status" and "Mark next" notes) | [§6 Scenario 2](../02-arc42/06-runtime-view.md#scenario-2-advance-a-parcels-status), [ADR-0006](../04-adr/0006-client-mirrors-of-api-rules.md) | `src/components/parcels/AdvanceStatusButton.tsx`, `src/domain/parcelStatus.ts`, `src/hooks/useParcels.ts` | None (no automated test) | Implemented |
| FR-10 | An admin assigns a delivery staff member to a parcel, or clears the assignment. | `README.md` ("Assign a courier") | [§5](../02-arc42/05-building-block-view.md#level-2-routes-and-pages) | `src/components/parcels/AssignStaffControl.tsx`, `src/api/parcels.ts` (`assignParcelStaff`), `src/hooks/useParcels.ts` | None (no automated test) | Implemented |
| FR-11 | An admin sees platform statistics. | `README.md` ("Statistics, users") | [§5](../02-arc42/05-building-block-view.md#level-2-routes-and-pages) | `src/routes/pages/AdminStats.tsx`, `src/components/admin/StatCard.tsx`, `src/api/admin.ts` | None (no automated test) | Implemented |
| FR-12 | An admin lists users and changes their roles. An admin cannot change their own role. | `README.md` ("Statistics, users") | [§5](../02-arc42/05-building-block-view.md#level-2-routes-and-pages) | `src/routes/pages/AdminUsers.tsx`, `src/components/admin/UsersTable.tsx`, `src/components/admin/RoleChangeDialog.tsx`, `src/hooks/useAdmin.ts`, `src/api/admin.ts` | None (no automated test) | Implemented |
| FR-13 | Customer and staff dashboards show the count of parcels in each status. | `README.md` ("Counts come from meta.total") | [§5](../02-arc42/05-building-block-view.md#level-2-routes-and-pages), [ADR-0005](../04-adr/0005-tanstack-query-and-context-state.md) | `src/routes/pages/Dashboard.tsx`, `src/hooks/useParcels.ts` (`useStatusCounts`) | None (no automated test) | Implemented |
| FR-14 | The landing and sign-in pages show seeded demo accounts that can be filled in with one click. | `README.md` ("Demo accounts") | [§5](../02-arc42/05-building-block-view.md#level-2-routes-and-pages), [§11](../02-arc42/11-risks-and-technical-debt.md) (R-01) | `src/routes/pages/Landing.tsx`, `src/routes/pages/Login.tsx`, `src/routes/pages/demoAccounts.ts` | None (no automated test) | Implemented |
| FR-15 | Forms validate input before submission, and show the API's field errors beside the fields. | Inferred from code | [§8](../02-arc42/08-crosscutting-concepts.md#validation) | `src/components/parcels/CreateParcelForm.tsx`, `src/routes/pages/Login.tsx`, `src/routes/pages/Register.tsx`, `src/lib/errorMessages.ts` | None (no automated test) | Implemented |
| FR-16 | Signing out removes the stored session and every cached response, so the next user sees none of this user's data. | Inferred from code | [§8](../02-arc42/08-crosscutting-concepts.md#caching-and-server-state), [ADR-0005](../04-adr/0005-tanstack-query-and-context-state.md) | `src/hooks/useAuth.tsx` (`logout`) | None (no automated test) | Implemented |
| FR-17 | When the API reports that the token is missing, expired, invalid or unknown, the session ends, and the user is sent to sign-in with a notice. A wrong password does not end the session. | `README.md` ("A 401 does not always mean the session died") | [§6 Scenario 4](../02-arc42/06-runtime-view.md#scenario-4-the-session-ends), [§8](../02-arc42/08-crosscutting-concepts.md#authentication-and-session) | `src/lib/ApiError.ts`, `src/lib/apiClient.ts`, `src/hooks/useAuth.tsx`, `src/routes/guards.tsx` | None (no automated test) | Implemented |

## Non-functional requirements

| ID | Requirement | Source | Design | Implementation | Verification | Status |
|----|-------------|--------|--------|----------------|--------------|--------|
| NFR-01 | When the API is asleep, a GET is retried once with a 70 second timeout, and a banner says the API is waking. | `README.md` ("Cold starts") | [§6 Scenario 3](../02-arc42/06-runtime-view.md#scenario-3-the-api-is-asleep-cold-start), [QS-01](../02-arc42/10-quality-requirements.md), [ADR-0007](../04-adr/0007-retry-only-reads-and-cold-start-failures.md) | `src/lib/apiClient.ts`, `src/lib/config.ts`, `src/components/ui/ColdStartBanner.tsx` | None (no automated test) | Implemented |
| NFR-02 | Writes (POST and PATCH) and 4xx answers are never retried. | `README.md` ("Cold starts") | [ADR-0007](../04-adr/0007-retry-only-reads-and-cold-start-failures.md), [QS-02](../02-arc42/10-quality-requirements.md) | `src/lib/apiClient.ts`, `src/api/parcels.ts`, `src/api/auth.ts` | None (no automated test) | Implemented |
| NFR-03 | The app still works when a browser blocker stops the API host. The footer probe avoids the blocked path, and a same-origin proxy is available. | `README.md` ("Client-side blocking") | [§4](../02-arc42/04-solution-strategy.md), [ADR-0004](../04-adr/0004-api-base-url-and-same-origin-proxy.md), [QS-05](../02-arc42/10-quality-requirements.md) | `src/api/health.ts`, `vercel.json`, `vite.config.ts`, `src/lib/config.ts` | None (no automated test) | Implemented |
| NFR-04 | The footer shows the API host the build resolved, with a live health dot. Polling is faster while the API is down. | `README.md` ("Environment") | [§8](../02-arc42/08-crosscutting-concepts.md#logging-and-monitoring), [QS-07](../02-arc42/10-quality-requirements.md) | `src/components/layout/ApiStatusFooter.tsx`, `src/hooks/useApiHealth.ts` | None (no automated test) | Implemented |
| NFR-05 | The stored session is checked on reload. A network failure keeps the cached session. | `README.md` ("Session is localStorage + revalidation") | [§8](../02-arc42/08-crosscutting-concepts.md#authentication-and-session), [ADR-0003](../04-adr/0003-bearer-token-in-local-storage.md) | `src/hooks/useAuth.tsx` | None (no automated test) | Implemented |
| NFR-06 | Users can choose a light or dark theme. The theme is applied before first paint. | Inferred from code | [§8](../02-arc42/08-crosscutting-concepts.md#ui-and-styling) | `index.html`, `src/hooks/useTheme.tsx`, `src/components/layout/ThemeToggle.tsx`, `src/lib/storage.ts` | None (no automated test) | Implemented |
| NFR-07 | Vendor code is split into its own bundle, so app changes do not invalidate it in caches. | Inferred from code | [§7](../02-arc42/07-deployment-view.md), [QS-09](../02-arc42/10-quality-requirements.md) | `vite.config.ts`, `vercel.json` | None (no automated test) | Implemented |
| NFR-08 | The API, not the client, enforces role and scope on every request. | `README.md` ("The route guards here are for navigation, not security") | [§8](../02-arc42/08-crosscutting-concepts.md#authorisation), [ADR-0002](../04-adr/0002-static-spa-with-separate-api.md) | `src/routes/guards.tsx` (navigation only). Enforcement is in the API repository, which is not here. | None (no automated test) | Unverified |

## Coverage summary

| Measure | Count |
|---------|-------|
| Requirements | 25 (17 FR, 8 NFR) |
| With an automated test | 0 |
| Implemented / Partial / Not implemented / Unverified / Removed | 23 / 0 / 0 / 2 / 0 |

FR-06 and NFR-08 are Unverified because the API, not this repository, decides which parcels and records a
user gets back. The client only shows the role-scoped view. FR-09 also relies on the API to limit staff to
their own parcels, but the client-side action is present and is marked Implemented.

FR-16 and FR-17 were added on 2026-12-06. They describe behaviour that the code already has and that the
first version of this matrix did not list. No existing ID was renumbered or reused.

## Gaps

- **No automated test:** all 25 requirements. The repository has no test runner and no test files.
- **Stated but not implemented:** none found. Each feature named in the README has source files in this repository.
- **Unverified:** FR-06 and NFR-08, because enforcement is in the API repository.
- **Tooling gaps that affect the requirements:** `npm run lint` cannot run as configured (R-05), and no CI
  workflow runs the typecheck or the build (R-06). See [§11 Risks](../02-arc42/11-risks-and-technical-debt.md).
- **Documentation drift:** the API's README states an 8-character password minimum, but the API code uses
  1 (R-14). The client uses 1 on purpose, so that the seeded demo logins still work (comment in
  `src/routes/pages/Login.tsx`).
