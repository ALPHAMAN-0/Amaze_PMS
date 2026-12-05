# Amaze PMS documentation

These docs describe the code in this repository as it is on 2026-12-05. Start with the architecture index if you are new to the project.

## What is in this folder

| Folder or file | What it holds |
|----------------|---------------|
| [architecture/](architecture/README.md) | The architecture in the arc42 structure. Twelve sections, one file each. |
| [adr/](adr/README.md) | Architecture decision records. The index, the template and one file per decision. |
| [requirements/traceability-matrix.md](requirements/traceability-matrix.md) | The requirements, with their design, code and test links. |

Notes that already exist at the repository root are not moved or changed:

- [README.md](../README.md): project overview, setup and deploy steps.
- [ARCHITECTURE.md](../ARCHITECTURE.md): short directory map and entry points.
- [CLAUDE.md](../CLAUDE.md): notes for AI coding assistants.

## Docs as code

The docs follow these rules.

- Docs live in this repository, next to the code. They are Markdown files with Mermaid diagrams. Mermaid diagrams render on GitHub.
- A change that alters behaviour, structure, configuration or setup updates the docs in the same pull request as the code.
- A new architectural decision gets a new ADR. Never rewrite an accepted ADR. Write a new ADR that supersedes it, and mark the old one as superseded.
- Every new requirement gets a row in the traceability matrix. Every new test or code path that serves a requirement is linked from that row.
- Write only facts that the code, the config or the README show. Mark inferred statements as `(inferred)`.
