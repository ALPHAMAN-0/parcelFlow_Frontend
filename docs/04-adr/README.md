# Architecture Decision Records

This folder records the significant technical decisions of ParcelFlow Frontend in the
[MADR](https://adr.github.io/madr/) format: one file per decision, numbered, never deleted.

| ADR | Title | Status | Date |
|-----|-------|--------|------|
| [0001](0001-use-markdown-architectural-decision-records.md) | Use Markdown Architectural Decision Records | accepted | 2026-12-05 |
| [0002](0002-static-spa-with-separate-api.md) | Static single-page app with a separate API | accepted | 2026-08-28 |
| [0003](0003-bearer-token-in-local-storage.md) | Bearer token in localStorage, no cookies | accepted | 2026-08-28 |
| [0004](0004-api-base-url-and-same-origin-proxy.md) | Direct API base URL with a same-origin proxy as escape hatch | accepted | 2026-08-28 |
| [0005](0005-tanstack-query-and-context-state.md) | TanStack Query for server state and React context for client state | accepted | 2026-08-28 |
| [0006](0006-client-mirrors-of-api-rules.md) | Client copies of the status flow and tracking-code rules | accepted | 2026-08-28 |
| [0007](0007-retry-only-reads-and-cold-start-failures.md) | Retry only reads and cold-start network failures, never writes | accepted | 2026-08-28 |

The dates of ADR-0002 to ADR-0007 are the earliest git evidence for each decision. The records were
backfilled from the code on 2026-12-05 and 2026-12-06. Format: [template.md](template.md).

## Adding a decision

1. Copy [template.md](template.md) to the next free number: `NNNN-short-title.md`.
2. Fill it in with `status: proposed`, and commit it with the code change (or in the same pull
   request as the code change).
3. Set `status: accepted` when the change is merged, and add a row to this table and to
   [arc42 §9](../02-arc42/09-architecture-decisions.md).
4. To change an accepted decision, write a new ADR and set the old one to
   `superseded by ADR-NNNN`. Do not edit the old ADR's content.
