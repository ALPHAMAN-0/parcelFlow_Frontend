# ADR-0001: Record architecture decisions

**Date**: 2026-12-05
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown; 2026-12-05 is the date this record was written, not the date of a decision.

## Context

The repository had no record of why its architecture looks the way it does. The reasons were
spread across the README, comments in `src/` and two short root notes (`ARCHITECTURE.md` and
the other root Markdown files). A new reader had to read the code to find them. Several
choices depend on the API's behaviour, and that behaviour lives in another repository.

## Decision

We record architecture decisions as short Markdown files in `docs/adr/`, numbered in order, using the format in [template.md](template.md). An accepted decision is not rewritten. A changed decision gets a new ADR that supersedes the old one.

## Alternatives Considered

### Alternative 1: Keep reasons in code comments only
- **Pros**: Reasons sit next to the code they explain. No extra files.
- **Cons**: Comments cannot list alternatives or consequences. They are hard to find across files.
- **Why not**: The repo already keeps some reasons in comments. These are useful but do not give a single index. (inferred)

### Alternative 2: Keep reasons in the README only
- **Pros**: One file for the reader to open.
- **Cons**: The README is already long, and it mixes setup, troubleshooting and design.
- **Why not**: The README covers design notes in a "Notes on a few decisions" section, but has no status or index. (inferred)

## Consequences

### Positive
- Each decision has a stable number, a status and a place to look.
- Reviewers can point to an ADR when a change touches a recorded decision.

### Negative
- Writing an ADR takes time for each decision.
- Backfilled ADRs may miss decisions that were never written down.

### Risks
- ADRs can go stale if the code changes without a new ADR. The docs-as-code rules in [../README.md](../README.md) require a new ADR in the same pull request.
