# Amaze PMS: documentation

Amaze PMS is the public marketing website of a facility-management company in Hyderabad. It is a Next.js 15 (App Router) and React 19 app written in TypeScript. The build writes static files that GitHub Pages serves, so the site has no server code and no database.

## The five pillars

| # | Pillar | What it answers | Start here |
|---|--------|-----------------|------------|
| 1 | Docs as Code | How these docs are written, reviewed and kept current | [01-docs-as-code](01-docs-as-code/README.md) |
| 2 | arc42 | The whole architecture, in 12 standard sections | [02-arc42](02-arc42/README.md) |
| 3 | C4 model | Architecture diagrams: context → containers → components → code | [03-c4-model](03-c4-model/README.md) |
| 4 | ADR (MADR) | Why each significant technical decision was made | [04-adr](04-adr/README.md) |
| 5 | RTM | Requirement → design → code → test, and the gaps | [05-rtm](05-rtm/README.md) |

## Where to start

| You are… | Read |
|----------|------|
| New to the project | [arc42 §1 Introduction](02-arc42/01-introduction-and-goals.md), then [C4 Level 1](03-c4-model/01-system-context.md) and [Level 2](03-c4-model/02-container.md) |
| About to change the code | [Docs as Code guide](01-docs-as-code/README.md) and [ADR index](04-adr/README.md) |
| Reviewing or testing | [Traceability matrix](05-rtm/README.md) |
| Running or deploying it | [arc42 §7 Deployment view](02-arc42/07-deployment-view.md) |

## Other documentation

These files sit outside this folder. This documentation does not change them.

- [README.md](../README.md): project overview, setup commands and deploy steps.
- [ARCHITECTURE.md](../ARCHITECTURE.md): an older short directory map and entry points.
- [CLAUDE.md](../CLAUDE.md): notes for AI coding assistants. Some of its statements are out of date (see [arc42 §11](02-arc42/11-risks-and-technical-debt.md), R-09).
- Short note stubs at the repository root: `App_Router.md`, `Layout_Providers.md`, `Sections.md`, `UI_Components.md`, `Graphics.md`, `Lib.md`, `Types.md`. They link to each other with wiki-style links.
- `Instruction.md`: a prompt written for an AI tool, not project documentation.
- `AMAZE_PMS.pen`: a design file in a binary format. It was not read for these docs.

## Status

| Generated | Commit | Scope |
|-----------|--------|-------|
| 2026-12-06 | `636be3a` | Whole repository. The 2026-12-05 docs were migrated to the five pillars and checked against the code. |
