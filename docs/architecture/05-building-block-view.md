# 5. Building block view

## Level 1: main blocks

```mermaid
flowchart TD
    App["App Router src/app"]
    Layout["Layout and providers"]
    Sections["Page sections"]
    UI["UI primitives"]
    Graphics["SVG graphics"]
    Lib["Lib data and helpers"]
    Types["Content types"]
    Tests["Test suite tests"]
    App --> Layout
    App --> Sections
    Layout --> UI
    Layout --> Graphics
    Layout --> Lib
    Sections --> UI
    Sections --> Graphics
    Sections --> Lib
    UI --> Lib
    Lib --> Types
    Tests -.-> App
    Tests -.-> Sections
    Tests -.-> Lib
```

The edges come from the imports in the files listed below. The dotted edges show what the tests load.

| Block | Responsibility | Source path |
|-------|----------------|-------------|
| App Router | Routes, metadata, sitemap, robots, 404 page, global CSS | `src/app` |
| Layout and providers | Root layout with fonts and JSON-LD, header, footer, smooth scroll provider | `src/app/layout.tsx`, `src/components/layout`, `src/components/providers` |
| Page sections | One component per visible section of each page | `src/components/sections` |
| UI primitives | Reusable pieces such as reveal, glass card, magnetic button, marquee, back to top | `src/components/ui` |
| SVG graphics | Hand-built skyline, tower, orbit, map and icon set | `src/components/graphics` |
| Lib | All content (`data.ts`), motion values, GSAP setup, a class-name helper, a reduced motion hook | `src/lib` |
| Content types | TypeScript interfaces for content | `src/types/content.ts` |
| Test suite | Node tests for form logic, content, metadata and config files | `tests` |

## Level 2: page sections

```mermaid
flowchart TD
    Home["Home sections"]
    Services["Services sections"]
    About["About sections"]
    Contact["Contact sections"]
    Shared["Shared home sections"]
    Home --> Shared
    Services --> Shared
    Contact --> Lib2["Lib data"]
    Home --> Lib2
    Services --> Lib2
    About --> Lib2
```

The `Shared home sections` node stands for the CTA banner, which the services page also uses (`src/app/services/page.tsx`).

| Block | Responsibility | Source path |
|-------|----------------|-------------|
| Home sections | Hero, trust strip, stats scene, services rail, reasons, presence map, testimonials, CTA banner. The stats scene and services rail load with `next/dynamic`. | `src/components/sections/home` |
| Services sections | Services navigation and the detail list for each service | `src/components/sections/services` |
| About sections | Milestone timeline and a tilt card (responsibilities from file names, not read in full) | `src/components/sections/about` |
| Contact sections | Contact form with the reducer and validators, and contact details | `src/components/sections/contact` |
| Lib data | `siteConfig`, `navLinks`, `services`, `stats`, `whyUs`, `sectors`, `testimonials`, `milestones`, `propertyTypes` | `src/lib/data.ts` |

## Key modules

| Module | Purpose | Exports used elsewhere |
|--------|---------|------------------------|
| `src/lib/data.ts` | All site content | `siteConfig`, `navLinks`, `services`, `stats`, `propertyTypes` |
| `src/lib/gsap.ts` | Registers GSAP plugins once | `gsap`, `ScrollTrigger`, `useGSAP` |
| `src/lib/animations.ts` | Shared easing value | `EASE` |
| `src/lib/utils.ts` | Class-name helper | `cn` |
| `src/components/providers/SmoothScrollProvider.tsx` | One Lenis instance on the GSAP ticker | `SmoothScrollProvider`, `useLenis` |
| `src/components/sections/contact/ContactForm.tsx` | Form state, validators and view | `ContactForm`, `reducer`, `validateField`, `validateAll`, `initialState` |
