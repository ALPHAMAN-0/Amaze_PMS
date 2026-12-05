# 1. Introduction and goals

## Purpose
Amaze PMS is a public website for Amaze Property Management Solutions. The company provides in-house facility management in Hyderabad, India. The site presents its seven service areas and its history. It also offers a contact form for a free site assessment. The README says the site is a premium rebuild of the company's marketing site, built as a hiring assignment.

## Key features
- Home page with a hero, trust strip, a scroll-linked stats scene, a horizontal services rail, reasons to choose the company, a presence map, testimonials and a call-to-action. Source: `src/app/page.tsx`.
- Services page with an orbit graphic, a navigation list and a detail list for each service. Source: `src/app/services/page.tsx`.
- About page with a milestone timeline. Source: `src/app/about/page.tsx`.
- Contact page with a validated form and contact details. Source: `src/app/contact/page.tsx`.
- Responsive header, mobile menu and footer. Source: `src/components/layout/`.
- Search engine files (sitemap and robots) and page metadata. Source: `src/app/sitemap.ts`, `src/app/robots.ts`, `src/app/layout.tsx`.

## Top quality goals
1. **Visual polish with fast first paint.** The hero headline is in the server HTML. Heavy scroll scenes load later (see [quality requirements](10-quality-requirements.md)).
2. **Respect reduced motion.** Motion is turned off or set to end states when the visitor asks for it.
3. **Easy content edits.** Copy lives in one typed module. A developer can change it without touching components.
4. **Simple hosting.** The site is static files. No server is needed.
5. **Accessible forms.** Labels, error messages and focus handling follow the README rules.

## Stakeholders

| Role | Interest | Source |
|------|----------|--------|
| Site visitors (prospective clients and residents) | Find services and request an assessment | Inferred from the site copy |
| The company (Amaze PMS) | Accurate content and a working contact route | README.md |
| Repository maintainers | Clear code, tests and deploy | README.md, CLAUDE.md |
| Hiring reviewers | Quality of the rebuild | README.md (Built as a hiring assignment) |
