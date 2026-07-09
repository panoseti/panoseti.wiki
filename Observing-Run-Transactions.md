# Observing Run Transactions

Transactional integrity and rollback mechanisms in the observatory control plane (`pseti start` and `pseti stop`), implemented via a **Context Manager Architecture**, plus the decoupled Transfer Daemon that owns all bulk I/O. See also [Debugging Guide](Debugging-Guide) and [`pseti xfr`](PSETI-CLI-Reference#transfer-queue-pseti-xfr).

## Overview
<img width="80%" height="auto" alt="start-transaction-figure" src="https://github.com/user-attachments/assets/459631e8-2383-4abc-a5c3-1bef6ecae6ce" />

The control plane manages a distributed system (head node, DAQ nodes, Quabo detectors). Starting or stopping an observation is handled atomically by `StartTransaction` and `StopTransaction` context managers. Both are split into their own modules — **not** defined inside `start.py`/`stop.py` themselves:

| Concern | Module |
|---|---|
| `StartTransaction` (rollback ladder, lock management) | `control/src/control/start_transaction.py` |
| Pre-flight validation/reachability checks for start | `control/src/control/start_preflight.py` |
| `start_run()` orchestration + CLI (`pseti start`) | `control/src/control/start.py` |
| `StopTransaction` (teardown ladder, lock management) | `control/src/control/stop_transaction.py` |
| `stop_run()` orchestration + CLI (`pseti stop`) | `control/src/control/stop.py` |

Bulk data transfer (rsync, manifest generation, selective cleanup) is decoupled from the advisory lock and executed by the Transfer Daemon (`control/src/control/transfer/daemon.py`).

## State management & locking

### Advisory lock hierarchy

Three separate advisory locks prevent concurrent operations at different granularities:

| Lock file | Mechanism | Held by | Duration |
|---|---|---|---|
| `state/locks/panoseti_control.lock` | `SoftFileLock` (`O_EXCL` wrapper) | `pseti start` / `pseti stop` | Seconds (hardware I/O only) |
| `state/locks/transfer.lock` | `SoftFileLock` (`O_EXCL` wrapper) | Transfer Daemon | Full job duration (minutes to hours) |
| `state/locks/interleave.lock` | `SoftFileLock` (`O_EXCL` wrapper) | Interleave Controller | Full observing run duration |

All locks use the `SoftFileLock` class from the `filelock` package — atomic file creation (`O_CREAT | O_EXCL`), fully compatible with Docker volumes (where `fcntl`/`flock` is unreliable). `RunStateManager.acquire_lock()` waits up to 5 seconds; if the lock is held by a dead PID it's still treated as a live conflict at the lock layer (`LockError`) — the *ledger's* separate stale-`STARTING`/`STOPPING` self-heal (below) is what actually clears a crashed run, not the lock itself timing out.

## High-performance orchestration

The control plane uses native asynchronous gRPC for all distributed operations:

- **Async-native gRPC**: `AsyncDaqControlClient` (built on `grpc.aio`) for non-blocking coordination of the DAQ fleet.
- **Strict parameter validation**: all gRPC requests are validated client-side via dedicated Pydantic `client_models.py` before hitting the network.
- **Concurrent execution**: multi-node operations (start/stop/status) run in parallel via `asyncio.TaskGroup`, so the head node scales to large observatory topologies without thread-pool bottlenecks. (`pseti admin deploy`/`build` use the same pattern for concurrent per-node Docker orchestration — see [`pseti` CLI Reference](PSETI-CLI-Reference#daq-node-deployment-pseti-admin).)
- **Authoritative resolution**: `util.get_quabo_ip_port()` is the single source of truth for resolving effective Quabo addresses, correctly handling gateway port forwarding for both TCP (gRPC) and UDP (command) traffic.

### Distributed ledger

System state is persisted in a TOML-based ledger (`state/runs/ledger.toml`). State transitions are automatically logged by `RunStateManager`.

**Full status vocabulary (`RunStatus` enum, `pydantic_config_models.py`):**

| Status | Owner | Meaning |
|---|---|---|
| `STARTING` | pseti start | Hardware bring-up in progress |
| `ACTIVE` | pseti start | Observation recording |
| `ABORTED` | pseti start | Rollback completed after startup failure |
| `STOPPING` | pseti stop | Hardware teardown in progress |
| `RECORDING_ENDED` | pseti stop | Hardware stopped cleanly; transfer job enqueued |
| `STOPPED_WITH_ERRORS` | pseti stop | Stop transaction itself hit an unhandled error before reaching a clean teardown — **no transfer job is enqueued** for this outcome (see [Stop Transaction](#stop-transaction-stoptransaction) below); distinct from the daemon-owned terminal status of the same name for a transfer that failed after enqueueing |
| `MANIFEST_PENDING` | daemon | Job claimed; about to request manifests |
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

`STOPPED_WITH_ERRORS` appears twice in this table on purpose — it's both a possible immediate outcome of `pseti stop` itself (below) and a possible terminal outcome of the daemon's own retry ladder ([Transfer Daemon](#transfer-daemon-controltransferdaemonpy)); the ledger doesn't distinguish which path produced it, only the log/`last_transfer_error` context does.

**Node receipts** (`NodeReceipt` in `pydantic_config_models.py`) track per-DAQ-node state: `status` (`NodeStatus`: `STARTING`, `START_SUCCESS`, `START_FAILED`, `STOPPED`), `hashpipe_pid`, `data_dir`, `message`, `manifest_path`, `manifest_bytes`, `rsync_bytes_transferred`, `rsync_last_progress_at`, `verify_ok`, `cleanup_ok`.

### Ledger mirroring

The Transfer Daemon maintains "ledger truth" by mirroring its internal state onto the central run ledger — every transfer-attempt increment or error calls `state_mgr.transition()` to update `transfer_attempts`/`last_transfer_error`. This lets operators inspect the ledger at any time (`pseti stat ledger`) to understand why a transfer is retrying or has failed.

---

## Start Transaction (`StartTransaction`)

Managed via `async with StartTransaction(...) as tx:` in `start.py`'s `start_run()`. `StartTransaction` itself (`start_transaction.py`) only owns the lock and the rollback ladder — all pre-flight validation and the actual DAQ-start/heartbeat sequence live in `start_run()`/`start_recording()`/`start_preflight.py`, inside the `with` block.

### 0. Before the transaction: DAQ reachability sweep

Before `StartTransaction` is even entered, `start_run()` optionally runs `_check_daq_reachability()` — a parallel gRPC `StatusDaq` ping against every configured DAQ node. Skipped with `--no-check-daq`. This is a fast fail: if a node's gRPC server itself is unreachable, there's no point acquiring the lock and initializing a ledger entry at all.

### 1. `__aenter__`
- Acquires the control advisory lock (`panoseti_control.lock`).
- Returns the transaction context.

Nothing else happens here — no ledger reads, no validation. That all happens next, inside the `with` block, in `start_run()`.

### 2. Execution phase (in `start_run()`, inside the `with` block)

In order:
1. **Config validation**: `config_file.validate_all(check_network=False)` — schema + cross-config rules only, network reachability is checked separately below.
2. **Head-node identity**: `util.is_local(daq_config.head_node_ip_addr, ...)` — this machine must be the configured head node.
3. **Stale ledger self-heal**: see below.
4. **HK recorder not already running.**
5. **Redis daemons**: if not already running, `start_run()` **actively starts them** (`util.start_redis_daemons()`) and waits 2s, rather than just failing — only if that auto-start itself doesn't bring them up does this become a (strict-mode) hard error.
6. **PH baseline file** exists, non-empty, and is less than 24h old (`ph_baseline_file_ok()`).
7. **Ledger initialized**: writes the `STARTING` ledger entry; `tx.ledger_initialized = True` from this point on.
8. **Run directories created** (`make_run_dirs`/`fs_mgr.create_run_dirs`), unless `--no-data`.
9. `get_sw_info()`, `config_file.associate()`, `show_daq_assignments()`.
10. **Quabo reachability sweep** (`_check_quabo_reachability`) — unless `--no-data`. Runs *after* run-directory creation, not as an early gate.
11. **Remote Hashpipe not already running** (`_check_no_remote_hashpipe`) — unless `--no-data`. See [below](#remote-hashpipe-pre-flight).
12. **Start data flow**: `tx.data_flow_started = True` set immediately before calling `start_data_flow()` (UDP commands to Quabos) — see the [safety invariant](#data_flow_started-safety-invariant).
13. **`start_recording()`**: local daemons, concurrent `StartDaq`, heartbeat, and stabilization liveness probe — see [below](#start_recording-in-detail).
14. **DaqData gateway status check** (`_check_daq_data_status`), with optional re-initialization if `--init-snapshot` (default on) — a post-start convenience so `pseti show sci` works immediately, not a pass/fail gate; failures here only log a warning.
15. **Mark `ACTIVE`** in the ledger. `tx.success = True`.

### `start_recording()` in detail

The docstring says "≤5 attempts" but `start_run()` actually calls it with **`startdaq_retries=15`** — both the `StartDaq` RPC retry loop and the heartbeat probe loop use this same count, 1s apart. Four phases:

1. **Local daemons**: HK recorder, then (unless `--no-hv`) HV updater and temperature monitor.
2. **Concurrent `StartDaq`**: one task per DAQ node with `module_ids`, via `asyncio.TaskGroup`. Each retries transient `UNAVAILABLE` errors up to 15 times (1s backoff); a hard failure or exhausted retries writes a `START_FAILED` node receipt and raises, which fails the whole `TaskGroup`.
3. **Heartbeat probe** (`probe_node`): up to 15 attempts, 1s apart, polling `StatusDaq`. First `hashpipe_running=True` response writes a `START_SUCCESS` receipt (with PID) and returns.
4. **Phase 5 — stabilization liveness probe** (`verify_liveness_final`): sleeps 2s, then re-polls `StatusDaq` **once more**. If Hashpipe has already died since the heartbeat check passed, this is where it's caught — this is the exact check that produces the `hashpipe exited during stabilization` error message. Not documented anywhere before this page; it's a real, separate phase from the heartbeat loop, not the same check retried.

### 3. `__aexit__` (rollback ladder)

If an exception occurs at any point in the `with` block above, `__aexit__` triggers the rollback ladder. **Order matters and differs from a naive "undo forwards" reading** — the ledger is updated *first* (write-ahead-log pattern), not last:

1. **Update ledger to `ABORTED` immediately** — but only if `tx.ledger_initialized` is `True` (a failure before step 7 above never touched the ledger, so there's nothing to mark). Re-loads the ledger from disk first, to pick up any node receipts written just before cancellation.
2. **Stop remote DAQs** — concurrently, but **only for nodes in `tx.nodes_attempted`** (never a pre-existing run's nodes). For each: `StopDaq` over gRPC; **if that RPC itself fails, escalates to `ssh ... pkill -9 hashpipe`** (using the node's port-forwarding gateway/port if configured) as a last-resort hard kill. This SSH escalation path isn't in the RPC docs at all — it only exists here, in the rollback ladder.
3. **Stop Quabo data flow** — only if `tx.data_flow_started` is `True` (see the safety invariant below).
4. **Kill local daemons** — HK recorder, HV updater, temperature monitor.
5. **Archive partial artifacts**: moves whatever's in the local run directory to `_aborted/{run_name}[_N]/`, and writes a `start_failure_context.json` with the exception message and full traceback into that directory.
6. **Release the lock** — always, in a `finally`, regardless of any of the above.

**Exception suppression semantics** (easy to get wrong reading this code): a `ValidationError` is always suppressed (`__aexit__` returns `True`) after the ladder runs, so `pseti start` exits cleanly rather than showing a raw traceback. Any *other* exception is also suppressed **unless** it's `KeyboardInterrupt`, `SystemExit`, or `asyncio.CancelledError` — those three propagate. In practice this means most `StartDaq`/heartbeat failures never reach `start_run()`'s own outer `except Exception` — they're already handled by the time `__aexit__` returns.

```mermaid
flowchart TD
    Z[--no-check-daq? no] --> A0[Pre-flight DAQ gRPC reachability sweep]
    A0 --> A[Start Request] --> B[tx.__aenter__: Acquire Control Lock]
    B --> C0[Config + head-node + stale-ledger + HK + Redis + PH-baseline checks]
    C0 --> C1[Initialize Ledger: STARTING]
    C1 --> C2[Create run directories, associate configs]
    C2 --> C3[Quabo reachability + remote-Hashpipe checks]
    C3 --> D0[start_data_flow: tx.data_flow_started = True]
    D0 --> D[start_recording: local daemons, StartDaq, heartbeat]
    D --> D5[Phase 5: 2s stabilization liveness probe]
    D5 -- Success --> E[DaqData gateway check + Update Ledger: ACTIVE]
    E --> F[tx.__aexit__: Release Control Lock]
    D5 -- Failure / Exception --> G[tx.__aexit__: Rollback Ladder]
    G --> G1[1. Update Ledger: ABORTED first -- WAL]
    G1 --> G2[2. StopDaq attempted nodes -- SSH pkill escalation on RPC failure]
    G2 --> G3[3. Stop Quabo flow, if this tx started it]
    G3 --> G4[4. Kill local daemons]
    G4 --> G5[5. Archive partial artifacts + failure context JSON]
    G5 --> F
```

---

## Pre-flight checks & strictness mode

Whether a failing check aborts the transaction or merely warns depends on **strictness mode**.

### Strictness resolution order

1. **CLI flag** (highest priority): `--strict` or `--no-strict`.
2. **Environment variable**: `PSETI_STRICT=1` (strict) or `PSETI_STRICT=0` (lenient).
3. **Tier-aware default** (lowest priority): lenient only when `daq_config.json` has `head_node_container: true` **and** `PSETI_TEST_TIER` is `tier3_fleet`, `tier4_chaos`, or `tier5_integration` — everything else (bare-metal, HITL containers, any unrecognized tier) defaults to strict.

Encoded in `_resolve_strict_mode(strict_flag, daq_config)` in `start_preflight.py` (not `start.py` — moved during the pre-flight-checks split).

### Pre-flight check inventory

| # | Check | Strict mode | Lenient mode | Gated by |
|---|---|---|---|---|
| — | DAQ node gRPC reachability (before the transaction) | Abort | Abort | `--no-check-daq` to skip entirely |
| 1 | Config file validation (Pydantic + cross-config rules) | Abort | Abort (always enforced) | — |
| 2 | Head-node identity (`util.is_local()` against `daq_config`) | Abort | Warn + continue | — |
| 3 | **Ledger freshness** (no stale `STARTING`/`STOPPING`/`ACTIVE` ledger) | Abort | Abort (has its own force flag) | `--force-reset` |
| 4 | HK recorder not running | Abort | Warn + continue | — |
| 5 | Redis daemons reachable (auto-started if not; only fails if the auto-start fails) | Abort | Warn + continue | `--no-redis` |
| 6 | PH baseline file age (< 24h) | Abort | Warn + continue | — |
| 7 | Quabo reachability (UDP ping each configured Quabo) | Abort | Warn + continue | `--no-data` to skip entirely; runs after run-dir creation |
| 8 | **Remote Hashpipe not running** (gRPC `StatusDaq` per DAQ node) | Abort | Warn + continue | `--no-data` to skip entirely; `--force-restart` to auto-`StopDaq` instead of aborting |
| — | DaqData gateway status (post-start, not pass/fail) | Warn only | Warn only | `--init-snapshot` (default on) to also re-initialize |

### Stale ledger self-healing (check #3)

- **`STARTING` or `STOPPING`**: if the PID recorded in the ledger is no longer alive on the head node, the ledger is declared stale and auto-archived to `_aborted/`.
- **`ACTIVE`**: PID-based healing is disabled — an `ACTIVE` run is considered valid even if the `pseti start` process that created it has exited. Clear it with `pseti stop` or `pseti start --force-reset`.

Check #8 is the most critical — it prevents `pseti start` from issuing UDP reconfiguration to Quabos while an existing observation is in progress on the same hardware.

### Remote Hashpipe pre-flight

`_check_no_remote_hashpipe(daq_config, net_client, force_restart=False)` (`start_preflight.py`) queries every DAQ node concurrently via `StatusDaq`.

- **`force_restart=False`** (default): raises `ValidationError`. The rollback ladder triggers, but since `start_data_flow` hasn't been called yet at this point, `data_flow_started` stays `False` and `stop_data_flow` is **not** called — the pre-existing observation continues unharmed.
- **`force_restart=True`** (`--force-restart`): calls `StopDaq` on offending nodes first, then continues.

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

Managed via `async with StopTransaction(...) as tx:` in `stop.py`'s `stop_run()`. Like `StartTransaction`, the class itself (`stop_transaction.py`) only owns the lock and the teardown ladder — pre-flight validation is in `stop_run()`.

### 1. `__aenter__`

Acquires the control advisory lock. **That's all** — no ledger read, no validation happens here (a difference from what you might expect by analogy with `StartTransaction`; both transactions actually follow the *same* pattern of "only lock in `__aenter__`, everything else in the caller's `with` block").

### 2. Pre-flight validation (in `stop_run()`, inside the `with` block)

1. **Head-node identity** (`util.is_local`) — warns instead of aborting when `daq_config.head_node_container` is set (container/CI environments), raises `ValidationError` otherwise.
2. **Load the ledger**, tolerating a corrupt/missing TOML file (logs a warning, proceeds with `ledger = None`).
3. **Resolve the run to stop**: explicit `--run` argument, else the ledger's `run_name`, else the legacy `util.read_run_name()` marker file.
4. **Nothing to stop**: if no run name resolves at all, returns success immediately — this is a valid, common case (`pseti stop` called with nothing running).
5. **Refuse if already terminal**: if the ledger's status isn't one of `{STARTING, ACTIVE, STOPPING}`, raises `ValidationError` unless `--force-stop`.
6. **Refuse on run-name mismatch**: if `--run` names something other than the ledger's current run, raises `ValidationError` unless `--force-stop`.
7. **Transition to `STOPPING`.**

A `ValidationError` here is caught by `StopTransaction.__aexit__` and treated as a **successful no-op** (`tx.success = True`, exception suppressed) — "nothing to stop" and "refused, already handled" both look like a clean exit to the caller, not a failure.

### 3. `__aexit__` (teardown ladder)

Resilient best-effort hardware shutdown — **every step attempts to run even if an earlier one failed**, with failures collected into `tx.all_errors` rather than aborting the ladder. If the `with` block itself raised something other than `ValidationError` before reaching here, the ladder *still* runs (to avoid leaving hardware in a running state) but the outcome differs at the end:

1. **Stop DAQs**: `net_client.stop_daq_node(node, timeout_s=20.0, retries=2)` per node, concurrently. Failures are appended to `all_errors`, not raised.
2. **Kill local daemons**, in this order: HV updater, HK recorder, temperature monitor.
3. **Stop Quabo data flow.**
4. **Enqueue for transfer** — but **only if `can_enqueue = (exc_type is None) and run_dir_exists`**. If the pre-flight body above raised something unexpected (not caught as a clean `ValidationError` no-op) before reaching `__aexit__` normally, or the local run directory doesn't exist, **no transfer job is created at all**, regardless of how the hardware teardown itself went. When enqueuing does happen:
   - Writes a `recording_ended` marker file into the run directory (if not already present).
   - Builds and enqueues a `TransferJob` (see schema below) — skipped (but still marked as "clean") if `--no-transfer`.
   - **Snapshots the pending job TOML and the finalized ledger TOML into the run directory itself** (`transfer_job.toml`, `run_ledger.toml`) — not documented before this page. This is what makes the `.pffd` directory a self-contained record of the run's lifecycle, independent of whether `state/` is later cleared.
5. **Finalize the ledger status**: `RECORDING_ENDED` if the `with` block completed cleanly, **`STOPPED_WITH_ERRORS` if it didn't** (`exc_type is not None`) — this is a real, reachable outcome of `pseti stop` itself, not just something the Transfer Daemon can produce later.
6. **Release the lock** — always, in a `finally`.

### TransferJob schema — the stop→daemon contract

`pseti stop` constructs a `TransferJob` (`control/src/control/transfer/models.py`) and serializes it as TOML into the pending queue. The daemon parses it with `TransferJob.model_validate(toml.load(f))`. All fields round-trip exactly, including `port_forwarding`.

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
    B --> C0[Head-node identity, load ledger, resolve run name]
    C0 -- no run resolved --> C0a[Return success: nothing to stop]
    C0 --> C1{Ledger status stoppable\nor --force-stop?}
    C1 -- No --> C1a[ValidationError -- treated as clean no-op]
    C1 -- Yes --> C2[Set Ledger: STOPPING]
    C2 --> D[tx.__aexit__: Teardown Ladder]
    D --> D1[1. StopDaq all nodes -- errors collected, not raised]
    D1 --> D2[2. Kill local daemons: HV, HK, temp monitor]
    D2 --> D3[3. Stop Quabo data flow]
    D3 --> D4{can_enqueue?\nwith-block exc is None\nAND run dir exists}
    D4 -- Yes, not --no-transfer --> D4a[Build+enqueue TransferJob\nsnapshot transfer_job.toml + run_ledger.toml into run dir]
    D4 -- No --> D4b[Skip enqueue]
    D4a --> D5
    D4b --> D5{with-block exc is None?}
    D5 -- Yes --> D5a[Ledger: RECORDING_ENDED]
    D5 -- No --> D5b[Ledger: STOPPED_WITH_ERRORS]
    D5a --> F[Release Control Lock -- seconds elapsed]
    D5b --> F
    F --> K[Transfer Daemon picks up job asynchronously, if enqueued]
```

### `pseti stop` flags

| Flag | Effect |
|---|---|
| `--no-transfer` | Skip enqueue entirely; data stays on DAQ nodes. |
| `--keep-daq-data` | Sets `no_cleanup=True` on the job (`.pff` files preserved after archive). |
| `--skip-verify` | Sets `skip_verify=True` (manifest re-hash skipped). Discouraged — CLI prints a warning. |
| `--force-stop` | Bypasses the ledger stoppable-status and run-name-match checks; runs the full teardown ladder regardless. |
| `--yes` / `-y` | Auto-confirm safety prompts including the daemon-down warning. |

**Daemon-down warning**: before enqueuing, `pseti stop`'s CLI layer (not `stop_run()` itself) checks the heartbeat at `state/transfer/daemon.heartbeat` (`_transfer_daemon_healthy()`, 30s staleness threshold). If stale: interactive TTY prompts to confirm; non-interactive/`--yes` proceeds and emits a WARNING log. Skipped entirely if `--no-transfer` (nothing will be enqueued anyway).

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
    RE[RECORDING_ENDED] --> MP[MANIFEST_PENDING]
    MP --> MG[MANIFEST_GENERATING]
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

The CLEANING stage passes `manifest_digest` (SHA-256 of the manifest file content) to `CleanupData(mode=CLEANUP_SELECTIVE)`. The DAQ Control server recomputes the digest of its local manifest and refuses the RPC with `FAILED_PRECONDITION` on mismatch. This closes the loop: the head node must prove it verified the same manifest the DAQ node generated, or deletion is impossible. See [DAQ Control Service §CleanupData](gRPC-DAQ-Control-Service#cleanupdata) for the RPC-level detail.

### Selective cleanup

`CleanupData(mode=CLEANUP_SELECTIVE, manifest_digest=<sha256_of_manifest>)` with:
- `delete_patterns = ["*.pff"]` — science files removed from DAQ nodes.
- `preserve_patterns = ["*.json", "*.log", "*.toml"]` — metadata retained on-DAQ as a permanent catalog.

### Retry ladder

Constants live in `control/transfer/lifecycle.py`: `MAX_ATTEMPTS = 3`, `RETRY_DELAYS = [5, 30]` (seconds).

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

*`pseti stop` reported `STOPPED_WITH_ERRORS` and no job was enqueued:* check the head-node log (`PSETI.Stop` logger) for what raised before `__aexit__`; the run directory is left in place, so a manual `pseti stop --run <name> --force-stop` retry (once the underlying issue is fixed) can still enqueue it.

---

## Network interaction

```mermaid
sequenceDiagram
    participant Head as Head Node (pseti stop)
    participant Daemon as Transfer Daemon
    participant DAQ as DAQ Nodes
    participant Quabo as Quabo Boards

    Head->>Head: tx.__aenter__ (Control Lock)
    Head->>DAQ: StopDaq (Concurrent gRPC, retries=2)
    Head->>Quabo: Stop Data Flow
    Head->>Head: Enqueue TransferJob → state/transfer/queue/pending/ (if clean + run dir exists)
    Head->>Head: Snapshot transfer_job.toml + run_ledger.toml into run dir
    Head->>Head: Ledger: RECORDING_ENDED (or STOPPED_WITH_ERRORS)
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
