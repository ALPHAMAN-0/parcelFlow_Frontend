---
status: accepted
date: 2026-08-28
decision-makers: project maintainers
---

# TanStack Query for server state and React context for client state

## Context and Problem Statement

Most screens show data from the API. That data needs caching, retry rules, placeholder data while a
page loads, and invalidation after a write. The app also holds a few pieces of client state: the
signed-in user, the theme and toast messages. Which libraries should hold each kind of state?

## Decision Drivers

* Server data needs caching, retries and invalidation in one place.
* Sign-out must clear all cached data, so no user's data stays in memory.
* Few dependencies for the small client state.

## Considered Options

* TanStack Query for server state, React context for client state
* A global store such as Redux Toolkit
* Hand-written fetch hooks with `useState`

## Decision Outcome

Chosen option: "TanStack Query for server state, React context for client state", because most of the
state is server data, and TanStack Query carries the caching, retry and invalidation rules. Session,
theme and toasts are React context providers (`AuthProvider`, `ThemeProvider`, `ToastProvider`),
composed in `src/main.tsx`. Query keys are centralised in `src/lib/queryKeys.ts`.

### Consequences

* Good, because retry, cache and invalidation rules live in a small number of hooks.
* Good, because signing out clears the whole query cache, so no user's data stays in memory
  (`src/hooks/useAuth.tsx`).
* Bad, because there are two state patterns to learn: query hooks for server data and context for
  client state.
* Bad, because one query key (`['parcels', 'status-counts']`) is written inline and not in
  `src/lib/queryKeys.ts` (risk R-13).

### Confirmation

`src/main.tsx` sets the provider order. `AuthProvider` sits below the `QueryClientProvider`, because
sign-out calls `queryClient.clear()`. The file comment in `src/main.tsx` records this order. A
change to the order is checked in review.

## Pros and Cons of the Options

### A global store such as Redux Toolkit

* Good, because one store holds all state, and the pattern is well known.
* Bad, because it needs more code to fetch, cache and invalidate, which duplicates what TanStack Query
  does (inferred).

### Hand-written fetch hooks with `useState`

* Good, because there is no library, and the code has full control.
* Bad, because each hook would reimplement caching, retries and invalidation. The retry and
  invalidation helpers in `src/hooks/useParcels.ts` show the rules the library carries (inferred).

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence:
`src/main.tsx`, `src/lib/queryKeys.ts`, `src/hooks/useAuth.tsx`, `src/hooks/useParcels.ts`,
`package.json` (`@tanstack/react-query` 5). The earliest git evidence is the first commit that adds
the dependency, on 2026-08-28. The original reasoning was not recorded; points marked (inferred) are
reconstructed.
