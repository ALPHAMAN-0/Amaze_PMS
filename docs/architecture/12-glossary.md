# 12. Glossary

## Domain terms

| Term | Meaning in this repo |
|------|----------------------|
| Amaze PMS | The company and the site. Amaze Property Management Solutions. |
| Facility management | Running the daily operation of a building or campus. |
| In-house | Staff are the company's own employees, not subcontractors (README.md, `src/lib/data.ts`). |
| Sq ft | Square feet. The unit for the area of a property. |
| Security services | Guards, access control, CCTV and emergency drills. A service area. |
| Housekeeping | Cleaning programmes for buildings. A service area. |
| Technical (MEP) | Mechanical, electrical and plumbing work. A service area. |
| MEP | Mechanical, electrical and plumbing. |
| HVAC | Heating, ventilation and air conditioning. |
| AMC | Annual maintenance contract. |
| DG | Diesel generator. |
| UPS | Uninterruptible power supply. |
| STP and WTP | Sewage treatment plant and water treatment plant. |
| Landscaping | Horticulture, irrigation and planting. A service area. |
| IPM | Integrated pest management. |
| Pest control | Treatment for rodents, termites and insects. A service area. |
| Help desk | A ticketed desk for requests and complaints. A service area. |
| SLA | Service-level agreement. A target response time for requests. |
| SOP | Standard operating procedure. |
| EHS | Environment, health and safety audits. |
| MIS | Management information system report. |
| Parking management | Valet, marshals and access systems. A service area. |
| Quiet Precision | The name of the design system in the README. |
| Indian mobile number | Ten digits starting with 6 to 9, with an optional +91. |
| Action Group | The parent group named in the footer and the about milestones. |

## Technical terms

| Term | Meaning in this repo |
|------|----------------------|
| App Router | The Next.js routing model in `src/app`. |
| Server Component | A React component that runs at build time or on the server. Default for pages. |
| Client Component | A component that starts with `"use client"` and runs in the browser. |
| Static export | `output: "export"` in `next.config.ts`. Writes plain files to the out folder. |
| basePath | The URL prefix for the GitHub Pages site. Set from the repository name. |
| assetPrefix | The prefix for asset URLs. Set with the base path. |
| GitHub Pages | The static host used by the deploy workflow. |
| GSAP | GreenSock Animation Platform. The timeline and tween library. |
| ScrollTrigger | A GSAP plugin that ties animations to scroll position. |
| DrawSVG | A GSAP plugin that draws SVG strokes. |
| Lenis | A library for smooth scrolling. |
| Motion | The React animation library, imported from `motion/react`. |
| Ticker | The GSAP loop that calls its callbacks each frame. Lenis runs on it. |
| useReducer | A React hook for state changes through actions. The contact form uses it. |
| Reduced motion | A user setting that asks for less animation. Read with `prefers-reduced-motion`. |
| Tailwind CSS | A utility-first CSS framework. Version 4 is used. |
| Tokens | Named design values such as colours and spacing in the CSS. |
| JSON-LD | Structured data in a script tag. The root layout uses it for a local business. |
| Open Graph | Metadata for link previews on social media. |
| Sitemap | The list of pages for search engines. Built by `src/app/sitemap.ts`. |
| LCP | Largest Contentful Paint. A page speed measure. |
| ADR | Architecture decision record. See [the ADR index](../adr/README.md). |
| arc42 | The architecture documentation template used in this folder. |
| RTM | Requirements traceability matrix. See [the matrix](../requirements/traceability-matrix.md). |
| node:test | Node's built-in test runner. Used by the tests folder. |
