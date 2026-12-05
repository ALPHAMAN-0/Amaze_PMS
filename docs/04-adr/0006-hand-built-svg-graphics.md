---
status: accepted
date: 2026-07-31
decision-makers: project maintainers
---

# Draw all graphics as hand-built SVG and CSS, with no icon library and no photos

## Context and Problem Statement

The README says the site has no photo assets and no icon library. The design needs a skyline, a blueprint tower, a service orbit, a dot-matrix India map, mesh blobs and a line icon set. Where do the graphics come from?

## Decision Drivers

* The design goal of original graphics, stated in the README.
* Graphics should animate with GSAP and Motion and respect reduced motion.
* No image licences to track.

## Considered Options

* Hand-built SVG and CSS graphics as React components
* An open-source icon package
* Stock photos or illustrations

## Decision Outcome

Chosen option: "Hand-built SVG and CSS graphics as React components", because the design asks for original graphics, and code-based graphics can animate and respect reduced motion.

### Consequences

* Good, because there are no image licences to track for graphics.
* Good, because graphics are code. They can animate with GSAP and Motion and respect reduced motion.
* Good, because page weight stays low for the graphics (inferred).
* Bad, because drawing and maintaining SVG components takes effort.
* Bad, because some graphics are large React components that are harder to edit than an image file.
* Bad, because client logos or photos cannot be shown without a new decision.

### Confirmation

All graphics are React components in `src/components/graphics/`, and `src/components/graphics/Icon.tsx` holds the icon set. `package.json` lists no icon package. The site uses no photo files for content.

## Pros and Cons of the Options

### An open-source icon package

* Good, because many icons are ready to use, which saves drawing work.
* Bad, because it adds a dependency, and the icons look like those of many other sites.
* Neutral, because no icon package is in `package.json`, and the design goal of original graphics is stated in the README.

### Stock photos or illustrations

* Good, because they show real images of buildings and staff.
* Bad, because of licensing, heavier pages, and a result that is not original.
* Neutral, because the README says there are no photo assets.

## More Information

Backfilled on 2026-12-06 from the code. Evidence: `src/components/graphics/`, `src/components/graphics/Icon.tsx`, `package.json`, `README.md`. The earliest git evidence is `Icon.tsx` was first added on 2026-07-31. The original reasoning was not recorded; points marked (inferred) are reconstructed.
