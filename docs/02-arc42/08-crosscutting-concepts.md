# 8. Crosscutting concepts

The purpose of this section is to describe the concerns that run through many parts of the code.

## Authentication and authorisation

Not applicable: the site is public and has no user accounts, no admin area and no protected routes. No route handler exists.

## Persistence and data

Not applicable: no database, no ORM and no browser storage is used. All content is typed data in `src/lib/data.ts`. The contact form keeps its values in component state only, and they are lost on reset.

## Validation

The contact form validators are in `src/components/sections/contact/ContactForm.tsx`.

- Name: at least two characters after trimming.
- Email: no spaces, one `@` sign, and a dot followed by at least two characters.
- Phone: an Indian mobile number with 10 digits starting with 6 to 9, with an optional `+91`. Spaces and dashes are removed first.
- Property type and services: required.
- Area: a positive, finite number. Commas are removed first.
- Message: optional.

Errors show on blur for fields the user has touched, and on submit for all fields. Tests: `tests/contact-form.test.mjs`.

## Error handling

- The form shows an error row per field with `role="alert"` and links it with `aria-describedby`.
- A failed submit moves focus to the first field with an error.
- Unknown routes show the custom page in `src/app/not-found.tsx`.
- No error boundary or client error reporting exists in the repository.

## Logging and monitoring

Not applicable: no logging library, analytics script or error reporting service is listed in `package.json`. The site runs as static files.

## Internationalisation

The site is English only. The root layout sets `lang="en"` and the Open Graph locale `en_IN` (`src/app/layout.tsx`). Phone numbers use the Indian format. The stats use the `en-IN` number format in `src/components/sections/home/StatsScene.tsx`.

## Accessibility and motion

- `prefers-reduced-motion` is honoured in three places: Motion `MotionConfig` with `reducedMotion="user"` (`src/components/providers/SmoothScrollProvider.tsx`), GSAP `matchMedia` in the stats scene, the services rail and the milestone timeline, and CSS keyframes (`src/app/globals.css`). Lenis is never created when reduced motion is on.
- Form fields have labels, `aria-invalid` and `aria-describedby`. The service options in the contact form are toggle buttons with `aria-pressed`.

## SEO and metadata

- Root metadata sets a title template, description, keywords, Open Graph and Twitter card (`src/app/layout.tsx`).
- Each route can set its own metadata, for example the services page (`src/app/services/page.tsx`).
- A `LocalBusiness` JSON-LD block is in the root layout.
- `src/app/sitemap.ts` lists four routes. `src/app/robots.ts` allows all crawling and names the sitemap.

## Styling

Tailwind CSS v4 runs through `postcss.config.mjs`. Global CSS in `src/app/globals.css` holds tokens, keyframes and glass utilities. Fonts come from `next/font` in `src/app/layout.tsx`.

## Security

- The site has no server code, and no user input is sent anywhere.
- The test `tests/config-integrity.test.mjs` reads the build config files as text. It flags padded lines, `eval`, dynamic code and child-process use. It is a supply-chain guard. Its results were not reproduced for these docs.
- `package.json` defines no install-time scripts. The test checks this.
- The `.gitignore` file ignores `*.pem`. It does not yet ignore env files (see [risks](11-risks-and-technical-debt.md), R-02).

**Evidence:** `src/components/sections/contact/ContactForm.tsx`, `src/app/layout.tsx`, `src/app/globals.css`, `src/app/sitemap.ts`, `src/app/robots.ts`, `src/lib/data.ts`, `tests/config-integrity.test.mjs`, `tests/contact-form.test.mjs`, `package.json`, `.gitignore`
