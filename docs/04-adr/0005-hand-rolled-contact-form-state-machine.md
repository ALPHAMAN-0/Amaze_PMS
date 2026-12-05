---
status: accepted
date: 2026-07-31
decision-makers: project maintainers
---

# Build the contact form with a hand-written reducer and no form library

## Context and Problem Statement

The contact page has seven fields. Some are required, one is optional, and one is a multi-select of services. Errors show on blur and again on submit. A failed submit shakes the form and moves focus to the first bad field. The form does not send data anywhere yet; its submit step is a timer that shows a success state after 1400 ms. How should the form state and validation be built?

## Decision Drivers

* Error timing (on blur, on submit, live after a fix) and animated error rows.
* State logic that can be tested without rendering.
* A short dependency list.

## Considered Options

* A hand-written `useReducer` with plain validator functions
* A form library such as React Hook Form with a schema library
* Native HTML validation only

## Decision Outcome

Chosen option: "A hand-written `useReducer` with plain validator functions", because the state logic is small, the error timing is custom, and the reducer and validators can be tested without rendering.

### Consequences

* Good, because the state logic is pure and easy to test. `tests/contact-form.test.mjs` covers validators and reducer transitions.
* Good, because no new dependency is added for forms.
* Bad, because the team must maintain the validators and the reducer by hand.
* Bad, because the Indian mobile number rule and the area rule are custom code.
* Bad, because the submit step is simulated. No data leaves the browser, and a visitor sees a success message even though nothing is sent (see [RTM](../05-rtm/README.md), FR-07).

### Confirmation

`src/components/sections/contact/ContactForm.tsx` holds the state in a `useReducer`, and `package.json` does not list a form library. The reducer and validators are exported, and `tests/contact-form.test.mjs` tests them. The form sets `noValidate` and uses its own error rows with `role="alert"`.

## Pros and Cons of the Options

### A form library such as React Hook Form with a schema library

* Good, because it means less custom code and common patterns.
* Bad, because it adds two dependencies, and neither is in `package.json`.
* Neutral, because the repository does not state why no library was used; the lean dependency list is inferred from `package.json`.

### Native HTML validation only

* Good, because it needs no code, and the browser shows the messages.
* Bad, because the messages are hard to style, and the timing of errors is limited.
* Bad, because the design asks for animated, styled errors (inferred from `README.md`).

## More Information

Backfilled on 2026-12-06 from the code. Evidence: `src/components/sections/contact/ContactForm.tsx`, `tests/contact-form.test.mjs`, `package.json`, `README.md`. The earliest git evidence is `ContactForm.tsx` was first added on 2026-07-31; the tests were added on 2026-10-07. The original reasoning was not recorded; points marked (inferred) are reconstructed.
