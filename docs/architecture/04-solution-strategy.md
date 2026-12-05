# 4. Solution strategy

| Goal or force | Strategy | Decision record |
|---------------|----------|-----------------|
| Static hosting with no server | Next.js static export to GitHub Pages | [ADR-0002](../adr/0002-static-export-on-github-pages.md) |
| Easy copy changes | One typed content module with TypeScript interfaces | [ADR-0003](../adr/0003-typed-content-module-without-cms.md) |
| Scroll-linked scenes and smooth scroll | GSAP with ScrollTrigger, Lenis on the GSAP ticker, and Motion for small effects | [ADR-0004](../adr/0004-scroll-and-motion-animation-stack.md) |
| Form with clear error states and tests | Hand-written reducer and validators, no form library | [ADR-0005](../adr/0005-hand-rolled-contact-form-state-machine.md) |
| Original look with no photos or icon set | Hand-built SVG and CSS graphics | [ADR-0006](../adr/0006-hand-built-svg-graphics.md) |
| Fast first paint | Server-rendered hero, heavy scenes loaded with `next/dynamic` | [§10](10-quality-requirements.md) |
| Respect reduced motion | Three layers: Motion `MotionConfig`, GSAP `matchMedia`, and CSS | [§8](08-crosscutting-concepts.md) |

## Structure choices
- **Server-first pages.** Pages and layouts are Server Components. Client code sits in leaf components.
- **Route folders mirror sections.** Each route has a folder under `src/components/sections/`.
- **Shared primitives.** Small reusable pieces live in `src/components/ui/`.

## Test strategy
Tests use Node's built-in runner. They load TypeScript sources through a small loader in `tests/support/ts-hooks.mjs`. They cover validators, reducer transitions, content rules, metadata routes, the base path logic and the config files. No browser tests exist.
