# C4 Level 1: System Context, ParcelFlow Web Client

This diagram shows the web client as one system, the three roles that use it, and the external
systems it depends on. It is for everyone who needs the big picture.

```mermaid
flowchart TB
    customer(["<b>Customer</b><br/>[Person]<br/>Creates parcels and follows their status"])
    staff(["<b>Delivery staff</b><br/>[Person]<br/>Sees assigned parcels and advances them"])
    admin(["<b>Admin</b><br/>[Person]<br/>Assigns couriers, manages roles and statistics"])
    web["<b>ParcelFlow Web Client</b><br/>[Software System]<br/>Lets users create, track and manage parcels in a browser"]
    api["<b>ParcelFlow API</b><br/>[External System]<br/>Owns the data, the auth and the role rules (separate repository)"]
    vercel["<b>Vercel</b><br/>[External System]<br/>Serves the static build and rewrites /api requests"]
    fonts["<b>Google Fonts</b><br/>[External System]<br/>Serves the Inter and JetBrains Mono typefaces"]

    customer -->|"Uses in a browser<br/>[HTTPS]"| web
    staff -->|"Uses in a browser<br/>[HTTPS]"| web
    admin -->|"Uses in a browser<br/>[HTTPS]"| web
    web -->|"Reads and writes parcels, users and sessions using<br/>[JSON over HTTPS, Bearer token]"| api
    vercel -->|"Serves the static build of<br/>[HTTPS]"| web
    vercel -->|"Rewrites /api/* requests to<br/>[HTTPS]"| api
    web -->|"Loads web fonts from<br/>[HTTPS]"| fonts

    classDef c4person fill:#08427b,stroke:#052e56,color:#ffffff
    classDef c4system fill:#1168bd,stroke:#0b4884,color:#ffffff
    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    class customer,staff,admin c4person
    class web c4system
    class api,vercel,fonts c4external
```

## Elements

| Element | Type | Technology | Responsibility |
|---------|------|------------|----------------|
| Customer | Person | Browser | Creates parcels and follows its own parcels. |
| Delivery staff | Person | Browser | Sees assigned parcels and advances them. |
| Admin | Person | Browser | Sees everything, assigns couriers, manages roles and statistics. |
| ParcelFlow Web Client | Software system | React 19, Vite 6, TypeScript | The user interface in this repository. |
| ParcelFlow API | External system | Node.js service on Render, separate repository | Owns the data, the authentication and the role rules. |
| Vercel | External system | Static hosting with rewrites | Serves the built files and rewrites `/api/*` to the API. |
| Google Fonts | External system | Web font service | Serves the Inter and JetBrains Mono fonts loaded by `index.html`. |

## Relationships

| From | To | Description | Protocol / technology |
|------|----|-------------|-----------------------|
| Customer, Delivery staff, Admin | ParcelFlow Web Client | Use the app in a browser | HTTPS |
| ParcelFlow Web Client | ParcelFlow API | Reads and writes parcels, users and sessions | JSON over HTTPS, `Authorization: Bearer` header |
| Vercel | ParcelFlow Web Client | Serves the static build | HTTPS |
| Vercel | ParcelFlow API | Proxies `/api/*` (same-origin escape hatch, see ADR-0004) | HTTPS rewrite in `vercel.json` |
| ParcelFlow Web Client | Google Fonts | Loads web fonts | HTTPS |

The API is out of scope for this repository. Its database and rate limits are described only as far as
the client depends on them, in [arc42 §3](../02-arc42/03-context-and-scope.md).

**Evidence:** `README.md` ("Architecture / How it Works", "Deploying to Vercel"), `src/lib/config.ts`,
`src/types/api.ts`, `vercel.json`, `index.html`
