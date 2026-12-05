# 3. Context and scope

The purpose of this section is to show who uses the system and which external systems it touches.

## Business context

The diagram is in [C4 Level 1: System Context](../03-c4-model/01-system-context.md).

| Partner | Input to the system | Output from the system |
|---------|---------------------|------------------------|
| Visitor | Browsing and form input | Rendered pages, validation messages, success message |
| Mail client | Receives `mailto:` links from the header menu, footer and contact details | None. The site does not send mail. |
| Phone dialler | Receives a `tel:` link built from the phone number in `siteConfig` | None |

The contact form does not send data. No external service receives visitor input at this time. See [ADR-0005](../04-adr/0005-hand-rolled-contact-form-state-machine.md).

## Technical context

| Channel | Protocol or tool | Notes |
|---------|------------------|-------|
| Developer to repository | git push to `main` | The owner commits straight to `main` (`README.md`). |
| Repository to CI | GitHub Actions, on push to `main` or by hand | `.github/workflows/deploy.yml` |
| CI to hosting | `actions/upload-pages-artifact` and `actions/deploy-pages` | Uploads the `out` folder |
| Build to fonts | `next/font/google` | Four font families are declared in `src/app/layout.tsx`. The font files are fetched at build time (inferred from the `next/font` usage). |
| Browser to host | HTTPS | Static files and assets |

Environment variables read at build time: `GITHUB_ACTIONS` and `GITHUB_REPOSITORY` (names only; set by GitHub Actions).

## Scope

In scope: the public site, its build, and its deploy. Out of scope: any back office, booking or payment flow. None exists in the repository.

**Evidence:** `src/app/contact/page.tsx`, `src/components/sections/contact/ContactForm.tsx`, `src/components/sections/contact/ContactInfo.tsx`, `src/components/layout/Footer.tsx`, `src/components/layout/MobileNav.tsx`, `src/lib/data.ts`, `src/app/layout.tsx`, `next.config.ts`, `.github/workflows/deploy.yml`
