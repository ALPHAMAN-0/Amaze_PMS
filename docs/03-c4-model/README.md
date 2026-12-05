# C4 model: architecture diagrams

The C4 model (see [c4model.com](https://c4model.com)) shows a software architecture as a set of maps at different zoom levels. These pages are the single source of the diagrams. [arc42](../02-arc42/README.md) links here instead of copying them.

| Level | Page | Shows | Audience |
|-------|------|-------|----------|
| 1 | [System Context](01-system-context.md) | The website as one box, its visitors and maintainer, and the external systems it touches | Everyone |
| 2 | [Container](02-container.md) | The Static Site and the Deploy Workflow, and how they talk to GitHub and the browser | Technical people |
| 3 | [Component](03-component.md) | The main parts inside the Static Site | Developers |
| 4 | [Code](04-code.md) | Entities of one component, only where it helps | Developers (not applicable here) |
| + | [Deployment](05-deployment.md) | Where the containers run: GitHub Actions runner, GitHub Pages, browser | Developers, operators |

## Legend

```mermaid
flowchart LR
    p(["<b>Person</b>"])
    s["<b>Software system</b><br/>this one"]
    c["<b>Container</b>"]
    k["<b>Component</b>"]
    x["<b>External system</b>"]
    d[("<b>Data store</b>")]
    classDef c4person fill:#08427b,stroke:#052e56,color:#ffffff
    classDef c4system fill:#1168bd,stroke:#0b4884,color:#ffffff
    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef c4component fill:#85bbf0,stroke:#5d82a8,color:#000000
    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    class p c4person
    class s c4system
    class c,d c4container
    class k c4component
    class x c4external
```

The site has no data store of its own. The contact form keeps its values in browser memory only, so the legend's data store is not used in these diagrams.

## Notation rules

1. Every element shows its name, its type in brackets, its technology (for containers and components) and a one-line responsibility.
2. Every arrow points one way and has a label: what it does, plus the protocol or technology.
3. Every diagram has a heading that says its level and scope.
4. At most about 15 to 20 elements per diagram.
5. Same names everywhere: in all levels, in arc42, in ADRs and in the RTM.
6. Only what exists. Every element and arrow is backed by code, config or a README statement.

**Names used on every page**

| Name | Type | Pages |
|------|------|-------|
| Visitor | Person | 01, 02 |
| Maintainer | Person | 01, 02, 05 |
| Amaze PMS Website | Software system | 01, 02 |
| Static Site | Container: Next.js 15 static export, React 19 | 02, 03, 05 |
| Deploy Workflow | Container: GitHub Actions workflow | 02, 05 |
| App Router, Layout and Providers, Page Sections, Contact Form, UI Primitives, SVG Graphics, Content Module, Animation Helpers | Components of the Static Site | 03 |
| GitHub Repository, GitHub Pages, Google Fonts, Mail Client, Phone Dialer | External systems | 01, 02, 05 |

**Evidence:** `README.md`, `ARCHITECTURE.md`, `src/app/layout.tsx`, `.github/workflows/deploy.yml`, `next.config.ts`
