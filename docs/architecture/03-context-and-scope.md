# 3. Context and scope

## Business context

```mermaid
flowchart TD
    Visitor["Visitor in a web browser"]
    Site["Amaze PMS static site"]
    Mail["Mail client"]
    Phone["Phone dialler"]
    Visitor -->|"reads pages and submits form"| Site
    Visitor -->|"opens mailto link"| Mail
    Visitor -->|"opens tel link"| Phone
```

| Partner | Input to the system | Output from the system |
|---------|---------------------|------------------------|
| Visitor | Browsing, form input | Rendered pages, validation messages, success message |
| Mail client | Receives `mailto:` links from the footer and contact info | None. The site does not send mail. |
| Phone dialler | Receives `tel:` links built from the phone number in `siteConfig` | None |

The contact form does not send data. No external service receives visitor input at this time. See [the form decision](../adr/0005-hand-rolled-contact-form-state-machine.md).

## Technical context

```mermaid
flowchart TD
    Dev["Developer"]
    GitHub["GitHub repository"]
    Actions["GitHub Actions workflow"]
    Pages["GitHub Pages host"]
    Fonts["Google Fonts via next/font"]
    Browser["Visitor browser"]
    Dev -->|"git push to main"| GitHub
    GitHub -->|"triggers"| Actions
    Actions -->|"uploads out folder"| Pages
    Fonts -->|"font files at build time (inferred)"| Actions
    Browser -->|"HTTPS requests"| Pages
```

| Channel | Protocol or tool | Notes |
|---------|------------------|-------|
| Browser to host | HTTPS | Static files and assets |
| Build to fonts | `next/font/google` | Four font families are declared in `src/app/layout.tsx`. The download happens at build time (inferred from the `next/font` usage). |
| Deploy | GitHub Actions and `actions/deploy-pages` | Triggered on push to `main` or by hand |

## Scope
In scope: the public site, its build, and its deploy. Out of scope: any back office, booking, or payment flow. None exists in the repository.
