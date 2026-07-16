# Deploying the Modernized Control System

This guide covers deploying the modernized PANOSETI control stack: the unified gRPC services (`panoseti_grpc`), Docker-context-based DAQ node management (`pseti admin`), and Grafana Alloy/Loki log shipping. It assumes the branch you're deploying includes the `feature/admin-cli-deploy` work (zombie-hashpipe hardening, DaqData gateway config, `pseti admin` fixes) merged into `test-pseti` (or `dev`/`master` once that lands).

It complements, rather than replaces, the older bare-metal guides ([Setting up a head node](Setting-up-a-head-node), [Setting up a DAQ node](Setting-up-a-DAQ-node)) and the config file reference ([Configuration files](Configuration-files)). Read those first if you're unfamiliar with the six config files or the raw OS-level dependencies (Redis, InfluxDB, NTP, Hashpipe's build deps) — this guide focuses on what's different in the modernized deployment: how services are packaged and started, and how a multi-node/multi-dome observatory is described and brought up.

---

## 1. Architecture recap

```
Head Node                                    DAQ Node(s) (one container/host each)
┌─────────────────────────────┐              ┌───────────────────────────────────┐
│ pseti CLI (control/)         │   gRPC       │ pseti-grpc server --profile daq_node│
│ Redis, InfluxDB, Grafana     │◄────────────►│   daq_control  (StartDaq/StopDaq)  │
│ pseti-grpc server            │              │   daq_data     (edge role)         │
│   --profile gateway          │              │ Hashpipe (same container/PID ns)   │
│   telemetry + daq_data       │              │ Grafana Alloy (host network)       │
│     (role=gateway)           │              └───────────────────────────────────┘
│ Grafana Alloy + Loki         │                        ▲
└─────────────────────────────┘                         │ UDP (science + HK)
                                                          │
                                                   Quabos (4 per module)
```

Key modernized pieces:

- **Unified gRPC server** (`panoseti_grpc.server`) hosts `daq_control`, `daq_data`, and `telemetry` behind one process per profile (`daq_node`, `gateway`, `headnode`, `default`). See the root `CLAUDE.md` and `grpc/CLAUDE.md` for the full service matrix.
- **Two-server DaqData model**: each DAQ node runs `daq_data` in **edge** role (reads Hashpipe's UDS output); the head node runs `daq_data` in **gateway** role, fanning in from every edge node so consumers (`pseti show sci`, notebooks) connect to one endpoint instead of one per node. The gateway needs `daq_config_path`/`network_config_path` pointed at the site's config files — see `grpc/deploy/Dockerfile.daqnode` reference config `server_gateway.toml`.
- **`pseti admin`**: deploys/checks the DAQ node stack (gRPC server + Hashpipe + Alloy) over a Docker context per node, so the head node never needs a local Docker daemon to manage remote containers.
- **Grafana Alloy**: tails `{service}.jsonl` files under `/var/log/panoseti/*/*.jsonl` and ships them to Loki. This is gradually replacing the legacy gRPC `Log` RPC forwarding path (see [§6](#6-log-shipping-alloyloki-vs-the-legacy-grpc-path)).

---

## 2. Prerequisites

On the **head node**:
```bash
git clone --recurse-submodules https://github.com/panoseti/panoseti.git
cd panoseti && git checkout test-pseti   # or your deployment branch
pip install -r control/packages/requirements.txt
cd control && pip install -e ".[dev]"
cd ../grpc && pip install -e ".[dev]"
```

On each **DAQ node** you plan to manage via `pseti admin` (docker mode):
- Docker installed, and reachable over SSH from the head node.
- A **Docker context** pointing at it:
  ```bash
  docker context create pseti-daq-<name> --docker "host=ssh://<user>@<daq-node-ip>"
  docker --context pseti-daq-<name> ps   # sanity check
  ```
- Enough free disk (`.pff` files accumulate fast — see `data_config.json`'s `max_file_size_mb`).

For the **bare-metal** DAQ node path instead of Docker: `grpc/scripts/setup_panoseti_grpc.sh` installs a `panoseti_grpc` systemd unit and expects a `grpc-py314` conda env plus sudo access; see `pseti admin --help` and `control/CLI.md`'s `pseti admin` section.

---

## 3. Configure the observatory

This is unchanged in shape from the classic setup — see [Configuration files](Configuration-files) for the full schema — but every field now needs to be filled in for *every* dome/node/module you're deploying, not just one:

1. **`obs_config.json`** — one entry per dome under `domes[]`, one entry per module under each dome's `modules[]`. Each dome can have its own WPS (`"wps1"`, `"wps2"`, ... — any key containing `wps` is auto-discovered by `pseti power`).
2. **`daq_config.json`** — one entry per DAQ node under `daq_nodes[]`, each with the `module_ids` it's responsible for, and (for the modernized deploy path) a `docker_context` matching what you created in [§2](#2-prerequisites).
3. **`network_config.json`** — if any dome or DAQ node sits behind a router/gateway (common for remote sites), add a `port_forwarding` entry for it. Every `pseti` command that talks to hardware resolves the real endpoint through `control.utils.util.daq_grpc_endpoint()` / `get_quabo_ip_port()`, so this is the single place port-forwarding lives — you don't need to special-case it anywhere else. Set `port_forwarding.grpc_port` explicitly for any node whose gRPC traffic is actually forwarded through the gateway (it's not implied by `status: true` alone — omitting it means "gRPC isn't forwarded here," which routes `daq_grpc_endpoint()` to a *direct* connection instead). For a directly-reachable DAQ node that still needs a non-default port, `daq_config.json`'s `daq_nodes[].grpc_port` is the equivalent per-node override — both take precedence over the fleet-wide `HEADNODE_GRPC_PORT`/`DAQNODE_GRPC_PORT` env vars (see §9's co-location section for those).
4. Symlink the active files: `control/configs/` → `control/configs/<site>/`.

### Dynamic Reconfiguration (`.env`)
The control software natively supports reading `.env` files from the current working directory to seamlessly override `PSETI_*` environment variables (e.g., `PSETI_CONFIG`). This enables operators to switch between complex configuration profiles dynamically without polluting the system `~/.bashrc`.

If you have multiple configurations, use the `PSETI_ENV_FILE` variable to point to a specific file:
```bash
PSETI_ENV_FILE=/configs/my-session.env pseti start
```
Use the `--no-env` flag to disable this auto-loading behavior.

**Multi-node/multi-dome config is not new plumbing** — `obs_config.json`/`daq_config.json`/`network_config.json` were already list-of-object schemas designed for this (see the Lick example in [Configuration files](Configuration-files) with two domes and two DAQ nodes). Adding hardware is additive: new list entries, not new fields.

---

## 4. Deploy the head node

The head node runs Redis, InfluxDB, Grafana, Loki, Alloy, and the gRPC server in `gateway` profile (telemetry + daq_data gateway). If you're using the HITL Docker Compose stack as your deployment vehicle:

```bash
cd control
pseti test hw build          # builds headnode + daqnode images
pseti test hw deploy         # brings up headnode profile locally, daqnode profile per docker_context
pseti test hw check-env --post-deploy
```

For a hand-rolled production deployment (not through the HITL compose file), point the gRPC server at the `gateway`-role config (`control/deploy/grpc-server-headnode.toml`, based on `grpc/src/panoseti_grpc/config/server_gateway.toml`), filling in:
```toml
[daq_data.gateway]
daq_config_path     = "/path/to/daq_config.json"
network_config_path = "/path/to/network_config.json"
```
Deliberately **don't** set `[server].port` or `[daq_data.gateway].edge_port` here — both resolve from env vars (`HEADNODE_GRPC_PORT` for the server's own bind port via `--port-env`, `DAQNODE_GRPC_PORT` for `edge_port`'s default) so a fleet-wide port change never needs a TOML edit. An explicit value in either field silently wins over the env var and is exactly how a past deployment desynced (a stale hardcoded `port = 50052` here, while every client still assumed 50051).

Verify with `pseti grpc stat` (should show `daq_data: SERVING` on localhost — if it shows `NOT_SERVING`, the gateway role wasn't picked up; this was the root cause of a `pseti show sci` outage fixed in this branch) and `pseti health` (checks the server is actually listening on the port every client resolves to, not just that *some* port answers).

### Grafana provisioning

Dashboards and datasources are provisioned straight from the `grafana/` submodule — `docker-compose.headnode.yml` bind-mounts `grafana/grafana_provisioning/dashboards` and `.../datasources` read-only. To change a dashboard for good, edit the JSON under `grafana/grafana_provisioning/dashboards/panoseti/` (or `datasource.yml` for datasources) and redeploy; `dashboard.yml`'s `editable: true` + `allowUiUpdates: true` also let you edit a provisioned dashboard directly from the web UI, but those edits land in Grafana's own sqlite DB (`${PSETI_DATA_DIR}/grafana`), not back in the JSON file.

**Known gotcha**: the `grafana/grafana:latest` image runs as UID 472 GID 0, not root. If `${PSETI_DATA_DIR}/grafana` doesn't exist yet, Docker auto-creates it as `root:root` on first `up`, and the container crash-loops forever on `mkdir: can't create directory '/var/lib/grafana/plugins': Permission denied`. `docker-compose.headnode.yml` pins `user: "472:0"` to match the image, but that doesn't retroactively fix an *already* root-owned directory — if you hit this crash loop, run:
```bash
sudo chown -R 472:0 ${PSETI_DATA_DIR:-/mnt/panoseti-data}/grafana
pseti admin deploy headnode --mode docker
```
(Same root cause, and the same fix pattern, as the `loki` service's own `user: "10001:10001"` in that file.)

---

## 5. Deploy each DAQ node

```bash
pseti admin deploy <node-ip-or-hostname> --mode docker
pseti admin status <node-ip-or-hostname> --mode docker
```

Or for all configured nodes at once:
```bash
pseti admin deploy all --mode docker
```
(`all` resolves from `daq_config.json`'s `daq_nodes` list.)

This brings up, per node: the unified gRPC server (`daq_control` + `daq_data` in edge role) and Grafana Alloy, both on `network_mode: host` for zero-overhead UDP capture and correct interface binding. Confirm Hashpipe can actually reach line rate before trusting a new node — `network_mode: host` + `IPC_LOCK`/`SYS_NICE` capabilities + the `ulimits` (`memlock`, `rtprio`) in `grpc/deploy/docker-compose.daqnode.yml` get it to near-bare-metal performance, but a quick `pseti test sw integration` real-hashpipe run (or an observing run at target rate) is the only real proof.

**Gotcha — if you're modifying `pseti-grpc server`'s CLI flags, edit `grpc/src/panoseti_grpc/_cli/server.py`, not `unified_main.py`.** The `pseti-grpc` console script (`[project.scripts]` in `grpc/pyproject.toml`) resolves `server` to `_cli/server.py`'s Typer app — a second, independent implementation of "load config, apply --services, resolve the bind port, run." `unified_main.py`'s argparse-based `main()` is only reached via `python -m panoseti_grpc`, which no compose file or systemd unit in this repo actually invokes. Confirmed live: a `--port-env` fix applied only to `unified_main.py` was silently dead code from every real deployment's perspective, and crash-looped a DAQ node container with `No such option: --port-env` the first time it was actually deployed. Both entry points now share one `resolve_bind_port()` function so the *precedence logic* can't drift again, but a brand-new flag still needs to be added to both parsers by hand — there is no test that will catch a flag added to only one without you running `pseti-grpc server --help` (or the `test_cli_server_app_exposes_port_env_option`-style regression test) against the real console script.

---

## 6. Log shipping: Alloy/Loki vs. the legacy gRPC path

Every `panoseti_grpc` service (and `pseti` itself, via `get_logger()`) writes structured `{service}.jsonl` files under `$PANOSETI_LOG_DIR`. Two independent paths ship these to Loki today:

1. **Alloy** (current, preferred): tails `.jsonl` files directly and pushes to Loki. Needs an Alloy container/process on **every host that produces logs** — headnode and each DAQ node — pointed at the headnode's Loki via `HEADNODE_IP`.
2. **Legacy gRPC `Log` RPC** (`grpc_logging=true` in each service's TOML): forwards log records to the Telemetry service, which queues them in Redis and ships them via `storeLoki.py`. This predates Alloy and is being phased out.

**Status as of this branch:** Alloy is deployed on the headnode; DAQ nodes were previously relying solely on path 2. This branch adds Alloy to the DAQ node profile too (see `grpc/deploy/alloy/docker-compose.alloy.yml`, folded into `pseti admin deploy`), which is the prerequisite for turning path 2 off. Do **not** disable `grpc_logging` in daq node configs until you've confirmed Alloy-shipped logs from that node are actually landing in Loki (`pseti stat` / a direct Loki query for `{host="<daq-node-hostname>"}`) — losing both paths at once means losing DAQ-node logs silently.

---

## 7. Adding a new dome

1. **Physical**: wire the new module(s) (mobo + up to 4 quabos), WPS outlet, and network drop. Decide which existing (or new) DAQ node will receive its data.
2. **`obs_config.json`**: add a new entry to `domes[]` with `name`, `obslat`/`obslon`/`obsalt`, and a `modules[]` list (each with `mobo_serialno`, `ip_addr`, `quabo_version`, `timing_mode`). Add a new `"wpsN"` entry if it's on its own switch.
3. **`daq_config.json`**: if the new dome's modules are handled by an *existing* DAQ node, add their module IDs to that node's `module_ids` range. If it needs a *new* DAQ node, add a new entry (see [§8](#8-adding-a-new-daq-node) below).
4. **`network_config.json`**: if the new dome is behind a router (remote site, VPN gateway), add a `modules[]` entry with `port_forwarding` — gateway IP, `reboot_port`, `cmd_port`.
5. **Discover hardware UIDs**: `pseti uids` (wraps `get_uids.py`) — writes/updates `quabo_uids.json` for the new module(s). Boards with no response come back with an empty UID; don't proceed until all 4 are populated (or intentionally masked absent).
6. **Calibrate**: `pseti session-start --stage maroc_config` (resumes from the calibration stage — no need to re-power-cycle boards that are already up) runs MAROC config, mask config, and PH baseline calibration for every configured module, including the new one. If any quabo's UID isn't yet in `control/quabos/quabo_info.json` (a new, never-before-seen board), you'll be prompted to fall back to default calibration — fine for initial bring-up, but add a proper entry to `quabo_info.json` (serial number, board version, detector serials) as soon as you have it, since default calibration doesn't know the board's real per-pixel gain.
7. **Verify** per [§8](#readiness-checks) below before trusting data from it.

## 8. Adding a new DAQ node

1. Physically rack/network the machine; install Docker (or the bare-metal `grpc-py314` conda env).
2. Create its Docker context: `docker context create pseti-daq-<name> --docker "host=ssh://<user>@<ip>"`.
3. Add an entry to `daq_config.json`'s `daq_nodes[]`: `ip_addr`, `username`, `data_dir`, `module_ids` (the modules it will own — must not overlap another node's range), `bindhost` (the real NIC name, e.g. `eth0`/`enp3s0` — **not** the Docker-CI default `lo`), `docker_context`.
4. If it's behind a router, add a `network_config.json` entry (see [§3](#3-configure-the-observatory)).
5. `pseti admin deploy <new-node> --mode docker`, then `pseti admin status <new-node> --mode docker`.
6. Run the readiness checks below before assigning it real modules in a live observing run.

### Scaling beyond the current 4 nodes: what to record

The production observatory currently runs 4 domes / 4 DAQ nodes / 4 WPS / 16 quabos (4 quabos per DAQ node, 1:1 dome-to-node). Adding a 5th (or Nth) node is purely additive — the config schema has no hardcoded node count anywhere (`daq_config.json`'s `daq_nodes` is an unbounded list, and every code path that walks it — `start_recording`, `StopTransaction`, `graph_builder.py`, `pseti admin deploy/status all` — iterates the whole list rather than assuming a fixed size). There's no "changes needed to make it work at N+1" beyond what's below; the system doesn't need to be told it's growing.

For each new node, record the following facts *before* you consider it deployed — this is the minimum an operator needs to reconstruct or audit the fleet later, and each line maps directly to a config field or one-time setup action:

| Fact to record | Where it lives | Notes |
|---|---|---|
| Physical hostname / rack location | (ops log, not in-repo) | Not tracked by any config file — keep this in whatever inventory doc you already use for the other 4. |
| DAQ node's real network IP | `daq_config.json` → `daq_nodes[].ip_addr` | |
| SSH username for that host | `daq_config.json` → `daq_nodes[].username` | Must have passwordless SSH key auth from the head node already set up (see [Setting up a DAQ node](Setting-up-a-DAQ-node)). |
| Head-node-visible data directory path | `daq_config.json` → `daq_nodes[].data_dir` | Must match convention used by the other 4 nodes unless you also special-case it in `_check_daq_data_status` (see the scalability note below). |
| Module ID(s) this node owns | `daq_config.json` → `daq_nodes[].module_ids` | Derived from the module's base IP (see root `CLAUDE.md`'s module ID formula) — compute it, don't guess; overlap with another node's range will pass config validation but silently corrupt hashpipe's per-module output routing. |
| Real NIC name for hashpipe | `daq_config.json` → `daq_nodes[].bindhost` | `ip link` on the new machine; wrong value here is the single most common new-node bring-up failure (hashpipe silently captures 0 packets). |
| Docker context name | `daq_config.json` → `daq_nodes[].docker_context` | Created once via `docker context create` (step 2 above); if omitted, `pseti admin`/`pseti test hw` fall back to an auto-generated `pseti-daq-<ip-with-dashes>` name, which works but is worth setting explicitly so `docker context ls` stays self-documenting as the fleet grows. |
| Port-forwarding gateway + port (if any) | `network_config.json` → `daq_nodes[]` entry | Only needed if the new node isn't directly reachable from the head node's network. |
| Which dome/module(s) feed this node | `obs_config.json` (already recorded when you added the dome) | Cross-check: every `module_ids` entry in `daq_config.json` should correspond to a real module in `obs_config.json`'s `domes[].modules[]` — `pseti val` catches most mismatches here. |
| Quabo UIDs for that node's modules | `quabo_uids.json`, written by `pseti uids` | Regenerate after any hardware swap on that node's modules. |
| WPS assignment (if the new node also has its own switch) | `obs_config.json` → new `"wpsN"` key | Not always 1:1 with DAQ nodes — a WPS is assigned per-module in `obs_config.json`, independent of which DAQ node receives that module's data. |

Everything above is either a JSON field addition (no schema changes) or a one-time host/network setup action — there is no code change required to add a 5th node. The one spot worth double-checking as the fleet grows past 4 nodes with genuinely different `data_dir` conventions: `start_preflight.py`'s `_check_daq_data_status` currently reads `daq_config.daq_nodes[0].data_dir` as a fallback when re-initializing the DaqData gateway's view of a run directory, which assumes all nodes share the same `data_dir` convention. If a new node uses a different path, this is worth generalizing (or just keep the convention consistent — simpler, and matches how the existing 4 nodes are already set up).

---

## 9. Co-locating Head Node and DAQ Node (Single-Node Deployments)

Deploying both the head node and the DAQ node on the same physical machine is fully supported and is a common configuration for test environments (like the Lick observatory). The `pseti admin` tools automatically handle this topology to prevent container and port collisions.

### Key Considerations for Co-location:

1. **Port Collisions (gRPC)**: By default, both the head node and DAQ node gRPC servers attempt to bind to port `50051` using host networking. To prevent a collision, override their ports in your working `.env` (or `~/.env`) file:
   ```bash
   HEADNODE_GRPC_PORT=50052
   DAQNODE_GRPC_PORT=50051
   ```
   `HEADNODE_GRPC_PORT`/`DAQNODE_GRPC_PORT` are the single source of truth for both sides: the unified gRPC server binds via this var (`--port-env` on the compose `command:` / bare-metal `start_grpc.sh`, resolved by `unified_main.resolve_bind_port()` — shared verbatim by both of `pseti-grpc server`'s CLI entry points, see §5's gotcha), and every control-plane/daq_data client resolves the *same* var (`control.utils.util.resolve_grpc_port()`, used by `daq_grpc_endpoint()`, `pseti health`, `pseti stat`, `pseti show sci`, the `pseti-grpc` CLI). Setting these two vars is now sufficient on its own — no TOML profile needs hand-editing, and no client needs a separate override. (Older deployments that hand-patched a profile TOML's `port =` line directly should remove that override; an explicit TOML port always wins over every env var, which is what caused a stale hardcoded `port = 50052` to silently desync from an operator's `.env` in the past.)

2. **Data Directory Collisions**: `DAQ_DATA_DIR` (the DAQ node's raw `.pff` output) and `PSETI_DATA_DIR` (the headnode services' durable state — Redis/InfluxDB/Loki/Grafana) must also be distinct on a co-located node, for the same reason as the ports — a shared value corrupts one side's data with the other's. `pseti health` checks this (see below) alongside the port check.

3. **Alloy Log-Shipping Conflicts**: Since the head node's `docker-compose.headnode.yml` stack natively runs Grafana Alloy, `pseti admin deploy` intelligently detects if a target DAQ node is the local head node. If it is, the deploy script automatically skips spinning up the DAQ-specific Alloy container to prevent duplicate instances competing for the same host ports. The DAQ-specific Alloy compose file also no longer hardcodes a `container_name`, so even in the (unsupported) case of manually bringing it up alongside the head node's own Alloy service, the two don't collide on a fixed name.

4. **Telemetry Daemon**: The unified head node server (running the `gateway` profile) natively handles the telemetry service routines. Therefore, you **must ensure that `"telemetry_service": false`** in your `daemons.json`. Attempting to run the legacy `capture_telemetry_service.py` concurrently will cause severe race conditions.

### Debugging Co-located Nodes:
- **`pseti health`** now runs a dedicated, no-network pre-check for exactly this topology: if the head node and a DAQ node resolve to the same machine (`control.utils.util.is_local()`) and `HEADNODE_GRPC_PORT == DAQNODE_GRPC_PORT`, or `DAQ_DATA_DIR`/`PSETI_DATA_DIR` overlap, it fails loudly with the actual resolved values *before* any container is touched — run this first when co-locating, not just after something breaks.
- **Containers Restarting**: If the DAQ node's gRPC server container continually restarts (seen via `pseti admin status all --mode docker`), it is almost certainly a port binding conflict. Double-check your `.env` values (`pseti env` prints what's actually resolved) and ensure no orphaned containers are holding the port (`docker ps -a`).
- **Missing Logs**: If logs are missing in Loki for a co-located deployment, verify that the head node's Alloy container is healthy (`docker compose -f control/deploy/docker-compose.headnode.yml ps`). Remember, the separate DAQ node Alloy container is intentionally omitted in this configuration.
- **Config Validation Errors**: If `pseti-grpc` crashes on startup complaining about `daemons.json` or `data_config.json`, verify that booleans are saved as JSON primitives (`true`/`false`) rather than strings (`"true"`). The `pseti cfg edit` wizard automatically handles this for you.

---

## Readiness checks

Run these after any topology change (new dome, new DAQ node, or a fresh deployment) — roughly in order of how quickly they catch a problem:

```bash
pseti health                       # single all-systems-green check -- run this first
pseti val                          # config schema + cross-config validation (no hardware needed)
pseti val network                  # parallel TCP reachability sweep against every configured IP
pseti admin status all --mode docker   # gRPC/container health per DAQ node
pseti grpc stat                    # unified server health, both on localhost (gateway) and per-node
pseti uids                         # confirms every configured quabo answers and has a UID
pseti test hw check-env --pre-deploy --post-deploy   # docker contexts, disk space, WPS/quabo reachability
```

`pseti health` folds most of the above into one command (config, WPS, Quabo reachability, co-located port/data-dir collisions, head+DAQ gRPC health on the exact endpoint a real client would resolve to, container status per `pseti admin`'s project-naming convention, transfer daemon) — a good first stop, with the individual commands above useful when you need to isolate which specific layer is failing.

Then a real (short) observing cycle exercises the full data path end to end:
```bash
pseti session-start --no-hv
pseti start -y --no-hv --nsecs 30
pseti stat        # watch for "HP: RUNNING (PID:...) [4/4 threads]" per DAQ node -- "[STUCK: N/4 threads]"
                   # means Hashpipe is alive but never finished spawning net_thread/compute_thread/
                   # output_thread (see the stale-semaphore note below), not a data-rate problem
pseti stop -y
pseti session-stop
```

**A live PID is not enough evidence Hashpipe is working.** If a prior process was killed (not stopped cleanly) rather than exiting via `StopDaq`, it can leave a stale shared-memory semaphore behind; the next Hashpipe process then blocks forever during shared-memory init, before ever spawning its worker threads — no crash, no error, indistinguishable from healthy at the process-list level. `pseti stat`'s `[N/4 threads]` display and `pseti start --force-clean-semaphores` (opt-in recovery, not automatic) exist specifically to catch and clear this.

---

## Related documentation

- [Coexisting with Legacy Software](Coexisting-with-Legacy-Software) — running old
  (`mount-metadata`-branch) software alongside this stack on the same machine
  during the transition period: packaging/config/network isolation, a live-found
  container-conflict gotcha, and the `control/legacy/` SSH+UDP fallback for
  stopping a recording without gRPC.
- [Configuration files](Configuration-files) — full schema reference for all six config files.
- [Setting up a head node](Setting-up-a-head-node) / [Setting up a DAQ node](Setting-up-a-DAQ-node) — OS-level dependencies (still required regardless of deployment path).
- `control/TEST-HW-SW.md` — HITL test topology and `pseti test hw` reference.
- `control/TRANSACTIONS.md` — the start/stop transaction and rollback-ladder internals.
- `control/CLI.md` — full `pseti` command reference, including `pseti admin`.
