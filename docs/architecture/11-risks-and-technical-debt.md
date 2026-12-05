# 11. Risks and technical debt

Each risk comes from something seen in the code or the README. The mitigation is a suggestion for the maintainers.

| ID | Risk or debt | Evidence | Suggested mitigation |
|----|--------------|----------|----------------------|
| R-01 | Contact requests are lost. The form shows success but sends nothing. | `src/components/sections/contact/ContactForm.tsx` uses a 1400 ms timer. README.md lists "wire the contact form to a real endpoint" as a next step. | Add a route handler or a form service, and change the success step to depend on its response. Record the choice in a new ADR. |
| R-02 | Env files could be committed. The test expects an env-file rule, but the file does not have one. | `.gitignore` has an empty "env files" heading. `tests/config-integrity.test.mjs` asserts that an env-file rule is listed. | Add a rule that ignores env files and keeps the example file tracked. Then check the test result. (Not run during this documentation pass.) |
| R-03 | Canonical URLs and sitemap may point to the wrong host. | `siteConfig.url` in `src/lib/data.ts` is a Vercel-style host. The deploy workflow publishes to GitHub Pages under a base path. | Set the site URL per environment. Check the canonical links and the sitemap after deploy. (inferred) |
| R-04 | Build commands differ between CI and local. | CI runs `npx next build` in `.github/workflows/deploy.yml`. `npm run build` runs `next build --turbopack`. | Pick one command for both, or document the reason for the difference. |
| R-05 | Motion and reduced motion have no browser tests. | No browser test tool is in `package.json`. README.md lists Playwright smoke tests as a next step. | Add a small browser test for the form and for reduced motion. |
| R-06 | Most pages and sections have no tests. | Only three test files exist. They cover the form logic, content and config. | Add tests for the page sections, or a build check in CI. |
| R-07 | Claims about the business are static copy. | Figures such as the square footage and staff count, and the testimonials, are in `src/lib/data.ts`. The repo does not show their source. | Owners confirm each figure and quote before a change is published. |
| R-08 | Root notes are short stubs. | Files such as `App_Router.md` and `Lib.md` have 7 lines each and link to other notes with wikilinks. | Merge the useful parts into `ARCHITECTURE.md` or remove the stubs. This documentation set does not change them. |
| R-09 | Project notes may be out of date. | `CLAUDE.md` says no test script is defined. `package.json` defines `npm test`. | Correct `CLAUDE.md`. This documentation set does not change it. |
| R-10 | Font download at build time needs network access. | `src/app/layout.tsx` uses `next/font/google` for four families. (inferred) | Check the build in an environment with network access. Keep the font files local if builds must run offline. |

## Technical debt summary
- The contact form is a stub (R-01).
- The env file rule is missing (R-02).
- The site URL and the deployment target do not match (R-03).
