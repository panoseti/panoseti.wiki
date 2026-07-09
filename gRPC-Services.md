# PANOSETI gRPC Services

The `panoseti_grpc` package (submodule `grpc/` in the main repo, source at [panoseti/panoseti_grpc](https://github.com/panoseti/panoseti_grpc)) is the structured RPC layer between the control system and DAQ/GNSS nodes, replacing SSH-based control. It provides gRPC interfaces for real-time data access, observatory control, and telemetry logging.

For deployment (Docker/bare-metal, port configuration), see [Deploying the Modernized Control System](Deploying-the-Modernized-Control-System) and [`pseti` CLI Reference §DAQ node deployment](PSETI-CLI-Reference#daq-node-deployment-pseti-admin). This page covers the services themselves — architecture, installation, and how to run/extend them directly.

---

## Service Directory

Each service operates independently but all run on a single unified server process (`pseti-grpc server`) by default.

| Service | Status | Purpose | Docs |
|---|---|---|---|
| **DAQ Control** | 🟢 Production | Hashpipe lifecycle on DAQ nodes (start/stop/status), manifest generation, selective cleanup | [DAQ Control Service](gRPC-DAQ-Control-Service) |
| **DAQ Data** | 🟢 Production | Streams real-time science data from Hashpipe via a headnode gateway | [DAQ Data Service](gRPC-DAQ-Data-Service) |
| **Telemetry** | 🟡 Beta | Device status → Redis/InfluxDB; log shipping → Grafana Alloy → Loki | [Telemetry Service](gRPC-Telemetry-Service) |
| **ML Inference** | 🟡 Beta | Real-time cloud-detection scores from the streaming pipeline; pub-sub for predictions and alerts | [ML Inference Service](gRPC-ML-Inference-Service) |
| **U-blox Control** | 🔴 Deprecated | GNSS chip control (F9T/F9P) — disabled by default; use Telemetry's `ReportStatus` with `GnssPayload` instead | — |

---

## Unified Server Architecture

`pseti-grpc server` co-hosts all active services on a single TCP port — gRPC routes RPCs by proto package name automatically, so there's no collision between services.

```mermaid
graph TD
    subgraph "pseti-grpc server (single port)"
        S[gRPC Server Engine]
        T[TelemetryServicer]
        DC[DaqControlServicer]
        DD[DaqDataServicer / GatewayServicer]
        H[grpc.health.v1.HealthServicer]

        S --> T
        S --> DC
        S --> DD
        S --> H
    end

    Client["Head Node / Client"] -- "port 50051 (default)" --> S
    HP["Hashpipe (DAQ node)"] -- "UDS" --> DD
```

### Deployment Profiles

| Profile flag | Config file | Services | Machine |
|---|---|---|---|
| _(default)_ | `server.toml` | telemetry + daq_data + daq_control | Single-machine dev/test |
| `--profile daq_node` | `server_daq_node.toml` | daq_data (edge) + daq_control | Each DAQ compute node |
| `--profile headnode` | `server_headnode.toml` | telemetry + daq_data (gateway) | Observatory head node |
| `--profile gateway` | — | telemetry + daq_data (gateway) | Same shape as `headnode`; kept separate for sites that want a telemetry-only vs. gateway split later |

None of these profiles hardcode `[server].port` — it resolves at startup from (highest priority first) `--port`, the env var named by `--port-env`, the legacy `GRPC_PORT` env var, then the built-in `50051` default (`unified_main.resolve_bind_port()`). An explicit `port =` line in a custom `--config` TOML always wins over every env var, so don't add one if you want a deployment's `.env` to control it — a hardcoded `port = 50052` in an earlier version of the `headnode` profile is exactly how this silently desynced from every client still assuming `50051`. See [`pseti` CLI Reference §gRPC port overrides](PSETI-CLI-Reference#grpc-port-overrides-headnode_grpc_port--daqnode_grpc_port) for the full client/server precedence story.

On DAQ nodes (`telemetry = false`), services with `grpc_logging = true` automatically forward logs to the head node's telemetry endpoint via `HEADNODE_IP`/`HEADNODE_GRPC_PORT`.

### Initialization order

Services start `telemetry → daq_data → daq_control`. Telemetry is live before other servicers initialize, so their `get_logger(..., grpc_enabled=True)` calls can connect to the local telemetry endpoint immediately.

### Health checks

After all services start, the server auto-registers `grpc.health.v1.HealthServicer` and marks every active service `SERVING`. The old `daq_data.Ping` RPC is deprecated — use health checks instead:

```bash
grpc_health_probe -addr=daqnode-1:50051 -service=daqdata.DaqData
grpc_health_probe -addr=daqnode-1:50051 -service=daqcontrol.DaqControl
grpc_health_probe -addr=headnode:50051  -service=telemetry.Telemetry
```

```python
from panoseti_grpc.grpc_utils.health import HealthClient
async with HealthClient("daqnode-1", 50051) as hc:
    ok = await hc.check("daqdata.DaqData")
```

### DAQ node status command

`pseti-grpc daqnode` reports gRPC service health, Grafana Alloy liveness, and log-disk usage for a running node:

```bash
pseti-grpc daqnode --log-dir /var/log/panoseti              # human-readable table
pseti-grpc --json daqnode --log-dir /var/log/panoseti       # JSON, for scripting
pseti-grpc daqnode --skip-alloy --log-dir /var/log/panoseti # skip Alloy check
pseti-grpc --host daqnode-1 --port 50051 daqnode --log-dir /data/panoseti/logs
```

---

## Installation

### Client mode (scripts/analysis only)

```bash
pip install panoseti-grpc
```

```python
# Stream real-time science images from the headnode gateway
import asyncio
from panoseti_grpc.daq_data.client import AioDaqDataClient

async def main():
    async with AioDaqDataClient(host="headnode", port=50051) as client:
        async for image in client.stream_images(stream_movie_data=True):
            print(f"Module {image['module_id']}  {image['type']}")

asyncio.run(main())
```

```python
# Upload device telemetry
from panoseti_grpc.telemetry.client import TelemetryClient
client = TelemetryClient("headnode", 50051)
client.log_flexible("DEV_weather", "station-01", {"status": "Online", "is-raining": True})
```

### Development install

`pseti admin deploy`'s Docker path builds `panoseti-grpc` from local source (not PyPI) automatically — this section is for working on the package directly, or a bare-metal deployment.

```bash
git clone https://github.com/panoseti/panoseti_grpc.git
cd panoseti_grpc

# Option 1: pip + conda
conda create -n grpc-py314 python=3.14
conda activate grpc-py314
pip install -e ".[dev]"

# Option 2: uv (no conda needed)
uv tool install -e .
```

---

## Running a Server

```bash
pseti-grpc -h                                               # see all options

# DAQ node: daq_data (edge) + daq_control
pseti-grpc server --profile daq_node --port-env DAQNODE_GRPC_PORT

# Head node: telemetry + daq_data (gateway)
pseti-grpc server --profile headnode --port-env HEADNODE_GRPC_PORT

# Custom config file
pseti-grpc server --config /etc/panoseti/server.toml --port-env HEADNODE_GRPC_PORT

# List all registered services
pseti-grpc server --list-services
```

`--port-env` is what makes one `PanosetiServerConfig` shape serve two roles without profile-sniffing — always pass it explicitly for any launcher outside the bundled compose files/systemd units (which already do).

**Gotcha — two CLI entry points.** `pseti-grpc server` (the real console-script command) resolves to `panoseti_grpc._cli.server:app`, a Typer implementation separate from `unified_main.py`'s argparse-based `main()` (only reached via `python -m panoseti_grpc`, which nothing in the deployment path invokes). A new server-side CLI flag has to be added to `_cli/server.py`, not just `unified_main.py`, or it's silently unreachable — this was a real, live-hardware-discovered bug, not a hypothetical. See [Deploying the Modernized Control System](Deploying-the-Modernized-Control-System) for the full story.

### Config file structure

```toml
[server]
shutdown_grace_period = 5.0
# port intentionally NOT set here -- see the precedence note above

[server.services]
telemetry   = true
daq_data    = true
daq_control = true

[telemetry]
redis_host = "localhost"
redis_port = 6379

[daq_data]
# see gRPC-DAQ-Data-Service's daq_data_server_config.json reference

[daq_control]
log_dir = "/var/log/panoseti"
```

---

## Engineering Standards

- **Unified logging**: every service uses `panoseti_grpc.telemetry.logger.get_logger()` (four destinations: console, plain-text log, `.jsonl` for Alloy→Loki, and the legacy gRPC `Log` RPC — see [Telemetry Service](gRPC-Telemetry-Service)).
- **Async-first**: all servicer methods must be `async def`; blocking I/O must go through `asyncio.to_thread`.
- **Error handling**: all RPC handlers must be decorated with `@grpc_error_handler` (`panoseti_grpc.util.error_handling`) — catches unhandled exceptions, returns a consistent `INTERNAL` status, and correctly propagates `CancelledError`.
- **Client error handling**: client methods are decorated with `@grpc_call` (`grpc_utils.decorators`), mapping `grpc.RpcError` to typed `PanosetiRpcError` subclasses — catch those instead of raw `grpc.RpcError`:
  ```python
  from panoseti_grpc.grpc_utils import FailedPreconditionError, UnavailableError
  try:
      await client.CleanupData(params)
  except FailedPreconditionError as e:
      logger.error("Cleanup refused: %s", e.details)
  except UnavailableError:
      logger.warning("DAQ node unreachable")
  ```

---

## Testing

```bash
pseti test grpc all               # via the pseti CLI, from panoseti/panoseti
pseti test grpc lint

# From within the grpc/ checkout directly:
python tests/qa.py all            # unified QA runner (recommended)
python tests/qa.py lint
python tests/qa.py telemetry      # any single suite

pytest tests/unified_server/unit/ -v
pytest tests/unified_server/integration/ -v --timeout=90
```

See [CI Testing Infrastructure](CI-Testing-Infrastructure) for the broader test topology this fits into.

---

## Adding a New Service

New services slot into the unified server without modifying `PanosetiServer` itself.

0. **Branch off `dev`**: `git checkout dev && git checkout -b feature/my-service`.
1. **Define the interface**: create `protos/my_service.proto`.
   ```protobuf
   syntax = "proto3";
   package panoseti.my_service;
   service MyService {
     rpc DoThing (ThingRequest) returns (ThingResponse) {}
   }
   ```
2. **Compile**: `python scripts/compile_protos.py` — generates `src/panoseti_grpc/generated/my_service_pb2.py` and `my_service_pb2_grpc.py`. Never edit generated files by hand; recompile after every `.proto` change.
3. **Create the service module**: `mkdir -p src/panoseti_grpc/my_service && touch src/panoseti_grpc/my_service/__init__.py`, then implement `server.py`/`client.py`.
4. **Register with the unified server** (`src/panoseti_grpc/server.py`):
   1. Write `async def _make_my_service_servicer(cfg, shutdown_event) -> (servicer, [post_start_coros])`.
   2. Add `my_service: NewServiceConfig = Field(default_factory=NewServiceConfig)` to `PanosetiServerConfig`.
   3. Add `my_service: bool = False` to `ServiceToggles`.
   4. Call `ServiceRegistry.register(ServiceDescriptor("my_service", ...))` at module level.
   5. Add a `[my_service]` section to the relevant `server*.toml` profile files.
5. **Add CI tests**: `tests/my_service/`, a BuildKit stage in the root `Dockerfile.ci`, a runner script `scripts/run-ci-tests/run-my-service-ci-test.sh`, and unit + integration tests.

---

## Changelog

Track modernization efforts and breaking changes in [`grpc/docs/CHANGELOG.md`](https://github.com/panoseti/panoseti_grpc/blob/dev/docs/CHANGELOG.md).
