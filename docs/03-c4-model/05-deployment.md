# C4 Deployment view: where the Web App and the API run

This supplementary diagram shows where the containers run in production, from the deployment
evidence in the repository. It is for developers and operators.

```mermaid
flowchart TB
    subgraph browserNode ["Visitor browser [Deployment node: user device]"]
        webB["<b>Web App</b><br/>[Container: JavaScript bundle running in the browser]"]
    end
    subgraph vercelNode ["Vercel [Deployment node: static hosting with rewrites]"]
        webI["<b>Web App</b><br/>[Container: static files in dist/]"]
    end
    subgraph renderNode ["Render [Deployment node: free-tier web service]"]
        apiI["<b>ParcelFlow API</b><br/>[External System: Node.js service]<br/>Owns the data, the auth and the role rules"]
    end

    webI -->|"Serves the bundle to<br/>[HTTPS]"| webB
    webB -->|"Calls the API directly with a Bearer token<br/>[HTTPS]"| apiI
    webI -->|"Rewrites /api/* to, the same-origin escape hatch<br/>[HTTPS rewrite in vercel.json]"| apiI

    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    class webB,webI c4container
    class apiI c4external
    style browserNode fill:none,stroke:#444444
    style vercelNode fill:none,stroke:#444444
    style renderNode fill:none,stroke:#444444
```

## Deployment facts

| Item | Value | Source |
|------|-------|--------|
| Production hosting | Vercel, with the repository root as the project | `README.md` ("Deploying to Vercel") |
| Build | `npm run build` (`tsc -b && vite build`), output in `dist/` | `package.json`, `README.md` |
| API hosting | Render free-tier web service, separate repository | `README.md` ("Connecting to the Render backend") |
| Local development | `npm run dev` on port 5173, with an `/api` proxy to the API | `vite.config.ts` |
| Production build variable | `VITE_API_BASE_URL`, inlined at build time, so a change needs a redeploy | `src/lib/config.ts`, `.env.example` |

No Dockerfile, compose file or CI workflow exists in this repository. The Vercel project does the
build and the deploy. The API's own settings (build and start commands, its environment variables)
are listed in the README for reference, and they are managed in the API repository.

**Evidence:** `README.md`, `vercel.json`, `vite.config.ts`, `package.json`, `src/lib/config.ts`,
`.env.example`
