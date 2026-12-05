# Requirements Traceability Matrix

The requirements below come from the README, from the behaviour the code clearly implements, and from the non-functional settings visible in code and config. No separate requirements document exists in the repository. The matrix was traced against commit `636be3a` on 2026-12-06. Tests were read, not run.

**Status legend:** `Implemented` (code exists and does what the requirement says) · `Partial` (some of it exists) · `Not implemented` (stated but missing in code) · `Unverified` (code exists, but reading it cannot tell whether it works) · `Removed` (dropped, kept for history).

## Functional requirements

| ID | Requirement | Source | Design | Implementation | Verification | Status |
|----|-------------|--------|--------|----------------|--------------|--------|
| FR-01 | The home page shows a hero, a trust strip, stats, a services rail, reasons to choose the company, a presence map, testimonials and a call to action. | `README.md` | [§5](../02-arc42/05-building-block-view.md), [C4 L3](../03-c4-model/03-component.md) | `src/app/page.tsx`, `src/components/sections/home/Hero.tsx` | None (no automated test) | Implemented |
| FR-02 | The services page lists seven service areas. Each has a unique slug, a number and three chips. | Inferred from code | [§5](../02-arc42/05-building-block-view.md), [ADR-0003](../04-adr/0003-typed-content-module-without-cms.md) | `src/app/services/page.tsx`, `src/lib/data.ts` | `tests/site-content.test.mjs` | Implemented |
| FR-03 | Each service has a detail list of features. | Inferred from code | [§5](../02-arc42/05-building-block-view.md) | `src/components/sections/services/ServiceDetailList.tsx`, `src/lib/data.ts` | `tests/site-content.test.mjs` (data only, not the page) | Implemented |
| FR-04 | The about page shows company milestones as a timeline. | Inferred from code | [§5](../02-arc42/05-building-block-view.md) | `src/app/about/page.tsx`, `src/components/sections/about/MilestoneTimeline.tsx`, `src/lib/data.ts` | None (no automated test) | Implemented |
| FR-05 | The contact form requires a name, a work email, an Indian mobile number, a property type, an area and at least one service. The message is optional. | `README.md` | [§8](../02-arc42/08-crosscutting-concepts.md#validation), [ADR-0005](../04-adr/0005-hand-rolled-contact-form-state-machine.md) | `src/components/sections/contact/ContactForm.tsx` | `tests/contact-form.test.mjs` | Implemented |
| FR-06 | The contact form shows errors on blur and on submit. A failed submit focuses the first bad field. | `README.md` | [§6](../02-arc42/06-runtime-view.md#scenario-2-visitor-submits-the-contact-form), [ADR-0005](../04-adr/0005-hand-rolled-contact-form-state-machine.md) | `src/components/sections/contact/ContactForm.tsx` | `tests/contact-form.test.mjs` (blur and submit state; focus not tested) | Implemented |
| FR-07 | The contact form sends each request to a real endpoint. | `README.md` ("What I'd Do Next") | [§6](../02-arc42/06-runtime-view.md#scenario-2-visitor-submits-the-contact-form), [ADR-0005](../04-adr/0005-hand-rolled-contact-form-state-machine.md) | `src/components/sections/contact/ContactForm.tsx` (a timer stands in for the request) | None (no automated test) | Not implemented |
| FR-08 | The contact details show a phone number with a dial link, an email and an address. | Inferred from code | [§5](../02-arc42/05-building-block-view.md) | `src/components/sections/contact/ContactInfo.tsx`, `src/components/layout/Footer.tsx`, `src/lib/data.ts` | `tests/site-content.test.mjs` (dial link and email format) | Implemented |
| FR-09 | The header and the mobile menu link to Home, Services, About and Contact. | Inferred from code | [§5](../02-arc42/05-building-block-view.md) | `src/components/layout/Header.tsx`, `src/components/layout/MobileNav.tsx`, `src/lib/data.ts` | `tests/site-content.test.mjs` (internal link format only) | Implemented |
| FR-10 | The site publishes a sitemap of its four public pages and a robots file that allows crawling. | Inferred from code | [§8](../02-arc42/08-crosscutting-concepts.md#seo-and-metadata) | `src/app/sitemap.ts`, `src/app/robots.ts` | `tests/site-content.test.mjs` | Implemented |
| FR-11 | Each page sets its own metadata. The site adds Open Graph tags and a LocalBusiness JSON-LD block. | `README.md` | [§8](../02-arc42/08-crosscutting-concepts.md#seo-and-metadata) | `src/app/layout.tsx`, `src/app/services/page.tsx` | None (no automated test) | Implemented |
| FR-12 | Unknown addresses show a custom not-found page. | Inferred from code | [§8](../02-arc42/08-crosscutting-concepts.md#error-handling) | `src/app/not-found.tsx` | None (no automated test) | Implemented |
| FR-13 | The stats scene draws a blueprint tower and scrubs four counters with the scroll. | `README.md` | [§6](../02-arc42/06-runtime-view.md), [ADR-0004](../04-adr/0004-scroll-and-motion-animation-stack.md) | `src/components/sections/home/StatsScene.tsx`, `src/components/graphics/BlueprintTower.tsx` | None (no automated test) | Unverified |
| FR-14 | The services rail pins and scrolls sideways on desktop. Below the large breakpoint it is a snap carousel. | `README.md` | [§5](../02-arc42/05-building-block-view.md), [ADR-0004](../04-adr/0004-scroll-and-motion-animation-stack.md) | `src/components/sections/home/ServicesRail.tsx` | None (no automated test) | Unverified |
| FR-15 | A back-to-top button scrolls the page to the top. | Inferred from code | [§5](../02-arc42/05-building-block-view.md) | `src/components/ui/BackToTop.tsx` | None (no automated test) | Implemented |
| FR-16 | After a valid submit, the contact form shows a success panel with a button that resets the form. | `README.md` (SVG check-draw success state) | [§6](../02-arc42/06-runtime-view.md#scenario-2-visitor-submits-the-contact-form), [ADR-0005](../04-adr/0005-hand-rolled-contact-form-state-machine.md) | `src/components/sections/contact/ContactForm.tsx` | `tests/contact-form.test.mjs` (reducer transitions; the panel itself is not tested) | Implemented |
| FR-17 | The header is transparent at the top of the page and turns into a glass bar once the page is scrolled. | `README.md` ("scroll-aware glass") | [§5](../02-arc42/05-building-block-view.md) | `src/components/layout/Header.tsx` | None (no automated test) | Implemented |

## Non-functional requirements

| ID | Requirement | Source | Design | Implementation | Verification | Status |
|----|-------------|--------|--------|----------------|--------------|--------|
| NFR-01 | Reduced motion is honoured in JavaScript and in CSS. | `README.md` | [§8](../02-arc42/08-crosscutting-concepts.md#accessibility-and-motion), [§10 QS-03](../02-arc42/10-quality-requirements.md) | `src/components/providers/SmoothScrollProvider.tsx`, `src/components/sections/home/StatsScene.tsx`, `src/lib/hooks/usePrefersReducedMotion.ts`, `src/app/globals.css` | None (no automated test) | Unverified |
| NFR-02 | The contact form is accessible. Fields have labels, `aria-invalid`, `aria-describedby` and alert rows. | `README.md` | [§8](../02-arc42/08-crosscutting-concepts.md#accessibility-and-motion), [§10 QS-04](../02-arc42/10-quality-requirements.md) | `src/components/sections/contact/ContactForm.tsx` | None (no automated test) | Implemented |
| NFR-03 | The hero is server-rendered. The heavy scroll scenes load on demand. | `README.md` | [§6](../02-arc42/06-runtime-view.md), [§10 QS-01](../02-arc42/10-quality-requirements.md) | `src/app/page.tsx`, `src/components/sections/home/Hero.tsx` | None (no automated test) | Unverified |
| NFR-04 | The site builds as a static export. The base path comes from the repository name. A workflow deploys it to GitHub Pages. | `README.md` | [ADR-0002](../04-adr/0002-static-export-on-github-pages.md), [§7](../02-arc42/07-deployment-view.md) | `next.config.ts`, `.github/workflows/deploy.yml` | `tests/site-content.test.mjs` (base path cases) | Implemented |
| NFR-05 | Build config files are read as text and checked for hidden or injected code. The install does not run scripts. The `.gitignore` file ignores env files. | Inferred from code (test file header) | [§8](../02-arc42/08-crosscutting-concepts.md#security), [§10 QS-07](../02-arc42/10-quality-requirements.md) | `package.json`, `postcss.config.mjs`, `next.config.ts`, `eslint.config.mjs`, `.gitignore` | `tests/config-integrity.test.mjs` | Partial |
| NFR-06 | All copy and structured content lives in one typed module. | `README.md` | [ADR-0003](../04-adr/0003-typed-content-module-without-cms.md), [§5](../02-arc42/05-building-block-view.md) | `src/lib/data.ts`, `src/types/content.ts` | `tests/site-content.test.mjs` | Implemented |
| NFR-07 | The code is linted with ESLint and built with strict TypeScript settings. | Inferred from code | [§2](../02-arc42/02-architecture-constraints.md) | `eslint.config.mjs`, `tsconfig.json` | None (lint is run by hand, not by `npm test`) | Implemented |
| NFR-08 | Graphics are hand-built SVG and CSS. The site has no photo assets and no icon package. | `README.md` | [ADR-0006](../04-adr/0006-hand-built-svg-graphics.md), [§2](../02-arc42/02-architecture-constraints.md) | `src/components/graphics/` | None (no automated test) | Implemented |

## Coverage summary

| Measure | Count |
|---------|-------|
| Requirements | 25 (17 FR, 8 NFR) |
| With an automated test | 11 (8 FR, 3 NFR) |
| Implemented / Partial / Not implemented / Unverified / Removed | 19 / 1 / 1 / 4 / 0 |

## Gaps

- **No automated test:** FR-01, FR-04, FR-07, FR-11, FR-12, FR-13, FR-14, FR-15, FR-17, NFR-01, NFR-02, NFR-03, NFR-07, NFR-08.
- **Stated but not implemented:** FR-07. The README lists a real endpoint as a next step. The form uses a timer in its place.
- **Partial:** NFR-05. The `.gitignore` file has an "env files" heading but no env-file rule. The test in `tests/config-integrity.test.mjs` expects a rule, so it is expected to fail until the rule is added (inferred from reading the test; not run).
- **Unverified:** FR-13, FR-14 and NFR-01 depend on browser behaviour and timing. NFR-03 depends on the render output, which a static read cannot show.
- **Open check:** FR-10 and NFR-04. The site URL in `src/lib/data.ts` does not match the GitHub Pages address. Check the sitemap and canonical links after each deploy (see [arc42 §11](../02-arc42/11-risks-and-technical-debt.md), R-03).
- **CI:** the deploy workflow runs no test (see [arc42 §11](../02-arc42/11-risks-and-technical-debt.md), R-05), so the verification column is not a release gate.
