# ADR-0004: Use GSAP with ScrollTrigger, Lenis and Motion for animation

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown.

## Context
The home page has scroll-linked scenes. A stats scene pins the page and scrubs counters with the scroll. A services rail scrolls sideways. Scroll positions must stay in sync with pinned sections. The README says the design needs one motion language across CSS, Motion and GSAP.

## Decision
We use GSAP 3 with ScrollTrigger and DrawSVG for scroll scenes (`src/lib/gsap.ts`). We use Lenis for smooth scrolling. `SmoothScrollProvider` runs Lenis on the GSAP ticker, so both share one clock. We use Motion (`motion/react`) for small interactions and the form. The hero uses CSS keyframes so the headline does not wait for JavaScript.

## Alternatives Considered
### Alternative 1: Motion only
- **Pros**: One library. Good for React components.
- **Cons**: Pinned, scroll-scrubbed timelines are harder to build and keep in sync in React alone (inferred).
- **Why not**: The scroll scenes depend on GSAP ScrollTrigger (inferred from `src/components/sections/home/StatsScene.tsx`).

### Alternative 2: CSS scroll-driven animations only
- **Pros**: No JavaScript runtime cost.
- **Cons**: Less control over pinned timing and counters. Browser support varies (inferred).
- **Why not**: Not stated in the repo. The reason is inferred.

## Consequences
### Positive
- Pinned scenes stay in step with smooth scrolling.
- `gsap.matchMedia` and `useGSAP` handle reduced motion and React strict mode.
- Heavy scenes load with `next/dynamic`, so they do not block the first paint.

### Negative
- Three animation libraries must be learned and kept up to date.
- Smooth scrolling adds JavaScript that runs on every frame.

### Risks
- A version change in GSAP or Lenis can change scroll timing. There are no browser tests for these scenes.
