# CI Testing Infrastructure

This page documents the **network topology and node roles** used by the `control/` test suites — what containers exist, what IPs they get, and how they talk to each other. For how to *run* the tests, see [Testing the Control System](Testing-the-Control-System) (software-only tiers) and [Hardware-in-the-Loop Testing](Hardware-in-the-Loop-Testing) (real hardware). For the `pseti test` CLI itself, see [`pseti` CLI Reference](PSETI-CLI-Reference#test-suites-pseti-test).

There are two separate topologies, because they test fundamentally different things: **Tier 5 (software-only integration)** simulates a multi-node fleet entirely in Docker with no real hardware, while **HITL** drives real Quabos and a real DAQ node over the physical network. Tiers 1–4 don't have a fixed topology at all — Tier 1/2 run in-process with no containers, and Tier 3/4 boot an ad-hoc fleet of testcontainers per test module (via `FleetSpec`), torn down immediately after.

---

## Tier 5 (software-only integration) — static compose topology

Defined in `control/src/ci/docker-compose.integration.yml`, driven by `pseti test sw integration`. Three isolated Docker networks model the observatory's real network segmentation (head↔DAQ, DAQ↔Quabo), so tests exercise the same routing/gateway logic production deployments rely on, without needing real hardware:

```
headnode_net (10.0.1.0/24)          daqnode_net (192.168.0.0/24)      quabo_net (192.168.3.0/24)
─────────────────────────           ──────────────────────────       ──────────────────────────
int-tester      10.0.1.5    ───┐    int-tester      192.168.0.5  ───┐  int-tester    192.168.3.5
headnode        10.0.1.22       │    gateway         192.168.0.254   │  mock-quabo    192.168.3.32
redis           10.0.1.20       │    daqnode         192.168.0.10    │
loki            10.0.1.21       │    daqnode-2       192.168.0.20   ─┘
gateway         10.0.1.254  ────┘
grafana          (headnode_net, no fixed IP)
```

| Node | Role |
|---|---|
| `int-tester` | pytest runner; the only container with a leg on all three networks |
| `gateway` | socat TCP bridge between `headnode_net` and `daqnode_net` — models the real router a head node reaches DAQ nodes through, so gRPC/port-forwarding logic gets exercised, not bypassed |
| `redis` | log queue (`logs:ingress`) |
| `loki` | log aggregation, fed by `storeloki` (a Redis→Loki daemon) |
| `grafana` | dashboards, same provisioning as production (`grafana/grafana_provisioning/`) |
| `daqnode` | `daq_control` gRPC + a **real** Hashpipe binary (built in the same image via the `hashpipe-plugin-builder` stage of `Dockerfile.ci`) |
| `daqnode-2` | a second, independent `daq_control` node — used by two-node tests; has its own isolated data volume (see below) |
| `mock-quabo` | replays UDP science/housekeeping packets so Hashpipe's net_thread has real traffic to capture |

**Why three networks, not one:** collapsing `daqnode_net`/`quabo_net` into `headnode_net` would let tests reach DAQ nodes and Quabos directly, silently skipping the gateway/port-forwarding code paths that matter in a real deployment (e.g. `network_config.json`'s `port_forwarding.grpc_port`, `util.get_quabo_ip_port()`'s gateway resolution). The `gateway` container is what actually exercises that.

**`BINDHOST=lo`**: every container binds Hashpipe's net_thread to loopback, not `eth0` — Docker's virtual NICs don't support the `TPACKET_V3` mode net_thread requires on a real interface. This is a Docker-specific accommodation, not something a real deployment does.

**`daqnode-2`'s isolation**: it gets its own `daq_data_2` Docker volume, separate from `daqnode`'s, specifically to avoid both nodes racing to write `module.config` if a test exercises them concurrently.

**The `integration-daqnode` entrypoint** copies `hashpipe.so` from `/usr/local/lib/` to `/data/` at container startup — this works around a race in Docker volume initialization where an anonymous volume can shadow files baked into the image layer at build time.

Relevant env vars (all have defaults matching the diagram above, only need overriding for non-default topologies):

| Variable | Default | Purpose |
|---|---|---|
| `DAQNODE_DIRECT_HOST` | `192.168.0.10` | direct daqnode IP |
| `DAQNODE_DATA_HOST` | `192.168.0.11` | daq_data gRPC server IP (edge role) |
| `DAQNODE2_HOST` | `192.168.0.20` | second DAQ node IP |
| `DAQNODE_GATEWAY_HOST` | `10.0.1.254` | socat gateway IP, headnode-side |
| `BINDHOST` | `lo` | hashpipe network interface (always loopback in Docker CI) |
| `RUN_REAL_DATA_TESTS` | unset | set to `1` to enable tcpreplay/hashpipe tests |
| `ENABLE_TELEMETRY_TESTS` | unset | set to `1` to enable Telemetry gRPC tests |

---

## Tier 3/4 (fleet, chaos) — dynamic testcontainers, no fixed topology

Unlike Tier 5's static compose file, Tier 3 (`tier3_fleet/`) and Tier 4 (`tier4_chaos/`) boot containers **per test module** via a `FleetSpec` DSL (`control/src/ci/software_only/infra/spec.py`) and tear them down immediately after — there is no persistent topology to document, because each test declares its own:

```python
spec = (
    FleetSpec(seed=42)
        .with_headnode(ip="10.0.1.5")
        .add_module(id=200, version="qfp", timing="wr", ip="192.168.3.32")
        .add_daq_node(ip="192.168.0.10", modules=[200])
        .build()
)
```

`orchestrator/network.py`'s `SharedNetwork` shifts each pytest-xdist worker's subnet (e.g. into the `50.x` block) so parallel workers' testcontainer fleets never collide with each other or with Tier 5's static network. `Fleet` (in `orchestrator/fleet.py`) turns a `FleetSpec` into live `HeadnodeContainer` + N×`DaqNodeSimContainer` instances, waits for gRPC health via `grpc_health_probe`, and exposes typed client handles (`fleet.daq_control_client(idx)`, `fleet.daq_data_client(idx)`).

Tier 4 additionally exposes `fleet.chaos` — netem (packet loss/latency), iptables blackholing, disk-fill (`ENOSPC` simulation), process kill/freeze, and an in-process gRPC fault-injection proxy — against that same ad-hoc fleet.

---

## Hardware-in-the-Loop (HITL) — real hardware topology

A completely separate topology, driving **real Quabos and a real DAQ node** over the physical network — see [Hardware-in-the-Loop Testing](Hardware-in-the-Loop-Testing) for the full diagram, state machine, and CLI. Summary: a head node container (Beelink PC), a router/gateway, a DAQ node reached over SSH via `docker --context`, and a module of 4 physical Quabos behind a White Rabbit switch. `pseti test hw` orchestrates it; nothing here is simulated.

---

## Isolation guarantees across all tiers

- **Tier 1/2**: `pseti_workspace` fixture redirects every `PSETI_*` env var to a unique `tmp_path` per test — no shared state, no Docker.
- **Tier 3/4**: subnet-shifted per pytest-xdist worker (above); containers are ephemeral, created and destroyed per test module.
- **Tier 5**: a single static compose stack, shared across the whole Tier 5 run — tests within it must not assume exclusive access to `daqnode`/`daqnode-2` (hence `daqnode-2`'s dedicated volume, and `module_id` ranges chosen per test to avoid collisions, e.g. edge-case tests use `module_id=[252]` specifically to stay clear of the main integration test's `[250, 251]`).
- **HITL**: deliberately **not** isolated — it reads real configs and drives real hardware, by design. This is why HITL and any concurrent manual `pseti admin deploy`/`build` testing against the same physical rig will contend for the same DAQ node and can produce spurious failures (`hashpipe exited during stabilization`) that have nothing to do with either one's actual correctness — always free the physical hardware before triggering a HITL CI run.
