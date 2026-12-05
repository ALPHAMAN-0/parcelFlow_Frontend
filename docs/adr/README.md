# Architecture Decision Records

Each file records one architecture decision. Format: [template.md](template.md). Numbering is
sequential. An accepted ADR is not rewritten. A changed decision gets a new ADR that supersedes it.

| ADR | Title | Status | Date |
|-----|-------|--------|------|
| [0001](0001-record-architecture-decisions.md) | Record architecture decisions | accepted | 2026-12-05 |
| [0002](0002-static-spa-with-separate-api.md) | Static single-page app with a separate API | accepted | unknown |
| [0003](0003-bearer-token-in-local-storage.md) | Bearer token in localStorage, no cookies | accepted | unknown |
| [0004](0004-api-base-url-and-same-origin-proxy.md) | Direct API base URL with a same-origin proxy as escape hatch | accepted | unknown |
| [0005](0005-tanstack-query-and-context-state.md) | TanStack Query for server state and React context for client state | accepted | unknown |
| [0006](0006-client-mirrors-of-api-rules.md) | Client copies of the status flow and tracking-code rules | accepted | unknown |

The dates for 0002 to 0006 are `unknown`. No dated file in the repo shows when these choices were made.
ADR-0001 is dated with the day this record was written. The ADRs were backfilled from the code on that day.
