# Debugging Guide — Control Plane

Hard-won debugging strategies and core principles for the `control/` plane. Assumes familiarity with the architecture in [Control system implementation](Control-system-implementation) and [Observing Run Transactions](Observing-Run-Transactions).

---

## Core principles

1. **Atomic receipt first (WAL)**: always write the node receipt to the ledger *before* issuing a gRPC call. This ensures the rollback ladder knows which nodes to clean up if the process is killed mid-RPC.
2. **At most one run per hardware**: a module ID can only be active in one run at a time. The control plane strictly enforces this via global process sweeps on DAQ nodes. Orphaned `hashpipe` processes are treated as active collisions.
3. **Path totality**: never use bare strings for paths (e.g. `open("data.json")`). Always use `PanoPaths` accessors — constructing a path outside `PanoPaths` is an architectural defect.
4. **Explicit success validation**: gRPC responses often return `success: bool`. Never assume a response without an exception is a success — always check `resp.success` and log `resp.message`.
5. **State isolation**: when debugging tests, always set `PSETI_STATE` to a unique temporary directory (via `monkeypatch` or the `pseti_workspace` fixture) to prevent pollution of the global `/app/state`.
6. **The permission paradox**: containers in HITL/CI often start as root during entrypoint setup, but host-side tests prepare their data directories as the host user. Call `os.chmod(path, 0o777)` recursively on any host directories created for container use, or the container fails to write/delete across the UID/GID boundary. (See [`pseti admin attach`](PSETI-CLI-Reference#daq-node-deployment-pseti-admin) for the same class of issue on the operational side — an attached shell defaults to root unless `--user` is passed.)
7. **Subnet shifting**: to isolate static CI environments from persistent backbones, shift the third octet (e.g. into the `50.x` block). This is the correct way to avoid Docker network overlaps without pruning the entire host — see [CI Testing Infrastructure](CI-Testing-Infrastructure).

---

## 1. State management & locks

Role-segregated hierarchy under `control/state/` (override via `PSETI_STATE`).

### Orphaned advisory locks

- **Location**: `state/locks/panoseti_control.lock` (held by `pseti start`/`pseti stop`), `state/locks/transfer.lock` (held by the Transfer Daemon), `state/locks/interleave.lock` (held by the Interleave Controller).
- **Mechanism**: `os.O_EXCL` for atomic creation.
- **Self-healing**: if acquisition fails, the system reads the PID in the lock file. If that process is dead, the lock is cleared automatically.
- **Manual debugging**:
  ```bash
  cat state/locks/panoseti_control.lock          # see who claims it
  ps -p $(cat state/locks/panoseti_control.lock) # verify if alive
  ```

### Run ledger issues

- **Location**: `state/runs/ledger.toml`
- **Statuses that block a new start**: `STARTING`, `ACTIVE`, `STOPPING`, `RECORDING_ENDED`.
- **Resetting state**: `pseti stat ledger` to inspect first; `pseti start --force-reset` to clear a stale ledger.
- **PID protection**: `ACTIVE` runs are protected from PID-based auto-healing — you must use `pseti stop` or `--force-reset` to clear them.

---

## 2. Transfer queue pipeline

### Inspecting queue stages

Jobs move between subdirectories in `state/transfer/queue/`:
- `pending/` — enqueued by `pseti stop`.
- `active/` — claimed by the transfer daemon.
- `completed/` — success; includes a `run_complete` marker on the head node.
- `failed/` — exhausted `MAX_ATTEMPTS` (3).

### Daemon troubleshooting

- **Heartbeat**: written every 5s to `state/transfer/daemon.heartbeat`. Staleness >30s indicates a crashed daemon.
- **Mocking pitfall**: patching the entire `asyncio` module breaks `TaskGroup` and `to_thread`. Patch only specific functions like `asyncio.sleep`.

See [`pseti xfr`](PSETI-CLI-Reference#transfer-queue-pseti-xfr) for the operator-facing recovery commands.

---

## 3. Container log & gRPC pipeline

- **Redis ingress**: `docker exec <redis-container> redis-cli LLEN logs:ingress` (should be near 0).
- **Server internal log**: `/var/log/panoseti/daq_control_server.log` inside the `daqnode-server` container.
- **Status consistency**: `StatusDaq` returns `hashpipe_pid`. If `StartDaq` rejects a call but `StatusDaq` reported not running, verify the server's global process sweep is identifying all orphans.
- **Validation failure**: if a gRPC call fails with "Validation Error," check `grpc/src/panoseti_grpc/daq_control/config.py` — the server enforces strict existence checks on `run_dir` and `module_id` paths.

---

## 4. Test infrastructure gotchas

### TaskGroup error suppression

`asyncio.TaskGroup` cancels all remaining tasks if one fails — the correct pattern for an all-or-nothing fan-out, but wrong for a best-effort one (e.g. the transfer daemon's `_process_job`, or `pseti admin deploy`/`build`'s concurrent per-node execution — see [`pseti` CLI Reference](PSETI-CLI-Reference#daq-node-deployment-pseti-admin)). In those cases, wrap each task so it catches its own exception and records an outcome instead of letting it propagate to the group, so one node's/job's failure doesn't silently cancel or hide another's.

### Shared volume race conditions

If a Tier 5 integration test and the `daqnode-server` container share `/data`, a directory created by the test is visible to the gRPC server instantly — but if Hashpipe hasn't received packets yet, module directories may be missing, causing `GenerateManifest` to fail validation. **Fix**: pre-create module directories in test setup.

### Resource contention between manual testing and CI

A `hashpipe exited during stabilization` failure in [HITL CI](Hardware-in-the-Loop-Testing) doesn't always mean a code regression — if a manually-deployed `pseti admin deploy`/`build` session is still running against the same physical DAQ node when an automated HITL run starts, both compete for port 50051 and NIC access on that node. Check timestamps: if your own manual testing window overlaps the CI failure window, tear down your manual deployment and re-run before assuming the code is broken.
