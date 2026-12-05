# ADR-0002: Build a static export and host it on GitHub Pages

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown.

## Context
The site is a marketing site with fixed content. It has no database and no login. The repository has no route handlers and no `src/app/api` folder. The deploy workflow `.github/workflows/deploy.yml` runs on every push to `main`. The README says the site is served from GitHub Pages at a repository sub-path.

## Decision
We use the Next.js App Router with `output: "export"` in `next.config.ts`. The build writes plain files to the out folder. A GitHub Actions workflow uploads that folder to GitHub Pages. Image optimisation is off (`images.unoptimized` is true) because a static host has no image server.

## Alternatives Considered
### Alternative 1: Run a Node server with `next start`
- **Pros**: Route handlers and server-side code are available. Image optimisation works.
- **Cons**: Needs a server host and its cost and upkeep.
- **Why not**: No server feature is used. The contact form has no endpoint yet (inferred).

### Alternative 2: Host on Vercel with the default Next.js runtime
- **Pros**: Zero config for Next.js. The `siteConfig.url` in `src/lib/data.ts` already uses a Vercel-style host.
- **Cons**: The deploy workflow in this repo targets GitHub Pages, not Vercel.
- **Why not**: The repo chose GitHub Pages for its workflow. The reason is not written in the repo (inferred).

## Consequences
### Positive
- No server to run. The site can be served by any static host.
- The build output is a folder of files that can be previewed with `npx serve out`, as the README describes.

### Negative
- No server code. Any feature that needs a backend needs a new host or a third-party service.
- `basePath` and `assetPrefix` must follow the repository name. `next.config.ts` reads `GITHUB_REPOSITORY` and `GITHUB_ACTIONS` for this.

### Risks
- The `siteConfig.url` value points to a different host than the GitHub Pages address. Canonical links and the sitemap may point to the wrong place. See [risks](../architecture/11-risks-and-technical-debt.md).
