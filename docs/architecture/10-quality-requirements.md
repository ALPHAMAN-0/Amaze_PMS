# 10. Quality requirements

## Quality tree

```mermaid
flowchart TD
    Quality["Quality"]
    Quality --> Perf["Performance"]
    Quality --> Access["Accessibility"]
    Quality --> Maint["Maintainability"]
    Quality --> Deploy["Deployability"]
    Quality --> Secure["Security"]
    Perf --> P1["Hero visible before scripts run"]
    Perf --> P2["Heavy scenes loaded on demand"]
    Access --> A1["Reduced motion respected"]
    Access --> A2["Form errors announced and linked"]
    Maint --> M1["Copy in one typed module"]
    Maint --> M2["Tests for form logic and content"]
    Deploy --> D1["Static build with a repeatable workflow"]
    Secure --> S1["No server code and no secrets needed"]
    Secure --> S2["Build config files checked by a test"]
```

## Quality scenarios

| ID | Quality | Scenario | Measure | Status |
|----|---------|----------|---------|--------|
| QS-01 | Performance | A visitor opens the home page. The hero headline appears in the first HTML response. | No target is written in the repo. Not measured. | Unverified |
| QS-02 | Performance | A visitor opens the home page. The stats scene and services rail load after the first paint. | Code split with `next/dynamic` in `src/app/page.tsx`. No timing data in the repo. | Unverified |
| QS-03 | Accessibility | A visitor has reduced motion on. Scroll scenes show end states and no smooth scroll starts. | Code in `src/components/providers/SmoothScrollProvider.tsx` and `src/components/sections/home/StatsScene.tsx`. No browser test. | Unverified |
| QS-04 | Accessibility | A visitor submits the form with an empty required field. The first bad field gets focus and an alert text appears. | Code in `src/components/sections/contact/ContactForm.tsx`. Reducer tested, focus not tested. | Partial |
| QS-05 | Maintainability | A developer changes a service name in `src/lib/data.ts`. The site updates without component edits. | Structure in place. Content tests in `tests/site-content.test.mjs`. | Implemented |
| QS-06 | Deployability | A push to `main` builds and publishes the static site. | Workflow in `.github/workflows/deploy.yml`. No run history in the repo. | Unverified |
| QS-07 | Security | A change adds a padded or dynamically executed line to a build config. | Detected by `tests/config-integrity.test.mjs`. | Implemented |

## Quality tests in the repo

| Test file | Quality covered |
|-----------|-----------------|
| `tests/contact-form.test.mjs` | Form validators and reducer transitions |
| `tests/site-content.test.mjs` | Content rules, metadata routes, base path logic, `cn` helper |
| `tests/config-integrity.test.mjs` | Config file safety, repository hygiene, no install-time scripts |

The tests run with `npm test`. This document does not record a test result.
