# C4 Level 3: Component, inside the Static Site

This diagram zooms into the Static Site container. It is for developers. The Deploy Workflow has no meaningful internal structure (one workflow file with two jobs), so it has no component diagram of its own.

## Static Site (container)

```mermaid
flowchart TB
    visitor(["<b>Visitor</b><br/>[Person]"])
    subgraph siteBoundary ["Static Site [Container: Next.js 15 static export]"]
        appRouter["<b>App Router</b><br/>[Component: Next.js App Router]<br/>Routes, metadata, sitemap, robots and 404 page"]
        layout["<b>Layout and Providers</b><br/>[Component: React]<br/>Root layout, fonts, JSON-LD, header, footer and smooth scroll"]
        sections["<b>Page Sections</b><br/>[Component: React]<br/>One component per visible section of each page"]
        contact["<b>Contact Form</b><br/>[Component: React reducer]<br/>Form state, validators and the success state"]
        ui["<b>UI Primitives</b><br/>[Component: React]<br/>Reveal, glass card, magnetic button, marquee, back to top"]
        graphics["<b>SVG Graphics</b><br/>[Component: SVG in React]<br/>Skyline, tower, orbit, map and the icon set"]
        content["<b>Content Module</b><br/>[Component: TypeScript]<br/>All copy and structured content, typed"]
        anim["<b>Animation Helpers</b><br/>[Component: GSAP and Motion]<br/>GSAP setup, shared easing and the reduced motion hook"]
    end

    visitor -->|"Requests pages through<br/>[HTTPS]"| appRouter
    appRouter -->|"Wraps pages in"| layout
    appRouter -->|"Renders"| sections
    sections -->|"Renders the form in"| contact
    sections -->|"Draws with"| graphics
    sections -->|"Uses"| ui
    sections -->|"Reads copy from"| content
    layout -->|"Reads site settings from"| content
    layout -->|"Uses"| ui
    ui -->|"Reads shared easing from"| anim
    sections -->|"Animates with"| anim
    contact -->|"Validates with its own rules, no network call"| contact

    classDef c4person fill:#08427b,stroke:#052e56,color:#ffffff
    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef c4component fill:#85bbf0,stroke:#5d82a8,color:#000000
    class visitor c4person
    class appRouter,layout,sections,contact,ui,graphics,content,anim c4component
    style siteBoundary fill:none,stroke:#444444,stroke-dasharray:5 5
```

### Elements

| Element | Type | Technology | Responsibility | Source path |
|---------|------|------------|----------------|-------------|
| App Router | Component | Next.js App Router | Routes, metadata, sitemap, robots and the 404 page | `src/app` |
| Layout and Providers | Component | React | Root layout with fonts and JSON-LD, header, footer and the smooth scroll provider | `src/app/layout.tsx`, `src/components/layout`, `src/components/providers` |
| Page Sections | Component | React | Home, services, about and contact sections | `src/components/sections` |
| Contact Form | Component | React `useReducer` | Form state, validators and the success state | `src/components/sections/contact/ContactForm.tsx` |
| UI Primitives | Component | React | Reusable UI pieces | `src/components/ui` |
| SVG Graphics | Component | SVG in React | Hand-built graphics and icons | `src/components/graphics` |
| Content Module | Component | TypeScript | All copy and structured content | `src/lib/data.ts`, `src/types/content.ts` |
| Animation Helpers | Component | GSAP, Motion | GSAP plugin registration, shared easing, reduced motion hook | `src/lib/gsap.ts`, `src/lib/animations.ts`, `src/lib/hooks/usePrefersReducedMotion.ts` |

### Relationships

| From | To | Description | Protocol / technology |
|------|----|-------------|-----------------------|
| Visitor | App Router | Requests pages | HTTPS |
| App Router | Layout and Providers | Wraps every page | React tree |
| App Router | Page Sections | Renders the page sections | React import |
| Page Sections | Contact Form | Renders the form on the contact page | React import |
| Page Sections | SVG Graphics | Draws the graphics | React import |
| Page Sections | UI Primitives | Uses shared pieces | React import |
| Page Sections | Content Module | Reads copy | Import of `src/lib/data.ts` |
| Layout and Providers | Content Module | Reads site settings for metadata and JSON-LD | Import of `siteConfig` |
| UI Primitives | Animation Helpers | Reads shared easing and the reduced motion hook | Import |
| Page Sections | Animation Helpers | Animates with GSAP and Motion | Import |

The contact form makes no network call. Its validators run in the browser.

**Evidence:** `src/app/`, `src/components/sections/`, `src/components/layout/`, `src/components/providers/`, `src/components/ui/`, `src/components/graphics/`, `src/lib/`, `src/types/content.ts`

## Other containers

No component diagram for Deploy Workflow: one workflow file with a build job and a deploy job.
