# 4. Solution strategy

The strategy is a thin client. The API is the source of truth. The client keeps its own copies
of two small rules, so it can make the UI honest without spending a request.

| Choice | Why (from the code and README) | Decision record |
|--------|--------------------------------|-----------------|
| Static single-page app, no own backend | The README says the app has no backend of its own. Vite builds a static `dist/` folder. | [ADR-0002](../adr/0002-static-spa-with-separate-api.md) |
| Bearer token in `localStorage`, no cookies | The API answers `Access-Control-Allow-Origin: *`, which rules out credentialed cross-origin requests. | [ADR-0003](../adr/0003-bearer-token-in-local-storage.md) |
| Direct API calls by default, with a same-origin `/api` proxy as the escape hatch | Blockers match `onrender.com` paths. The proxy hides requests from them but shares one rate-limit bucket. | [ADR-0004](../adr/0004-api-base-url-and-same-origin-proxy.md) |
| TanStack Query for server state, React context for session, theme and toasts | Server data needs caching, retries and invalidation. Session and theme are small client state. | [ADR-0005](../adr/0005-tanstack-query-and-context-state.md) |
| Client copies of the status flow and tracking-code rules | Lets the UI show only the legal next step, and reject a bad code without a request. The API still re-checks. | [ADR-0006](../adr/0006-client-mirrors-of-api-rules.md) |
| Vite 6, React 19, TypeScript, Tailwind CSS 4, React Router 7, Zod 3 | Versions from `package.json`. The reasons for each choice are not written down (inferred: a common modern stack). | Not recorded as an ADR |
| Route guards for navigation only | The API re-checks roles on every request. The client guards only decide what to show. | [ADR-0002](../adr/0002-static-spa-with-separate-api.md) (context) |
| No charts library | The statistics bars are CSS and SVG. The README gives the reason: a charting dependency adds bundle size for five rows. | Not recorded as an ADR |

Top-level structure: a provider tree in `src/main.tsx`, a route table in `src/App.tsx`, and
layers for API, hooks, domain rules, and UI. The layers are described in
[05-building-block-view.md](05-building-block-view.md).

Quality goals this strategy serves are listed in [10-quality-requirements.md](10-quality-requirements.md).
