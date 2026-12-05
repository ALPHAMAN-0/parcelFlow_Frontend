# C4 Level 3: Component, Web App

This diagram zooms into the Web App. It shows the main parts inside the React application and how a
request flows from a page to the API. It is for developers.

## Web App

```mermaid
flowchart TB
    api["<b>ParcelFlow API</b><br/>[External System]<br/>Owns the data, the auth and the role rules"]
    storage[("<b>Browser storage</b><br/>[Container: localStorage]")]
    subgraph webBoundary ["Web App [Container: React 19 SPA]"]
        main["<b>Bootstrap and providers</b><br/>[Component: React root]<br/>Creates the query client and mounts the providers"]
        routes["<b>Routes and guards</b><br/>[Component: React Router]<br/>Maps URLs to pages and blocks routes by sign-in state and role"]
        pages["<b>Pages</b><br/>[Component: React]<br/>One component per route"]
        features["<b>Feature components</b><br/>[Component: React]<br/>Parcel, admin and layout UI"]
        hooks["<b>Session and data hooks</b><br/>[Component: TanStack Query, React context]<br/>Session, parcel and admin queries and mutations"]
        apiw["<b>API wrappers</b><br/>[Component: TypeScript]<br/>One typed function per endpoint"]
        client["<b>HTTP client</b><br/>[Component: fetch]<br/>Timeouts, cold-start retry, envelope parsing and error mapping"]
        domain["<b>Domain rules</b><br/>[Component: TypeScript]<br/>Status transitions and tracking-code format, copied from the API"]
        config["<b>Config and errors</b><br/>[Component: TypeScript]<br/>Base URL, timeouts, error codes and user-facing copy"]
        store["<b>Storage access</b><br/>[Component: TypeScript]<br/>Safe localStorage reads and writes"]
    end

    main -->|"Mounts the route table in"| routes
    main -->|"Provides session and query cache to"| hooks
    routes -->|"Renders"| pages
    pages -->|"Renders"| features
    pages -->|"Reads and mutates data through"| hooks
    features -->|"Uses domain rules from"| domain
    hooks -->|"Calls typed endpoints in"| apiw
    hooks -->|"Checks transitions with"| domain
    apiw -->|"Sends requests through"| client
    client -->|"Reads the base URL and timeouts from"| config
    client -->|"Maps failures to ApiError using"| config
    client -->|"Calls over HTTPS with Bearer token<br/>[JSON/HTTPS]"| api
    hooks -->|"Reads and writes the session through"| store
    store -->|"Reads and writes<br/>[Web Storage API]"| storage

    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef c4component fill:#85bbf0,stroke:#5d82a8,color:#000000
    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    class storage c4container
    class api c4external
    class main,routes,pages,features,hooks,apiw,client,domain,config,store c4component
    style webBoundary fill:none,stroke:#444444,stroke-dasharray:5 5
```

### Elements

| Element | Type | Technology | Source path | Responsibility |
|---------|------|------------|-------------|----------------|
| Bootstrap and providers | Component | React root | `src/main.tsx` | Creates the query client, mounts the providers and the root error boundary. |
| Routes and guards | Component | React Router | `src/App.tsx`, `src/routes/guards.tsx` | Maps URLs to pages. `RequireAuth`, `RequireRole` and `RedirectIfAuthed` decide what to show. Navigation only. |
| Pages | Component | React | `src/routes/pages/` | One page component per route. |
| Feature components | Component | React | `src/components/parcels/`, `src/components/admin/`, `src/components/layout/`, `src/components/ui/` | Parcel and admin UI, the signed-in shell, and shared primitives. |
| Session and data hooks | Component | TanStack Query, React context | `src/hooks/` | `useAuth` holds the session. Query hooks hold parcel and admin data, and mutations invalidate it. |
| API wrappers | Component | TypeScript | `src/api/` | One typed function per endpoint, grouped by resource. |
| HTTP client | Component | `fetch` | `src/lib/apiClient.ts` | The only module that knows HTTP and the response envelope. Applies timeouts and the cold-start retry. |
| Domain rules | Component | TypeScript | `src/domain/` | Client copies of the status transitions and the tracking-code format. |
| Config and errors | Component | TypeScript | `src/lib/config.ts`, `src/lib/ApiError.ts`, `src/lib/errorMessages.ts` | Reads `VITE_API_BASE_URL`, sets timeouts, defines `ApiError`, and maps each error code to copy. |
| Storage access | Component | TypeScript | `src/lib/storage.ts` | Reads and writes `localStorage` without throwing. |

### Relationships

| From | To | Description | Protocol / technology |
|------|----|-------------|-----------------------|
| Bootstrap and providers | Routes and guards | Mounts the route table | React |
| Bootstrap and providers | Session and data hooks | Provides the session and the query cache | React context, TanStack Query |
| Routes and guards | Pages | Renders the page for each route | React Router |
| Pages | Feature components | Renders parcel and admin UI | React |
| Pages | Session and data hooks | Reads and mutates data | React hooks |
| Feature components | Domain rules | Shows only the legal actions | TypeScript import |
| Session and data hooks | API wrappers | Calls typed endpoints | TypeScript import |
| Session and data hooks | Domain rules | Checks a transition before sending it | TypeScript import |
| API wrappers | HTTP client | Sends every request | TypeScript import |
| HTTP client | Config and errors | Reads the base URL and timeouts, and maps errors | TypeScript import |
| HTTP client | ParcelFlow API | Calls the API with a Bearer token | JSON over HTTPS |
| Session and data hooks | Storage access | Persists the session | TypeScript import |
| Storage access | Browser storage | Reads and writes the session and theme | Web Storage API |

**Evidence:** `src/main.tsx`, `src/App.tsx`, `src/routes/guards.tsx`, `src/hooks/useAuth.tsx`,
`src/hooks/useParcels.ts`, `src/api/parcels.ts`, `src/lib/apiClient.ts`, `src/lib/config.ts`,
`src/domain/parcelStatus.ts`, `src/lib/storage.ts`

## Browser storage

No component diagram for Browser storage: it is a single store with two keys. Its keys and contents
are listed in [arc42 §8](../02-arc42/08-crosscutting-concepts.md#persistence).
