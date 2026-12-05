# 2. Architecture constraints

This section lists the limits the design must respect: technical limits from the stack and hosting,
organisational limits, and the conventions the source follows.

## Technical constraints

| Constraint | Source |
|------------|--------|
| The app is a static SPA. It has no server-side code of its own. | [README.md](../../README.md), "Architecture / How it Works" |
| The backend is a separate ParcelFlow API, reached over HTTPS. | [README.md](../../README.md) |
| Auth is an `Authorization: Bearer` header. No cookies are sent (`credentials: 'omit'`). | `src/lib/apiClient.ts` |
| `VITE_*` variables are inlined at build time. Changing `VITE_API_BASE_URL` needs a rebuild and redeploy. | `src/lib/config.ts`, [README.md](../../README.md), "Environment" |
| Hosting target is Vercel, with the repository root as the project root. | [README.md](../../README.md), "Deploying to Vercel" |
| `vercel.json` must list the `/api` rewrite before the SPA fallback. The first matching rewrite wins. | [README.md](../../README.md), "Deploying to Vercel" |
| `vercel.json` is validated by a strict schema. Unknown keys, such as a comment field, fail the build. | [README.md](../../README.md), "Deploying to Vercel" |
| The build runs `tsc -b` before `vite build`. Type errors fail the build. | `package.json` (`scripts.build`) |
| TypeScript runs in strict mode with `noUnusedLocals` and `noUnusedParameters`. | `tsconfig.app.json` |
| The `@/` alias maps to `src/`. | `vite.config.ts`, `tsconfig.app.json` |
| Runtime and framework versions: React 19, Vite 6, React Router 7, TanStack Query 5, Zod 3, Tailwind CSS 4. | `package.json` |
| The UI copy is English only. | `index.html` (`lang="en"`) |

## Organisational constraints

Not applicable: the repository does not record team size, approval rules or deadlines. The owner
commits straight to `main`, and the repository's review rules are in the
[Docs as Code guide](../01-docs-as-code/README.md).

## Conventions

| Convention | Source |
|------------|--------|
| One page component per file in `src/routes/pages/`, named `<Name>Page`. | `src/App.tsx`, [ARCHITECTURE.md](../../ARCHITECTURE.md) |
| Provider components named `<Name>Provider`, composed in `src/main.tsx`. | `src/main.tsx` |
| All HTTP goes through `src/lib/apiClient.ts`. Pages call the typed wrappers in `src/api/`. | `src/lib/apiClient.ts` header comment |
| Static route before dynamic route: `/parcels/new` is declared before `/parcels/:trackingCode`. | `src/App.tsx` |
| Query keys are centralised in `src/lib/queryKeys.ts`, with one inline exception (risk R-13). | `src/lib/queryKeys.ts`, `src/hooks/useParcels.ts` |
| Branch on the API error `code`, never on its message. | `src/lib/ApiError.ts` header comment |
| Client-only copies of API rules carry a header that names the API file they mirror. | `src/domain/parcelStatus.ts`, `src/domain/trackingCode.ts` |

**Evidence:** `package.json`, `tsconfig.app.json`, `vite.config.ts`, `vercel.json`, `src/lib/config.ts`,
`src/lib/apiClient.ts`, `src/App.tsx`, `src/main.tsx`, `index.html`
