# 001. New version in a `web/` folder of the existing repository

## Context

site-monitor exists as a Python API (FastAPI, SQLite, Prometheus metrics) at the repository root, with its own README, CI and 12 decision records. The goal is now a full-stack web application (React + TypeScript UI, Node.js + TypeScript REST API, MongoDB) that monitors websites and displays their status and statistics. The Python version must stay untouched. Both versions are portfolio pieces.

## Options

| Option | Pros | Cons |
|---|---|---|
| New repository | Dedicated README, CI and history; can be pinned separately on GitHub | Two repositories to maintain; the link between them is manual |
| **`web/` folder in this repository (monorepo)** | One repository tells the whole story of the project; one pin on GitHub | Root README and CI describe the Python version; mixed commit history; two CI workflows needed |
| Separate branch | Nothing changes on `main` | Recruiters only look at the default branch, so the work would be invisible |

## Decision

Monorepo: the new version lives in `web/`, with its own `CLAUDE.md` and `docs/decisions/` (numbering restarts at 001). The final goal is one web application that monitors websites and shows their statistics, and the developer prefers to keep the whole project in one place.

## Consequences

- No Python file is modified. New commits are added to the shared history, and the existing commits are not rewritten.
- The web CI will be a separate workflow, triggered only by changes under `web/**`.
- The existing Python CI also runs on changes under `web/`. This is harmless but wastes minutes. A `paths-ignore` filter would mean editing the Python workflow, so it needs the developer's agreement.
- The root README still describes only the Python version. A link to `web/` will be proposed in step 4, with the developer's agreement.
- The two versions are independent applications. The web API does not call the Python API.
