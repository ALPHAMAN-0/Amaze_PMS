# 5. Building block view

The purpose of this section is to show the main parts of the code and what each one is responsible for. The C4 diagrams in [03-c4-model](../03-c4-model/README.md) show the same blocks as boxes and arrows.

## Level 1: main blocks of the whole system

See [C4 Level 2: Container](../03-c4-model/02-container.md) for the containers and [C4 Level 3: Component](../03-c4-model/03-component.md) for the parts inside the Static Site.

| Building block | Responsibility | Source path |
|----------------|----------------|-------------|
| App Router | Routes, metadata, sitemap, robots, 404 page, global CSS | `src/app` |
| Layout and Providers | Root layout with fonts and JSON-LD, header, footer, smooth scroll provider | `src/app/layout.tsx`, `src/components/layout`, `src/components/providers` |
| Page Sections | One component per visible section of each page | `src/components/sections` |
| UI Primitives | Reusable pieces such as reveal, glass card, magnetic button, marquee, back to top | `src/components/ui` |
| SVG Graphics | Hand-built skyline, tower, orbit, map and icon set | `src/components/graphics` |
| Content Module | All site copy and structured content, and the content types | `src/lib/data.ts`, `src/types/content.ts` |
| Animation Helpers | GSAP setup, shared easing, reduced motion hook, class-name helper | `src/lib/gsap.ts`, `src/lib/animations.ts`, `src/lib/hooks`, `src/lib/utils.ts` |
| Tests | Node tests for form logic, content, metadata and config files | `tests` |

The edges between these blocks follow the imports in the files above. The tests load `src/app`, `src/components/sections` and `src/lib`.

## Level 2: inside the important blocks

### Page Sections

Mapped to [C4 Level 3: Component](../03-c4-model/03-component.md#static-site-container).

| Block | Responsibility | Source path |
|-------|----------------|-------------|
| Home sections | Hero, trust strip, stats scene, services rail, reasons, presence map, testimonials, CTA banner. The stats scene and services rail load with `next/dynamic`. | `src/components/sections/home` |
| Services sections | Services navigation and the detail list for each service | `src/components/sections/services` |
| About sections | Milestone timeline and a tilt card | `src/components/sections/about` |
| Contact sections | Contact form with the reducer and validators, and contact details | `src/components/sections/contact` |

## Key modules

| Module | Purpose | Exports used elsewhere |
|--------|---------|------------------------|
| `src/lib/data.ts` | All site content | `siteConfig`, `navLinks`, `services`, `stats`, `whyUs`, `sectors`, `testimonials`, `milestones`, `propertyTypes` |
| `src/lib/gsap.ts` | Registers GSAP plugins once | `gsap`, `ScrollTrigger`, `useGSAP` |
| `src/lib/animations.ts` | Shared easing value | `EASE` |
| `src/lib/utils.ts` | Class-name helper | `cn` |
| `src/components/providers/SmoothScrollProvider.tsx` | One Lenis instance on the GSAP ticker | `SmoothScrollProvider`, `useLenis` |
| `src/components/sections/contact/ContactForm.tsx` | Form state, validators and view | `ContactForm`, `reducer`, `validateField`, `validateAll`, `initialState` |

**Evidence:** `src/app/`, `src/components/`, `src/lib/`, `src/types/content.ts`, `tests/`
