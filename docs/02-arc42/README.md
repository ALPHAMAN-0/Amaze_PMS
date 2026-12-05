# Architecture (arc42)

This folder holds the architecture of Amaze PMS in the arc42 structure, with one file per section. Generated on 2026-12-06 from the code in this repository.

Amaze PMS is a static marketing site for a facility-management company. It is built with Next.js 15 (App Router), React 19 and TypeScript. The build writes static files that GitHub Pages serves. Animation uses GSAP, Lenis and Motion. All copy is in one typed content module. The contact form validates input but does not send it anywhere yet.

## Sections

| § | Section | Summary |
|---|---------|---------|
| 1 | [Introduction and goals](01-introduction-and-goals.md) | What the site does, its key features, five quality goals and the stakeholder roles |
| 2 | [Architecture constraints](02-architecture-constraints.md) | Framework and runtime versions, static export, GitHub Pages hosting, and the coding conventions |
| 3 | [Context and scope](03-context-and-scope.md) | Visitors, mail and phone links, and the GitHub build and deploy path; no back office |
| 4 | [Solution strategy](04-solution-strategy.md) | The technology choices and how each quality goal is met, with links to the ADRs |
| 5 | [Building block view](05-building-block-view.md) | The source folders and their responsibilities, with the main modules |
| 6 | [Runtime view](06-runtime-view.md) | Three browser scenarios: home page load, contact form submit, reduced motion |
| 7 | [Deployment view](07-deployment-view.md) | Build and run commands, the GitHub Actions pipeline, and the two environment variables it reads |
| 8 | [Crosscutting concepts](08-crosscutting-concepts.md) | Validation, error handling, accessibility, metadata and security measures |
| 9 | [Architecture decisions](09-architecture-decisions.md) | The table of all ADRs |
| 10 | [Quality requirements](10-quality-requirements.md) | Quality tree and seven measurable scenarios, most not yet measured |
| 11 | [Risks and technical debt](11-risks-and-technical-debt.md) | Twelve risks, including the stub contact form and the injected-code history |
| 12 | [Glossary](12-glossary.md) | Domain terms (facility management, service areas) and technical terms |

## Quick tour

Read §1 for the goals, §3 and §4 for the context and the big choices, and §5 for the code layout. The diagrams are in [03-c4-model](../03-c4-model/README.md).

Related: [docs index](../README.md), [ADRs](../04-adr/README.md), [traceability matrix](../05-rtm/README.md).

**Evidence:** `README.md`, `ARCHITECTURE.md`, `package.json`, `next.config.ts`, `.github/workflows/deploy.yml`, `src/app/`, `src/components/`, `src/lib/`
