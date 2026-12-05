# 4. Solution strategy

The purpose of this section is to name the main technology choices and how they meet the quality goals in §1.

| Goal or force | Strategy | Decision record |
|---------------|----------|-----------------|
| Static hosting with no server | Next.js static export to GitHub Pages | [ADR-0002](../04-adr/0002-static-export-on-github-pages.md) |
| Server-first pages | Next.js App Router. Pages and layouts are Server Components; client code sits in leaves. | [ADR-0007](../04-adr/0007-nextjs-app-router-with-server-components.md) |
| Easy copy changes | One typed content module with TypeScript interfaces | [ADR-0003](../04-adr/0003-typed-content-module-without-cms.md) |
| Scroll-linked scenes and smooth scroll | GSAP with ScrollTrigger, Lenis on the GSAP ticker, and Motion for small effects | [ADR-0004](../04-adr/0004-scroll-and-motion-animation-stack.md) |
| Form with clear error states and tests | Hand-written reducer and validators, no form library | [ADR-0005](../04-adr/0005-hand-rolled-contact-form-state-machine.md) |
| Original look with no photos or icon set | Hand-built SVG and CSS graphics | [ADR-0006](../04-adr/0006-hand-built-svg-graphics.md) |
| Fast first paint | Server-rendered hero; the two GSAP scenes are loaded with `next/dynamic` | [§10](10-quality-requirements.md) (QS-01, QS-02) |
| Respect reduced motion | Three layers: Motion `MotionConfig`, GSAP `matchMedia`, and CSS | [§8](08-crosscutting-concepts.md#accessibility-and-motion) |

## Structure choices

- **Server-first pages.** Pages and layouts are Server Components. Client code sits in leaf components.
- **Route folders mirror sections.** Each route has a folder under `src/components/sections/`.
- **Shared primitives.** Small reusable pieces live in `src/components/ui/`.

## Test strategy

Tests use Node's built-in runner. They load TypeScript sources through a small loader in `tests/support/register.mjs` and `tests/support/ts-hooks.mjs`. They cover validators, reducer transitions, content rules, metadata routes, the base path logic and the config files. No browser tests exist.

**Evidence:** `package.json`, `next.config.ts`, `src/app/page.tsx`, `src/lib/gsap.ts`, `src/components/providers/SmoothScrollProvider.tsx`, `src/components/sections/contact/ContactForm.tsx`, `tests/support/register.mjs`
