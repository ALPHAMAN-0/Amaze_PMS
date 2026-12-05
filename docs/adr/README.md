# Architecture Decision Records

Architecture decisions for Amaze PMS. Each record explains one choice, the other options, and the results. The format is Nygard style. See [ADR-0001](0001-record-architecture-decisions.md) for why we keep them. Use [template.md](template.md) for new records.

Rules:

- Accepted records are never rewritten. A changed decision gets a new record that supersedes the old one. Then the old record's status changes to `superseded by ADR-NNNN`.
- Numbers only go up. Do not reuse a number.
- Most records here were reconstructed from the code. Their dates are `unknown`.

| ADR | Title | Status | Date |
|-----|-------|--------|------|
| [0001](0001-record-architecture-decisions.md) | Record architecture decisions | accepted | 2026-12-05 |
| [0002](0002-static-export-on-github-pages.md) | Build a static export and host it on GitHub Pages | accepted | unknown |
| [0003](0003-typed-content-module-without-cms.md) | Keep all site copy in one typed TypeScript module, with no CMS | accepted | unknown |
| [0004](0004-scroll-and-motion-animation-stack.md) | Use GSAP with ScrollTrigger, Lenis and Motion for animation | accepted | unknown |
| [0005](0005-hand-rolled-contact-form-state-machine.md) | Build the contact form with a hand-written reducer and no form library | accepted | unknown |
| [0006](0006-hand-built-svg-graphics.md) | Draw all graphics as hand-built SVG and CSS, with no icon library and no photos | accepted | unknown |
