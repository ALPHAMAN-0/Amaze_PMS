# C4 Deployment view: build and hosting

This supplementary diagram shows where the containers run. It is for developers and operators. It is drawn from `.github/workflows/deploy.yml` and `next.config.ts`. No other hosting configuration exists in the repository.

```mermaid
flowchart TB
    subgraph runner ["GitHub-hosted runner [Deployment node: ubuntu-latest]"]
        ci["<b>Deploy Workflow</b><br/>[Container: GitHub Actions, Node 20]<br/>Runs npx next build and writes the out folder"]
        artifact["Static export (out folder)<br/>[Artifact: uploaded Pages artifact]"]
    end
    subgraph pagesNode ["GitHub Pages [Deployment node: static hosting]"]
        siteI["<b>Static Site</b><br/>[Container: Next.js 15 static export]<br/>Served at the repository sub-path"]
    end
    subgraph browser ["Visitor browser [Deployment node: web browser]"]
        appI["<b>Static Site instance</b><br/>[Container: React 19 in the browser]<br/>Hydrates and runs the animations"]
    end

    ci -->|"Writes and uploads<br/>[actions/upload-pages-artifact]"| artifact
    artifact -->|"Is deployed by<br/>[actions/deploy-pages]"| siteI
    siteI -->|"Sends static files over<br/>[HTTPS]"| appI

    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef c4artifact fill:#ffffff,stroke:#438dd5,color:#000000,stroke-dasharray:3 3
    class ci,siteI,appI c4container
    class artifact c4artifact
    style runner fill:none,stroke:#444444
    style pagesNode fill:none,stroke:#444444
    style browser fill:none,stroke:#444444
```

Legend: the dashed box is the build artifact (the `out` folder with a `.nojekyll` file).

## Elements

| Element | Type | Technology | Responsibility |
|---------|------|------------|----------------|
| GitHub-hosted runner | Deployment node | `ubuntu-latest` | Runs the build and the deploy jobs |
| Deploy Workflow | Container | GitHub Actions | Builds the static export |
| Static export | Artifact | `out` folder | The files that are published |
| GitHub Pages | Deployment node | Static hosting | Serves the files at the repository sub-path |
| Static Site | Container | Next.js static export | The served site |
| Visitor browser | Deployment node | Any modern browser | Runs the React code and the animations |

## Relationships

| From | To | Description | Protocol / technology |
|------|----|-------------|-----------------------|
| Deploy Workflow | Static export | Writes the files and uploads them | `actions/upload-pages-artifact` |
| Static export | Static Site | Is deployed to Pages | `actions/deploy-pages` |
| Static Site | Visitor browser | Sends the files | HTTPS |

Local development runs `npm run dev` on port 3000 with no base path. Production hosting outside GitHub Pages is not defined in the repository.

**Evidence:** `.github/workflows/deploy.yml`, `next.config.ts`, `package.json`, `README.md`
