# 4. Solution strategy

This section gives the main technology and structure choices, and how each one serves a quality goal.
The strategy is a thin client: the API is the source of truth, and the client keeps its own copies of
two small rules, so that the UI can be honest without spending a request.

| Goal or problem | Approach | Decision |
|-----------------|----------|----------|
| Keep the client simple and cheap to host | Static single-page app with no own backend. Vite builds a static `dist/` folder. | [ADR-0002](../04-adr/0002-static-spa-with-separate-api.md) |
| Authenticate each request | Bearer token kept in `localStorage`, with no cookies. | [ADR-0003](../04-adr/0003-bearer-token-in-local-storage.md) |
| Reach the API when blockers are active | Direct API calls by default, with a same-origin `/api` proxy as the escape hatch. | [ADR-0004](../04-adr/0004-api-base-url-and-same-origin-proxy.md) |
| Cache server data and keep client state small | TanStack Query for server state. React context for session, theme and toasts. | [ADR-0005](../04-adr/0005-tanstack-query-and-context-state.md) |
| Show only legal actions, without a round trip | Client copies of the status flow and tracking-code rules. The API re-checks everything. | [ADR-0006](../04-adr/0006-client-mirrors-of-api-rules.md) |
| Survive a sleeping API without duplicate writes | Retry reads once on a cold start. Never retry writes or 4xx answers. | [ADR-0007](../04-adr/0007-retry-only-reads-and-cold-start-failures.md) |
| Enforce role and scope | Route guards for navigation only. The API re-checks the role on every request. | [ADR-0002](../04-adr/0002-static-spa-with-separate-api.md) (context) |
| Keep the UI light | No charts library. The statistics bars are CSS and SVG, as the README explains. | Not recorded as an ADR (the README gives the reason). |
| Build and ship quickly | Vite 6, React 19, TypeScript, Tailwind CSS 4, React Router 7 and Zod 3, versions from `package.json`. | Not recorded as an ADR. The reasons are not written down (inferred: a common modern stack). |

## Top-level structure

A provider tree in `src/main.tsx`, a route table in `src/App.tsx`, and layers for the API, hooks, domain
rules and UI. The layers are described in [05-building-block-view.md](05-building-block-view.md) and in
[C4 Level 3](../03-c4-model/03-component.md).

## Quality goals served

The quality goals from [§1](01-introduction-and-goals.md) are served as follows: role-scoped behaviour by
the API and the sidebar filter; resilience by the cold-start rules (ADR-0007); reachability by the
direct-call default with the proxy escape hatch (ADR-0004). The scenarios are in
[§10](10-quality-requirements.md).

**Evidence:** `src/main.tsx`, `src/App.tsx`, `src/lib/apiClient.ts`, `src/domain/parcelStatus.ts`,
`src/domain/trackingCode.ts`, `src/lib/config.ts`, `vite.config.ts`, `package.json`, `README.md`
