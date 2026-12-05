# 9. Architecture decisions

Each decision has its own file in [docs/adr](../adr/README.md). Accepted records are not rewritten. A changed decision gets a new record.

| ADR | Title | Status | Date | Affects |
|-----|-------|--------|------|---------|
| [0001](../adr/0001-record-architecture-decisions.md) | Record architecture decisions | accepted | 2026-12-05 | All sections |
| [0002](../adr/0002-static-export-on-github-pages.md) | Build a static export and host it on GitHub Pages | accepted | unknown | [§4](04-solution-strategy.md), [§7](07-deployment-view.md) |
| [0003](../adr/0003-typed-content-module-without-cms.md) | Keep all site copy in one typed TypeScript module, with no CMS | accepted | unknown | [§5](05-building-block-view.md), [§8](08-crosscutting-concepts.md) |
| [0004](../adr/0004-scroll-and-motion-animation-stack.md) | Use GSAP with ScrollTrigger, Lenis and Motion for animation | accepted | unknown | [§6](06-runtime-view.md), [§10](10-quality-requirements.md) |
| [0005](../adr/0005-hand-rolled-contact-form-state-machine.md) | Build the contact form with a hand-written reducer and no form library | accepted | unknown | [§6](06-runtime-view.md), [§11](11-risks-and-technical-debt.md) |
| [0006](../adr/0006-hand-built-svg-graphics.md) | Draw all graphics as hand-built SVG and CSS, with no icon library and no photos | accepted | unknown | [§5](05-building-block-view.md) |

Decisions visible in the code but without a record: none listed. Add one if a new framework, host, or data store is chosen.
