# 2. Architecture constraints

The purpose of this section is to list the limits that the technology, the organisation and the team's conventions put on the design.

## Technical constraints

| Constraint | Detail | Source |
|------------|--------|--------|
| Framework | Next.js 15.5.27 with the App Router, React 19.1.0 | `package.json` |
| Language | TypeScript 5, `strict` mode on | `package.json`, `tsconfig.json` |
| Static output | `output: "export"`. No server runtime at run time. | `next.config.ts` |
| Hosting | GitHub Pages, deployed from GitHub Actions | `.github/workflows/deploy.yml` |
| Node version | Node 20 or later locally (README), Node 20 in CI | `README.md`, `.github/workflows/deploy.yml` |
| Package manager | npm. A `package-lock.json` is present. | `package-lock.json`, `CLAUDE.md` |
| Images | Not optimised. `images.unoptimized` is true because the host is static. | `next.config.ts` |
| URLs | Trailing slashes on. Base path set from the repository name when the build runs on GitHub Actions. | `next.config.ts` |
| Styling | Tailwind CSS v4 through the PostCSS plugin | `postcss.config.mjs`, `package.json` |
| Animation | GSAP 3.15 with ScrollTrigger and DrawSVG, Lenis 1.3, Motion 12 | `package.json`, `src/lib/gsap.ts` |
| Tests | Node built-in test runner (`node:test`). No browser test tool is installed. | `package.json`, `tests/` |

## Organisational constraints

| Constraint | Detail | Source |
|------------|--------|--------|
| Hiring assignment | The README says the project was built as a hiring assignment. | `README.md` |
| Content facts | The README says the business facts are real and the copy is original. | `README.md` |
| No photo assets | Graphics are hand-built. | `README.md` |
| No icon library | Icons are drawn in code. | `README.md`, `package.json` |

## Conventions

| Convention | Detail | Source |
|------------|--------|--------|
| Server Components first | Page and layout files are Server Components. Client code is limited to animation and form leaves. | `README.md`, `src/app/page.tsx` |
| Client marker | Client files start with `"use client"`. | `src/components/sections/contact/ContactForm.tsx`, `src/components/providers/SmoothScrollProvider.tsx` |
| Data-driven content | Components render data from `src/lib/data.ts`. | `README.md` |
| Path alias | `@/` points to `src/`. | `tsconfig.json` |
| Section folders | One folder per route under `src/components/sections/`. | `ARCHITECTURE.md` |
| Lint | ESLint with the Next.js core web vitals and TypeScript rules. | `eslint.config.mjs` |

## Not applicable

Not applicable: no legal or regulatory constraints are written in the repository. The site makes marketing claims. The site owner checks them.

**Evidence:** `package.json`, `next.config.ts`, `tsconfig.json`, `postcss.config.mjs`, `eslint.config.mjs`, `.github/workflows/deploy.yml`, `README.md`, `src/app/page.tsx`
