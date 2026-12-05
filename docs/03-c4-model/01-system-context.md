# C4 Level 1: System Context, Amaze PMS Website

This diagram shows the website as one box, the people who use it and the external systems it touches. It is for everyone.

```mermaid
flowchart TB
    visitor(["<b>Visitor</b><br/>[Person]<br/>Browses services and asks for a site assessment"])
    maintainer(["<b>Maintainer</b><br/>[Person]<br/>Changes the copy and code, and publishes the site"])
    site["<b>Amaze PMS Website</b><br/>[Software System]<br/>Presents the company, its services and a contact form"]
    gh["<b>GitHub Repository</b><br/>[External System: git hosting]<br/>Stores the source and starts the deploy"]
    pages["<b>GitHub Pages</b><br/>[External System: static hosting]<br/>Serves the built files over HTTPS"]
    fonts["<b>Google Fonts</b><br/>[External System: font files]<br/>Provides the four font families at build time (inferred)"]
    mail["<b>Mail Client</b><br/>[External System]<br/>Opens a new message from mailto links"]
    phone["<b>Phone Dialler</b><br/>[External System]<br/>Places a call from tel links"]

    visitor -->|"Reads pages and submits the form using<br/>[HTTPS]"| site
    maintainer -->|"Pushes changes to main using<br/>[git]"| gh
    site -->|"Is served from<br/>[HTTPS]"| pages
    site -->|"Opens a message using<br/>[mailto link]"| mail
    site -->|"Opens a call using<br/>[tel link]"| phone
    gh -->|"Starts the build and deploy using<br/>[GitHub Actions]"| site

    classDef c4person fill:#08427b,stroke:#052e56,color:#ffffff
    classDef c4system fill:#1168bd,stroke:#0b4884,color:#ffffff
    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    class visitor,maintainer c4person
    class site c4system
    class gh,pages,fonts,mail,phone c4external
```

## Elements

| Element | Type | Technology | Responsibility |
|---------|------|------------|----------------|
| Visitor | Person | Web browser | Reads the pages and submits the contact form |
| Maintainer | Person | git, Node.js | Edits the content and code, and pushes to `main` |
| Amaze PMS Website | Software system | Next.js 15, React 19 | The site described in these docs |
| GitHub Repository | External system | git, GitHub Actions | Source storage and trigger for the deploy |
| GitHub Pages | External system | Static hosting | Serves the built files |
| Google Fonts | External system | `next/font/google` | Font files used at build time (inferred) |
| Mail Client | External system | `mailto:` links | Receives the messages a visitor starts from the links |
| Phone Dialler | External system | `tel:` links | Places calls from the phone number link |

## Relationships

| From | To | Description | Protocol / technology |
|------|----|-------------|-----------------------|
| Visitor | Amaze PMS Website | Reads pages and submits the form | HTTPS |
| Maintainer | GitHub Repository | Pushes changes to `main` | git |
| Amaze PMS Website | GitHub Pages | Is served as static files | HTTPS |
| Amaze PMS Website | Mail Client | Opens a message from the links | `mailto:` |
| Amaze PMS Website | Phone Dialler | Opens a call from the link | `tel:` |
| GitHub Repository | Amaze PMS Website | Starts the build and deploy on push | GitHub Actions |

The contact form sends nothing. See [ADR-0005](../04-adr/0005-hand-rolled-contact-form-state-machine.md).

**Evidence:** `src/components/sections/contact/ContactInfo.tsx`, `src/components/layout/Footer.tsx`, `src/components/layout/MobileNav.tsx`, `src/lib/data.ts`, `src/app/layout.tsx`, `.github/workflows/deploy.yml`, `README.md`
