# ADR-0005: TanStack Query for server state and React context for client state

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown; the date is `unknown` because no dated file in the repo shows it.

## Context

Most screens show data from the API. That data needs caching, retry rules, placeholder data while a page loads, and invalidation after a write. The app also has a few pieces of client state: the signed-in user, the theme and toast messages. The package list includes `@tanstack/react-query` 5, `react` 19 and no global state library.

## Decision

Server data is held in TanStack Query. Query keys are centralised in `src/lib/queryKeys.ts`. Session, theme and toasts are React context providers (`AuthProvider`, `ThemeProvider`, `ToastProvider`), composed in `src/main.tsx`.

## Alternatives Considered

### Alternative 1: Global store such as Redux Toolkit
- **Pros**: One store for all state. Well known.
- **Cons**: Needs more code to fetch, cache and invalidate. Duplicates what TanStack Query does.
- **Why not**: Not discussed in the repo. (inferred) Server data is most of the state, and TanStack Query handles it.

### Alternative 2: Hand-written fetch hooks with `useState`
- **Pros**: No library. Full control.
- **Cons**: Each hook reimplements caching, retries and invalidation.
- **Why not**: Not discussed in the repo. (inferred) The `retryPolicy` and invalidation helpers in `src/hooks/useParcels.ts` show the rules the library carries.

## Consequences

### Positive
- Retry, cache and invalidation rules live in a small number of hooks.
- Signing out clears the whole cache, so no user's data stays in memory (`src/hooks/useAuth.tsx`).

### Negative
- Two state patterns to learn: query hooks for server data and context for client state.
- One query key (`['parcels', 'status-counts']`) is written inline and not in `src/lib/queryKeys.ts`.

### Risks
- The sign-out cache clear depends on the provider order in `src/main.tsx`. `AuthProvider` needs the query client to exist above it. A change to that order would break sign-out cleanup. The file comment records this.
