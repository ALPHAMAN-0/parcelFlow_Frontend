# Architecture (arc42)

This folder follows the [arc42](https://arc42.org) template, one file per section. ParcelFlow
Frontend is a static single-page app built with Vite, React 19 and TypeScript. It has no server
of its own. It calls the ParcelFlow API over HTTPS with a Bearer token, and it is hosted on Vercel.
The app serves three roles (customer, delivery staff and admin) and enforces a linear parcel
status flow. The API enforces the rules. The client mirrors them only to keep the UI honest.

## Sections

1. [Introduction and goals](01-introduction-and-goals.md)
2. [Architecture constraints](02-architecture-constraints.md)
3. [Context and scope](03-context-and-scope.md)
4. [Solution strategy](04-solution-strategy.md)
5. [Building block view](05-building-block-view.md)
6. [Runtime view](06-runtime-view.md)
7. [Deployment view](07-deployment-view.md)
8. [Crosscutting concepts](08-crosscutting-concepts.md)
9. [Architecture decisions](09-architecture-decisions.md)
10. [Quality requirements](10-quality-requirements.md)
11. [Risks and technical debt](11-risks-and-technical-debt.md)
12. [Glossary](12-glossary.md)

Decision records live in [../adr/](../adr/README.md). Requirements live in
[../requirements/traceability-matrix.md](../requirements/traceability-matrix.md).
