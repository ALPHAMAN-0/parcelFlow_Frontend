# C4 Level 2: Container, ParcelFlow Web Client

This diagram zooms into the web client. It has two containers: the Web App that runs in the browser,
and the browser storage it keeps its session and theme in. It is for technical people.

```mermaid
flowchart TB
    customer(["<b>Customer</b><br/>[Person]"])
    staff(["<b>Delivery staff</b><br/>[Person]"])
    admin(["<b>Admin</b><br/>[Person]"])
    subgraph boundary ["ParcelFlow Web Client [Software System]"]
        spa["<b>Web App</b><br/>[Container: React 19, Vite 6, TypeScript]<br/>Renders the pages, guards the routes and calls the API"]
        storage[("<b>Browser storage</b><br/>[Container: localStorage]<br/>Session token, cached user and theme choice")]
    end
    api["<b>ParcelFlow API</b><br/>[External System: Node.js on Render]<br/>Owns the data, the auth and the role rules"]
    vercel["<b>Vercel</b><br/>[External System]<br/>Serves the build and rewrites /api requests"]
    fonts["<b>Google Fonts</b><br/>[External System]<br/>Serves the web fonts"]

    customer -->|"Uses<br/>[HTTPS]"| spa
    staff -->|"Uses<br/>[HTTPS]"| spa
    admin -->|"Uses<br/>[HTTPS]"| spa
    vercel -->|"Serves the static files of<br/>[HTTPS]"| spa
    spa -->|"Reads and writes the session and theme using<br/>[Web Storage API]"| storage
    spa -->|"Calls with a Bearer token, directly by default<br/>[JSON/HTTPS]"| api
    vercel -->|"Proxies /api/* to, when VITE_API_BASE_URL is /api<br/>[HTTPS rewrite]"| api
    spa -->|"Loads web fonts from<br/>[HTTPS]"| fonts

    classDef c4person fill:#08427b,stroke:#052e56,color:#ffffff
    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    class customer,staff,admin c4person
    class spa,storage c4container
    class api,vercel,fonts c4external
    style boundary fill:none,stroke:#444444,stroke-dasharray:5 5
```

## Elements

| Element | Type | Technology | Responsibility |
|---------|------|------------|----------------|
| Web App | Container | React 19, Vite 6, TypeScript, Tailwind CSS 4 | Renders the pages, guards the routes and calls the API. Built into static files in `dist/`. |
| Browser storage | Container (data store) | `localStorage` | Holds the session under `parcelflow.auth.v1` and the theme under `parcelflow.theme.v1`. |
| ParcelFlow API | External system | Node.js on Render | Owns the data, the authentication and the role rules. Separate repository. |
| Vercel | External system | Static hosting with rewrites | Serves the Web App's files and rewrites `/api/*` to the API. |
| Google Fonts | External system | Web font service | Serves the fonts loaded by `index.html`. |

## Relationships

| From | To | Description | Protocol / technology |
|------|----|-------------|-----------------------|
| Customer, Delivery staff, Admin | Web App | Use the app | HTTPS |
| Web App | Browser storage | Stores the session and the theme choice, and reads them on reload | Web Storage API |
| Web App | ParcelFlow API | Calls the API directly by default | JSON over HTTPS, `Authorization: Bearer` |
| Vercel | Web App | Serves the static files | HTTPS |
| Vercel | ParcelFlow API | Proxies `/api/*` when `VITE_API_BASE_URL` is `/api` (escape hatch) | HTTPS rewrite |
| Web App | Google Fonts | Loads the web fonts | HTTPS |

The API has its own repository. Its containers (the API server and its database) are not shown here.

**Evidence:** `src/lib/config.ts`, `src/lib/apiClient.ts`, `src/lib/storage.ts`, `vercel.json`,
`vite.config.ts`, `index.html`, `package.json`
