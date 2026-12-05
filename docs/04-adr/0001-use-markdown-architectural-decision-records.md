---
status: accepted
date: 2026-12-05
decision-makers: project maintainers
---

# Use Markdown Architectural Decision Records

## Context and Problem Statement

Architectural decisions in this project were not written down, so the reasons behind the
current design are hard to recover. The reasons were spread across the README, comments in
`src/` and the root notes (`ARCHITECTURE.md` and others), and several choices depend on the
API's behaviour, which lives in another repository. How should decisions be recorded so they
stay next to the code and are easy to review?

## Decision Drivers

* Decisions must sit in the repository, next to the code they explain.
* A reader must be able to find the reason for a choice without reading the code.
* Each record must show the options that were considered, not only the result.

## Considered Options

* MADR (Markdown Architectural Decision Records) in `docs/04-adr/`
* Nygard-style ADRs
* A wiki page outside the repository
* No written records

## Decision Outcome

Chosen option: "MADR in `docs/04-adr/`", because it is plain Markdown that lives in the
repository, is reviewed in the same commit (or pull request) as the code change, and has a
well-known structure that records options and trade-offs, not only the result.

### Consequences

* Good, because every significant decision has a dated, reviewable record.
* Good, because new contributors can read why the design is the way it is.
* Bad, because each significant change needs a short extra document.

### Confirmation

Changes to the architecture include a new ADR in the same commit (or pull request) as the code
change, and the [ADR index](README.md) lists every record.

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence:
`docs/04-adr/`, `README.md` ("Notes on a few decisions"), `ARCHITECTURE.md`. The record was first
added in commit `131e159` on 2026-12-05. It replaces the 2026-12-05 Nygard-format record
`0001-record-architecture-decisions.md`. The original reasoning was not recorded; points marked
(inferred) are reconstructed. MADR: https://adr.github.io/madr/
