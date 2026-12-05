# 10. Quality requirements

The purpose of this section is to make the quality goals from §1 testable. Each scenario names the requirement it supports in the [RTM](../05-rtm/README.md).

## Quality tree

```mermaid
flowchart LR
    Quality["Quality"]
    Quality --> Perf["Performance efficiency"]
    Quality --> Usab["Usability (accessibility)"]
    Quality --> Maint["Maintainability"]
    Quality --> Port["Portability"]
    Quality --> Secure["Security"]
    Perf --> QS01["QS-01, QS-02"]
    Usab --> QS03["QS-03, QS-04"]
    Maint --> QS05["QS-05"]
    Port --> QS06["QS-06"]
    Secure --> QS07["QS-07"]
```

## Quality scenarios

Each scenario runs as: source → stimulus → response. A measure is written only where the repo states one.

| ID | Quality | Scenario | Measure | Related requirement |
|----|---------|----------|---------|---------------------|
| QS-01 | Performance efficiency | A visitor opens the home page. The hero headline appears in the first HTML response. | Target not defined. Not measured (Unverified). | NFR-03 ([RTM](../05-rtm/README.md#non-functional-requirements)) |
| QS-02 | Performance efficiency | A visitor opens the home page. The stats scene and services rail load after the first paint. | Code split with `next/dynamic` in `src/app/page.tsx`. Target not defined. No timing data in the repo. | NFR-03 ([RTM](../05-rtm/README.md#non-functional-requirements)) |
| QS-03 | Usability (accessibility) | A visitor has reduced motion on. Scroll scenes show end states and no smooth scroll starts. | Code in `src/components/providers/SmoothScrollProvider.tsx` and `src/components/sections/home/StatsScene.tsx`. No browser test. | NFR-01 ([RTM](../05-rtm/README.md#non-functional-requirements)) |
| QS-04 | Usability (accessibility) | A visitor submits the form with an empty required field. The first bad field gets focus and an alert text appears. | Code in `src/components/sections/contact/ContactForm.tsx`. The reducer is tested; focus is not. | NFR-02 ([RTM](../05-rtm/README.md#non-functional-requirements)) |
| QS-05 | Maintainability | A developer changes a service name in `src/lib/data.ts`. The site updates without component edits. | Structure in place. Content tests in `tests/site-content.test.mjs`. | NFR-06 ([RTM](../05-rtm/README.md#non-functional-requirements)) |
| QS-06 | Portability | A push to `main` builds and publishes the static site. | Workflow in `.github/workflows/deploy.yml`. No run history in the repo. | NFR-04 ([RTM](../05-rtm/README.md#non-functional-requirements)) |
| QS-07 | Security | A change adds a padded or dynamically executed line to a build config. | Detected by `tests/config-integrity.test.mjs` when `npm test` runs. The test was not run for these docs. | NFR-05 ([RTM](../05-rtm/README.md#non-functional-requirements)) |

## Quality tests in the repo

| Test file | Quality covered |
|-----------|-----------------|
| `tests/contact-form.test.mjs` | Form validators and reducer transitions |
| `tests/site-content.test.mjs` | Content rules, metadata routes, base path logic, `cn` helper |
| `tests/config-integrity.test.mjs` | Config file safety, repository hygiene, no install-time scripts |

The tests run with `npm test`. This document does not record a test result.

**Evidence:** `src/app/page.tsx`, `src/components/providers/SmoothScrollProvider.tsx`, `src/components/sections/home/StatsScene.tsx`, `src/components/sections/contact/ContactForm.tsx`, `src/lib/data.ts`, `.github/workflows/deploy.yml`, `tests/`
