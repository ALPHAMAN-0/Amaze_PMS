# Requirements traceability matrix

Generated on 2026-12-05 from the code, the README and the tests in this repository. No requirements document exists in the repo. Most requirements are inferred from the code. Each row links the requirement to its design, its code and its tests.

## Sources and legend

**Sources**
- `README.md`: the stated goals and features.
- `Inferred from code`: the page, component or data exists, so the feature is treated as a requirement.

**Status**
- `Implemented`: the code for the requirement exists in the repository. Checked by reading the code. Tests were not run.
- `Partial`: the code exists, but part of the requirement is missing or not covered.
- `Not implemented`: the requirement is described in the repo, but the code does not do it.
- `Unverified`: the behaviour depends on a browser or on timing, so a static read cannot confirm it.

## Functional requirements

| ID | Requirement | Source | Design (arc42 / ADR) | Implementation | Verification | Status |
|----|-------------|--------|----------------------|----------------|--------------|--------|
| FR-01 | The home page shows a hero, a trust strip, stats, a services rail, reasons to choose the company, a presence map, testimonials and a call to action. | README.md | [§5](../architecture/05-building-block-view.md) | `src/app/page.tsx`, `src/components/sections/home/Hero.tsx` | None (no automated test) | Implemented |
| FR-02 | The services page lists seven service areas. Each has a unique slug, a number and three chips. | Inferred from code | [§5](../architecture/05-building-block-view.md), [ADR-0003](../adr/0003-typed-content-module-without-cms.md) | `src/app/services/page.tsx`, `src/lib/data.ts` | `tests/site-content.test.mjs` | Implemented |
| FR-03 | Each service has a detail list of features. | Inferred from code | [§5](../architecture/05-building-block-view.md) | `src/components/sections/services/ServiceDetailList.tsx`, `src/lib/data.ts` | `tests/site-content.test.mjs` (data only, not the page) | Implemented |
| FR-04 | The about page shows company milestones as a timeline. | Inferred from code | [§5](../architecture/05-building-block-view.md) | `src/app/about/page.tsx`, `src/components/sections/about/MilestoneTimeline.tsx`, `src/lib/data.ts` | None (no automated test) | Implemented |
| FR-05 | The contact form requires a name, a work email, an Indian mobile number, a property type, an area and at least one service. The message is optional. | README.md | [§8](../architecture/08-crosscutting-concepts.md), [ADR-0005](../adr/0005-hand-rolled-contact-form-state-machine.md) | `src/components/sections/contact/ContactForm.tsx` | `tests/contact-form.test.mjs` | Implemented |
| FR-06 | The contact form shows errors on blur and on submit. A failed submit focuses the first bad field. | README.md | [§6](../architecture/06-runtime-view.md), [ADR-0005](../adr/0005-hand-rolled-contact-form-state-machine.md) | `src/components/sections/contact/ContactForm.tsx` | `tests/contact-form.test.mjs` (blur and submit state; focus not tested) | Implemented |
| FR-07 | The contact form sends each request to a real endpoint. | README.md ("What I'd Do Next") | [§6](../architecture/06-runtime-view.md), [ADR-0005](../adr/0005-hand-rolled-contact-form-state-machine.md) | `src/components/sections/contact/ContactForm.tsx` (a timer stands in for the request) | None (no automated test) | Not implemented |
| FR-08 | The contact details show a phone number with a dial link, an email and an address. | Inferred from code | [§5](../architecture/05-building-block-view.md) | `src/components/sections/contact/ContactInfo.tsx`, `src/components/layout/Footer.tsx`, `src/lib/data.ts` | `tests/site-content.test.mjs` (dial link and email format) | Implemented |
| FR-09 | The header and the mobile menu link to Home, Services, About and Contact. | Inferred from code | [§5](../architecture/05-building-block-view.md) | `src/components/layout/Header.tsx`, `src/components/layout/MobileNav.tsx`, `src/lib/data.ts` | `tests/site-content.test.mjs` (internal link format only) | Implemented |
| FR-10 | The site publishes a sitemap of its four public pages and a robots file that allows crawling. | Inferred from code | [§8](../architecture/08-crosscutting-concepts.md) | `src/app/sitemap.ts`, `src/app/robots.ts` | `tests/site-content.test.mjs` | Implemented |
| FR-11 | Each page sets its own metadata. The site adds Open Graph tags and a LocalBusiness JSON-LD block. | README.md | [§8](../architecture/08-crosscutting-concepts.md) | `src/app/layout.tsx`, `src/app/services/page.tsx` | None (no automated test) | Implemented |
| FR-12 | Unknown addresses show a custom not-found page. | Inferred from code | [§8](../architecture/08-crosscutting-concepts.md) | `src/app/not-found.tsx` | None (no automated test) | Implemented |
| FR-13 | The stats scene draws a blueprint tower and scrubs four counters with the scroll. | README.md | [§6](../architecture/06-runtime-view.md), [ADR-0004](../adr/0004-scroll-and-motion-animation-stack.md) | `src/components/sections/home/StatsScene.tsx`, `src/components/graphics/BlueprintTower.tsx` | None (no automated test) | Unverified |
| FR-14 | The services rail pins and scrolls sideways on desktop. Below the large breakpoint it is a snap carousel. | README.md | [§5](../architecture/05-building-block-view.md), [ADR-0004](../adr/0004-scroll-and-motion-animation-stack.md) | `src/components/sections/home/ServicesRail.tsx` | None (no automated test) | Unverified |
| FR-15 | A back-to-top button scrolls the page to the top. | Inferred from code | [§5](../architecture/05-building-block-view.md) | `src/components/ui/BackToTop.tsx` | None (no automated test) | Implemented |

## Non-functional requirements

| ID | Requirement | Source | Design (arc42 / ADR) | Implementation | Verification | Status |
|----|-------------|--------|----------------------|----------------|--------------|--------|
| NFR-01 | Reduced motion is honoured in JavaScript and in CSS. | README.md | [§8](../architecture/08-crosscutting-concepts.md), [§10 QS-03](../architecture/10-quality-requirements.md) | `src/components/providers/SmoothScrollProvider.tsx`, `src/components/sections/home/StatsScene.tsx`, `src/lib/hooks/usePrefersReducedMotion.ts`, `src/app/globals.css` | None (no automated test) | Unverified |
| NFR-02 | The contact form is accessible. Fields have labels, `aria-invalid`, `aria-describedby` and alert rows. | README.md | [§8](../architecture/08-crosscutting-concepts.md), [§10 QS-04](../architecture/10-quality-requirements.md) | `src/components/sections/contact/ContactForm.tsx` | None (no automated test) | Implemented |
| NFR-03 | The hero is server-rendered. The heavy scroll scenes load on demand. | README.md | [§6](../architecture/06-runtime-view.md), [§10 QS-01](../architecture/10-quality-requirements.md) | `src/app/page.tsx`, `src/components/sections/home/Hero.tsx` | None (no automated test) | Unverified |
| NFR-04 | The site builds as a static export. The base path comes from the repository name. A workflow deploys it to GitHub Pages. | README.md | [ADR-0002](../adr/0002-static-export-on-github-pages.md), [§7](../architecture/07-deployment-view.md) | `next.config.ts`, `.github/workflows/deploy.yml` | `tests/site-content.test.mjs` (base path cases) | Implemented |
| NFR-05 | Build config files are read as text and checked for hidden or injected code. The install does not run scripts. The `.gitignore` file ignores env files. | Inferred from code (test file header) | [§8](../architecture/08-crosscutting-concepts.md), [§10 QS-07](../architecture/10-quality-requirements.md) | `package.json`, `postcss.config.mjs`, `next.config.ts`, `eslint.config.mjs`, `.gitignore` | `tests/config-integrity.test.mjs` | Partial (the `.env*` rule is missing from `.gitignore`, see [§11 R-02](../architecture/11-risks-and-technical-debt.md)) |
| NFR-06 | All copy and structured content lives in one typed module. | README.md | [ADR-0003](../adr/0003-typed-content-module-without-cms.md), [§5](../architecture/05-building-block-view.md) | `src/lib/data.ts`, `src/types/content.ts` | `tests/site-content.test.mjs` | Implemented |
| NFR-07 | The code is linted with ESLint and built with strict TypeScript settings. | Inferred from code | [§2](../architecture/02-architecture-constraints.md) | `eslint.config.mjs`, `tsconfig.json` | None (lint is run by hand, not by `npm test`) | Implemented |

## Coverage summary

| Measure | Count |
|---------|-------|
| Functional requirements (FR) | 15 |
| Non-functional requirements (NFR) | 7 |
| Total requirements | 22 |
| Requirements with an automated test | 10 (7 FR, 3 NFR) |
| Requirements without an automated test | 12 |
| Status Implemented | 16 |
| Status Partial | 1 (NFR-05) |
| Status Not implemented | 1 (FR-07) |
| Status Unverified | 4 (FR-13, FR-14, NFR-01, NFR-03) |

The test counts come from reading the test files. The tests were not run for this document.

## Gaps

### Requirements without an automated test
- FR-01, FR-04, FR-07, FR-11, FR-12, FR-13, FR-14, FR-15
- NFR-01, NFR-02, NFR-03, NFR-07

### Documented features missing from the code
- FR-07: the contact form does not send data. A timer stands in for the request. The README lists a real endpoint as a next step.

### Partial requirements
- NFR-05: the `.gitignore` file has no env-file rule. The test in `tests/config-integrity.test.mjs` expects one. The test is expected to fail until the rule is added. This was not run during this pass.

### Open checks
- FR-10 and NFR-04: the site URL in `src/lib/data.ts` does not match the GitHub Pages address. Check the sitemap and canonical links after each deploy. See [§11 R-03](../architecture/11-risks-and-technical-debt.md).
