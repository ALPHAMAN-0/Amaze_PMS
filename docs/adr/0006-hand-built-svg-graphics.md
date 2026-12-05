# ADR-0006: Draw all graphics as hand-built SVG and CSS, with no icon library and no photos

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown.

## Context
The README says the site has no photo assets and no icon library. Every graphic is hand-built in SVG or CSS. The graphics include a skyline, a blueprint tower, a service orbit, a dot-matrix India map, mesh blobs and a 17-icon line set. The README says the design and the graphics are original work.

## Decision
All graphics are React components in `src/components/graphics/`. Icons come from `src/components/graphics/Icon.tsx`. The site uses no image files for content and no icon package.

## Alternatives Considered
### Alternative 1: An icon package such as an open-source icon set
- **Pros**: Many icons ready to use. Less drawing work.
- **Cons**: Adds a dependency. Icons look like many other sites.
- **Why not**: No icon package is in `package.json`. The design goal of original graphics is stated in the README.

### Alternative 2: Stock photos or illustrations
- **Pros**: Real images of buildings and staff.
- **Cons**: Licensing. Heavier pages. Not original.
- **Why not**: The README says there are no photo assets.

## Consequences
### Positive
- No image licences to track for graphics.
- Graphics are code. They can animate with GSAP and Motion and respect reduced motion.
- Page weight stays low for the graphics (inferred).

### Negative
- Drawing and maintaining SVG components takes effort.
- Some graphics are large React components. They are harder to edit than an image file.

### Risks
- Client logos or photos cannot be shown without a new decision.
