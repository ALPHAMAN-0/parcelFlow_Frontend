# 2. Architecture constraints

## Technical constraints

| Constraint | Source |
|------------|--------|
| The app is a static SPA. It has no server-side code of its own. | [README.md](../../README.md), "Architecture / How it Works" |
| The backend is a separate ParcelFlow API, reached over HTTPS. | [README.md](../../README.md) |
| Auth is an `Authorization: Bearer` header. No cookies are sent (`credentials: 'omit'`). | `src/lib/apiClient.ts` |
| `VITE_*` variables are inlined at build time. Changing `VITE_API_BASE_URL` needs a rebuild and redeploy. | `src/lib/config.ts`, [README.md](../../README.md), "Environment" |
| Hosting target is Vercel, with the repo root as the project root. | [README.md](../../README.md), "Deploying to Vercel" |
| `vercel.json` must list the `/api` rewrite before the SPA fallback. The first matching rewrite wins. | [README.md](../../README.md), "Deploying to Vercel" |
| `vercel.json` is validated by a strict schema. Unknown keys, such as a comment field, fail the build. | [README.md](../../README.md), "Deploying to Vercel" |
| Build runs `tsc -b` before `vite build`. Type errors fail the build. | `package.json` scripts |
| TypeScript runs in strict mode with `noUnusedLocals` and `noUnusedParameters`. | `tsconfig.app.json` |
| The `@/` alias maps to `src/`. | `vite.config.ts`, `tsconfig.app.json` |
| The UI copy is English only. | `index.html` (`lang="en"`) |

## Organisational constraints

Not applicable: the repository does not record team size, process or approval rules. The
pull request and review rules are described in [../README.md](../README.md) ("Docs as code").

## Conventions

| Convention | Source |
|------------|--------|
| One page component per file in `src/routes/pages/`, named `<Name>Page`. | `src/App.tsx`, [ARCHITECTURE.md](../../ARCHITECTURE.md) |
| Provider components named `<Name>Provider`, composed in `src/main.tsx`. | `src/main.tsx` |
| All HTTP goes through `src/lib/apiClient.ts`. Pages call the typed wrappers in `src/api/`. | `src/lib/apiClient.ts` header comment |
| Static route before dynamic route: `/parcels/new` is declared before `/parcels/:trackingCode`. | `src/App.tsx` |
| Query keys are centralised in `src/lib/queryKeys.ts`. | `src/lib/queryKeys.ts` header comment |
| Branch on the API error `code`, never on its message. | `src/lib/ApiError.ts` header comment |
