# 🧑‍💻 Local Development

Use `scripts/dev/run` as the normal entrypoint for local-source or image-based development.

## ✅ Prerequisites

- **Docker Compose v5.1.4 or newer** Required

  ```bash
  docker compose version   # expect v5.1.4 or greater
  ```
  
- A `.env` file in the repo root. See [configuration.md](configuration.md).
- `uv` installed for API-related helpers such as `scripts/dev/load-data`.
- Local checkouts of the services you want to edit when using local source mode.

By default, local source mode expects sibling repositories:

```text
<bluecore-repos-directory>
  |-- bluecore-stack/
  |     `-- nginx/toolbox/   <- graph-toolbox (Git submodule)
  |-- bluecore_api/
  |-- bluecore-workflows/
  |-- bluecore-models/
  |-- marva_editor/
  |-- sinopia_editor/
  |-- dctap-dancer/   <- blue-core-lod/dctap-dancer (runs with Marva)
```

`bluecore-models` is included because the local API and workflows import it 
directly. See [bluecore-models.md](bluecore-models.md) for model-code reload 
behavior and migrations.

`graph-toolbox` is the one dependency that is *not* a sibling checkout: it is a 
Git submodule pinned inside this repo at `nginx/toolbox`. See 
[graph-toolbox is a submodule, not a sibling](#-graph-toolbox-is-a-submodule-not-a-sibling).

If your layout differs, set the shared local repository path variables before 
running `scripts/dev/run` or `scripts/dev/update-stack`:

Default values live in `scripts/dev/local-repo-paths`.
```bash
export LOCAL_BLUECORE_API_DIR=/path/to/bluecore_api
export LOCAL_BLUECORE_WORKFLOWS_DIR=/path/to/bluecore-workflows
export LOCAL_BLUECORE_MODELS_DIR=/path/to/bluecore-models
export LOCAL_MARVA_DIR=/path/to/marva_editor
export LOCAL_SINOPIA_DIR=/path/to/sinopia_editor
export LOCAL_DCTAP_DANCER_DIR=/path/to/dctap-dancer
export LOCAL_BLUECORE_AIRFLOW_COMMON_DIR=/path/to/bluecore-airflow-common
export LOCAL_GRAPH_TOOLBOX_DIR=/path/to/graph-toolbox  # the Airflow plugin
```
`scripts/dev/run`, `scripts/dev/update-stack`, and `scripts/dev/load-data` use 
the `local-repo-paths`.

## 🔄 Keep Blue Core Repositories Current

Use `scripts/dev/update-stack` to rapidly install, check, and update the 
repositories used by local source mode.

The script knows the default repository paths and base branches:

| Repository | Path variable | Default location | Base branch |
|---|---|---|---|
| `bluecore_api` | `LOCAL_BLUECORE_API_DIR` | sibling `../bluecore_api` | `main` |
| `bluecore-models` | `LOCAL_BLUECORE_MODELS_DIR` | sibling `../bluecore-models` | `main` |
| `bluecore-workflows` | `LOCAL_BLUECORE_WORKFLOWS_DIR` | sibling `../bluecore-workflows` | `main` |
| `sinopia_editor` | `LOCAL_SINOPIA_DIR` | sibling `../sinopia_editor` | `main` |
| `marva_editor` | `LOCAL_MARVA_DIR` | sibling `../marva_editor` | `bluecore-dev-mvp` |
| `dctap-dancer` | `LOCAL_DCTAP_DANCER_DIR` | sibling `../dctap-dancer` | `bluecore-dev-mvp` |
| `bluecore-airflow-common` | `LOCAL_BLUECORE_AIRFLOW_COMMON_DIR` | sibling `../bluecore-airflow-common` | `main` |
| `graph-toolbox` (Airflow plugin) | `LOCAL_GRAPH_TOOLBOX_DIR` | sibling `../graph-toolbox` | `main` |

```bash
./scripts/dev/update-stack --install  # clone missing repos, init the submodule, seed .env files
./scripts/dev/update-stack --check    # fetch and report current/ahead/behind/diverged
./scripts/dev/update-stack            # pull base branches; merge into feature branches
./scripts/dev/update-stack --rebase   # rebase feature branches instead of merging
```

### What `--install` does

`--install` only installs; it never pulls, merges, or rebases a repo that is 
already present. For each repository it:

- clones the repo at its base branch if the checkout is missing, and
  initializes the `nginx/toolbox` submodule at its pinned commit;
- generates the repo's `.env` from `scripts/dev/env-templates/<repo>.env` when 
  the repo has no `.env` yet. Existing `.env` files are never overwritten, and 
  repos without a template (`bluecore-models`) are left alone. See 
  [env-templates.md](env-templates.md);
- seeds `bluecore-stack`'s own `.env` from 
  `scripts/dev/env-templates/bluecore-stack.env` when it is missing.


### 🧩 graph-toolbox is a submodule, not a sibling

`graph-toolbox` supplies the Nginx landing page and graph tooling served at 
`nginx/toolbox`, and it is wired into `bluecore-stack` as a Git submodule 
(see `.gitmodules`) rather than as a sibling checkout. That changes how 
`update-stack` treats it:

- **Install**: `--install` runs `git submodule update --init --recursive` 
  instead of cloning. (This is the same thing `git clone --recurse-submodules` 
  or a manual `git submodule update --init --recursive` does; running 
  `--install` after a plain clone is enough to populate it.)

- **Check**: `--check` compares the pinned commit against `origin/main` and reports how far 
  behind it is, and an update checks out `main` before pulling.
  
- **Updating**: `update-stack` (no flags) checks out `main` and pulls all the latest updates.
  `bluecore-stack` shows an unstaged change to `nginx/toolbox`. That change *is* the new pointer. Commit it to bump the stack to the newer `graph-toolbox`:

  If you leave it unstaged, the next `git submodule update` (or a fresh clone) 
  resets `nginx/toolbox` back to the old pinned commit and your update is 
  discarded.

### 🧰 Graph Toolbox and airflow-common in local Airflow

In local mode, the Airflow services run your local checkouts of
`bluecore-airflow-common` and `graph-toolbox` instead of the versions in the
Workflows image. Their `src/` folders are mounted and put first on `PYTHONPATH`,
and `scripts/dev/airflow-plugins/graph_toolbox.py` is mounted into Airflow's
plugins folder to register the Toolbox plugin, so no pip install is needed.

- Whatever branch each checkout is on is what runs. `update-stack` keeps them on
  the latest `main`; switch branches in `nginx/toolbox` or
  `../bluecore-airflow-common` to try other work.
- Open the Toolbox at http://localhost/workflows/graph-toolbox/ (log in at
  `/workflows/` first) or from the Toolbox item in Airflow's nav.
- The Airflow API server runs with hot reload in local mode
  (`scripts/dev/airflow-apiserver-reload.py`). Python, template and CSS/JS
  edits in the Toolbox, `bluecore-airflow-common` or
  `bluecore-workflows/ils_middleware/plugins`, and branch switches in those
  checkouts, restart it automatically. Refresh the page after a few seconds.
- The Toolbox's version (landing page, `/health`) comes from the checkout's
  `pyproject.toml`, since the package isn't pip-installed in this mode.

## 🚀 Run the Stack

No flag starts all local-source services. Subset flags are local-source only; 
`--image` always runs the full published-image stack.

```bash
./scripts/dev/run                    # everything
./scripts/dev/run --api              # core + API only
./scripts/dev/run --marva            # core + Marva + middleware
./scripts/dev/run --sinopia          # core + Sinopia
./scripts/dev/run --airflow          # core + Airflow
./scripts/dev/run --marva --sinopia  # combine flags
./scripts/dev/run --image            # published images via compose-dev.yaml
```

The first local-source run builds images and installs frontend dependencies, so 
it can take a few minutes. Postgres, Keycloak, Nginx, and the Blue Core API 
always start because the API runs database migrations. Nginx tolerates 
absent services; disabled routes return `502`, and the landing page greys them out.

In local mode, `run` first checks that every Blue Core repo is installed (the 
sibling checkouts and the `graph-toolbox` submodule). If any are missing it 
lists them all and stops before starting Docker, so Docker never creates empty 
placeholder folders. Install them with `./scripts/dev/update-stack --install`.

To run a service from a git worktree instead of its main checkout, put 
`--worktree NAME` right after its `--api`, `--marva`, `--sinopia`, or 
`--airflow` flag (Airflow worktrees are of `bluecore-workflows`). `run` looks 
for each worktree at `../NAME`, then in that service's repo folder (e.g. 
`../sinopia_editor/NAME`), and stops if neither exists:

```bash
./scripts/dev/run --sinopia --worktree t271-sinopia-derived-from
./scripts/dev/run --marva --worktree my-marva --sinopia --worktree my-sinopia
```

> [!NOTE]
> If you keep a service's worktrees inside its repo folder with the main 
> checkout beside them, e.g. worktrees in `../sinopia_editor/` and the main 
> repo in `../sinopia_editor/sinopia_editor`, update that service's default in 
> `scripts/dev/local-repo-paths` (or export the variable) to point at the main 
> checkout:
>
> ```bash
> : "${LOCAL_SINOPIA_DIR:=$ROOT_DIR/../sinopia_editor/sinopia_editor}"
> ```
>
> Otherwise runs without `--worktree`, and `update-stack`, look for the repo at 
> `../sinopia_editor` and report it missing.

## 🔁 Live Reload Behavior

| Service | URL | Live reload behavior |
|---|---|---|
| Blue Core API | `http://localhost/api` | `fastapi dev` autoreload with `src/` mounted |
| Workflows / Airflow | `http://localhost/workflows` | DAG and task code mounted into Airflow services |
| Marva | `http://localhost/marva/` | Vite HMR |
| Marva middleware | internal | `node --watch` |
| Sinopia | `http://localhost/sinopia/` | webpack dev server through Nginx |

## 🛑 Bring the Stack Down

Use `scripts/dev/down` to tear everything down.

```bash
./scripts/dev/down            # stop & remove all containers + the network
./scripts/dev/down --volumes  # also delete named volumes (Postgres data)
```

Prefer it over a bare `docker compose down`. A plain `down` defaults to 
`compose.yaml` (not `compose-local-dev.yaml`). It also skips profile-gated services 
(`flower`, `airflow-cli`, …), leaving them running and holding the 
network open (`Resource is still in use`). The wrapper ensures whole stack and 
its network come down cleanly.

## 🔄 Recreate Containers After Compose or Nginx Changes

If you change compose files or Nginx configuration, recreate the stack:

```bash
./scripts/dev/down
./scripts/dev/run <flags>
```

## 📥 Load Data

`scripts/dev/load-data` ingests a Bibframe JSON-LD document into the running 
local stack. It runs the `bluecore` CLI from the sibling `bluecore_api` project 
and points it at the Nginx-fronted local stack.

```bash
./scripts/dev/load-data https://example.org/some/batch.jsonld
./scripts/dev/load-data  # prompt for bundled sample dev data
```

If `bluecore_api` is not in the default sibling location, set `LOCAL_BLUECORE_API_DIR` 
or the legacy `BLUECORE_API_DIR` override:

```bash
LOCAL_BLUECORE_API_DIR=/path/to/bluecore_api ./scripts/dev/load-data
```

## 🧩 Load Resource Templates

`scripts/dev/load-profiles` loads Sinopia Resource Templates into the running 
local stack by pulling them from a remote bluecore instance. 

```bash
./scripts/dev/load-profiles                        # prompt, then pull from the default remote
./scripts/dev/load-profiles https://dev.bcld.info  # pull from a specific remote
```

## 🧹 Clearing Development Data

`scripts/dev/clear-data` is the companion to `load-data`: it deletes loaded 
Bibframe resources out of the local `bluecore` database so you can start from a 
clean slate without restarting the stack.

```bash
./scripts/dev/clear-data                 # delete every resource
./scripts/dev/clear-data --keep-profiles # keep the Sinopia Resource Templates
./scripts/dev/clear-data --uploads       # also delete uploaded batch files in uploads/
./scripts/dev/clear-data --yes           # skip the confirmation prompt
```

Useful for when you want to re-ingest the same batch without duplicate resources, 
or when you are testing ingest behavior on an empty database.

It only removes *data*. The schema and `alembic_version` survive, so the running 
API does not re-migrate and the stack keeps serving. To throw away everything, 
including the Keycloak realm, Airflow history, and the Postgres volume itself, 
use `./scripts/dev/down --volumes` instead.

## 🐢 Find Slow Queries

Postgres can log how it ran each slow query (its plan), so you can see whether 
a query used an index or scanned the whole table. This is off by default and is 
for local dev only.

1. In `.env`, set how slow a query must be (in milliseconds) before it is logged:

   ```bash
   POSTGRES_EXPLAIN_SLOW_QUERY_MS=200  # queries slower than 200 ms
   POSTGRES_EXPLAIN_SLOW_QUERY_MS=0    # every query
   POSTGRES_EXPLAIN_SLOW_QUERY_MS=-1   # off (the default, also when not set)
   ```

2. Recreate Postgres so it picks up the change.


3. Follow the plans in color, then run a search (or anything else) in the API:

   ```bash
   ./scripts/dev/database/explain              # new plans only
   ./scripts/dev/database/explain --since 10m  # also the last 10 minutes
   ```

The script starts by showing the `.env` value next to the one Postgres is using, 
and warns if logging is off or Postgres still needs a restart. In the plans:

| Color | Meaning |
|---|---|
| Yellow | How long the query took (red when 100 ms or more) |
| Cyan / magenta | The SQL and its parameters |
| Red | Full table scans and rows thrown away (usually the slow part) |
| Green | Index lookups (usually the fast part) |
