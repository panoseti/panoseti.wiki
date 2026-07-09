# Grafana Dashboard Provisioning
<img width="100%" height="auto" alt="Grafana-metadata-dashboards" src="https://github.com/user-attachments/assets/cc899c9d-9a0f-4de5-a5e6-a5e58017d1cf" />

The `grafana/` submodule ([panoseti/grafana](https://github.com/panoseti/grafana)) manages "Infrastructure as Code" (IaC) configuration for PANOSETI's Grafana instance — dashboards and datasources are version-controlled, reproducible, and recoverable, rather than living only in a live Grafana database.

For how this fits into the head node's deployment (compose service, UID pinning, data-dir ownership), see [Deploying the Modernized Control System](Deploying-the-Modernized-Control-System). This page covers the provisioning workflow and the sync tool itself.

---

## Workflow Overview

Grafana doesn't support two-way sync natively between its live database and version-controlled JSON files, so this uses a **"ClickOps to Git"** workflow:

1. **Provision**: Grafana launches and loads dashboards from the `dashboards/` directory (bind-mounted read-only into the container).
2. **Edit**: users edit dashboards in the Grafana UI — enabled via `allowUiUpdates: true` in the provisioning config, so edits aren't rejected as "provisioned, read-only."
3. **Sync**: an administrator runs `sync_grafana.py` to pull UI changes back down to the local `dashboards/` JSON files.
4. **Commit**: changes are committed to Git, making the live edit permanent and reproducible for the next deployment.

UI edits land in Grafana's own sqlite database (persisted at `${PSETI_DATA_DIR}/grafana` in the production compose setup), not automatically back in the JSON files — step 3 is what closes that loop deliberately, rather than automatically, so an administrator reviews what's being committed.

---

## Setup

### 1. Install dependencies

```bash
pip install requests python-slugify
```

### 2. Create a service account

The sync script needs a Service Account Token to talk to Grafana:

1. Log in to Grafana as Admin.
2. **Administration** → **Users and access** → **Service Accounts** → **Add service account**.
   - Name: `SyncBot`
   - Role: `Viewer` (safe for pulling) or `Admin` (if pushing is needed later)
3. **Add token** → **Generate token** → copy it (e.g. `glsa_...`).

---

## Usage — `sync_grafana.py`

Compares the live Grafana dashboards against your local JSON files.

### Dry run (default — nothing written to disk)

```bash
export GRAFANA_API_KEY="glsa_YOUR_TOKEN_HERE"
python3 sync_grafana.py
```

### View diffs

```bash
python3 sync_grafana.py --diff
```

### Save changes (the actual "sync")

```bash
python3 sync_grafana.py --sync
```

### CLI options

| Flag | Description |
|---|---|
| `--key <token>` | Service Account Token (or use `GRAFANA_API_KEY` env var) |
| `--url <url>` | Grafana URL (default: `http://localhost:3000`) |
| `--dir <path>` | Output directory (default: `./grafana_provisioning/dashboards`) |
| `--sync` | **Required to save.** If omitted, runs read-only. |
| `--diff` | Prints colored line-by-line diffs of changes |

---

## Directory Structure

- `datasources/` — YAML configurations for InfluxDB, Loki, etc.
- `dashboards/` — JSON models of the dashboards.
- `sync_grafana.py` — the bridge tool described above.
- `Dockerfile` — builds the custom Grafana image with these files pre-loaded.

---

## Deployment Notes

`control/deploy/docker-compose.headnode.yml`'s `grafana` service bind-mounts `grafana_provisioning/dashboards|datasources` straight from this submodule (read-only) and persists Grafana's own sqlite DB (dashboards/alerts/auth state) at `${PSETI_DATA_DIR}/grafana`.

**UID gotcha**: the `grafana/grafana:latest` image runs as UID 472, GID 0 by default (not root) — the compose service pins `user: "472:0"` to match. If Docker auto-creates `${PSETI_DATA_DIR}/grafana` as `root:root` (a fresh/never-provisioned data dir), the container crash-loops on `mkdir: can't create directory '/var/lib/grafana/plugins': Permission denied`. Fix with:
```bash
chown -R 472:0 ${PSETI_DATA_DIR}/grafana
```
This is the same class of issue as Loki's own UID-472-equivalent fix (`10001:10001`) documented in [Telemetry Service §Infrastructure](gRPC-Telemetry-Service#infrastructure-loki--grafana) — both stem from Docker defaulting a fresh bind-mount to root ownership when the image itself runs as an unprivileged, fixed UID.

`dashboard.yml` sets `editable: true` + `allowUiUpdates: true` (the setting that makes step 2 of the workflow above possible) — hand-edit the JSON under `grafana_provisioning/` and redeploy for source-controlled changes instead of relying solely on live UI edits.
