# 12. Glossary

The purpose of this section is to define the terms used in the code and in these docs.

## Domain terms

| Term | Definition |
|------|------------|
| ACTION GROUP | The parent group named in the footer and in the company history (`src/components/layout/Footer.tsx`, `src/lib/data.ts`). |
| AMC | Annual maintenance contract. Used in the service copy (`src/lib/data.ts`). |
| Amaze PMS | The company and the site: Amaze Property Management Solutions. |
| DG | Diesel generator. |
| EHS | Environment, health and safety audits. |
| Facility management | Running the daily operation of a building or campus. |
| HVAC | Heating, ventilation and air conditioning. |
| In-house | Staff are the company's own employees, not subcontractors (`README.md`, `src/lib/data.ts`). |
| Indian mobile number | Ten digits starting with 6 to 9, with an optional `+91`. |
| IPM | Integrated pest management. |
| MEP | Mechanical, electrical and plumbing. |
| MIS | Management information system report. |
| Quiet Precision | The name of the design system in `README.md`. |
| SLA | Service-level agreement. A target response time for requests. |
| SOP | Standard operating procedure. |
| Sq. ft. | Square feet. The unit for the area of a property. |
| STP and WTP | Sewage treatment plant and water treatment plant. |
| UPS | Uninterruptible power supply. |

## Technical terms

| Term | Definition |
|------|------------|
| App Router | The Next.js routing model in `src/app`. |
| assetPrefix | The prefix for asset URLs. Set with the base path in `next.config.ts`. |
| basePath | The URL prefix for the GitHub Pages site. Set from the repository name. |
| Client Component | A component that starts with `"use client"` and runs in the browser. |
| GitHub Pages | The static host used by the deploy workflow. |
| GSAP | GreenSock Animation Platform. The timeline and tween library. |
| JSON-LD | Structured data in a script tag. The root layout uses it for a local business. |
| LCP | Largest Contentful Paint. A page speed measure. `README.md` describes an LCP-safe hero. |
| Lenis | A library for smooth scrolling. |
| Motion | The React animation library, imported from `motion/react`. |
| Open Graph | Metadata for link previews on social media. |
| Reduced motion | A user setting that asks for less animation. Read with `prefers-reduced-motion`. |
| ScrollTrigger | A GSAP plugin that ties animations to scroll position. |
| Server Component | A React component that runs at build time or on the server. Default for pages. |
| Sitemap | The list of pages for search engines. Built by `src/app/sitemap.ts`. |
| Static export | `output: "export"` in `next.config.ts`. Writes plain files to the `out` folder. |
| Tailwind CSS | A utility-first CSS framework. Version 4 is used. |
| Ticker | The GSAP loop that calls its callbacks each frame. Lenis runs on it. |
| Tokens | Named design values such as colours and spacing in `src/app/globals.css`. |
| useReducer | A React hook for state changes through actions. The contact form uses it. |
| ADR | Architecture decision record. See [the ADR index](../04-adr/README.md). |
| arc42 | The architecture documentation template used in this folder. |
| C4 | The C4 model for architecture diagrams. See [the C4 index](../03-c4-model/README.md). |
| MADR | Markdown Architectural Decision Records, the ADR format used here. |
| RTM | Requirements traceability matrix. See [the matrix](../05-rtm/README.md). |
| node:test | Node's built-in test runner. Used by the tests folder. |
