# 9. Architecture decisions

The purpose of this section is to list every recorded decision and the sections it affects. Each decision has its own file in [docs/04-adr](../04-adr/README.md). Accepted records are not rewritten. A changed decision gets a new record.

| ADR | Title | Status | Date | Affects |
|-----|-------|--------|------|---------|
| [0001](../04-adr/0001-use-markdown-architectural-decision-records.md) | Use Markdown Architectural Decision Records | accepted | 2026-12-05 | All sections |
| [0002](../04-adr/0002-static-export-on-github-pages.md) | Build a static export and host it on GitHub Pages | accepted | 2026-07-31 | [§4](04-solution-strategy.md), [§7](07-deployment-view.md) |
| [0003](../04-adr/0003-typed-content-module-without-cms.md) | Keep all site copy in one typed TypeScript module, with no CMS | accepted | 2026-07-31 | [§5](05-building-block-view.md), [§8](08-crosscutting-concepts.md) |
| [0004](../04-adr/0004-scroll-and-motion-animation-stack.md) | Use GSAP with ScrollTrigger, Lenis and Motion for animation | accepted | 2026-07-31 | [§6](06-runtime-view.md), [§10](10-quality-requirements.md) |
| [0005](../04-adr/0005-hand-rolled-contact-form-state-machine.md) | Build the contact form with a hand-written reducer and no form library | accepted | 2026-07-31 | [§6](06-runtime-view.md), [§11](11-risks-and-technical-debt.md) |
| [0006](../04-adr/0006-hand-built-svg-graphics.md) | Draw all graphics as hand-built SVG and CSS, with no icon library and no photos | accepted | 2026-07-31 | [§5](05-building-block-view.md) |
| [0007](../04-adr/0007-nextjs-app-router-with-server-components.md) | Use the Next.js App Router with Server Components by default | accepted | 2026-07-31 | [§2](02-architecture-constraints.md), [§4](04-solution-strategy.md), [§5](05-building-block-view.md) |

The decisions above are the only ones recorded. The code shows no other framework, host or data store choice that lacks a record.
