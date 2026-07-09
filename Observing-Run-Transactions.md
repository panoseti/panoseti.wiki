# Observing Run Transactions

Transactional integrity and rollback mechanisms in the observatory control plane (`pseti start` and `pseti stop`), implemented via a **Context Manager Architecture**, plus the decoupled Transfer Daemon that owns all bulk I/O. See also [Debugging Guide](Debugging-Guide) and [`pseti xfr`](PSETI-CLI-Reference#transfer-queue-pseti-xfr).

## Overview
<img width="80%" height="auto" alt="start-transaction-figure" src="https://github.com/user-attachments/assets/459631e8-2383-4abc-a5c3-1bef6ecae6ce" />

The control plane manages a distributed system (head node, DAQ nodes, Quabo detectors). Starting or stopping an observation is handled atomically by `StartTransaction` and `StopTransaction` context managers, implemented in `control/src/control/start.py` (`StartTransaction`) and `control/src/control/stop.py` (`StopTransaction`) respectively. Bulk data transfer (rsync, manifest generation, selective cleanup) is decoupled from the advisory lock and executed by the Transfer Daemon (`control/src/control/transfer/daemon.py`).

## State management & locking

### Advisory lock hierarchy

Three separate advisory locks prevent concurrent operations at different granularities:

| Lock file | Mechanism | Held by | Duration |
|---|---|---|---|
| `state/locks/panoseti_control.lock` | `SoftFileLock` (`O_EXCL` wrapper) | `pseti start` / `pseti stop` | Seconds (hardware I/O only) |
| `state/locks/transfer.lock` | `SoftFileLock` (`O_EXCL` wrapper) | Transfer Daemon | Full job duration (minutes to hours) |
| `state/locks/interleave.lock` | `SoftFileLock` (`O_EXCL` wrapper) | Interleave Controller | Full observing run duration |

All locks use the `SoftFileLock` class from the `filelock` package — atomic file creation (`O_CREAT | O_EXCL`), fully compatible with Docker volumes (where `fcntl`/`flock` is unreliable). Wait timeouts and retry logic are configured per component to handle contention or stale-lock eviction (e.g. dead PIDs).

## High-performance orchestration

The control plane uses native asynchronous gRPC for all distributed operations:

- **Async-native gRPC**: `AsyncDaqControlClient` (built on `grpc.aio`) for non-blocking coordination of the DAQ fleet.
- **Strict parameter validation**: all gRPC requests are validated client-side via dedicated Pydantic `client_models.py` before hitting the network.
- **Concurrent execution**: multi-node operations (start/stop/status) run in parallel via `asyncio.TaskGroup`, so the head node scales to large observatory topologies without thread-pool bottlenecks. (`pseti admin deploy`/`build` use the same pattern for concurrent per-node Docker orchestration — see [`pseti` CLI Reference](PSETI-CLI-Reference#daq-node-deployment-pseti-admin).)
- **Authoritative resolution**: `util.get_quabo_ip_port()` is the single source of truth for resolving effective Quabo addresses, correctly handling gateway port forwarding for both TCP (gRPC) and UDP (command) traffic.

### Distributed ledger

System state is persisted in a TOML-based ledger (`state/runs/ledger.toml`). State transitions are automatically logged by `RunStateManager`.

**Full status vocabulary (`RunStatus` enum):**

| Status | Owner | Meaning |
|---|---|---|
| `STARTING` | pseti start | Hardware bring-up in progress |
| `ACTIVE` | pseti start | Observation recording |
| `ABORTED` | pseti start | Rollback completed after startup failure |
| `STOPPING` | pseti stop | Hardware teardown in progress |
| `RECORDING_ENDED` | pseti stop | Hardware stopped; transfer job enqueued |
| `MANIFEST_GENERATING` | daemon | DAQ nodes computing checksums |
| `MANIFEST_READY` | daemon | All manifests generated |
| `TRANSFER_PENDING` | daemon | Awaiting rsync start |
| `TRANSFERRING` | daemon | rsync in progress; `transfer_attempts` mirrored to ledger |
| `TRANSFER_FAILED` | daemon | rsync failed; `last_transfer_error` mirrored to ledger |
| `VERIFYING` | daemon | Checking transferred files |
| `VERIFY_FAILED` | daemon | Digest mismatch detected; mirrored to ledger |
| `CLEANUP_PENDING` | daemon | Awaiting selective cleanup |
| `CLEANING` | daemon | Removing `.pff` files from DAQ nodes |
| `ARCHIVED` | daemon | `run_complete` marker written |
| `COMPLETED` | (legacy) | Synonymous with `ARCHIVED` in old code |
| `STOPPED_WITH_ERRORS` | daemon | Archive complete but with errors |

**Node receipts** (`NodeReceipt` in `pydantic_config_models.py`) track per-DAQ-node state: `manifest_path`, `manifest_bytes`, `rsync_bytes_transferred`, `rsync_last_progress_at`, `verify_ok`, `cleanup_ok`.

### Ledger mirroring

The Transfer Daemon maintains "ledger truth" by mirroring its internal state onto the central run ledger — every transfer-attempt increment or error calls `state_mgr.transition()` to update `transfer_attempts`/`last_transfer_error`. This lets operators inspect the ledger at any time (`pseti stat ledger`) to understand why a transfer is retrying or has failed.

---

## Start Transaction (`StartTransaction`)

Managed via `async with StartTransaction(...) as tx:`.

### 1. `__aenter__`
- Acquires the control advisory lock.
- Returns the transaction context.

### 2. Execution phase (in `start_run`)
- **Pre-flight**: validates configs, checks Quabo reachability.
- **Initialize**: writes `STARTING` status and node receipts; sets `tx.ledger_initialized = True`.
- **Start**: launches local daemons, concurrent `StartDaq` RPCs, and heartbeat probes; populates `tx.nodes_attempted` for every node that received a gRPC call.

### 3. `__aexit__` (rollback ladder)

If an exception occurs (e.g. node timeout), `__aexit__` triggers the rollback:
1. **Stop attempted DAQs**: concurrent `StopDaq` ONLY for nodes in `self.nodes_attempted` — prevents a failed start attempt from stopping a pre-existing active run on overlapping hardware.
2. **Stop Quabo flow**: halt data transmission.
3. **Kill local daemons**: cleanup HK/HV/temp processes.
4. **Archive artifacts**: move partial run data to `_aborted/` with a context dump.
5. **Update ledger**: mark `ABORTED` only if `self.ledger_initialized` is `True`.
6. **Release lock**.

```mermaid
flowchart TD
    A[Start Request] --> B[tx.__aenter__: Acquire Control Lock]
    B --> C[Validate & Initialize Ledger: STARTING]
    C --> D[TaskGroup: StartDaq & Heartbeat]
    D -- Success --> E[Update Ledger: ACTIVE]
    E --> F[tx.__aexit__: Release Control Lock]
    D -- Failure / Exception --> G[tx.__aexit__: Rollback Ladder]
    G --> H[Stop DAQs & Quabo Flow]
    H --> I[Kill Daemons & Archive Data]
    I --> J[Update Ledger: ABORTED]
    J --> F
```

---

## Pre-flight checks & strictness mode

`pseti start` runs pre-flight checks before issuing any hardware commands. Whether a failing check aborts the transaction or merely warns depends on **strictness mode**.

### Strictness resolution order

1. **CLI flag** (highest priority): `--strict` or `--no-strict`.
2. **Environment variable**: `PSETI_STRICT=1` (strict) or `PSETI_STRICT=0` (lenient).
3. **Tier-aware default** (lowest priority):
   - **Lenient**: `daq_config.json` has `head_node_container: true` **and** `PSETI_TEST_TIER` is `tier3_fleet`, `tier4_chaos`, or `tier5_integration` — lets pure software CI bypass hardware checks.
   - **Strict**: everything else — bare-metal deployments, HITL containers, or any container environment without a recognized CI tier.

Encoded in `_resolve_strict_mode(strict_flag, daq_config)` in `start.py`.

### Pre-flight check inventory

| # | Check | Strict mode | Lenient mode |
|---|---|---|---|
| 1 | Config file validation (Pydantic + cross-config rules) | Abort | Abort (always enforced) |
| 2 | Head-node identity (`socket.gethostname()` matches config) | Abort | Warn + continue |
| 3 | **Ledger freshness** (no stale `ACTIVE` ledger) | Abort | Warn + continue |
| 4 | HK recorder not running (would conflict with new run) | Abort | Warn + continue |
| 5 | Redis daemons reachable | Abort | Warn + continue |
| 6 | PH baseline file age (< 24h) | Abort | Warn + continue |
| 7 | Quabo reachability (UDP ping each configured Quabo) | Abort | Warn + continue |
| 8 | **Remote Hashpipe not running** (gRPC `StatusDaq` per DAQ node) | Abort | Warn + continue |

### Stale ledger self-healing (check #3)

- **`STARTING` or `STOPPING`**: if the PID recorded in the ledger is no longer alive on the head node, the ledger is declared stale and auto-archived to `_aborted/`.
- **`ACTIVE`**: PID-based healing is disabled — an `ACTIVE` run is considered valid even if the `pseti start` process that created it has exited. Clear it with `pseti stop` or `pseti start --force-reset`.

Check #8 is the most critical — it prevents `pseti start` from issuing UDP reconfiguration to Quabos while an existing observation is in progress on the same hardware.

### Remote Hashpipe pre-flight (check #8)

`_check_no_remote_hashpipe(daq_config, force_restart=False)` queries every DAQ node via `StatusDaq(check_hashpipe_running=True)`.

- **`force_restart=False`** (default): raises `ValidationError`. The rollback ladder triggers, but since `start_data_flow` hasn't been called, `data_flow_started` stays `False` and `stop_data_flow` is **not** called — the pre-existing observation continues unharmed.
- **`force_restart=True`** (`--force-restart`): calls `StopDaq` on offending nodes first. Use only when the operator knows the orphaned Hashpipe isn't a valid active observation.

### `data_flow_started` safety invariant

`StartTransaction` tracks whether `start_data_flow()` (sends UDP configuration commands to Quabos) has actually run, via `self.data_flow_started: bool`:

```
data_flow_started = False   (initial)
     ↓
_check_no_remote_hashpipe()   ← abort here: data_flow_started stays False
     ↓
tx.data_flow_started = True   ← set immediately before call
     ↓
start_data_flow(...)          ← UDP commands sent to Quabos
```

In `__aexit__` (rollback, step 3): `if self.data_flow_started: stop_data_flow(...)` — only undo what *this* transaction started.

**Guarantee**: a failed `pseti start` that aborts before issuing UDP commands never calls `stop_data_flow`, which would otherwise halt data flow for any co-existing valid observation on the same Quabos.

---

## Stop Transaction (`StopTransaction`)

Managed via `async with StopTransaction(...) as tx:`.

### 1. `__aenter__` (pre-flight ledger guard)
- Acquires the control advisory lock.
- **Ledger validation**: if the ledger indicates a terminal state (e.g. `ARCHIVED`, `TRANSFER_FAILED`), the transaction refuses hardware commands and raises `ValidationError` — prevents redundant teardown on runs already cleanly stopped and enqueued.
- **Force override**: `--force-stop` bypasses all ledger status checks, allowing a full teardown attempt even if the ledger is missing or unexpected.

### 2. `__aexit__` (teardown sequence)

Resilient best-effort hardware shutdown — all steps execute even if previous ones fail. Bulk I/O is **not** in this sequence:

1. **Stop DAQs**: concurrent `StopDaq` RPCs to all DAQ nodes.
   - **Robust termination ladder**: the DAQ node server sweeps for **all** `hashpipe` processes, sends `SIGINT`, waits up to **60 seconds** for graceful termination (buffer flush), then escalates to `SIGKILL` for survivors.
   - **Sidecar cleanup**: also ensures `capture_hk.py` is terminated.
2. **Kill daemons**: terminate local control processes (HV updater, HK recorder, etc.).
3. **Stop Quabos**: signal hardware to halt data generation.
4. **Enqueue transfer job**: build a `TransferJob` and write `{run_name}.job.toml` to `state/transfer/queue/pending/`. Skipped if `--no-transfer`.
5. **Update ledger**: transition to `RECORDING_ENDED`.
6. **Release control lock** — happens in seconds, not hours.

### TransferJob schema — the stop→daemon contract

`pseti stop` constructs a `TransferJob` (`control/src/control/utils/pydantic_config_models.py`) and serializes it as TOML into the pending queue. The daemon parses it with `TransferJob.model_validate(toml.load(f))`. All fields round-trip exactly, including `port_forwarding`.

```toml
schema_version = 1
run_name = "start_2024-01-01T00:00:00Z.sci"
head_data_dir = "/data/panoseti"
head_node_username = "panoseti"
created_at = "2024-01-01T00:00:00+00:00"
attempts = 0
no_cleanup = false
no_collect = false
skip_verify = false

[[daq_nodes]]
ip_addr = "192.168.0.10"
username = "panoseti"
data_dir = "/data"
module_ids = [250, 251]

[daq_nodes.port_forwarding]
status = true
gw_ip = "10.0.1.254"
port = 2200
```

**Key invariant**: the `port_forwarding` block is preserved from `daq_config.json` through `TransferNodeSpec` into the TOML — dropping it silently used to break rsync over a physical router when the observatory uses a VPN gateway.

```mermaid
flowchart TD
    A[Stop Request] --> B[tx.__aenter__: Acquire Control Lock]
    B --> C[Set Ledger: STOPPING]
    C --> D[tx.__aexit__: Resilient Hardware Teardown]
    D --> E[Stop DAQs via gRPC + Kill Daemons + Stop Quabos]
    E --> F{--no-transfer?}
    F -- No --> G[Build TransferJob + enqueue to state/transfer/queue/pending/]
    F -- Yes --> H[Skip enqueue — log WARNING]
    G --> I[Set Ledger: RECORDING_ENDED]
    H --> I
    I --> J[Release Control Lock — seconds elapsed]
    J --> K[Transfer Daemon picks up job asynchronously]
```

### `pseti stop` flags

| Flag | Effect |
|---|---|
| `--no-transfer` | Skip enqueue entirely; data stays on DAQ nodes. |
| `--keep-daq-data` | Sets `no_cleanup=True` on the job (`.pff` files preserved after archive). |
| `--skip-verify` | Sets `skip_verify=True` (manifest re-hash skipped). Discouraged — CLI prints a warning. |
| `--force-stop` | Force teardown ladder regardless of ledger state. |
| `--yes` / `-y` | Auto-confirm safety prompts including the daemon-down warning. |

**Daemon-down warning**: before enqueuing, `pseti stop` checks the heartbeat at `state/transfer/daemon.heartbeat`. If stale (>30s since last write): interactive TTY prompts to confirm; non-interactive/`--yes` enqueues and emits a WARNING log.

---

## Transfer Daemon (`control/transfer/daemon.py`)

### Lifecycle

Started by `session_start.py` after Redis daemons. Writes its PID to `state/transfer/daemon.pid` and updates a heartbeat at `state/transfer/daemon.heartbeat` every 5 seconds.

`session_stop.py` sends SIGTERM and waits up to 30 seconds for the daemon to finish its current processing step before escalating to SIGKILL — an in-flight rsync always completes its current attempt before the daemon exits.

On SIGTERM/SIGINT: the daemon finishes the current stage, moves any active job back to `pending/` (crash recovery), releases the flock, and exits cleanly.

### Queue layout

```
state/transfer/queue/
  pending/    {run_name}.job.toml   ← pseti stop writes here
  active/     {run_name}.job.toml   ← daemon moves here on claim()
  failed/     {run_name}.job.toml   ← daemon moves here after MAX_ATTEMPTS
  completed/  {run_name}.job.toml   ← daemon moves here on success
```

All transitions use `os.rename` (POSIX-atomic). Double-enqueue of the same run is idempotent.

### State machine per job

```mermaid
flowchart TD
    RE[RECORDING_ENDED] --> MG[MANIFEST_GENERATING]
    MG -- all manifests OK --> TR[TRANSFERRING]
    MG -- partial failure --> TR
    TR -- rsync OK --> VY[VERIFYING]
    TR -- rsync error --> TFail[TRANSFER_FAILED]
    TFail -- retry < MAX_ATTEMPTS\nbackoff 5s / 30s --> TR
    TFail -- exhausted --> SE[STOPPED_WITH_ERRORS]
    VY -- all digests match --> CL[CLEANING]
    VY -- any mismatch --> VF[VERIFY_FAILED]
    VF --> SE
    CL -- manifest_digest accepted --> AR[ARCHIVED]
    CL -- FAILED_PRECONDITION --> VF
```

### Integrity invariant — no deletion without verified integrity

The VERIFYING stage calls `verify_manifest()` (`transfer/verify.py`) on every manifest file found on the head node (`manifest.blake3`, `manifest.xxh3_128`, `manifest.sha256`). Each listed file is re-hashed and compared against the recorded digest. On any mismatch, the daemon transitions to `VERIFY_FAILED`, logs the exact file paths, and **skips cleanup** — DAQ-side `.pff` files are preserved for manual recovery.

The CLEANING stage passes `manifest_digest` (SHA-256 of the manifest file content) to `CleanupData(mode=CLEANUP_SELECTIVE)`. The DAQ Control server recomputes the digest of its local manifest and refuses the RPC with `FAILED_PRECONDITION` on mismatch. This closes the loop: the head node must prove it verified the same manifest the DAQ node generated, or deletion is impossible.

### Selective cleanup

`CleanupData(mode=CLEANUP_SELECTIVE, manifest_digest=<sha256_of_manifest>)` with:
- `delete_patterns = ["*.pff"]` — science files removed from DAQ nodes.
- `preserve_patterns = ["*.json", "*.log", "*.toml"]` — metadata retained on-DAQ as a permanent catalog.

### Retry ladder

| Attempt | Backoff before next attempt |
|---|---|
| 1 → 2 | 5s |
| 2 → 3 | 30s |
| 3 (MAX) | → `failed/` queue, no retry |

### Daemon crash recovery

On startup the daemon sweeps `active/` for jobs left behind by a prior crash. `_sweep_stranded_jobs()`:

- **Below `MAX_ATTEMPTS`**: renames the stranded job back to `pending/` for retry on the next poll.
- **At or above `MAX_ATTEMPTS`**: moves the job directly to `failed/` with a sentinel `last_transfer_error`.

**Why the bounce is impossible**: the daemon persists the incremented `attempts` count into `active/` **before** calling `_process_job` (pre-commit on claim). If the daemon dies mid-job, `_sweep_stranded_jobs` finds the job with the bumped count already on disk and uses it to decide retry vs. permanent failure — there's no window where a crashed daemon leaves an unincremented count.

---

## Operator recovery (`pseti xfr`)

| Command | Purpose |
|---|---|
| `pseti xfr stat` | Daemon health (heartbeat age, PID) + per-bucket job counts. |
| `pseti xfr stat <run>` | Show which bucket a specific run is in. |
| `pseti xfr queue [pending\|active\|completed\|failed]` | List jobs in a bucket. |
| `pseti xfr retry <run>` | Move a failed job back to pending/ (resets attempts). |
| `pseti xfr start` | Start the daemon (idempotent; no-op if already running). |
| `pseti xfr stop` | SIGTERM the daemon; wait up to 60s for graceful exit. |
| `pseti xfr tail [-f] [-n N]` | Tail `state/logs/transfer_daemon/transfer_daemon.log`. |
| `pseti xfr verify <run>` | Run manifest verification standalone (no state transitions). |

**Common recovery flows:**

*Transfer daemon was down when `pseti stop` ran:*
```bash
pseti xfr stat            # confirm daemon is down
pseti xfr start            # restart it
# daemon auto-picks up the pending job
pseti xfr stat <run>       # confirm it moved to active/
```

*rsync failed and exhausted retries:*
```bash
pseti xfr queue failed    # confirm run is in failed/
# investigate root cause (disk space, network, SSH keys)
pseti xfr retry <run>     # move back to pending/
pseti xfr start           # ensure daemon is running
```

*Manifest digest mismatch (VERIFY_FAILED):*
```bash
pseti xfr verify <run>    # re-run verification to confirm which files differ
# DAQ data is preserved — do NOT run CleanupData manually
# Fix the head-side issue (re-rsync the specific file), then:
pseti xfr retry <run>
```

---

## Network interaction

```mermaid
sequenceDiagram
    participant Head as Head Node (pseti stop)
    participant Daemon as Transfer Daemon
    participant DAQ as DAQ Nodes
    participant Quabo as Quabo Boards

    Head->>Head: tx.__aenter__ (Control Lock)
    Head->>DAQ: StopDaq (Concurrent gRPC)
    Head->>Quabo: Stop Data Flow
    Head->>Head: Enqueue TransferJob → state/transfer/queue/pending/
    Head->>Head: Ledger: RECORDING_ENDED
    Head->>Head: tx.__aexit__ (Release Control Lock)

    Note over Head,Quabo: Control lock released in seconds

    Daemon->>Daemon: Acquire Transfer Lock
    Daemon->>Daemon: Recover stranded active/ jobs → pending/
    Daemon->>DAQ: GenerateManifest (per module, blake3)
    Daemon->>DAQ: rsync run directories (up to 3 attempts, backoff 5s/30s)
    Daemon->>Head: verify_manifest() — re-hash every file in manifest
    Note over Daemon,Head: VERIFY_FAILED → skip cleanup, preserve DAQ data
    Daemon->>DAQ: CleanupData SELECTIVE (*.pff only, manifest_digest required)
    Daemon->>Head: Write run_complete marker
    Daemon->>Head: Ledger: ARCHIVED
```
