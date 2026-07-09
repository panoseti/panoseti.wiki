# Testing the Control System

The PANOSETI control plane uses a 5-tier test suite under `control/src/ci/software_only/`, run via the `pseti test sw` CLI. For the network topology behind Tiers 3–5, see [CI Testing Infrastructure](CI-Testing-Infrastructure). For hardware-in-the-loop tests, see [Hardware-in-the-Loop Testing](Hardware-in-the-Loop-Testing).

---

## Test hierarchy

| Tier | Directory | Purpose | Infrastructure |
|---|---|---|---|
| 1 (Unit) | `tier1_unit/` | Pure logic, Pydantic models, driver parsing | None (fast, parallel) |
| 2 (Logic) | `tier2_logic/` | Subsystem/state-machine logic with an isolated workspace | None (isolated state) |
| 3 (Fleet) | `tier3_fleet/` | Multi-node distributed flows, dynamic containers | testcontainers, no persistent service |
| 4 (Chaos) | `tier4_chaos/` | Fault injection & resilience | testcontainers + fault injection |
| 5 (Integration) | `tier5_integration/` | Real Hashpipe binary + tcpreplay/PCAP, real gRPC end-to-end | Static Docker Compose |

There is a single test tree — `control/src/ci/software_only/` — not a "v1"/"v2" split. (An earlier v1→v2 migration consolidated everything here; if you find a doc or comment referring to `software_only_v2/` or `pseti test sw2`, it's stale — that directory and that command no longer exist.)

---

## Quick start

```bash
pseti test sw unit          # Tier 1: fast unit tests
pseti test sw logic         # Tier 2: state logic tests
pseti test sw fleet         # Tier 3: multi-node dynamic tests
pseti test sw chaos         # Tier 4: distributed resilience
pseti test sw integration   # Tier 5: heavy stack (Hashpipe/PCAP)
pseti test lint             # Ruff & MyPy

pseti test sw all           # Tiers 1-5 sequentially
pseti test sw build         # rebuild all test images
pseti test sw cleanup       # tear down all test containers/volumes
```

Shared flags, placed **before** the tier subcommand: `--dev` (hot-mount source into the container for fast iteration without a rebuild), `--no-build` (reuse the cached image), `--tool docker|podman`, `--debug`/`--no-teardown` (preserve containers after a failure for post-mortem).

```bash
pseti test --dev sw logic -k test_stop_run
```

---

## Key fixtures & utilities

### `pseti_workspace` — isolated environment

Every test that touches configs uses `pseti_workspace` (function-scoped) to redirect all `PSETI_*` env vars to a unique `tmp_path` and write all 7 config files from a `FleetSpec`. `GlobalConfigValidator.validate_all()` runs at fixture setup — no raw-dict configs, no bypassed validators.

```python
@pytest.mark.parametrize("pseti_workspace", [FleetSpec.minimal_fleet()], indirect=True)
def test_something(pseti_workspace):
    assert pseti_workspace.topology.daq_config.daq_nodes[0].node_ip == "..."
```

### `session_fleet` — dynamic testcontainers fleet (Tier 3/4)

Module-scoped fixture. Boots a `Fleet` of `HeadnodeContainer` + N×`DaqNodeSimContainer` from a `FleetSpec`, waits for gRPC health, yields the `Fleet` handle, then tears down.

```python
def test_two_node(session_fleet: Fleet) -> None:
    client = session_fleet.daq_control_client(0)
    resp = client.StatusDaq({"data_dir": "/data", "check_hashpipe_running": True, ...})
```

### `chaos` — fault injection accessor (Tier 4)

```python
def test_kill_server(chaos_fleet: Fleet) -> None:
    node = chaos_fleet.daq_nodes[0]
    with chaos_fleet.chaos.proc.kill_after(node, "pseti-grpc", delay_s=1.0):
        ...
    assert chaos_fleet.chaos.proc.wait_alive(node, "pseti-grpc", timeout=30)
```

Sub-handles: `chaos.net` (tc-netem), `chaos.iptables`, `chaos.disk`, `chaos.proc`, `chaos.grpc`.

### `FleetSpec` DSL — declarative topology

```python
spec = (
    FleetSpec(seed=42)
        .with_headnode(ip="10.0.1.5")
        .add_module(id=200, version="qfp", timing="wr", ip="192.168.3.32")
        .add_daq_node(ip="192.168.0.10", modules=[200])
        .build()
)
```

### Reliability & timeouts

- **Robust teardown**: all tests use a global cleanup fixture that performs a tiered termination (SIGINT → wait → SIGKILL) of remote processes.
- **Extended timeouts**: integration tests are configured for 120 seconds to accommodate the hardware-mandated 60-second graceful buffer-flush period during `StopDaq`.

---

## Docker permissions & UID injection

PANOSETI uses **build-time UID injection**: the container user is created matching your host UID/GID, eliminating "Permission Denied" errors on host-mounted volumes.

1. **Build phase**: `pseti test build` detects your host `UID`/`GID` and passes them as `--build-arg` to Docker.
2. **User creation**: `Dockerfile.ci` creates a `panoseti` user with those exact numeric IDs.
3. **Native access**: because the container user matches the host user, any mounted directory (`control/`, `/mnt/panoseti-test/`) is natively readable/writable without `root` or `chmod -R` hacks.

Key rules:
- Avoid runtime UID remapping (`gosu`/`usermod`) in new entrypoint scripts — rely on the image being built for the correct user. (The HITL headnode/daqnode entrypoints are an intentional exception — see [Hardware-in-the-Loop Testing](Hardware-in-the-Loop-Testing); they need root briefly for SSH key setup before dropping privileges.)
- In the physical lab, images must be rebuilt on the specific node if its host UID differs from the dev machine — `pseti test hw build` triggers coordinated builds across all nodes.

If you see `Permission denied` inside a container: check `id -u` on the host vs `docker exec <id> id -u` inside the container; if they mismatch, rebuild.

---

## Adding new tests

1. **Which tier?**
   - Just a function call? → Tier 1 (`tier1_unit/`).
   - Involves the `TransferQueue` or ledger transitions? → Tier 2 (`tier2_logic/`).
   - Needs real gRPC servers communicating between nodes? → Tier 3 (`tier3_fleet/`).
   - Testing how the system handles a killed process or timeout? → Tier 4 (`tier4_chaos/`).
   - Needs a real `hashpipe.so` binary or `tcpreplay`? → Tier 5 (`tier5_integration/`).
2. **Volume boundaries**: when a container writes to a bind-mounted directory, `os.chmod(path, 0o777)` it first so the container (running as its own user) can write to it.
3. **Subnet shifting**: if you add a new static environment, shift subnets (e.g. into the `50.x` block) so it never collides with the Tier 3/4 testcontainers network.
