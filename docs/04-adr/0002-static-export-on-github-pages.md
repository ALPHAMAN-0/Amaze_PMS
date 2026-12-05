---
status: accepted
date: 2026-07-31
decision-makers: project maintainers
---

# Build a static export and host it on GitHub Pages

## Context and Problem Statement

The site is a marketing site with fixed content. It has no database and no login. Which kind of runtime and host should it use?

## Decision Drivers

* The content changes rarely and has no per-user data.
* No server feature is used: the repository has no route handlers and no `src/app/api` folder.
* The site must work with a repository sub-path on GitHub Pages.

## Considered Options

* Build a static export and host it on GitHub Pages
* Run a Node server with `next start`
* Host on Vercel with the default Next.js runtime

## Decision Outcome

Chosen option: "Build a static export and host it on GitHub Pages", because the site needs no server, the deploy workflow already targets GitHub Pages, and the output is plain files.

### Consequences

* Good, because there is no server to run. Any static host can serve the site.
* Good, because the build output is a folder of files that can be previewed with `npx serve out`, as the README describes.
* Bad, because there is no server code. A feature that needs a backend needs a new host or a third-party service.
* Bad, because `basePath` and `assetPrefix` must follow the repository name. `next.config.ts` reads `GITHUB_REPOSITORY` and `GITHUB_ACTIONS` for this.
* Bad, because the `siteConfig.url` value in `src/lib/data.ts` points to a different host than the GitHub Pages address, so canonical links and the sitemap may point to the wrong place (see [arc42 §11](../02-arc42/11-risks-and-technical-debt.md), R-03).

### Confirmation

`next.config.ts` sets `output: "export"`, and `.github/workflows/deploy.yml` uploads the `out` folder to GitHub Pages. No file under `src/app/api` exists, and no route handler is found (checked by reading the file list).

## Pros and Cons of the Options

### Run a Node server with `next start`

* Good, because route handlers and server-side code are available.
* Good, because image optimisation works.
* Bad, because it needs a server host and its cost and upkeep.
* Bad, because no server feature is used today (inferred).

### Host on Vercel with the default Next.js runtime

* Good, because it needs no extra configuration for Next.js.
* Good, because `siteConfig.url` in `src/lib/data.ts` already uses a Vercel-style host.
* Bad, because the deploy workflow in this repository targets GitHub Pages, not Vercel.
* Neutral, because the reason for choosing GitHub Pages is not written in the repository (inferred: the workflow was the deciding factor).

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence: `next.config.ts`, `.github/workflows/deploy.yml`, `README.md`, `src/lib/data.ts`. The earliest git evidence is the files were first added on 2026-07-31. The original reasoning was not recorded; points marked (inferred) are reconstructed.
