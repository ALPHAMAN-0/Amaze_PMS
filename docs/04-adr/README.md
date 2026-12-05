# Architecture Decision Records

This folder records the significant technical decisions of Amaze PMS in the [MADR](https://adr.github.io/madr/) format: one file per decision, numbered, never deleted.

| ADR | Title | Status | Date |
|-----|-------|--------|------|
| [0001](0001-use-markdown-architectural-decision-records.md) | Use Markdown Architectural Decision Records | accepted | 2026-12-05 |
| [0002](0002-static-export-on-github-pages.md) | Build a static export and host it on GitHub Pages | accepted | 2026-07-31 |
| [0003](0003-typed-content-module-without-cms.md) | Keep all site copy in one typed TypeScript module, with no CMS | accepted | 2026-07-31 |
| [0004](0004-scroll-and-motion-animation-stack.md) | Use GSAP with ScrollTrigger, Lenis and Motion for animation | accepted | 2026-07-31 |
| [0005](0005-hand-rolled-contact-form-state-machine.md) | Build the contact form with a hand-written reducer and no form library | accepted | 2026-07-31 |
| [0006](0006-hand-built-svg-graphics.md) | Draw all graphics as hand-built SVG and CSS, with no icon library and no photos | accepted | 2026-07-31 |
| [0007](0007-nextjs-app-router-with-server-components.md) | Use the Next.js App Router with Server Components by default | accepted | 2026-07-31 |

Dates are the earliest git evidence for each decision. ADR-0001 was written on 2026-12-05. The first five records and ADR-0007 were backfilled from the code on 2026-12-06, so the original reasoning is partly reconstructed. Points marked `(inferred)` are reconstructions.

## Adding a decision

1. Copy [template.md](template.md) to the next free number: `NNNN-short-title.md`.
2. Fill it in with `status: proposed` and include it in the same commit (or pull request) as the code change.
3. Set `status: accepted` when the change lands on `main`, and add a row to this table and to [arc42 §9](../02-arc42/09-architecture-decisions.md).
4. To change an accepted decision, write a new ADR and set the old one to `superseded by ADR-NNNN`. Do not edit the old ADR's content.
