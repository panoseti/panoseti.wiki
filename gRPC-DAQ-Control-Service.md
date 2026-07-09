# DAQ Control Service

Part of [PANOSETI gRPC Services](gRPC-Services). Manages the lifecycle of the Hashpipe data-acquisition process on each DAQ node: starting, stopping, monitoring, generating data-integrity manifests, and cleaning up run data directories selectively or in full.

---

## Overview
<img width="80%" height="auto" alt="daq-control-overview" src="https://github.com/user-attachments/assets/700f2ea0-0dd4-4708-8117-f62622b615c8" />

Each physical DAQ node runs one instance of this server. The observatory control system (or any authorized client) issues RPCs to coordinate science runs across all nodes.

```
Observatory Control ──gRPC──► DaqControlServicer
                                    │
                                    ├── asyncio.create_subprocess_exec("hashpipe …")
                                    ├── psutil  (PID tracking, process signals)
                                    ├── manifest.py  (blake3/xxhash checksums)
                                    └── get_logger  (stdout/stderr piped to log files + Loki)
```

Hashpipe subprocess output streams in real time to two per-run log files (`hp_stdout.log`, `hp_stderr.log`) under `{data_dir}/{run_dir}/`, and is forwarded to the Telemetry gRPC logger (Loki sink) simultaneously.

---

## Python Client API

Both synchronous and asynchronous clients are provided. For performance-critical coordination (e.g. starting an observatory run), use the **async client**.

### Async client (`AsyncDaqControlClient`)

```python
from panoseti_grpc.daq_control.client import AsyncDaqControlClient

async def main():
    async with AsyncDaqControlClient(host="daq-node-01", port=50051) as client:
        await client.StartDaq({
            "data_dir": "/data/panoseti",
            "daq_ip_addr": "192.168.1.10",
            "bindhost": "eth0",
            "max_file_size_mb": 1024,
            "group_ph_frames": True,
            "run_dir": "start_2026-01-01T120000Z.pffd",
            "obs": "gj1132",
            "module_id": [224, 225],
        })

        success, status = await client.StatusDaq({
            "data_dir": "/data/panoseti",
            "check_hashpipe_running": True
        })
        print(f"Hashpipe running: {status['hashpipe_running']}")
```

### Sync client (`DaqControlClient`)

```python
from panoseti_grpc.daq_control.client import DaqControlClient

client = DaqControlClient(host="daq-node-01", port=50051)
client.StopDaq({"data_dir": "/data", "run_dir": "run.pffd"})
client.close()
```

### Error handling

All client methods are decorated with `@grpc_call`, mapping `grpc.RpcError` to typed `PanosetiRpcError` subclasses:

```python
from panoseti_grpc.grpc_utils import FailedPreconditionError, UnavailableError

try:
    await client.CleanupData(params)
except FailedPreconditionError as e:
    logger.error("Cleanup refused — manifest digest mismatch: %s", e.details)
except UnavailableError:
    logger.warning("DAQ node unreachable")
```

---

## gRPC API Reference

### `StartDaq`

Launches a new Hashpipe instance. Fails immediately if a Hashpipe process is already running.

| Request field | Type | Description |
|---|---|---|
| `data_dir` | `string` | Root directory for PANOSETI data (e.g. `/data/panoseti`) |
| `daq_ip_addr` | `string` | IP address of this DAQ node |
| `bindhost` | `string` | Ethernet interface name for packet reception (e.g. `eth0`) |
| `max_file_size_mb` | `float` | Maximum PFF output file size in MB |
| `group_ph_frames` | `bool` | Group pulse-height frames from all four Quabos into one PFF record |
| `run_dir` | `string` | Subdirectory name for this run (created under `data_dir`) |
| `obs` | `string` | Observation name tag (written into PFF headers) |
| `module_id` | `repeated uint32` | Module IDs (0–255) assigned to this node |

| Response field | Type | Description |
|---|---|---|
| `success` | `bool` | `true` if Hashpipe started successfully |
| `message` | `string` | Error description on failure |

**Side effects**: creates `{data_dir}/module.config`, `{data_dir}/{run_dir}/`, and `{data_dir}/module_{id}/{run_dir}/` per module ID; spawns Hashpipe in a new process session (`start_new_session=True`); starts background log-streaming of stdout/stderr.

### `StopDaq`

Sends `SIGINT` to the running Hashpipe process and waits for it to exit. Returns `success=True` immediately if no Hashpipe process is tracked.

| Request field | Type | Description |
|---|---|---|
| `data_dir` | `string` | Root data directory (used for validation) |
| `run_dir` | `string` | Run subdirectory (used for validation) |

| Response field | Type | Description |
|---|---|---|
| `success` | `bool` | `true` if Hashpipe has stopped (or was not running) |

### `StatusDaq`

Queries the state of this DAQ node. All checks are opt-in via boolean flags.

| Request field | Type | Description |
|---|---|---|
| `data_dir` | `string` | Root data directory |
| `check_hashpipe_running` | `bool` | Whether to check if Hashpipe is alive |
| `check_disk_usage` | `bool` | Whether to report disk usage for `data_dir` |
| `check_run_dirs` | `bool` | Whether to list `.pffd` run directories under `data_dir` |

| Response field | Type | Description |
|---|---|---|
| `success` | `bool` | Always `true` if the RPC reaches the server |
| `hashpipe_running` | `bool` | Whether the tracked Hashpipe PID is alive |
| `hashpipe_pid` | `int32` | PID of the running Hashpipe process, or `-1` if not running |
| `disk_usage` | `google.protobuf.Struct` | Keys: `total_disk_space`, `used_disk_space`, `free_disk_space` (bytes); `-1` when not requested |
| `run_dirs` | `repeated string` | Paths matching `{data_dir}/*.pffd` |

### `CleanupData`

Deletes run data from DAQ node directories. **Blocked while Hashpipe is running.** Idempotent — cleaning an already-deleted/never-existed directory returns `success=True`. Two modes via the `mode` field:

- **`CLEANUP_FULL`** (default, legacy-compatible): removes the entire run directory tree via `rmtree`. The `mode` field defaults to this when absent, so pre-Phase-1 clients are wire-compatible.
- **`CLEANUP_SELECTIVE`**: walks the run directory and deletes only files matching `delete_patterns` that aren't also matched by `preserve_patterns`. Empty subdirectories are left in place. Used by the Transfer Daemon to remove science `.pff` files while keeping metadata as a permanent on-DAQ catalog.

| Request field | Type | Description |
|---|---|---|
| `data_dir` | `string` | Root data directory |
| `run_dir` | `string` | Run subdirectory to clean |
| `module_id` | `repeated uint32` | Module IDs whose per-module run dirs to process |
| `force` | `bool` | Bypass the "hashpipe running" guard (use with caution) |
| `mode` | `CleanupMode` | `CLEANUP_FULL` (0, default) or `CLEANUP_SELECTIVE` (1) |
| `delete_patterns` | `repeated string` | Glob patterns to delete in selective mode (e.g. `["*.pff"]`) |
| `preserve_patterns` | `repeated string` | Glob patterns that take precedence over delete (e.g. `["*.json", "*.log"]`) |
| `manifest_digest` | `bytes` | SHA-256 of the manifest file; **required** for `CLEANUP_SELECTIVE` — the server refuses with `FAILED_PRECONDITION` if it doesn't match its local manifest |
| `dry_run` | `bool` | If `true`, return the audit trail without actually deleting any files |

| Response field | Type | Description |
|---|---|---|
| `success` | `bool` | `true` if cleanup completed (or path already gone) |
| `message` | `string` | Error description on failure |
| `deleted_count` | `uint32` | Number of files deleted (selective mode) |
| `freed_bytes` | `uint64` | Bytes freed (selective mode) |
| `preserved_paths` | `repeated string` | Relative paths of files that were preserved (audit trail) |

### `GenerateManifest`

Computes a cryptographic checksum manifest covering the root run directory and all specified module subdirectories. Written atomically to the root run directory.

| Request field | Type | Description |
|---|---|---|
| `data_dir` | `string` | Root data directory |
| `run_dir` | `string` | Run subdirectory |
| `module_id` | `repeated uint32` | Module ID(s) whose science data to include |
| `algorithm` | `string` | `"blake3"` (default) or `"xxh3_128"` |
| `include_patterns` | `repeated string` | Glob patterns for files (default: `["*.pff", "*.json", "*.log", "*.toml", "*.config"]`) |

| Response field | Type | Description |
|---|---|---|
| `success` | `bool` | `true` if manifest was written successfully |
| `message` | `string` | Error description on failure |
| `manifest_path` | `string` | Absolute path to the written manifest file |
| `file_count` | `uint32` | Number of files hashed |
| `total_bytes` | `uint64` | Total bytes of hashed files |
| `elapsed_seconds` | `double` | Wall-clock time for hashing |
| `algorithm` | `string` | Algorithm actually used |

**Manifest naming** ([Data file names](Data-file-names)-compliant): `dp_manifest.node_<hostname>.algo_<algo>.txt` (e.g. `dp_manifest.node_pseti-daqnode-0.algo_blake3.txt`).

**Manifest format** (4-column, newline-delimited): `{digest_hex}  {size_bytes}  {mtime_ns}  {filename}`.

Implementation: `manifest.py`'s `async def compute_manifest(source_dirs, output_dir, patterns, algo)`. Enforces algorithm consistency (fails loudly if the requested hashing library is missing); includes a 5s retry loop to outlast VirtioFS consistency lag.

### `GetManifest`

Server-streaming RPC. Reads a previously generated manifest and yields one `ManifestEntry` per file.

| Request field | Type | Description |
|---|---|---|
| `data_dir` | `string` | Root data directory |
| `run_dir` | `string` | Run subdirectory |
| `module_id` | `repeated uint32` | Module ID(s) associated with the run |

| Streamed `ManifestEntry` field | Type | Description |
|---|---|---|
| `relative_path` | `string` | Filename (globally unique per run) |
| `digest_hex` | `string` | Hex-encoded checksum |
| `size_bytes` | `uint64` | File size in bytes |
| `mtime_ns` | `int64` | Modification time in nanoseconds |

The server locates the manifest via the new unique naming format, falling back to legacy module-specific manifests if necessary.

### `GetTransferStatus`

Returns per-node transfer readiness (hashpipe state, run directories, disk usage, manifest presence). Used by the head node to coordinate multi-node transfers.

| Request field | Type | Description |
|---|---|---|
| `data_dir` | `string` | Root data directory |
| `run_dir` | `string` | Run subdirectory |

| Response field | Type | Description |
|---|---|---|
| `success` | `bool` | Always `true` if the RPC reaches the server |
| `message` | `string` | Status message |
| `hashpipe_running` | `bool` | Whether Hashpipe is active |
| `free_bytes` / `total_bytes` | `uint64` | `data_dir` partition space |
| `run_dirs` | `repeated string` | All `.pffd` directories found |
| `manifest_files` | `repeated string` | Manifest files found for the specific `run_dir` |

### `GetManifestDigest`

Returns the SHA-256 hex digest of the manifest file itself. Used by the Transfer Daemon to populate `CleanupData`'s `manifest_digest` field for the integrity precondition.

| Request field | Type | Description |
|---|---|---|
| `data_dir` | `string` | Root data directory |
| `run_dir` | `string` | Run subdirectory |
| `module_id` | `repeated uint32` | Module ID(s) associated with the run |

| Response field | Type | Description |
|---|---|---|
| `success` | `bool` | `true` if manifest was found and hashed |
| `digest_hex` | `string` | SHA-256 of the manifest file content |
| `algo_suffix` | `string` | Algorithm used for entries (e.g. `blake3`) |
| `manifest_path` | `string` | Absolute path to the manifest file |

### `RetryFailedTransfer`

Re-computes and returns the digest for a single specific file — reconciliation when one file fails transfer without re-rsyncing the entire run.

| Request field | Type | Description |
|---|---|---|
| `data_dir` | `string` | Root data directory |
| `run_dir` | `string` | Run subdirectory |
| `module_id` | `repeated uint32` | Module IDs |
| `file_path` | `string` | Absolute or relative path to the file on the DAQ node |

| Response field | Type | Description |
|---|---|---|
| `success` | `bool` | `true` if file was found and hashed |
| `size_bytes` | `uint64` | Size of the file in bytes |
| `digest_hex` | `string` | Hex-encoded checksum of the file |
| `algorithm` | `string` | Algorithm used for hashing |

---

## Typical Async Workflow — Multi-node Coordination

```python
import asyncio
from panoseti_grpc.daq_control.client import AsyncDaqControlClient

async def run_observatory():
    nodes = ["daq-1", "daq-2", "daq-3"]
    run_dir = "start_2026-01-01T120000Z.pffd"

    async def start_node(host):
        async with AsyncDaqControlClient(host=host) as client:
            return await client.StartDaq({...})

    results = await asyncio.gather(*[start_node(n) for n in nodes])
    # ... wait for run to finish ...

    async def gen_manifest(host):
        async with AsyncDaqControlClient(host=host) as client:
            return await client.GenerateManifest({...})

    await asyncio.gather(*[gen_manifest(n) for n in nodes])
```

This is the same shape the actual control plane uses internally — see [Observing Run Transactions](Observing-Run-Transactions) for the full `StartTransaction`/`StopTransaction` rollback-ladder context these calls run inside of.

---

## Configuration & Validation

Request parameters are validated server-side via Pydantic v2 models (`config.py`):

| Model | Used by | Key constraints |
|---|---|---|
| `StartDaqModel` | `StartDaq` | `data_dir` auto-created; `module_id` values in 0–255; `obs`/`bindhost` 1–16 chars |
| `StopDaqModel` | `StopDaq` | `run_dir` resolution handled asynchronously with retry |
| `StatusDaqModel` | `StatusDaq` | `data_dir` must exist |
| `CleanupDataModel` | `CleanupData` | `run_dir` resolution handled asynchronously; `CLEANUP_SELECTIVE` requires patterns |
| `GenerateManifestModel` | `GenerateManifest` | `algorithm` must be `"blake3"` or `"xxh3_128"`; `module_id` is a list |

---

## Log Files

| File | Location | Content |
|---|---|---|
| Server log | `/var/log/panoseti/daq_control_server.log` | Service lifecycle events, RPC results |
| Hashpipe stdout | `{data_dir}/{run_dir}/hp_stdout.log` | Per-run Hashpipe standard output |
| Hashpipe stderr | `{data_dir}/{run_dir}/hp_stderr.log` | Per-run Hashpipe standard error |
| Manifest | `{data_dir}/{run_dir}/dp_manifest.node_<hostname>.algo_<algo>.txt` | Node-wide checksum manifest |

All logs are also forwarded to Loki via Grafana Alloy (primary path via `.jsonl`) and the Telemetry gRPC logger (shadow path) when available.

---

## Running the Server

```bash
pseti-grpc server --profile daq_node --port-env DAQNODE_GRPC_PORT   # recommended (unified server)

# Standalone (development/debugging only)
python -m panoseti_grpc.daq_control.server
panoseti-daq-control
```

### Environment Variables

| Variable | Default | Description |
|---|---|---|
| `DAQNODE_GRPC_PORT` | (resolves to `50051`) | The canonical var for this server's own bind port — pass `--port-env DAQNODE_GRPC_PORT` and set this, not `GRPC_PORT` directly. See [`pseti` CLI Reference §gRPC port overrides](PSETI-CLI-Reference#grpc-port-overrides-headnode_grpc_port--daqnode_grpc_port). |
| `GRPC_PORT` | `50051` | Legacy, lowest-priority port fallback — still read if `DAQNODE_GRPC_PORT` and `--port-env` aren't set, but don't rely on it for new deployments. |
| `HEADNODE_IP` | `localhost` | Host of the Telemetry gRPC service (for log forwarding) |
| `HEADNODE_GRPC_PORT` | `50051` | Port of the Telemetry gRPC service |

---

## Testing

```bash
# Via the pseti CLI, from panoseti/panoseti
pseti test grpc daq-control

# From within the grpc/ checkout
./scripts/run-ci-tests/run-daq-control-test.sh
python tests/qa.py daq_control
```

Tests live under `tests/daq_control/`:

**Unit** (`tests/daq_control/unit/`): `test_proto_schema.py` (proto field/enum existence), `test_cleanup_model.py` (Pydantic rejects `CLEANUP_SELECTIVE` with empty `delete_patterns`), `test_manifest_model.py` (algorithm enum guard, default include_patterns).

**Integration** (`tests/daq_control/integration/`): `test_cleanup_selective.py` (populate a fake run dir, verify only `.pff` removed), `test_manifest_roundtrip.py` (generate → stream back → verify digests match a `hashlib` reference), plus lifecycle tests (start/stop/status/cleanup, concurrent requests, crash detection, stale-PID recovery, disk usage reporting).

**Wire compatibility**: all new proto fields use new tag numbers; `CleanupMode` defaults to `CLEANUP_FULL` (0), so old clients that omit `mode` keep getting legacy `rmtree` behavior.
