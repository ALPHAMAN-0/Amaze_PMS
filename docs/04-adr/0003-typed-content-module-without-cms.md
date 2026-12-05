---
status: accepted
date: 2026-07-31
decision-makers: project maintainers
---

# Keep all site copy in one typed TypeScript module, with no CMS

## Context and Problem Statement

The site has seven service areas, four stats, testimonials, milestones and a list of property types. The copy is in English only and changes rarely. Where should the copy live, and how should it be typed?

## Decision Drivers

* Copy changes should be easy to find and review in diffs.
* Typos in structured content should fail the type check.
* The content is small and owned by developers.

## Considered Options

* One typed TypeScript module for all copy and structured content
* Hard-code copy in the JSX components
* A headless CMS or MDX files

## Decision Outcome

Chosen option: "One typed TypeScript module for all copy and structured content", because it keeps all facts about the business in one reviewable file, the type check catches typos, and the README sets the rule that components render data they are given.

### Consequences

* Good, because one file holds the facts about the business, and changes are visible in diffs.
* Good, because the `satisfies` operator keeps literal types narrow, so typos fail the type check.
* Good, because tests can read `siteConfig`, `services` and `navLinks` directly (`tests/site-content.test.mjs`).
* Bad, because only developers can change copy. Each change needs a commit and a deploy.
* Bad, because `src/lib/data.ts` is long and mixes several content groups.

### Confirmation

Components import their data from `src/lib/data.ts` and the interfaces in `src/types/content.ts`. `tests/site-content.test.mjs` checks the content rules. A new component that holds its own copy should fail review.

## Pros and Cons of the Options

### Hard-code copy in the JSX components

* Good, because there are fewer files and no indirection.
* Bad, because copy is spread across many components, so edits are harder to review.
* Neutral, because the README sets the rule that components render data (the reason for the rule is inferred).

### A headless CMS or MDX files

* Good, because non-developers can edit copy, and MDX can hold long text.
* Bad, because it adds a service or a build step, and needs a schema and a publishing flow.
* Bad, because the README lists this as a future step, not a current need (inferred).

## More Information

Backfilled on 2026-12-06 from the code. Evidence: `src/lib/data.ts`, `src/types/content.ts`, `tests/site-content.test.mjs`, `README.md`. The earliest git evidence is `src/lib/data.ts` was first added on 2026-07-31. The original reasoning was not recorded; points marked (inferred) are reconstructed. Figures such as the square footage and the staff count are static copy; the repository does not show their source (see [arc42 §11](../02-arc42/11-risks-and-technical-debt.md), R-08).
