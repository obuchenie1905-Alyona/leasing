# AGENTS.md

## Cursor Cloud specific instructions

### Repository status

This repository is a **greenfield placeholder** (`README.md` only). There is no application source, dependency manifest, Docker setup, or CI configuration yet. End-to-end dev workflows (install, lint, test, build, run) cannot be executed until application code is added.

### VM tooling available

The cloud VM includes:

- **Git** — repository is checked out at `/workspace`
- **Node.js** (v22 via nvm) with **npm**, **pnpm**, and **yarn**
- **Python 3.12**

When manifests appear (e.g. `package.json`, `pyproject.toml`, `docker-compose.yml`), re-scan the repo root and `README.md` for setup instructions and update this section with service-specific startup notes.

### Services

| Service | Status |
|---------|--------|
| *(none defined)* | No runnable services in the repository |

### Lint / test / run

No scripts are defined until dependency manifests and source code are added. After the first stack is committed, document the standard commands here (for example `pnpm install`, `pnpm dev`, `pnpm test`, `pnpm lint`).

### Update script

The VM update script is a no-op (`true`) because there are no project dependencies to refresh on startup.
