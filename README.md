# dsa-finals-psu

Unsorted data in, sorted data out, with every compare and swap shown.

## Setup on Windows

Double-click `scripts\setup.cmd`, or run it from a terminal:

```bat
scripts\setup.cmd
```

It installs Node LTS, Git, VS Code and GitHub Desktop through winget, refreshes PATH, and prints the versions with `SETUP OK`. Running it again is safe.

If winget is missing, install these by hand and reopen the terminal:

| Tool           | Source                        |
| -------------- | ----------------------------- |
| Node LTS       | https://nodejs.org            |
| Git            | https://git-scm.com           |
| VS Code        | https://code.visualstudio.com |
| GitHub Desktop | https://desktop.github.com    |

Frontend only, no database or backend:

```bat
cd frontend
npm ci
npm run dev
```

Then open http://localhost:5373.

## Host

Backend, in `backend/`:

```sh
npm ci
npm run dev
```

`DATABASE_URL` comes from compose and points at the `postgres` service. Running the backend outside compose means exporting one yourself: `DATABASE_URL=... npm run dev`.

Frontend, in `frontend/`:

```sh
npm ci
npm run dev
```

`flake.nix` supplies Node 24 and `playwright-mcp` to `nix develop` and direnv, and `.envrc` exports `.env` and `backend/.env` into that shell.

## Docker and Makefile

```sh
cp .env.example .env
cp backend/.env.example backend/.env
make build
make up
```

`compose.yml` sets the backend's `DATABASE_URL` from the `postgres` service, so `backend/.env` only has to exist.

## Commands

| Command                          | Does                                                  |
| -------------------------------- | ----------------------------------------------------- |
| `make build`                     | build dev images                                      |
| `make up`                        | free ports, start the dev stack                       |
| `make down` / `make clean`       | stop, stop and delete the dev volume                  |
| `make logs` / `make ps`          | follow logs, list containers                          |
| `make exec`                      | Biome, tsc, audit and outdated in both dev containers |
| `make lint`                      | Biome fix in both dev containers                      |
| `make shell` / `make psql`       | shell in the backend, psql into `DATABASE_URL`        |
| `make migrate` / `make rollback` | node-pg-migrate up / down                             |
| `make new-migration name=x`      | create a migration file                               |
| `make check-ports`               | free 5373/4100/5433 from other compose projects       |

## Architecture

```mermaid
---
config:
  layout: elk
---
flowchart TB
 subgraph Client["Public Internet"]
        Browser["Browser"]
  end

 subgraph Local["docker compose (project dsa-finals-psu-dev)"]
        subgraph ComposeWeb["dsa-finals-psu_frontend_dev :5373"]
            DevVite["Vite dev server (HMR, polling)"]
            DevProxy["Proxy /api (prefix kept, DEVELOPMENT_BACKEND_URL=http://backend:4100)"]
        end

        subgraph ComposeApi["dsa-finals-psu_backend_dev :4100"]
            DevServe["tsx watch src/serve.ts (SIGTERM drains pool)"]
            DevHono["Hono 4 (GET /api/healthz)"]
            DevPool["pg pool (DATABASE_URL)"]
        end

        subgraph ComposeData["Data"]
            Pg[("postgres:18-alpine :5433")]
            Psql["dsa-finals-psu_psql_dev (profile tools, psql DATABASE_URL)"]
            Migrate["node-pg-migrate (backend/migrations)"]
        end

        subgraph ComposeNet["Networks"]
            NetApp["app (egress)"]
            NetDb["db (internal)"]
        end

        subgraph ComposeVol["Volumes"]
            VolPg["postgres_data"]
            VolNm["anonymous node_modules"]
        end
  end

 subgraph Workflow["Makefile Workflow"]
        MPorts["check-ports (port-claimer.sh, 5373 4100 5433)"]
        MUp["make up"]
        MBuild["make build / buildcache"]
        MDown["make down / clean"]
        MLogs["make logs / ps"]
        MLint["make lint (biome --fix --unsafe)"]
        MExec["make exec (lint, typecheck, audit, outdated, prune)"]
        MShell["make shell"]
        MPsql["make psql"]
        MMigrate["make migrate / rollback / new-migration"]
        MPorts --> MUp
        MLint --> MExec
  end

 subgraph GitHub["GitHub Platform"]
        subgraph CI["CI workflow (push and PR to main, paths frontend/** backend/**)"]
            CiInstall["npm ci (Node 24, matrix frontend + backend)"]
            CiLint["Biome --fix --unsafe"]
            CiFormat["git diff --exit-code"]
            CiTypes["tsc --noEmit"]
            CiBuild["build"]
            CiAudit["npm audit (informational)"]
            CiInstall --> CiLint --> CiFormat --> CiTypes --> CiBuild --> CiAudit
        end

        subgraph Protection["Branch protection (main)"]
            PrRule["pull request, 1 approval, admins enforced"]
        end

        PrRule --> CI
  end

    Browser -- "http://localhost:5373" --> DevVite
    DevVite --> DevProxy
    DevProxy -- "/api/healthz" --> DevServe
    DevServe --> DevHono
    DevServe --> DevPool
    DevPool -- "DATABASE_URL" --> Pg
    Psql -.-> Pg
    Pg -.-> VolPg
    ComposeApi -.-> NetDb
    ComposeWeb -.-> NetApp

    MUp --> Local
    MBuild --> Local
    MDown --> Local
    MLogs --> Local
    MExec --> Local
    MShell --> Local
    MPsql --> Psql
    MMigrate --> Migrate
    Migrate -- "make migrate" --> Pg
```

## Decisions

| Decision                                                                                 | Why                                                                                                                                                                 |
| ---------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| TypeScript backend, Javascript frontend                                                  | Types pay where a mistake is quiet: SQL, storage, limits. On the frontend the mistake is on screen, and a type gate only stops the people who do not read types.    |
| Hono over Express                                                                        | Web-standard handlers and a typed context. Express as alternative as the reference for auth and middleware once routes exist.                                       |
| Plain Vite 8 over Vite+                                                                  | Vite+ bundles Vite, Vitest, Oxlint, Oxfmt and turbo behind a global installer and would replace Biome. Two services do not need that consolidation.                 |
| No Tailwind                                                                              | No UI design yet. Plain CSS for lessen complexity with separation of concerns .                                                                                     |
| No test runner                                                                           | Lowered-tier app: a test earns its place when the failure it catches costs more than the test. CI still gates lint, format, typecheck and build, and reports audit. |
| node-pg-migrate                                                                          | TypeScript runner with up and down in one file, no extra service.                                                                                                   |
| `/api` owned by the backend                                                              | The prefix is part of the route, so a path means the same thing in the code and in dev, and nothing rewrites it.                                           |
