# 2. arc42: the architecture in 12 sections

ParcelFlow Frontend is a static single-page app built with Vite, React 19 and TypeScript. It has no
server of its own. It calls the ParcelFlow API over HTTPS with a Bearer token, and it is hosted on
Vercel. The app serves three roles (customer, delivery staff and admin) and enforces a linear parcel
status flow. The API enforces the rules. The client mirrors two of them only to keep the UI honest.

The sections follow the [arc42](https://arc42.org) template, one file per section. The diagrams live
in [03-c4-model](../03-c4-model/README.md), and the decisions in [04-adr](../04-adr/README.md).

| § | Section | Summary for this project |
|---|---------|--------------------------|
| 1 | [Introduction and goals](01-introduction-and-goals.md) | The web client for the parcel API, its features, four quality goals and its stakeholder roles. |
| 2 | [Architecture constraints](02-architecture-constraints.md) | Static SPA, Bearer auth, build-time API URL, Vercel rewrite order, strict TypeScript. |
| 3 | [Context and scope](03-context-and-scope.md) | The three roles, the API and Vercel as neighbours, and what is out of scope. |
| 4 | [Solution strategy](04-solution-strategy.md) | A thin client: the API is the source of truth, and the client keeps two small rule copies. |
| 5 | [Building block view](05-building-block-view.md) | The source layers (routes, pages, hooks, API wrappers, HTTP client, domain rules, UI). |
| 6 | [Runtime view](06-runtime-view.md) | Four scenarios: sign-in, advancing a status, a cold start, and an ended session. |
| 7 | [Deployment view](07-deployment-view.md) | Vercel static hosting, the one build variable, and the local dev and preview commands. |
| 8 | [Crosscutting concepts](08-crosscutting-concepts.md) | Session, authorisation, validation, error handling, caching, logging and security notes. |
| 9 | [Architecture decisions](09-architecture-decisions.md) | The seven ADRs, with status and date. |
| 10 | [Quality requirements](10-quality-requirements.md) | Quality tree and ten quality scenarios with configured targets. |
| 11 | [Risks and technical debt](11-risks-and-technical-debt.md) | Eighteen ranked risks, from a committed key to missing tests and CI. |
| 12 | [Glossary](12-glossary.md) | Domain terms, roles, statuses and the acronyms used in these docs. |

## Quick tour

For a ten-minute overview, read §1 (what the app is for), §3 (who uses it and what it talks to),
§4 (the strategy) and §5 (the source layers). Then open [C4 Level 2](../03-c4-model/02-container.md).

**Evidence:** `README.md`, `package.json`, `vercel.json`, `src/App.tsx`, `src/main.tsx`
