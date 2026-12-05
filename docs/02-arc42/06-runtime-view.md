# 6. Runtime view

The purpose of this section is to show how the main scenarios run. The site has no server logic at run time, so every scenario runs in the visitor's browser.

## Scenario 1: Visitor opens the home page

```mermaid
sequenceDiagram
    participant Visitor
    participant Pages as GitHub Pages
    participant Browser
    participant Provider as SmoothScrollProvider
    Visitor->>Browser: opens the home page
    Browser->>Pages: requests the static HTML
    Pages-->>Browser: HTML with server-rendered hero
    Browser->>Browser: loads CSS and JavaScript and hydrates
    Browser->>Provider: mounts the provider
    Provider-->>Browser: creates Lenis unless reduced motion is on
    Browser->>Browser: loads stats scene and services rail on demand
```

The hero headline is server-rendered and uses CSS keyframes, so it shows before hydration (`README.md`). Source: `src/app/page.tsx`, `src/components/providers/SmoothScrollProvider.tsx`.

## Scenario 2: Visitor submits the contact form

```mermaid
sequenceDiagram
    participant User
    participant Form as ContactForm
    participant Reducer
    User->>Form: leaves a field
    Form->>Reducer: BLUR_FIELD
    Reducer-->>Form: error text for that field if invalid
    User->>Form: presses the submit button
    Form->>Form: validateAll on the values
    alt Errors found
        Form->>Reducer: SUBMIT_INVALID
        Form->>Form: shake the form and focus the first bad field
    else No errors
        Form->>Reducer: SUBMIT_START
        Form->>Form: wait 1400 ms in a timer
        Form->>Reducer: SUBMIT_SUCCESS
        Reducer-->>User: success panel with a reset button
    end
```

No network request is made. The timer stands in for a real request. Source: `src/components/sections/contact/ContactForm.tsx`.

## Scenario 3: Visitor has reduced motion turned on

```mermaid
sequenceDiagram
    participant Browser
    participant Provider as SmoothScrollProvider
    participant Stats as StatsScene
    Browser->>Provider: mounts
    Provider->>Provider: checks prefers-reduced-motion
    Provider-->>Browser: returns early, no Lenis instance
    Browser->>Stats: mounts
    Stats->>Stats: matchMedia reduce branch
    Stats-->>Browser: sets end states and final counter values
```

Source: `src/components/providers/SmoothScrollProvider.tsx`, `src/components/sections/home/StatsScene.tsx`. The CSS keyframes also stop for reduced motion (`src/app/globals.css`). Behaviour is not tested in a browser. See [the traceability matrix](../05-rtm/README.md).

**Evidence:** `src/app/page.tsx`, `src/components/sections/contact/ContactForm.tsx`, `src/components/providers/SmoothScrollProvider.tsx`, `src/components/sections/home/StatsScene.tsx`, `src/app/globals.css`
