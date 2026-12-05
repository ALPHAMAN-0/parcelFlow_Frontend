# 7. Deployment view

This section says how the client is built, where it is hosted, which environment variable it reads, and
which files configure it. The diagram is in [C4 Deployment](../03-c4-model/05-deployment.md).

## Build and run

| Step | Command or file | Result |
|------|-----------------|--------|
| Install | `npm install` (from `package-lock.json`) | Installs the dependencies. |
| Build | `npm run build`, which runs `tsc -b && vite build` | Typecheck, then a static bundle in `dist/`. |
| Local dev | `npm run dev` | Vite dev server on port 5173, with an `/api` proxy to the API host. |
| Preview | `npm run preview` | Serves `dist/` on port 4173. |
| Typecheck only | `npm run typecheck` | `tsc -b --noEmit`. |
| Lint | `npm run lint` | Runs `eslint .`. See the note below. |

Source: `package.json` (`scripts`), `vite.config.ts`. These commands are documented; they were not run for
this page.

Note on lint: the script calls `eslint`, but `package.json` has no ESLint dependency, and the repository
has no ESLint config file. The script therefore cannot pass as it is (risk R-05).

## Hosting

Target: Vercel, with the repository root as the project root
(from [README.md](../../README.md), "Deploying to Vercel").

| Setting | Value | Source |
|---------|-------|--------|
| Framework preset | Vite | README |
| Build command | `npm run build` | README |
| Output directory | `dist` | README and `vite.config.ts` |
| Install command | `npm install` | README |

`vercel.json` does three things:

1. Rewrites `/api/:path*` to the Render API host. This is the same-origin proxy.
2. Rewrites every other path that does not start with `api/` to `/index.html`. This is the SPA fallback.
3. Sets cache headers. `/index.html` must revalidate. `/assets/*` is cached for one year, as immutable.

Source: `vercel.json`.

## Environments

| Environment | How it is reached | Source |
|-------------|-------------------|--------|
| Local development | `npm run dev` at `http://localhost:5173`, with a local `.env.local` copied from `.env.example` | `vite.config.ts`, `README.md` ("Quick start") |
| Preview and production | Vercel deployments. Each one needs `VITE_API_BASE_URL` set for that environment. | `README.md` ("Deploying to Vercel") |

## Environment variables

| Name | Used at | Required | Purpose |
|------|---------|----------|---------|
| `VITE_API_BASE_URL` | Build time | Yes, in production. If unset, the code falls back to `/api`. | Base URL of the API. No trailing slash. Set in Vercel for Production, Preview and Development, and in `.env.local` for local work. |

Source: `src/lib/config.ts`, `.env.example`, [README.md](../../README.md), "Environment". Only the
variable name is recorded here. The value is the public API URL, which is in `.env.example`.

Changing this variable needs a redeploy, because Vite inlines it at build time.

## Configuration files

| File | Role |
|------|------|
| `vercel.json` | Rewrites and cache headers. Strict schema: unknown keys fail the build. |
| `vite.config.ts` | Dev server port, `/api` dev proxy, `@` alias, manual vendor chunks. |
| `index.html` | HTML shell and the blocking theme script. |
| `tsconfig.json`, `tsconfig.app.json`, `tsconfig.node.json` | TypeScript project setup. |
| `.gitignore` | Ignores `node_modules/`, `dist/`, `*.local` and `.vercel/`. Un-ignores `.env.example`. See risk R-16. |

## Not present in this repository

Not applicable: no Dockerfile, compose file or CI workflow exists in this repository, and there is no
`.github/` folder. Deployment is done by the Vercel project.

The API's own deployment settings (Render build and start commands, its environment variables) are
listed in the README for reference. They belong to the API repository and are not managed here.

**Evidence:** `package.json`, `vite.config.ts`, `vercel.json`, `src/lib/config.ts`, `.env.example`,
`.gitignore`, `index.html`, `tsconfig.app.json`, `README.md`
