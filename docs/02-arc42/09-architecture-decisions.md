# 9. Architecture decisions

Each decision is recorded as an ADR in [../04-adr/](../04-adr/README.md). The table below is the full
list, in the same order as the [ADR index](../04-adr/README.md).

| ADR | Title | Status | Date |
|-----|-------|--------|------|
| [0001](../04-adr/0001-use-markdown-architectural-decision-records.md) | Use Markdown Architectural Decision Records | accepted | 2026-12-05 |
| [0002](../04-adr/0002-static-spa-with-separate-api.md) | Static single-page app with a separate API | accepted | 2026-08-28 |
| [0003](../04-adr/0003-bearer-token-in-local-storage.md) | Bearer token in localStorage, no cookies | accepted | 2026-08-28 |
| [0004](../04-adr/0004-api-base-url-and-same-origin-proxy.md) | Direct API base URL with a same-origin proxy as escape hatch | accepted | 2026-08-28 |
| [0005](../04-adr/0005-tanstack-query-and-context-state.md) | TanStack Query for server state and React context for client state | accepted | 2026-08-28 |
| [0006](../04-adr/0006-client-mirrors-of-api-rules.md) | Client copies of the status flow and tracking-code rules | accepted | 2026-08-28 |
| [0007](../04-adr/0007-retry-only-reads-and-cold-start-failures.md) | Retry only reads and cold-start network failures, never writes | accepted | 2026-08-28 |

The dates of ADR-0002 to ADR-0007 are the earliest git evidence for each decision. ADR-0001 is dated
with the commit that added the ADR folder. The original reasoning for ADR-0002 to ADR-0007 was not
recorded; those records were reconstructed from the code.

**Evidence:** `docs/04-adr/README.md`, the ADR files in `docs/04-adr/`
