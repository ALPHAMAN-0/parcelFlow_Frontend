# ParcelFlow Frontend documentation

Last reviewed: 2026-12-05.

This folder documents the ParcelFlow web client: the architecture, the decisions behind it,
and how each requirement maps to code. The app itself is described in the repository
[README](../README.md). The API it calls lives in a separate repository and is not documented here.

## What is in this folder

| Path | Holds |
|------|-------|
| [architecture/](architecture/README.md) | arc42 architecture documentation, one file per section (12 sections) |
| [adr/](adr/README.md) | Architecture Decision Records, with the index and a blank template |
| [requirements/traceability-matrix.md](requirements/traceability-matrix.md) | Requirements traceability matrix: requirement, design, code, tests, status |

## Docs as code

These rules apply to every change in this repository.

- **Docs live in the repo, next to the code.** They are Markdown files. Diagrams use Mermaid,
  which GitHub renders.
- **Docs change in the same pull request as the code they describe.** A change to routes,
  environment variables, deployment or the status flow also updates the matching section.
- **New architectural decisions get a new ADR.** Use [adr/template.md](adr/template.md) and the
  next free number.
- **Accepted ADRs are never rewritten.** To change a decision, write a new ADR that supersedes
  the old one, and update the old one's status line only.
- **Every new requirement gets a row in the RTM.** Add it to
  [requirements/traceability-matrix.md](requirements/traceability-matrix.md) with its design,
  implementation and verification links.
- **Every path in backticks must exist.** Check paths before you merge.

## Related files outside this folder

The repository root also contains short Markdown notes (`ARCHITECTURE.md`, `Pages.md` and others).
They predate this folder. This folder is the reference set. The root notes are not changed here.
