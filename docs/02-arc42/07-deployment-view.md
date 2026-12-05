# 7. Deployment view

The purpose of this section is to show where the site is built and served, and which settings it reads.

The diagram is in [C4 deployment view](../03-c4-model/05-deployment.md).

## Build and run

| Step | Command or file | Notes |
|------|-----------------|-------|
| Install | `npm ci` (CI) or `npm install` (local) | Uses `package-lock.json` |
| Develop | `npm run dev` | Runs `next dev --turbopack` on port 3000 |
| Build locally | `npm run build` | Runs `next build --turbopack` and writes the `out` folder |
| Start | `npm run start` | Runs `next start`. The export is served as files, so `npx serve out` (README) is the simpler preview. |
| Lint | `npm run lint` | Runs `eslint`. Not run by CI. |
| Test | `npm test` | Runs three Node test files. Not run by CI. |

No `Dockerfile`, compose file or hosting config for another platform exists in the repository.

## Deployment pipeline

```mermaid
flowchart TD
    Push["Push to main branch"]
    Build["Job build on ubuntu-latest"]
    Install["Setup Node 20 and npm ci"]
    Config["configure-pages step"]
    Export["npx next build writes out folder"]
    Nojekyll["Touch out dot nojekyll"]
    Upload["upload-pages-artifact from out"]
    Deploy["Job deploy with deploy-pages"]
    Site["GitHub Pages site"]
    Push --> Build
    Build --> Install
    Install --> Config
    Config --> Export
    Export --> Nojekyll
    Nojekyll --> Upload
    Upload --> Deploy
    Deploy --> Site
```

Source: `.github/workflows/deploy.yml`. The workflow also runs on `workflow_dispatch`. Its permissions are `contents: read`, `pages: write` and `id-token: write`. A concurrency group named `pages` stops overlapping deploys.

The CI build runs `npx next build`. The local `npm run build` adds `--turbopack`. The two commands differ (see [risks](11-risks-and-technical-debt.md), R-04).

## Configuration

| Environment variable | Set by | Used in | Purpose |
|----------------------|--------|---------|---------|
| `GITHUB_ACTIONS` | GitHub Actions | `next.config.ts` | Turns on the base path |
| `GITHUB_REPOSITORY` | GitHub Actions | `next.config.ts` | Gives the base path from the repository name |

The repository reads no other environment variables. No secret values are needed for the build. The `.gitignore` file has a heading for env files but no env-file rule (see [risks](11-risks-and-technical-debt.md), R-02).

## One-time setup

Repository Settings, then Pages, then Build and deployment, then Source set to GitHub Actions (`README.md`).

## Where it runs

| Environment | Base path | Served at |
|-------------|-----------|-----------|
| Local dev or local preview | none | the domain root |
| GitHub Pages | the repository name as a sub-path | the repository sub-path |

**Evidence:** `package.json`, `next.config.ts`, `.github/workflows/deploy.yml`, `.gitignore`, `README.md`
