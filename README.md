# Blue Core Stack

`bluecore-stack` is the Docker Compose orchestration layer for local Blue Core 
development and integration testing. It wires together the Blue Core API, Blue Core 
Workflows/Airflow, Keycloak, Nginx, Postgres, Marva, DCTap Dancer (Marva's
template editor), Sinopia, and supporting services.

Application source code lives in sibling repositories such as `bluecore_api`, 
`bluecore-workflows`, `marva_editor`, `dctap-dancer`, and `sinopia_editor`. This repository starts 
those services either from published container images or from local checkouts 
with live reload.

Blue Core is deployed in the following environments:
- **[dev.bcld.info](https://dev.bcld.info)** Development environment running in 
  AWS as an EC2 instance. Once the Stanford University Libraries on-premises 
  development environment, currently hosted at [https://bluecore-dev.stanford.edu/](https://bluecore-dev.stanford.edu/) 
  is ready, we will migrate the bcld.info top-level DNS to use the on-premises server and remove the 
  AWS environment.
- **[stage.bcld.info](https://stage.bcld.info)** Staging environment hosted at Stanford University
  Libraries, currently being built but will be available early in Work Cycle two. The same server also
  serves [bluecore-stage.stanford.edu](https://bluecore-stage.stanford.edu) with its own TLS
  certificate — both domains serve the full stack
  (see [Two domains on one host](docs/deploy.md#-two-domains-on-one-host)).
- **[bcld.info](https://bcld.info)** Production Blue Core environment hosted at Stanford University
  Libraries, will start to be be available in Work Cycle Three, with actual production use occurring
  in the first half of 2027.

## 📐 Blue Core Technical Stack
```mermaid
graph LR;
    sinopia["Sinopia"] --> keycloak["Keycloak"]
    marva["Marva"] --> keycloak
    marva -- "Workspaces/Templates" --> dancer["DCTap Dancer"]
    dancer --> keycloak
    graph_toolkit["Graph Toolkit"] --> keycloak
    notebooks@{ shape: docs, label: "Jupyter Notebooks"} --> keycloak

    keycloak <--> api["Blue Core API"]
    keycloak <--> workflows["Blue Core Workflows (Airflow)"]
    api <--> db[("Blue Core Database")]
    api --> workflows
    workflows <--> db
    api <--> ai_agents@{ shape: procs, label: "LLM AI Agents"}
    ai_agents <--> workflows
    ai_agents <--> db
```

## 🚀 New Developer Quick Start

> ⚠️ Requires **Docker Compose v5.1.4 or newer** (`docker compose version`).
> See [docs/local-development.md](docs/local-development.md#-prerequisites).

1. Clone this repository with submodules:

   ```bash
   git clone --recurse-submodules https://github.com/blue-core-lod/bluecore-stack.git
   cd bluecore-stack
   ```

   If you already cloned without submodules, run:

   ```bash
   git submodule update --init --recursive
   ```

2. Create `.env` in the repository root.

   Use the local development values in [docs/configuration.md](docs/configuration.md). These settings provide local Airflow, Keycloak, database, Marva, and redirect configuration.

3. Decide how you want to run the stack.

   For normal application development and integration testing, keep repos organized in this structure:

   ```text
   <bluecore-repos-directory>
     |-- bluecore-stack/
     |     `-- nginx/toolbox/   <- graph-toolbox (Git submodule)
     |-- bluecore_api/
     |-- bluecore-workflows/
     |-- bluecore-models/
     |-- marva_editor/
     |-- dctap-dancer/      <- Marva's template editor (runs with Marva)
     |-- sinopia_editor/
   ```
   > 📝 Tip: You can run `./scripts/dev/update-stack --install` to quickly clone 
   > any missing sibling repositories into the required default paths, initialize the 
   > `graph-toolbox` submodule, and seed each repo's local `.env` (including this one's) 
   > from `scripts/dev/env-templates/`. See [docs/env-templates.md](docs/env-templates.md) 
   > and [docs/local-development.md](docs/local-development.md#-graph-toolbox-is-a-submodule-not-a-sibling).

   Then start the local-source stack:

   ```bash
   ./scripts/dev/run
   ```

   To run the full stack from published images instead:

   ```bash
   ./scripts/dev/run --image
   ```

   To run in production envrionment:

   ```bash
   ./scripts/prod/run
   ```

4. Open the local landing page:

   ```text
   http://localhost/
   ```

   Nginx routes the main services under this host:

   | Service | URL |
   |---|---|
   | Blue Core API | `http://localhost/api` |
   | Airflow / Workflows | `http://localhost/workflows` |
   | Keycloak | `http://localhost/keycloak` |
   | Marva | `http://localhost/marva/` |
   | DCTap Dancer (Marva templates) | `http://localhost/marva/dancer/` |
   | Sinopia | `http://localhost/sinopia/` |

5. Sign in with local development credentials.

   Airflow uses the imported Keycloak realm. Use username `developer` and password `123456`. See [docs/keycloak.md](docs/keycloak.md) for all local accounts and realm export steps.

6. Additional training resources, including some helpful jupyter notebooks, are located in the [training](training) folder.

## 🛠️ Common Tasks

| Task | Command or doc                                                                                                    |
|---|-------------------------------------------------------------------------------------------------------------------|
| Run local development stack | `./scripts/dev/run`                                                                                               |
| Bring the stack down | `./scripts/dev/down` ([Local development](docs/local-development.md#-bring-the-stack-down))                       |
| Run a subset | `./scripts/dev/run --sinopia` ([Local development](docs/local-development.md#run-the-stack))                      |
| Run a service from a git worktree | `./scripts/dev/run --sinopia --worktree NAME` ([Local development](docs/local-development.md#-run-the-stack)) |
| Keep sibling repos + submodule current | `./scripts/dev/update-stack` ([Local development](docs/local-development.md#-keep-blue-core-repositories-current)) |
| Load sample or remote JSON-LD data | `./scripts/dev/load-data` (**Airflow running required**)                                                          |
| Load Sinopia resource templates | `./scripts/dev/load-profiles` ([Local development](docs/local-development.md#-load-resource-templates))            |
| Run integration tests | `./scripts/test/integration-tests.sh`                                                                             |
| Export local Keycloak realm config | `./scripts/export-keycloak-realm.sh`                                                                              |

## 📚 Documentation

- ⚙️ [Configuration](docs/configuration.md): required `.env` values and local defaults.
- 🚀 [Deployment](docs/deploy.md): env values to change before a public-facing deploy.
- 🧑‍💻 [Local development](docs/local-development.md): local-source mode, image mode, subset starts, live reload, and data loading.
- 🧱 [Developing bluecore-models](docs/bluecore-models.md): local model-code reload behavior and migrations.
- 🔐 [Keycloak](docs/keycloak.md): local users, admin login, realm import/export, and Airflow auth.
- 💃 [DCTap Dancer](docs/dctap-dancer.md): Marva's template editor, its "Blue Core" workspace, where profiles are stored, and releases.
- 🧪 [Integration testing](docs/integration-testing.md): local test runner, dev mode, branch refs, local sources, and workflow parity.
- 🖥️ [UI testing](docs/ui-testing.md): browser-driven tests and Playwright debugging.
- 🏗️ [Architecture](docs/architecture.md): compose files, service topology, and Nginx routing.

## 📝 Notes

- The first local-source run builds images and installs frontend dependencies, so it can take a few minutes.
- If a service is disabled in subset mode, the landing page greys it out and refreshes its status periodically.
- `--worktree NAME` follows `--api`, `--marva`, `--sinopia`, or `--airflow` and can be repeated, e.g. `./scripts/dev/run --marva --worktree my-marva --sinopia --worktree my-sinopia`. Each worktree is looked up at `../NAME`, then `../<repo>/NAME` (e.g. `../sinopia_editor/NAME`).
- If you keep worktrees in `../sinopia_editor/` with the main repo at `../sinopia_editor/sinopia_editor`, update `LOCAL_SINOPIA_DIR` in `scripts/dev/local-repo-paths` to point at the main checkout (likewise for the other repos). See [Local development](docs/local-development.md#-run-the-stack).
