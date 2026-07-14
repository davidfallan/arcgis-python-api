# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repository is

This is the **content/documentation gallery** for the ArcGIS API for Python — **not** the source code of the `arcgis` library itself. It contains Jupyter notebooks (guides, samples, labs) plus the Esri-internal tooling that publishes those notebooks to ArcGIS Online (AGOL) organizations. The `arcgis` package is a third-party dependency here, consumed by the notebooks.

Consequences of this:
- Almost all "code" lives inside `.ipynb` notebooks. There is no repo-wide build step, and most notebooks are not "run" so much as executed cell-by-cell against a live portal. (`.gitattributes` marks `*.ipynb` as `linguist-language=Python` so GitHub reports the repo as Python.)
- There is no automated test suite for notebook content; correctness is verified by executing notebooks against a live GIS.
- Changes are usually notebook edits reviewed by humans, following the notebook conventions below.
- The **one genuinely runnable application** is the Azure Functions sample in `samples/devops_azure_functions/` (see below).

## Environment setup

The `arcgis` package is distributed via the `esri` conda channel (not on the default PyPI in a fully-featured form). Two equivalent definitions exist:

```bash
# pixi (pinned versions — arcgis 2.4.1, python 3.11)
pixi install
pixi shell                      # base environment
pixi shell -e mapping           # adds arcgis-mapping 4.31 for map widgets

# or conda/mamba
conda env create -f environment.yml   # channels: defaults, esri
```

Docker images for running the notebooks are defined in `docker/` (`NotebookImage.Dockerfile`, `LambdaBaseImage.Dockerfile`).

## Directory layout

- `guide/` — numbered guide chapters (`01-getting-started` … `18-working-with-AI-capabilities`), the conceptual documentation as notebooks.
- `samples/` — sample notebooks grouped by audience (`01_get_started`, `02_power_users_developers`, `03_org_administrators`, `04_gis_analysts_data_scientists`, `05_content_publishers`).
- `labs/` — short hands-on lab notebooks.
- `misc/` — publishing/state-management tooling (see below).
- `static/` — `thumbnails/`, `img/`, `video/` assets referenced by `items_metadata.yaml`.
- `items_metadata.yaml` — the manifest of publishable notebooks: title, `path`, `thumbnail`, snippet, description, tags. Every sample uploaded to AGOL has an entry here.
- `update_items.py` — the uploader (see below).
- `apidoc/` — points to the separately-hosted API reference (the reference docs are not built from this repo).

## The publishing pipeline (Esri-internal)

These scripts are run by Esri staff against real portals; they are not part of a normal contributor's workflow, but understand them before editing anything under `misc/` or `items_metadata.yaml`.

- **`update_items.py`** — reads `items_metadata.yaml`, converts each notebook to HTML for the item preview, stamps it with an ArcGIS Notebook runtime (Standard / Advanced / Advanced+GPU), and uploads it as a `Notebook` item to a portal. Invoked as:
  ```bash
  python update_items.py -u <username> -p <password> -r <portal_url> [-ver <version>] [--replace-profiles]
  ```
- **`misc/tools/replace_profiles.py`** — rewrites placeholder profile names (`your_online_profile`, `your_enterprise_profile`) in all notebooks under `guide/`, `samples/`, `labs/` into real credential kwargs before upload. Run via `update_items.py --replace-profiles`. Do not commit notebooks containing real credentials — notebooks in the repo use the placeholder profile names.
- **`misc/setup.py` / `misc/teardown.py`** — prepare/clean the test AGOL orgs (delete users/groups/items, set up the tracker user) before and after a full notebook run. Configuration (accounts to preserve vs. purge, service prefixes) lives in `misc/_common.py`.

## Notebook authoring conventions

New and edited notebooks must follow the checklist in `PULL_REQUEST_TEMPLATE.md`. The load-bearing rules:

- **Filename**: `all_lowercase_underscore_delimiter.ipynb`.
- **Imports** go in the first cell, ordered: standard library, then third-party, then `arcgis` imports.
- **GIS instantiation** must be one of: `GIS()`, `GIS('home')`, `GIS('pro')`, `GIS(profile="your_online_portal")`, or `GIS(profile="your_enterprise_portal")` — never hard-coded credentials.
- **Images** are embedded as base64 (`<img src="base64str_here">`), never external URLs. Map widgets must include a static preview image (`mapview_inst.take_screenshot()`).
- **File paths** use `os.path.join()`, never OS-specific separators.
- **Formatting**: code is formatted with Jupyter Black.
- If a notebook needs org setup/teardown, add it to `misc/setup.py` / `misc/teardown.py`. Staged portal items should be created under the `api_data_owner` account and fetched in-notebook via `gis.content.get(...)`.
- Only re-run the cells you changed — avoid re-executing an entire notebook unless necessary, so diffs stay minimal.

## The Azure Functions sample (only runnable app)

`samples/devops_azure_functions/` is a standalone Azure Functions app (`function_app.py`, `host.json`, `requirements.txt` pinning `azure-functions` + `arcgis==2.4.1`). It has its own VS Code run/debug config (`.vscode/`), keyed to this subpath:

```bash
cd samples/devops_azure_functions
python -m venv .venv && .venv/bin/python -m pip install -r requirements.txt
func host start   # Azure Functions Core Tools; VS Code task "func: host start" does this
```

Debug via the "Attach to Python Functions" launch config (debugpy on port 9091). The recommended VS Code extensions (`ms-azuretools.vscode-azurefunctions`, `ms-python.python`) exist for this sample.

## Contribution / branch flow

Per `CONTRIBUTING.md`, upstream Esri uses two target branches:
- **`dev_site_current`** — fixes to existing notebooks (typos, bugs).
- **`dev_site_next_release`** — brand-new sample notebooks for the next API release.

## CI

GitHub Actions (`.github/workflows/`) only build the Docker images and, on release publish, zip `samples/` into `samples.zip` and attach it to the release. There is no lint/test CI gate on notebook content.
