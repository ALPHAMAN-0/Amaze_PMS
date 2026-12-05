---
status: accepted
date: 2026-07-31
decision-makers: project maintainers
---

# Use the Next.js App Router with Server Components by default

## Context and Problem Statement

The site is built with React and needs routes, metadata, a sitemap and a static build. Which framework and rendering model should the code use? Most of the page is static, and only the animation and form parts need the browser.

## Decision Drivers

* Pages must be rendered to HTML at build time, so the hero shows before scripts run.
* Browser JavaScript should be limited to the parts that need it.
* Route-level metadata and a sitemap should come from the framework.

## Considered Options

* Next.js with the App Router, Server Components by default
* Next.js with the Pages Router (inferred)
* A client-only React single-page app (inferred)

## Decision Outcome

Chosen option: "Next.js with the App Router, Server Components by default", because it renders the pages to static HTML, keeps client code in leaf components, and provides metadata routes for the sitemap and robots file.

### Consequences

* Good, because every `page.tsx` and `layout.tsx` is a Server Component, and `'use client'` is limited to the animation and form leaves (`src/app/page.tsx`, `src/components/sections/contact/ContactForm.tsx`).
* Good, because the two GSAP scenes are split out with `next/dynamic`, and the server-rendered hero stays in the first HTML response.
* Good, because `src/app/sitemap.ts` and `src/app/robots.ts` generate the metadata files.
* Bad, because the framework must be upgraded with care. The repository updated Next.js to 15.5.27 and patched transitive advisories on 2026-10-07 (`2914bfc`).
* Bad, because the App Router needs a clear boundary between server and client code, which new contributors must learn.

### Confirmation

`package.json` pins `next` at 15.5.27. `src/app/page.tsx` uses `next/dynamic` for the two scenes. Client files start with `"use client"`, as the arc42 §2 conventions state. A new `"use client"` in a page or layout file should fail review.

## Pros and Cons of the Options

### Next.js with the Pages Router (inferred)

* Good, because it is the older model and has many examples.
* Bad, because the repository uses the App Router features (`src/app`, metadata routes) (inferred).

### A client-only React single-page app (inferred)

* Good, because it is simple to set up.
* Bad, because the hero and the metadata would wait for JavaScript, and the sitemap would need another tool.

## More Information

Backfilled on 2026-12-06 from the code. Evidence: `package.json`, `next.config.ts`, `src/app/layout.tsx`, `src/app/page.tsx`, `src/app/sitemap.ts`, `src/app/robots.ts`. The earliest git evidence is 2026-07-31, when `package.json` and the App Router pages were first added. The original reasoning was not recorded; points marked (inferred) are reconstructed. Related: [ADR-0002](0002-static-export-on-github-pages.md).
