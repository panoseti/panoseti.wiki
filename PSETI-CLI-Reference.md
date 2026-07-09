# PSETI CLI Reference

`pseti` is the single command-line entry point for the PANOSETI control plane — the observing-run lifecycle, hardware configuration, config validation, DAQ node deployment, and the QA test suites. It's implemented in `control/src/control/pseti.py` as a **lazy-loading Typer app**: every subcommand is registered in a `lazy_mapping` dict and its implementation module is only imported when that subcommand actually runs, so `pseti -h` stays fast regardless of how many subsystems the CLI covers.

This page is a practical, example-driven reference. For the terse flag-by-flag listing (kept in sync with the code, used as the canonical source when the two disagree), see `control/CLI.md`. For the config files the CLI reads and writes, see [Configuration files](Configuration-files). For deploying the modernized gRPC/Docker stack this CLI talks to, see [Deploying the Modernized Control System](Deploying-the-Modernized-Control-System).

---

## Discovery

```bash
pseti -h              # top-level help
pseti -t               # full command tree (every subcommand, one screen)
pseti <cmd> -h         # help for one command
pseti <cmd> <sub> -h   # help for one subcommand
```

---

## The observing-run lifecycle

This is the sequence for a full observing session, head-to-tail:

```bash
pseti session-start     # power on, discover UIDs, reboot, calibrate, start daemons
pseti start             # configure quabos, start DAQ/Hashpipe recording
pseti stat              # watch health while recording (-w to auto-refresh)
pseti stop              # stop recording, enqueue background transfer
pseti session-stop      # power off, stop daemons
```

Each step is detailed below.

### `pseti session-start`

Brings the observatory from cold/powered-off to actively calibrated and ready to record. Runs a fixed sequence of stages and starts the long-running Redis/InfluxDB/transfer daemons.

```bash
pseti session-start                          # full sequence, HV on
pseti session-start --no-hv                  # skip HV (bench testing, no detector bias)
pseti session-start --stage maroc_config     # resume from a specific stage
```

Stages, in order: `poweron → get_uids → reboot → hk_dest → start_redis → maroc_config → mask_config → calibrate_ph → show_ph_baselines`.

`--stage X` is the resume mechanism — useful when a later stage fails (e.g. a calibration prompt aborted non-interactively) and you don't want to re-power-cycle boards that are already up. It does **not** skip prerequisite hardware state checks; it just starts the stage sequence from `X` instead of `poweron`.

**Interactive prompt gotcha**: `maroc_config` prompts `Use default calibration file for {ip}? (Y/N):` for any quabo whose UID isn't yet in `quabos/quabo_info.json` (a never-before-calibrated board). In a non-interactive context (CI, `nohup`, backgrounded shell with no TTY) this aborts with no output rather than hanging — pipe `yes Y |` in front if you're deliberately accepting default calibration for new hardware:
```bash
yes Y | pseti session-start --stage maroc_config
```
Default calibration is fine for initial bring-up, but add a real `quabo_info.json` entry (serial number, board version, detector serials) once you have it — default calibration doesn't know the board's true per-pixel gain.

### `pseti start`
<img width="60%" height="auto" alt="Capture d’écran 2026-07-06 à 17 55 38" src="https://github.com/user-attachments/assets/e04b1b01-a970-4134-a13b-104128e3a2c5" />
<img width="60%" height="auto" alt="Capture d’écran 2026-07-06 à 17 56 02" src="https://github.com/user-attachments/assets/c1a9da9e-51aa-4ecc-b9ed-8610628fb146" />

<img width="60%" height="auto" alt="Capture d’écran 2026-07-06 à 17 54 38" src="https://github.com/user-attachments/assets/be095805-67f4-4b7b-a10d-e10ce4dbe9e7" />

Configures quabos for the active `data_config.json` mode and starts Hashpipe recording on every DAQ node.

```bash
pseti start                              # standard start, prompts for confirmation
pseti start -y                           # skip confirmation
pseti start --no-hv                      # no HV (bench/dev)
pseti start --nsecs 60                   # auto-stop after 60s
pseti start --nsecs 60 --stop-session    # ...and also run session-stop after
pseti start --force-restart              # kill any orphaned hashpipe first
pseti start --force-clean-semaphores     # clear stale shared-memory semaphores first
```

`--force-clean-semaphores` matters when a prior Hashpipe process was killed (not stopped cleanly via `pseti stop`) and left a stale POSIX semaphore behind (`/dev/shm/sem.*hashpipe_status_N`, named by instance ID rather than PID — it survives the dead process). The next Hashpipe then blocks forever inside shared-memory init, before spawning any worker thread, and looks alive-but-inert at the process-list level. This flag is **opt-in, not automatic** — deliberately, so a routine `pseti start` never silently deletes shared state that another process might still legitimately hold.

`--strict`/`--no-strict` controls whether hardware pre-flight failures (unreachable Quabo, unreachable DAQ node) are hard errors or warnings; defaults to strict outside the software-CI tiers (which run against simulated hardware with no real network to check).

`start` refuses to run if a recording is already in progress or the ledger shows stale/inconsistent state — use `--force-reset` to force-clear a stale ledger, or `pseti stat ledger` to inspect it first.

### `pseti stat`

<img width="100%" height="auto" alt="pseti stat -w --hashpipe-detail" src="https://github.com/user-attachments/assets/f2ce6098-59ae-4d66-a412-04ae9138a304" />

Read-only health snapshot: head node status, ledger state, per-DAQ-node Hashpipe status, transfer queue summary.

```bash
pseti stat                 # one-shot summary
pseti stat -w              # auto-refresh (like `watch`); -i N sets interval seconds
pseti stat -d              # Show hashpipe's live status shared-memory buffer per DAQ node (packet/drop counts, per-thread state).
pseti stat --no-remote     # skip the gRPC calls to DAQ nodes (head-node-only, faster)
pseti stat sweep           # full reachability sweep: Quabo ping + DAQ gRPC
```

**Reading the DAQ node line**: each node shows `HP: RUNNING (PID:N) [K/4 threads]` or `[STUCK: K/4 threads]`. A live PID is *not* sufficient evidence Hashpipe is actually working — see the semaphore gotcha above. `[4/4 threads]` (main + net_thread + compute_thread + output_thread) is the actual health signal; anything less after the startup window means it's stuck, and the fix is `pseti stop -y` then `pseti start --force-clean-semaphores`.

```bash
pseti stat ledger          # inspect the run-state ledger directly
```
<img width="60%" height="auto" alt="Capture d’écran 2026-07-06 à 17 51 43" src="https://github.com/user-attachments/assets/2ecb0261-7e6a-4c0b-9090-3490ca141ab5" />

### `pseti stop`
<img width="80%" height="auto" alt="Capture d’écran 2026-07-06 à 17 57 16" src="https://github.com/user-attachments/assets/75204baa-29bb-4de4-9cfd-030d0555df44" />

Stops recording, tears down hardware state in seconds, and enqueues the run for background transfer — it does **not** wait for the rsync/verify/cleanup pipeline itself (that's the Transfer Daemon's job, running independently).

```bash
pseti stop                    # prompts for confirmation
pseti stop -y                 # skip confirmation
pseti stop --run <name>       # stop/cleanup a specific run (default: current run from ledger)
pseti stop --force-stop        # bypass ledger-state validation, run the teardown ladder anyway
pseti stop --no-transfer       # don't enqueue transfer at all; data stays on DAQ nodes
pseti stop --keep-daq-data     # keep .pff files on DAQ nodes after transfer completes
```

`--force-stop` replaced an older `--force-cleanup` flag — if you find `--force-cleanup` in an old script or doc, it means `--force-stop` now. Use it when the ledger disagrees with reality (e.g. it thinks a different run is active, or thinks the run already finished) and you need the full stop ladder (StopDaq fan-out, daemon kill, Quabo data-flow stop) to run anyway.

`--skip-verify` is discouraged — it skips manifest digest verification before the Transfer Daemon deletes DAQ-side `.pff` files, so a partial/corrupt transfer wouldn't be caught before source data is gone.

### `pseti session-stop`

```bash
pseti session-stop
```

Powers off all Quabo modules and stops the Redis/InfluxDB background daemons. Does not touch the transfer queue — an in-flight or queued transfer keeps draining via the Transfer Daemon regardless of session state.

---

## Transfer queue (`pseti xfr`)

<img width="80%" height="auto" alt="Decoupling Observation Stop and Data Transfer" src="https://github.com/user-attachments/assets/f9f715b0-ea77-417e-a677-8351df72670d" />


The Transfer Daemon is a separate long-running process (started by `session-start`) that drains `pseti stop`-enqueued jobs through a 5-stage pipeline: `MANIFEST_GENERATING → TRANSFERRING → VERIFYING → CLEANING → ARCHIVED`.

```bash
pseti xfr stat              # daemon health + queue summary -- check this FIRST when data isn't moving
pseti xfr queue             # list pending jobs (add a bucket name: active/completed/failed)
pseti xfr queue failed
pseti xfr retry <run_name>  # move a failed job back to pending/, reset attempt counter
pseti xfr tail              # tail the daemon's log
pseti xfr verify <run_name> # re-run manifest verification only, no state changes
pseti xfr start              # start the daemon (idempotent, no-op if already running)
pseti xfr stop               # SIGTERM, wait for graceful exit
```

**If `pseti xfr start` reports "Transfer daemon started." but `pseti xfr stat` immediately shows `Daemon: NOT RUNNING`**: the daemon subprocess died right after launch. Check `state/logs/transfer_daemon/stderr.log` — a common cause is the daemon being launched with the wrong Python interpreter (resolved via `$PATH` rather than the one running `pseti`), which fails instantly with `ModuleNotFoundError: No module named 'control'` if some other Python happens to be first on `$PATH`. `start_daemon()`'s log-and-report-success-immediately behavior means this failure is otherwise silent — always check `stat` right after `start`, not just the printed message.

<img width="70%" height="auto" alt="Capture d’écran 2026-07-06 à 18 02 01" src="https://github.com/user-attachments/assets/2b43a2ce-ed97-4d26-bfec-6fd71e2322c9" />


---

## Hardware configuration (`pseti cfg`)

Direct hardware operations, mostly used standalone or for debugging rather than as part of the standard lifecycle (which calls most of these internally via `session-start`/`start`):

| Command | Purpose |
|---|---|
| `pseti cfg edit` | Interactive JSON configuration wizard (see [Configuration Wizard](Configuration-Wizard)) |
| `pseti cfg ping` | Ping all configured Quabos |
| `pseti cfg reboot` / `reboot-single` | Reboot all quabos, or one by IP |
| `pseti cfg loads` | Load silver firmware onto quabos |
| `pseti cfg hk-dest` | Set the housekeeping-packet destination IP |
| `pseti cfg maroc-config` | Configure MAROC ASIC registers from `data_config.json` + calibration |
| `pseti cfg mask-config` | Configure pixel masks from `data_config.json` |
| `pseti cfg calibrate-ph` | Run PH baseline calibration, write results to file |
| `pseti cfg show-ph-baselines` | Print PH baseline summary stats |
| `pseti cfg hv-on` / `hv-off` | Toggle detector high voltage |
| `pseti cfg shutter-open` / `shutter-close` | Toggle module shutters |
| `pseti cfg redis-daemons` / `stop-redis-daemons` | Start/stop HK/GPS/WR → Redis → InfluxDB daemons |
| `pseti cfg permanent-daemons` / `stop-permanent-daemons` / `show-permanent-daemons` | Long-lived `permanent_*.py` daemons |
| `pseti cfg init-daq-nodes` | Copy software to DAQ nodes (legacy SSH path; gRPC deployment now prefers `pseti admin deploy`) |
| `pseti cfg start-interleave` / `stop-interleave` / `dry-run-interleave` | Interleaved-mode observing schedule control; `dry-run` simulates 2 cycles without touching hardware |
| `pseti cfg disk-space` | Report free disk space |
| `pseti cfg show` | Print the dome/module/quabo topology |

## Power (`pseti power`)

```bash
pseti power on     # turn ON every configured WPS outlet
pseti power off    # turn OFF every configured WPS outlet
```

Discovers WPS units dynamically from `obs_config.json` — any top-level key containing `wps` (e.g. `"wps"`, `"wps1"`, `"wps-gh-runner"`) is treated as a switch and toggled. There's no per-switch `on`/`off` subcommand or status query at the CLI level currently; `power.py`'s `quabo_power_query()` helper exists internally but isn't exposed as a subcommand.

## Hardware UID discovery (`pseti uids`)

```bash
pseti uids                  # scan all configured quabo IPs, write quabo_uids.json
pseti uids --exclude 2      # skip quabo index 2 in every module (e.g. known-dead board)
```

## Validation (`pseti val`)
<img width="90%" height="auto" alt="pseti val" src="https://github.com/user-attachments/assets/e87a72bc-905a-495e-8d86-bcb3e97f9235" />

```bash
pseti val            # (no subcommand runs the callback's default view)
pseti val all         # full validation: Pydantic schema + cross-config rules + network + graph
pseti val network      # parallel TCP reachability sweep against every configured IP — no schema checks
pseti val graph        # render/validate the dome→module→quabo topology graph
pseti val debug        # verbose validation output for troubleshooting a rejected config
```

Run `pseti val` after any config file edit, before touching hardware — it's the fastest feedback loop (`pseti val` alone needs no network access; `pseti val network` does).

---

## gRPC Real-time Science Data Visualization
<img width="80%" height="auto" alt="pseti show sci --legend-local" src="https://github.com/user-attachments/assets/3590ca45-7889-4204-8124-c7c18189ecf5" />

```bash
pseti show sci                     # live text view of the science data stream (needs gRPC running)
pseti show sci --legend-local      # use per-plot statistics for the colorbar.
```
<img width="80%" height="auto" alt="" src="https://github.com/user-attachments/assets/a3cc53f2-ffbb-4f0d-9522-1fb3d3f69edd" />

```bash
pseti show pff <path>               # inspect a PFF file's structure/headers
```

## Dynamic Configuration & Path Resolution
<img width="80%" height="auto" alt="Context Switching with Dynamic Path Resolution" src="https://github.com/user-attachments/assets/54cd28f1-d2d9-4528-ae06-5ae93fb17267" />

### Environment File Loading (`.env`)

The `pseti` CLI automatically loads environment variables from a `.env` file in your current working directory at startup. These variables **overwrite** any existing variables in your shell environment, making it perfect for context switching (e.g. inside a long-running `tmux` session) without polluting your `~/.bashrc`.

You can also point it at a specific environment file dynamically using the `PSETI_ENV_FILE` meta-variable:
```bash
PSETI_ENV_FILE=/configs/my-session.env pseti start
```

If you need to disable this behavior (e.g., when scripting or running in an environment where you strictly want the inherited shell variables), use the `--no-env` flag:
```bash
pseti --no-env start
```

### `PSETI_*` Path Overrides

Set `PSETI_*` environment variables (ideally via a `.env` file) to dynamically change the directory paths resolved by the control software. Note that there is limited automatic verification of of the dynamically-resolved paths, so only use this feature if you know what you're doing. 

```bash
pseti paths                         # print all resolved PSETI_* paths and their overrides
pseti paths -t                      # ...as a file tree
```

### Example Applications for Dynamic Path Resolution

<img width="80%" height="auto" alt="Dynamic Path Resolution Example7" src="https://github.com/user-attachments/assets/064dd599-f5f2-4c4f-a7df-32608c491758" />

Use cases include programs that set to multiple values `PSETI_CONFIG` to switch between configuration directories.

For example:
* [Semantic-versioning](https://semver.org/) config-file management (no symlinks):
    * UHE obs:  `PSETI_CONFIG=/configs/uhe-v4.7.1  pseti start`
    * SETI obs:  `PSETI_CONFIG=/configs/seti-v1.0.2 pseti start`
* Simple sub-array control & scheduling loops that swap configs/ subdirectories

### Debugging Path Resolution
`pseti paths` is the fastest way to answer "where is this actually reading/writing from" when debugging a `PSETI_*` env var override gone wrong.

<img width="70%" height="auto" alt="pseti paths" src="https://github.com/user-attachments/assets/12b6b2cb-aeab-4a9c-a81b-22773d586aa9" />
<img width="50%" height="auto" alt="pseti paths -t" src="https://github.com/user-attachments/assets/621045dd-459f-439c-b1a4-8d4808ad64f6" />

### gRPC port overrides (`HEADNODE_GRPC_PORT` / `DAQNODE_GRPC_PORT`)

Alongside `PSETI_*` paths, the same `.env`/`PSETI_ENV_FILE` mechanism is the single source of truth for gRPC ports: `HEADNODE_GRPC_PORT` and `DAQNODE_GRPC_PORT` reconfigure both the unified gRPC server's bind port (docker compose/systemd, via `--port-env`) and every client's connect port (`control.utils.util.resolve_grpc_port()`, `daq_grpc_endpoint()`) from the same values. Required to differ when head and DAQ node are co-located on one machine — see [Deploying the Modernized Control System §9](Deploying-the-Modernized-Control-System#9-co-locating-head-node-and-daq-node-single-node-deployments).

```bash
pseti env                           # shows every PSETI_*/HEADNODE_GRPC_PORT/DAQNODE_GRPC_PORT
                                     # value currently active in the process
```

Per-node overrides (a specific DAQ node on a nonstandard port, or reached only through a port-forwarding gateway) belong in config, not `.env` — see `network_config.json`'s `port_forwarding.grpc_port` and `daq_config.json`'s `daq_nodes[].grpc_port` in [Configuration files](Configuration-files); both take precedence over the fleet-wide env vars.

---

## gRPC service operations (`pseti grpc`)

CLI client for the unified `panoseti_grpc` server (`daq_data`, `daq_control`, `telemetry`).

```bash
pseti grpc stat                        # probe all services, print summary
pseti grpc stat --host <daq-node-ip>   # probe a specific node instead of localhost
pseti grpc reflect                     # list services via gRPC reflection
pseti grpc daqnode                     # per-node health: gRPC services + Alloy + disk
pseti grpc daq-control ...             # DAQ Control service operations
pseti grpc daq-data ...                # DAQ Data service operations
pseti grpc telemetry ...               # Telemetry service operations
pseti grpc server ...                  # manage/run the unified server process itself
```

Global options apply before the subcommand: `--host`, `--port` (default resolves `HEADNODE_GRPC_PORT`, falling back to 50051 — see [Dynamic Configuration](#dynamic-configuration--path-resolution) below), `--timeout`, `--json` (machine-readable output), `--grpc-logging` (forward CLI's own logs to Telemetry).

**`pseti grpc stat` showing `daq_data: NOT_SERVING`** on the headnode usually means the gateway role wasn't picked up from the server config (`[daq_data.gateway]` section missing `daq_config_path`/`network_config_path`, or the server was started with the wrong profile) — see [Deploying the Modernized Control System §4](Deploying-the-Modernized-Control-System#4-deploy-the-head-node).

**A `--port`/`--port-env`-style flag missing from `pseti-grpc server --help`?** That command is `grpc/src/panoseti_grpc/_cli/server.py`, a separate Typer implementation from `unified_main.py` (only reached via `python -m panoseti_grpc`, which nothing in this repo's deployment path invokes) — a new server-side CLI flag has to be added to `_cli/server.py`, not just `unified_main.py`, or it's silently unreachable from every real deployment. See [Deploying the Modernized Control System §5](Deploying-the-Modernized-Control-System#5-deploy-each-daq-node) for the full story (this was a real, live-hardware-discovered bug, not a hypothetical).

## DAQ node deployment (`pseti admin`)

Manages the containerized (or bare-metal) gRPC server + Hashpipe stack and Grafana Alloy log shipping on remote DAQ nodes, from the head node — no local Docker daemon needed for the DAQ nodes themselves, since it drives them over per-node Docker contexts.

```bash
pseti admin deploy <node-ip-or-name> --mode docker
pseti admin deploy all --mode docker            # every DAQ node in daq_config.json + the head node
pseti admin build all                           # build images only, same nodes/concurrency, no `up -d`
pseti admin status <node-ip-or-name> --mode docker
pseti admin status all --mode docker
pseti admin down all --mode docker
pseti admin attach headnode                     # interactive shell in headnode-server
pseti admin logs 192.168.0.228 -f               # tail a DAQ node's daqnode-server logs
```

**`deploy` and `build` run every node's job concurrently**, not one at a time — this used to be O(N) wall-clock in the number of nodes (each node's full `compose up -d --build` blocked the next). Output is multiplexed with a `[host]` prefix per line, the same convention `docker compose`/`ansible`/`pm2` use for parallel job output, so N nodes' interleaved build logs stay readable instead of garbling together. A pass/fail summary table prints at the end:
```
Deploy summary:
  [headnode] OK
  [192.168.0.228] OK
```
One node's failure (bad SSH host, a network blip, a build error) doesn't cancel the others still in flight — every node gets to finish and report its own outcome independently, and the command exits non-zero only if *any* node failed.

`--mode docker` (default) builds and starts the gRPC server + Alloy containers via `docker --context <ctx> compose ... up -d --build`, where `<ctx>` comes from that node's `docker_context` field in `daq_config.json` (falling back to an auto-generated `pseti-daq-<ip-with-dashes>` if unset — works, but naming it explicitly keeps `docker context ls` self-documenting as the fleet grows). The context must already exist:
```bash
docker context create <ctx> --docker "host=ssh://<user>@<node-ip>"
```
Every compose invocation is deterministic regardless of the calling shell's CWD: `pseti admin` materializes the resolved env (including `HEADNODE_GRPC_PORT`/`DAQNODE_GRPC_PORT`) to a temp file and passes it via `--env-file`, rather than relying solely on subprocess env inheritance (which `down`/`status` used to skip entirely). The full reproducible invocation — including the port vars — is printed before each command runs.

The DAQ node image (`grpc/deploy/Dockerfile.daqnode`) installs `panoseti-grpc` from the **local checked-out `grpc/` submodule source**, not PyPI — a published PyPI release necessarily lags behind whatever's actually committed, so a fix landed in the submodule used to be invisible to every docker-mode deploy until someone remembered to cut a new release. The image now always matches exactly the commit this checkout has pinned.

`--mode bare-metal` instead SSHes in, activates a `grpc-py314` conda env, and installs `panoseti-grpc` via `pip install git+https://github.com/panoseti/panoseti_grpc.git@<sha>` — pinned to the exact commit this checkout's `grpc/` submodule gitlink has, the same "matches what's actually committed, not the last PyPI release" guarantee as `--mode docker`. It then writes/updates `/etc/panoseti/grpc.env` on the remote node with `HEADNODE_IP`/`HEADNODE_GRPC_PORT`/`DAQNODE_GRPC_PORT`/`PSETI_GRPC_PROFILE` (read by the `panoseti_grpc`/`panoseti_alloy` systemd units' `EnvironmentFile=`), and restarts both services (installed once via `grpc/scripts/setup_panoseti_grpc.sh`). This is what makes a bare-metal node's port/host reconfigurable from a head-node `.env` at all — previously the systemd units had no path for those vars to reach them.

**`pseti admin attach <node> [service]`** opens an interactive shell in a running container (default `headnode-server`/`daqnode-server`), execing in as `HOST_UID:HOST_GID` rather than root. Without this, a fresh `docker compose exec` session uses the image's baked-in default user — root, for these images (the main process itself drops to a non-root `panoseti` user at startup via `gosu`, but a brand-new exec session doesn't inherit that) — so anything written through a bind mount from an attached shell (e.g. editing `data_config.json` with `pseti cfg edit`) would land root-owned on the host instead of owned by the operator.

See [Deploying the Modernized Control System](Deploying-the-Modernized-Control-System) for the full node-onboarding checklist (what to record when adding a node beyond the ones you already have).

---

## Health check (`pseti health`)

Unified all-systems-green check, consolidating what would otherwise mean separately running `pseti val`, `pseti stat`, `pseti admin status`, and `pseti test hw check-env`:

```bash
pseti health                    # full check: config, WPS, Quabos, port/data-dir collisions,
                                 # head+DAQ gRPC service health, containers, transfer daemon
pseti health --skip-quabos      # skip the slowest check (real TFTP round-trip per Quabo)
pseti health --skip-containers  # skip docker compose ps checks
```

The **port/data-dir collision check** runs first, before any network I/O: if the head node and a DAQ node resolve to the same machine (`control.utils.util.is_local()`) and `HEADNODE_GRPC_PORT` == `DAQNODE_GRPC_PORT`, or `DAQ_DATA_DIR`/`PSETI_DATA_DIR` overlap, it fails loudly with the actual resolved values — the fastest way to catch a co-location misconfiguration before it manifests as "container keeps restarting" or, worse, silent data loss. See [Deploying the Modernized Control System §9](Deploying-the-Modernized-Control-System#9-co-locating-head-node-and-daq-node-single-node-deployments).

The **gRPC health checks** probe each server on the exact endpoint a real client would use (`control.utils.util.resolve_grpc_port()` for the headnode, `daq_grpc_endpoint()` per DAQ node) — a green result is a genuine guarantee that server and client agree on the port, not just that *something* is listening on 50051.

---

## Test suites (`pseti test`)

Full QA surface: lint, the two control/ software-only test tiers, the grpc/ submodule's own suite, hardware-in-the-loop, and PFF format tests.

```bash
pseti test lint                         # ruff + mypy
pseti test lint ruff                    # ruff only
pseti test lint mypy                    # mypy only
```

### Software-only suites (`pseti test sw`, current)

| Tier | Command | Docker | What it covers |
|---|---|---|---|
| 1 | `pseti test sw unit` | No | Pure logic, Pydantic models, driver parsing |
| 2 | `pseti test sw logic` | No | State-machine logic, isolated workspace |
| 3 | `pseti test sw fleet` | testcontainers | Multi-node E2E |
| 4 | `pseti test sw chaos` | testcontainers | Fault injection (process kill, disk fill, netem) |
| 5 | `pseti test sw integration` | static compose | Real Hashpipe binary + tcpreplay |

```bash
pseti test sw all                  # lint + all five tiers
pseti test sw fleet -k SCENARIO    # any pytest flag works after the subcommand
```

Shared flags, placed **before** the subcommand: `--dev` (hot-mount source into the container — fast iteration without an image rebuild), `--no-build` (reuse cached image), `--tool docker|podman`, `--debug`/`--no-teardown` (preserve containers after a failure for post-mortem).

```bash
pseti test --dev sw logic -k test_stop_run
```

### grpc/ submodule tests

```bash
pseti test grpc all
pseti test grpc lint
pseti test grpc daq-control
pseti test grpc daq-data
pseti test grpc telemetry
```

### Hardware-in-the-loop (`pseti test hw`)

Requires real Quabos and a DAQ node reachable from wherever this runs. See `control/TEST-HW-SW.md` for the full topology.

```bash
pseti test hw check-env               # verify docker contexts, disk space, WPS/quabo reachability
pseti test hw check-env --pre-deploy --post-deploy
pseti test hw build                   # build headnode + daqnode images
pseti test hw deploy                  # bring up headnode profile locally, daqnode profile per docker_context
pseti test hw down                    # tear down the stack
pseti test hw run                     # full suite; prompts for confirmation
pseti test hw run -y                  # skip confirmation
pseti test hw run -y -k boot_sequence # single scenario
pseti test hw run --dev               # skip power cycles, keep hardware running between test classes
pseti test hw run --explain <test-id> # print the state plan for one test without running it
```

`pseti test hw run` is state-aware: it batches tests by required hardware state (powered-off, powered-on-uncalibrated, calibrated, active-run, ...) to minimize redundant power cycles, and refuses risky primitives unless `--no-power-cycle` is explicitly *not* passed. `--assume-state X` lets you tell it hardware is already in state `X` (skip the setup work) when you know that from a prior run.

**Known false-positive**: `check-env`'s Quabo reachability probe sends a raw command byte and waits for a direct UDP reply on the same port — but the real Quabo command protocol on that port is fire-and-forget (no synchronous ack), so this specific check can report `✗` even when the Quabo is fully reachable and functional (confirmed separately via `pseti uids`, `pseti session-start`, or an actual `pseti start`/`stop` cycle succeeding). Don't treat a `check-env` quabo-reachability failure alone as proof of a hardware problem — cross-check with `pseti uids` or a real session-start.

### Other test/QA commands

```bash
pseti test pff        # PFF file format tests
pseti test prune       # prune stale Docker resources (images, networks, volumes)
```

---

## Adding or modifying a `pseti` command

The CLI is a thin lazy-loading proxy — you never edit `pseti.py`'s command definitions directly for existing commands.

- **Modify an existing command**: edit its implementation module directly (e.g. `control/src/control/start.py` for `pseti start`). `--help` output updates automatically since it's generated from the module's own Typer app.
- **Add a new command**:
  1. Implement it as a `typer.Typer()` app in its own module.
  2. Register the module in `control/src/control/pseti.py`'s `lazy_mapping` dict.
  3. Optionally set its position via the `command_order` argument.
  4. If the module defines exactly one command, the lazy loader auto-unwraps it (see "unwrap pattern" above) — no extra work needed to get the `pseti <cmd> --flag` shorthand.

### The "unwrap" pattern

Most implementation modules define a single Typer command (usually named `main`). The lazy loader auto-unwraps these, so you write:

```bash
pseti start --nsecs 60         # not: pseti start main --nsecs 60
```

Modules that expose multiple subcommands (`cfg`, `xfr`, `stat`, `val`, `power`, `show`, `grpc`, `admin`, `test`) keep their subcommand name:

```bash
pseti cfg hv-on
pseti xfr stat
```

Full developer-facing detail: `control/CLI.md`'s "Developer Guide" section.
