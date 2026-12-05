# C4 model: architecture diagrams

The [C4 model](https://c4model.com) shows the architecture as maps at different zoom levels, like
Google Maps. Each level answers a different question. These diagrams are the single source: the
[arc42 pages](../02-arc42/README.md) link here instead of copying them.

| Level | Page | Shows | Audience |
|-------|------|-------|----------|
| 1 | [System Context](01-system-context.md) | The web client as one box, its users and the external systems it talks to | Everyone |
| 2 | [Container](02-container.md) | The Web App and the browser storage, and how they talk to the API | Technical people |
| 3 | [Component](03-component.md) | The main parts inside the Web App (routes, pages, hooks, API client) | Developers |
| 4 | [Code](04-code.md) | Entities of the domain model, only where it helps | Developers (not applicable here) |
| + | [Deployment](05-deployment.md) | Where the Web App and the API run | Developers, operators |

A container in C4 is anything that runs or stores data separately. It is not the same as a Docker
container.

## Legend

```mermaid
flowchart LR
    p(["<b>Person</b>"])
    s["<b>Software system</b><br/>this one"]
    c["<b>Container</b>"]
    k["<b>Component</b>"]
    x["<b>External system</b>"]
    d[("<b>Data store</b>")]
    classDef c4person fill:#08427b,stroke:#052e56,color:#ffffff
    classDef c4system fill:#1168bd,stroke:#0b4884,color:#ffffff
    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef c4component fill:#85bbf0,stroke:#5d82a8,color:#000000
    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    class p c4person
    class s c4system
    class c,d c4container
    class k c4component
    class x c4external
```

## Notation rules

1. Every element shows its name, its type in brackets, its technology (for containers and
   components) and a one-line responsibility.
2. Every arrow points one way and has a label: what it does, plus the protocol or technology.
3. Every diagram has a heading that says its level and scope.
4. A diagram has at most about 15 to 20 elements. Larger areas are split.
5. Names are the same on every level, in arc42, in the ADRs and in the RTM.
6. Only what exists. Every element and arrow is backed by code or configuration. Platform behaviour
   that the code relies on is marked `(inferred)`.

**Evidence:** `README.md`, `src/main.tsx`, `src/App.tsx`, `vercel.json`, `vite.config.ts`
