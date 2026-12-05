# 1. Introduction and goals

The purpose of this section is to state what the site does, who uses it and which qualities matter most.

## Purpose

Amaze PMS is a public marketing website for Amaze Property Management Solutions. The company provides in-house facility management in Hyderabad, India. The site presents its seven service areas, its history and its contact details. It also has a contact form for a free site assessment. The README says the site is a premium rebuild of the company's marketing site, built as a hiring assignment.

## Requirements overview

- Home page with a hero, a trust strip, a scroll-linked stats scene, a horizontal services rail, reasons to choose the company, a presence map, testimonials and a call to action.
- Services page with an orbit graphic, a navigation list and a detail list for each service.
- About page with a milestone timeline.
- Contact page with a validated form and contact details. The form does not send data yet.
- Header, mobile menu and footer on every page.
- Sitemap, robots file and per-page metadata for search engines.

The full list with IDs, sources and test links is in the [RTM](../05-rtm/README.md).

**Evidence:** `src/app/page.tsx`, `src/app/services/page.tsx`, `src/app/about/page.tsx`, `src/app/contact/page.tsx`, `src/components/layout/`, `src/app/sitemap.ts`, `src/app/robots.ts`, `src/app/layout.tsx`, `README.md`

## Quality goals

| Priority | Quality goal (ISO 25010) | Motivation | Requirement |
|----------|--------------------------|------------|-------------|
| 1 | Performance efficiency: fast first paint | The hero headline is in the server HTML, and the heavy scroll scenes load on demand. The motivation is stated in the README (inferred for the priority order). | NFR-03 ([RTM](../05-rtm/README.md#non-functional-requirements)) |
| 2 | Usability: respect reduced motion and accessible forms | Motion is turned off or set to end states when the visitor asks for it. The form labels and error messages follow the README rules. | NFR-01, NFR-02 ([RTM](../05-rtm/README.md#non-functional-requirements)) |
| 3 | Maintainability: easy content edits | Copy lives in one typed module, and components render the data they receive (inferred from the README). | NFR-06, NFR-07 ([RTM](../05-rtm/README.md#non-functional-requirements)) |
| 4 | Portability: static hosting | The site is static files, so any static host can serve it. The workflow publishes to GitHub Pages. | NFR-04 ([RTM](../05-rtm/README.md#non-functional-requirements)) |
| 5 | Security: no server code, and build config files are checked | There are no route handlers and no user input leaves the browser. A test reads the build config files as text. | NFR-05 ([RTM](../05-rtm/README.md#non-functional-requirements)) |

## Stakeholders

| Role | Expectation |
|------|-------------|
| Site visitor (prospective client or resident) | Finds the services and can ask for an assessment |
| Site owner (the company) | Accurate content and a working contact route |
| Maintainer (developer) | Clear code, tests and a repeatable deploy |
| Reviewer (hiring assignment) | Quality of the rebuild |

**Evidence:** `README.md`, `CLAUDE.md`, `src/lib/data.ts`, `package.json`
