---
status: accepted
date: 2026-07-31
decision-makers: project maintainers
---

# Use GSAP with ScrollTrigger, Lenis and Motion for animation

## Context and Problem Statement

The home page has scroll-linked scenes. A stats scene pins the page and scrubs counters with the scroll, and a services rail scrolls sideways. Scroll positions must stay in sync with the pinned sections. Which animation libraries should the site use?

## Decision Drivers

* Pinned, scroll-scrubbed timelines must stay in step with smooth scrolling.
* One motion language across CSS, Motion and GSAP (README).
* Reduced motion must be respected.

## Considered Options

* GSAP with ScrollTrigger and DrawSVG, Lenis, and Motion
* Motion only
* CSS scroll-driven animations only

## Decision Outcome

Chosen option: "GSAP with ScrollTrigger and DrawSVG, Lenis, and Motion", because the scroll scenes need pinned, scrubbed timelines, and GSAP ScrollTrigger provides them. Lenis runs on the GSAP ticker, so both share one clock. Motion handles the small interactions.

### Consequences

* Good, because pinned scenes stay in step with smooth scrolling (`src/lib/gsap.ts`, `src/components/providers/SmoothScrollProvider.tsx`).
* Good, because `gsap.matchMedia` and `useGSAP` handle reduced motion and React strict mode.
* Good, because the heavy scenes load with `next/dynamic`, so they do not block the first paint (`src/app/page.tsx`).
* Bad, because three animation libraries must be learned and kept up to date.
* Bad, because smooth scrolling adds JavaScript that runs on every frame.
* Bad, because a version change in GSAP or Lenis can change scroll timing, and there are no browser tests for these scenes.

### Confirmation

`package.json` lists `gsap`, `@gsap/react`, `lenis` and `motion`. `src/lib/gsap.ts` registers the GSAP plugins once. `StatsScene.tsx` and `ServicesRail.tsx` use `gsap.matchMedia`. No browser test exists yet (see [RTM](../05-rtm/README.md), FR-13 and FR-14).

## Pros and Cons of the Options

### Motion only

* Good, because it is one library and works well with React components.
* Bad, because pinned, scroll-scrubbed timelines are harder to build and keep in sync in React alone (inferred).

### CSS scroll-driven animations only

* Good, because there is no JavaScript runtime cost.
* Bad, because there is less control over pinned timing and counters, and browser support varies (inferred).
* Neutral, because the repository does not state why this option was not chosen; the reason given here is inferred.

## More Information

Backfilled on 2026-12-06 from the code. Evidence: `src/lib/gsap.ts`, `src/components/providers/SmoothScrollProvider.tsx`, `src/components/sections/home/StatsScene.tsx`, `src/components/sections/home/ServicesRail.tsx`, `package.json`. The earliest git evidence is `src/lib/gsap.ts` was first added on 2026-07-31. The original reasoning was not recorded; points marked (inferred) are reconstructed.
