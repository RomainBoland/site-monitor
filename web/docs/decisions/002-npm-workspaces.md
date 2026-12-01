# 002. npm with workspaces as package manager

## Context

The web version has two JavaScript/TypeScript packages, the API (`web/server`) and the UI (`web/client`), in the `web/` folder of the monorepo ([001](001-monorepo-web-folder.md)). They need a package manager that installs dependencies reproducibly, locally, in Docker and in CI. Node.js v24 and npm 11 are already installed on the development machine.

## Options

| Option | Pros | Cons |
|---|---|---|
| **npm + workspaces** | Ships with Node, nothing extra to install; the most widely used, known by every tutorial and CI; `npm ci` gives exact, reproducible installs | Slower; larger `node_modules`; lets code import a package it did not declare if another package pulled it in |
| pnpm + workspaces | Faster, saves disk space; strict: blocks undeclared imports; popular in monorepos | One more tool to enable (corepack) or install, also in CI and Docker; symlinked `node_modules` occasionally confuses tools |
| Yarn 4 | Solid workspaces | Its default Plug'n'Play mode adds complexity; less common in new projects |

## Decision

npm with workspaces. `web/package.json` declares the `server` and `client` workspaces, so there is one lockfile (`web/package-lock.json`) and one `npm ci` installs everything. With only two packages, pnpm's speed and disk savings do not matter, and using the tool that ships with Node removes setup steps in CI and Docker.

## Consequences

- `web/package-lock.json` is committed; CI and Docker use `npm ci`, never `npm install`.
- The Node.js version will be pinned (`engines` field and/or `.nvmrc`) when the packages are created. The exact LTS version must be checked against the official Node.js release schedule at that time.
- npm does not block undeclared imports: each package must declare every dependency it imports, and reviews should check it.
- Switching to pnpm later is cheap: same `package.json` files, a new lockfile.
