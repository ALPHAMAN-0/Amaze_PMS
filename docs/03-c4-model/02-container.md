# C4 Level 2: Container, Amaze PMS Website

This diagram zooms into the website. It shows the two containers that make it up: the Static Site that browsers load, and the Deploy Workflow that builds and publishes it. It is for technical people.

```mermaid
flowchart TB
    visitor(["<b>Visitor</b><br/>[Person]"])
    maintainer(["<b>Maintainer</b><br/>[Person]"])
    subgraph boundary ["Amaze PMS Website [Software System]"]
        site["<b>Static Site</b><br/>[Container: Next.js 15 static export, React 19]<br/>Renders the pages, sections and contact form in the browser"]
        ci["<b>Deploy Workflow</b><br/>[Container: GitHub Actions, Node 20]<br/>Builds the static export and uploads it"]
    end
    gh["<b>GitHub Repository</b><br/>[External System]"]
    pages["<b>GitHub Pages</b><br/>[External System]"]
    fonts["<b>Google Fonts</b><br/>[External System]"]
    mail["<b>Mail Client</b><br/>[External System]"]

    visitor -->|"Loads pages and submits the form using<br/>[HTTPS]"| site
    visitor -->|"Opens mailto and tel links through<br/>[browser]"| mail
    maintainer -->|"Pushes to main using<br/>[git]"| gh
    gh -->|"Triggers on push to main using<br/>[GitHub Actions]"| ci
    ci -->|"Downloads font files during build using<br/>[HTTPS] (inferred)"| fonts
    ci -->|"Uploads the out folder using<br/>[actions/deploy-pages]"| pages
    pages -->|"Serves the static files of<br/>[HTTPS]"| site

    classDef c4person fill:#08427b,stroke:#052e56,color:#ffffff
    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    class visitor,maintainer c4person
    class site,ci c4container
    class gh,pages,fonts,mail,phone c4external
    style boundary fill:none,stroke:#444444,stroke-dasharray:5 5
```

## Elements

| Element | Type | Technology | Responsibility |
|---------|------|------------|----------------|
| Static Site | Container | Next.js 15.5 static export, React 19, TypeScript | Pages, sections, metadata and the contact form, run in the visitor's browser |
| Deploy Workflow | Container | GitHub Actions, Node 20, `actions/deploy-pages` | Installs, builds the `out` folder, and deploys it on push to `main` or by hand |
| GitHub Repository | External system | git | Source storage |
| GitHub Pages | External system | Static hosting | Serves the built files |
| Google Fonts | External system | `next/font/google` | Font files, fetched at build time (inferred) |
| Mail Client | External system | `mailto:` | Receives messages started from links |
| Phone Dialler | External system | `tel:` | Places calls from links |

## Relationships

| From | To | Description | Protocol / technology |
|------|----|-------------|-----------------------|
| Visitor | Static Site | Loads pages and submits the form | HTTPS |
| Visitor | Mail Client | Opens a message from a link | `mailto:` |
| Maintainer | GitHub Repository | Pushes to `main` | git |
| GitHub Repository | Deploy Workflow | Triggers the build and deploy | GitHub Actions |
| Deploy Workflow | Google Fonts | Downloads font files during the build (inferred) | HTTPS |
| Deploy Workflow | GitHub Pages | Uploads the `out` folder | `actions/deploy-pages` |
| GitHub Pages | Static Site | Serves the static files | HTTPS |

**Evidence:** `.github/workflows/deploy.yml`, `next.config.ts`, `src/app/layout.tsx`, `src/app/page.tsx`, `src/components/sections/contact/ContactForm.tsx`, `src/components/layout/Footer.tsx`
