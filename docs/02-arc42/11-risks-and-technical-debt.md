# 11. Risks and technical debt

The purpose of this section is to list the known risks and shortcuts, highest priority first. Each one comes from something seen in the code, the workflow, the README or the git history.

| ID | Risk or debt | Evidence | Impact | Suggested mitigation |
|----|--------------|----------|--------|----------------------|
| R-01 | Contact requests are lost. The form shows success but sends nothing. | `src/components/sections/contact/ContactForm.tsx` uses a 1400 ms timer. `README.md` lists "wire the contact form to a real endpoint" as a next step. | High: visitors believe their request was sent. | Add a route handler or a form service, and make the success step depend on its response. Record the choice in a new ADR. |
| R-02 | Env files are not ignored. | `.gitignore` has an empty "env files" heading and no rule under it. `tests/config-integrity.test.mjs` expects an env-file rule. | Medium: a real env file could be committed by mistake. | Add a rule that ignores `.env*` and keeps an example file tracked. Then run `npm test`. |
| R-03 | The site URL does not match the GitHub Pages address. | `siteConfig.url` in `src/lib/data.ts` is a Vercel-style host (`*.vercel.app`). The deploy workflow publishes to GitHub Pages under a base path. Used for `metadataBase`, canonical links and the sitemap. | Medium: canonical links and the sitemap may point to the wrong place. | Set the site URL per environment. Check the canonical links and the sitemap after each deploy. (inferred) |
| R-04 | Build commands differ between CI and local. | CI runs `npx next build` in `.github/workflows/deploy.yml`. `npm run build` runs `next build --turbopack`. | Low: the two builds may differ. | Use one command for both, or document the reason for the difference. |
| R-05 | The CI workflow does not run lint or tests. | `.github/workflows/deploy.yml` has only a build and a deploy job. `npm run lint` and `npm test` are not called. | Medium: a broken test or a tampered config reaches `main` and is deployed. | Add a job that runs `npm run lint` and `npm test` before the build. |
| R-06 | Motion and reduced motion have no browser tests. | No browser test tool is in `package.json`. `README.md` lists Playwright smoke tests as a next step. | Medium: scroll scenes can break without a signal. | Add a small browser test for the form and for reduced motion. |
| R-07 | Most pages and sections have no tests. | Only three test files exist. They cover the form logic, content and config. | Medium. | Add tests for the page sections, or a build check in CI. |
| R-08 | Business figures are static copy. | Figures such as the square footage, the staff count and the years of service are in `src/lib/data.ts`. The repo does not show their source. | Medium: wrong claims on a public site. | The site owner confirms each figure and quote before a change is published. |
| R-09 | Project notes may be out of date. | `CLAUDE.md` says no test script is defined, but `package.json` defines `npm test`. | Low: AI assistants may skip the tests. | Correct `CLAUDE.md`. This documentation set does not change it. |
| R-10 | Root notes are short stubs. | Files such as `App_Router.md` and `Lib.md` have a few lines each and link to other notes with wiki-style links. | Low. | Merge the useful parts into `ARCHITECTURE.md` or remove the stubs. This documentation set does not change them. |
| R-11 | Font files are fetched at build time. | `src/app/layout.tsx` loads four font families with the Google font loader that ships with Next.js. (inferred) | Medium: a build without network access may fail. | Check the build in an environment with network access. Keep the font files local if builds must run offline. |
| R-12 | Injected code was found in the branch history. | Commit `31be337` (2026-10-31) removed hidden code from `postcss.config.mjs`. Commit `d720545` (2026-11-01) removed an auto-run editor task, loader files and hooks from `package.json` and source files. The current tree has none of them. | High if it returns: build config runs on every install and build. | Keep the config-integrity test in CI (R-05). Review every change to config files. Check the history after any change of owner or account. |

## Technical debt summary

- The contact form is a stub (R-01).
- The env-file rule is missing (R-02).
- The site URL and the deployment target do not match (R-03).
- CI does not run the tests (R-05).
