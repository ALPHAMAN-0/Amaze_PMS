# ADR-0003: Keep all site copy in one typed TypeScript module, with no CMS

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown.

## Context
The site has about seven service pages, four stats, testimonials, milestones and a list of property types. The copy is in English only. The README says all copy lives in `src/lib/data.ts`. It also lists a thin CMS or MDX as a future step.

## Decision
We keep all copy and structured content in `src/lib/data.ts`. Each content group has a TypeScript interface in `src/types/content.ts`. Components render whatever data they receive. They do not hold copy.

## Alternatives Considered
### Alternative 1: Hard-code copy in the JSX components
- **Pros**: Fewer files. No indirection.
- **Cons**: Copy is spread across many components. Edits are harder to review.
- **Why not**: The README sets the rule that components render data. The reason for the rule is inferred from that text.

### Alternative 2: A headless CMS or MDX files
- **Pros**: Non-developers can edit copy. MDX can hold long text.
- **Cons**: Adds a service or a build step. Needs a schema and a publishing flow.
- **Why not**: The README lists this as a future step, not a current need (inferred).

## Consequences
### Positive
- One file holds the facts about the business. Changes are visible in diffs.
- The `satisfies` operator keeps literal types narrow, so typos fail the type check.
- Tests can read `siteConfig`, `services` and `navLinks` directly. See `tests/site-content.test.mjs`.

### Negative
- Only developers can change copy. Each change needs a commit and a deploy.
- `src/lib/data.ts` is long and mixes several content groups.

### Risks
- Figures such as "20M+ sq ft" and "15,000+" are static copy. The repository does not show their source. Owners must confirm them before publishing changes.
