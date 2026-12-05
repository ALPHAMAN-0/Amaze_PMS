# ADR-0005: Build the contact form with a hand-written reducer and no form library

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown.

## Context
The contact page has seven fields. Some are required, one is optional, and one is a multi-select of services. Errors show on blur and again on submit. A failed submit shakes the form and moves focus to the first bad field. The form does not send data anywhere yet. Its submit step is a timer that shows a success state after 1400 ms.

## Decision
`src/components/sections/contact/ContactForm.tsx` holds the form state in a `useReducer`. Field validators are plain functions. The reducer and validators are exported, so `tests/contact-form.test.mjs` can test them without rendering. The form sets `noValidate` and uses its own error rows with `role="alert"`.

## Alternatives Considered
### Alternative 1: A form library such as React Hook Form with a schema library
- **Pros**: Less custom code. Common patterns.
- **Cons**: Two more dependencies. The `package.json` does not list either one.
- **Why not**: Not stated in the repo. The lean dependency list is inferred from `package.json`.

### Alternative 2: Native HTML validation only
- **Pros**: No code. Browser messages.
- **Cons**: Messages are hard to style. Timing of errors is limited. The design asks for animated error rows.
- **Why not**: The design needs animated, styled errors (inferred from `README.md`).

## Consequences
### Positive
- The state logic is pure and easy to test. The test file covers validators and reducer transitions.
- No new dependency for forms.

### Negative
- The team must maintain the validators and the reducer by hand.
- The Indian mobile number rule and the area rule are custom code.

### Risks
- The submit step is simulated. No data leaves the browser. A visitor sees a success message even though nothing is sent. See the gaps in [the traceability matrix](../requirements/traceability-matrix.md).
