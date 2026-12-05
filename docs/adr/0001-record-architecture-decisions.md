# ADR-0001: Record architecture decisions

**Date**: 2026-12-05
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The date above is the date this record was written. The original decision date is unknown.

## Context
The repository has architecture notes at the root (`ARCHITECTURE.md`, `README.md`, `CLAUDE.md`). They describe the structure but not the reasons for the main choices. Later changes need those reasons to avoid undoing decisions by accident.

## Decision
We record architecture decisions as short Markdown files in `docs/adr/`. Each file uses the Nygard format from adr.github.io. Accepted ADRs are never rewritten. A changed decision gets a new ADR that supersedes the old one.

## Alternatives Considered
### Alternative 1: Keep decisions only in README and ARCHITECTURE notes
- **Pros**: One place to read. No new folder.
- **Cons**: The notes describe what exists, not why. Reasons get lost when notes are edited.
- **Why not**: The root notes do not keep a history of choices (inferred).

### Alternative 2: Use a wiki or issue tracker
- **Pros**: Easy to edit and discuss.
- **Cons**: Not versioned with the code. Can drift from the repository.
- **Why not**: The team keeps docs in the repository (inferred).

## Consequences
### Positive
- Each major choice has a file with its context and trade-offs.
- Reviews can link to an ADR when code follows or changes a decision.

### Negative
- Authors must write an ADR for each new decision. This takes time.

### Risks
- ADRs can become stale if the code changes without a new ADR. The docs rules in `docs/README.md` ask for a new ADR in the same pull request.
