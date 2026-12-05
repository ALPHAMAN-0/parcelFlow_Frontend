# Requirements traceability matrix

Last updated: 2026-12-05.

## 1. Where the requirements come from

Most requirements come from the repository [README.md](../../README.md): the role table, the status
flow, the cold-start, blocker and session notes. Requirements marked `Inferred from code` have no
written statement in the repo. They are read from the source files named in the row.

No requirements were found in issues or in a separate requirements document. The repo has no
`.github/` folder and no issue templates.

### Status legend

| Status | Meaning |
|--------|---------|
| `Implemented` | The code does what the requirement says, as far as static reading shows. |
| `Partial` | Some of the requirement is in code. The rest is missing. |
| `Not implemented` | The requirement is described, but the code does not have it. |
| `Unverified` | Static reading cannot tell. Often because the API, which is not in this repo, holds the check. |

### Verification legend

Every row shows `None (no automated test)`, because the repository contains no test files and no
test script. A row marked `None` means no test covers it, not that the behaviour is wrong.

## 2. Main table

| ID | Requirement | Source | Design (arc42 / ADR) | Implementation | Verification | Status |
|----|-------------|--------|----------------------|----------------|--------------|--------|
| FR-01 | A user signs in with email and password and gets a session. | README.md (demo accounts and sign-in) | [§6](../architecture/06-runtime-view.md), [ADR-0003](../adr/0003-bearer-token-in-local-storage.md) | `src/routes/pages/Login.tsx`, `src/hooks/useAuth.tsx`, `src/api/auth.ts` | None (no automated test) | Implemented |
| FR-02 | A new user registers an account, which is created with the customer role. | Inferred from code | [§5](../architecture/05-building-block-view.md), [ADR-0003](../adr/0003-bearer-token-in-local-storage.md) | `src/routes/pages/Register.tsx`, `src/api/auth.ts` | None (no automated test) | Implemented |
| FR-03 | A signed-out user is sent to sign-in and returned to the page they wanted. | Inferred from code | [§6](../architecture/06-runtime-view.md) | `src/routes/guards.tsx`, `src/routes/pages/Login.tsx` | None (no automated test) | Implemented |
| FR-04 | Pages are limited by role. Customers and admins can open the new-parcel page. Only admins can open statistics and users. | README.md ("What each role can do") | [§5](../architecture/05-building-block-view.md), [ADR-0002](../adr/0002-static-spa-with-separate-api.md) | `src/App.tsx`, `src/routes/guards.tsx`, `src/components/layout/Sidebar.tsx` | None (no automated test) | Implemented |
| FR-05 | A customer or admin creates a parcel, which starts in `PENDING`. | README.md ("What each role can do") | [§6](../architecture/06-runtime-view.md), [ADR-0002](../adr/0002-static-spa-with-separate-api.md) | `src/routes/pages/NewParcel.tsx`, `src/components/parcels/CreateParcelForm.tsx`, `src/api/parcels.ts` | None (no automated test) | Implemented |
| FR-06 | Parcel lists show only the parcels the role may see, with filters and pagination. | README.md ("Sees" row, "Counts come from meta.total") | [§5](../architecture/05-building-block-view.md) | `src/routes/pages/Parcels.tsx`, `src/components/parcels/ParcelFilters.tsx`, `src/components/parcels/ParcelTable.tsx`, `src/api/parcels.ts` | None (no automated test) | Unverified |
| FR-07 | A parcel opens by its tracking code and shows its full status history. | README.md ("Detail pages are keyed by tracking code") | [§6](../architecture/06-runtime-view.md) | `src/routes/pages/ParcelDetail.tsx`, `src/components/parcels/StatusTimeline.tsx`, `src/api/parcels.ts` | None (no automated test) | Implemented |
| FR-08 | A signed-in user looks up a parcel by tracking code. The code is checked before any request is sent. | README.md (rate limit on tracking lookup) | [§5](../architecture/05-building-block-view.md), [ADR-0006](../adr/0006-client-mirrors-of-api-rules.md) | `src/routes/pages/Track.tsx`, `src/components/parcels/TrackingCodeInput.tsx`, `src/domain/trackingCode.ts` | None (no automated test) | Implemented |
| FR-09 | Delivery staff advance their own parcels one step. Admins advance any parcel. The final step asks for confirmation. | README.md ("Advance status" and "Mark next" notes) | [§6](../architecture/06-runtime-view.md), [ADR-0006](../adr/0006-client-mirrors-of-api-rules.md) | `src/components/parcels/AdvanceStatusButton.tsx`, `src/domain/parcelStatus.ts`, `src/hooks/useParcels.ts` | None (no automated test) | Implemented |
| FR-10 | An admin assigns a delivery staff member to a parcel, or clears the assignment. | README.md ("Assign a courier") | [§5](../architecture/05-building-block-view.md) | `src/components/parcels/AssignStaffControl.tsx`, `src/api/parcels.ts` (`assignParcelStaff`), `src/hooks/useParcels.ts` | None (no automated test) | Implemented |
| FR-11 | An admin sees platform statistics. | README.md ("Statistics, users") | [§5](../architecture/05-building-block-view.md) | `src/routes/pages/AdminStats.tsx`, `src/components/admin/StatCard.tsx`, `src/api/admin.ts` | None (no automated test) | Implemented |
| FR-12 | An admin lists users and changes their roles. An admin cannot change their own role. | README.md ("Statistics, users") | [§5](../architecture/05-building-block-view.md) | `src/routes/pages/AdminUsers.tsx`, `src/components/admin/UsersTable.tsx`, `src/components/admin/RoleChangeDialog.tsx`, `src/hooks/useAdmin.ts`, `src/api/admin.ts` | None (no automated test) | Implemented |
| FR-13 | Customer and staff dashboards show the count of parcels in each status. | README.md ("Counts come from meta.total") | [§5](../architecture/05-building-block-view.md) | `src/routes/pages/Dashboard.tsx`, `src/hooks/useParcels.ts` (`useStatusCounts`) | None (no automated test) | Implemented |
| FR-14 | The landing and sign-in pages show seeded demo accounts that can be filled in with one click. | README.md ("Demo accounts") | [§5](../architecture/05-building-block-view.md), [§11](../architecture/11-risks-and-technical-debt.md) | `src/routes/pages/Landing.tsx`, `src/routes/pages/Login.tsx`, `src/routes/pages/demoAccounts.ts` | None (no automated test) | Implemented |
| FR-15 | Forms validate input before submission, and show the API's field errors beside the fields. | Inferred from code | [§8](../architecture/08-crosscutting-concepts.md) | `src/components/parcels/CreateParcelForm.tsx`, `src/routes/pages/Login.tsx`, `src/routes/pages/Register.tsx`, `src/lib/errorMessages.ts` | None (no automated test) | Implemented |
| NFR-01 | When the API is asleep, a GET is retried once with a 70 second timeout, and a banner says the API is waking. | README.md ("Cold starts") | [§6](../architecture/06-runtime-view.md), [QS-01](../architecture/10-quality-requirements.md) | `src/lib/apiClient.ts`, `src/lib/config.ts`, `src/components/ui/ColdStartBanner.tsx` | None (no automated test) | Implemented |
| NFR-02 | Writes (POST and PATCH) and 4xx answers are never retried. | README.md ("Cold starts") | [§6](../architecture/06-runtime-view.md), [QS-02](../architecture/10-quality-requirements.md) | `src/lib/apiClient.ts`, `src/api/parcels.ts`, `src/api/auth.ts` | None (no automated test) | Implemented |
| NFR-03 | The app still works when a browser blocker stops the API host. The footer probe avoids the blocked path, and a same-origin proxy is available. | README.md ("Client-side blocking") | [§4](../architecture/04-solution-strategy.md), [ADR-0004](../adr/0004-api-base-url-and-same-origin-proxy.md), [QS-05](../architecture/10-quality-requirements.md) | `src/api/health.ts`, `vercel.json`, `vite.config.ts`, `src/lib/config.ts` | None (no automated test) | Implemented |
| NFR-04 | The footer shows the API host the build resolved, with a live health dot. Polling is faster while the API is down. | README.md ("Environment") | [§8](../architecture/08-crosscutting-concepts.md), [QS-07](../architecture/10-quality-requirements.md) | `src/components/layout/ApiStatusFooter.tsx`, `src/hooks/useApiHealth.ts` | None (no automated test) | Implemented |
| NFR-05 | The stored session is checked on reload. A network failure keeps the cached session. | README.md ("Session is localStorage + revalidation") | [§8](../architecture/08-crosscutting-concepts.md), [ADR-0003](../adr/0003-bearer-token-in-local-storage.md) | `src/hooks/useAuth.tsx` | None (no automated test) | Implemented |
| NFR-06 | Users can choose a light or dark theme. The theme is applied before first paint. | Inferred from code | [§8](../architecture/08-crosscutting-concepts.md) | `index.html`, `src/hooks/useTheme.tsx`, `src/components/layout/ThemeToggle.tsx`, `src/lib/storage.ts` | None (no automated test) | Implemented |
| NFR-07 | Vendor code is split into its own bundle, so app changes do not invalidate it in caches. | Inferred from code | [§7](../architecture/07-deployment-view.md), [QS-09](../architecture/10-quality-requirements.md) | `vite.config.ts`, `vercel.json` | None (no automated test) | Implemented |
| NFR-08 | The API, not the client, enforces role and scope on every request. | README.md ("The route guards here are for navigation, not security") | [§8](../architecture/08-crosscutting-concepts.md), [ADR-0002](../adr/0002-static-spa-with-separate-api.md) | `src/routes/guards.tsx` (navigation only). Enforcement is in the API repo, which is not here. | None (no automated test) | Unverified |

## 3. Coverage summary

| Measure | Count |
|---------|-------|
| Functional requirements (FR) | 15 |
| Non-functional requirements (NFR) | 8 |
| Total requirements | 23 |
| With automated tests | 0 |
| Implemented | 21 |
| Partial | 0 |
| Not implemented | 0 |
| Unverified | 2 (FR-06 and NFR-08) |

FR-06 and NFR-08 are Unverified because the API, not this repo, decides which parcels and records a
user gets back. The client only shows the role-scoped view. FR-09 also relies on the API to limit staff to their own parcels,
but the client-side action is present and is marked Implemented.

## 4. Gaps

### Requirements without automated tests

All 23 requirements have no automated test. The repo has no test runner and no test files.

### Documented features missing from the code

None found. Each feature named in the README has source files in this repo.

### Other gaps seen while mapping

- `npm run lint` calls ESLint. `package.json` has no ESLint dependency, and the repo has no ESLint config file. (Static reading only.)
- No CI workflow exists in the repo, so no check runs on a pull request.
- The demo admin account is published on public pages. See [risks](../architecture/11-risks-and-technical-debt.md), R-01.
- `vercel.json` sets no Content-Security-Policy header. See [risks](../architecture/11-risks-and-technical-debt.md), R-03.
