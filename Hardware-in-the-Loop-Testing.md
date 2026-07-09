# Hardware-in-the-Loop (HITL) Testing
<img width="70%" height="auto" alt="hitl-testing" src="https://github.com/user-attachments/assets/1fd047e3-d512-49a7-8552-a2072365a8b9" />

This page describes the Hardware-in-the-Loop testing infrastructure for PANOSETI — tests that bridge the gap between pure software simulation and production deployment by orchestrating real hardware across a physical network. For the software-only (no hardware) test tiers, see [Testing the Control System](Testing-the-Control-System). For general CI network topology, see [CI Testing Infrastructure](CI-Testing-Infrastructure).

## HW-SW system topology

The HITL environment consists of a physical head node, a dedicated router, a DAQ node, and a module containing 4 physical Quabos.

```mermaid
graph TD
    subgraph "Head Node (Beelink PC) - 192.168.88.103"
        HN_S[telemetry_service, loki, power, hk, wr]
        GHR[GitHub Runner]
    end

    subgraph "Network Core"
        R[Router Gateway - 192.168.88.152]
        WPS[wps-gh-runner]
        WR[White Rabbit - 192.168.1.254]
        GNSS[U-blox F9T + Antenna]
    end

    subgraph "DAQ Node - 192.168.0.228"
        DN_S["
        pseti-grpc server
        - daq_control
        - daq_data
        "]
        HP[Hashpipe]
    end

    subgraph "Module 254"
        Q0[Quabo 192.168.3.248]
        Q1[Quabo 192.168.3.249]
        Q2[Quabo 192.168.3.250]
        Q3[Quabo 192.168.3.251]
    end

    WR --> Q0

    GHR --> HN_S
    HN_S -- "SSH (Port 22)" --> R
    R -- "Port Forwarding" --> DN_S
    HN_S -- "Daq Control (60000-60007)" --> R
    R <-- "Port Forwarding" --> Q0
    HN_S -- "HTTP" --> WPS
    DN_S <-- "Pipe" --> HP
    DN_S <-- "UDS" --> HP
    Q0 & Q1 & Q2 & Q3 --> HP
    WPS -- "Socket 6" --> Q0
    GNSS -- "SMA" --> Q0
```

## Deployment strategy: compose-over-SSH

Docker/Podman Compose `profiles` and SSH transport maintain physical network realism without the complexity of Docker Swarm.

- **Headnode profile**: deployed locally on the head node.
- **DAQnode profile**: deployed to the remote DAQ node via SSH (`docker --context`).

### Container engine support

Supports both Podman (default) and Docker. Podman uses `CONTAINER_HOST`; Docker uses `DOCKER_HOST`, for the remote connection.

### Zero-overhead UDP capture

The DAQ node container uses `network_mode: "host"` so Hashpipe has direct access to the physical NIC, bypassing the virtual bridge and guaranteeing zero-overhead capture of high-bandwidth UDP streams from the Quabos.

### Privilege drop pattern

The HITL headnode/daqnode entrypoints (`entrypoint-headnode-hw.sh` → `entrypoint.sh`) are an intentional exception to the "avoid runtime UID remapping" rule that applies elsewhere (see [Testing the Control System](Testing-the-Control-System)): they start as root to copy SSH keys from the bind-mounted host `.ssh` directory and align UID/GID, then `exec gosu panoseti "$@"` to drop to the non-root build-time user for the actual long-running process. A **fresh** `docker compose exec` session into an already-running container does *not* inherit that drop — it starts from the image's own baked-in default user (root, for these images), which is why `pseti admin attach`/`pseti test hw attach` explicitly pass `--user` to land as the correct non-root user instead (see [`pseti` CLI Reference](PSETI-CLI-Reference#daq-node-deployment-pseti-admin)).

## CLI usage

The `pseti test hw` command group orchestrates HITL testing.

### Configuration

Defaults to Podman; switch with `--tool`:
```bash
pseti test hw --tool docker build
```

### 1. Build images

```bash
pseti test hw build
```

### 2. Check environment

Verify config files, WPS reachability, network connectivity, and disk space (default 10 GB) on the SSD mount:
```bash
pseti test hw check-env --min-gb 20
pseti test hw check-env --pre-deploy --post-deploy
```

### 3. Deploy stack

```bash
pseti test hw deploy
```

### 4. Run tests

```bash
pseti test hw run                    # full suite; prompts for confirmation
pseti test hw run -y                 # skip confirmation
pseti test hw run -y -k boot_sequence # single scenario
pseti test hw run --dev              # skip power cycles, keep hardware running between test classes
pseti test hw run --explain <test-id> # print the state plan for one test without running it
```

The framework uses a state machine to automatically transition hardware to the required state before each batch, minimizing redundant power cycles.

#### State machine & boot semantics

**Golden path principle**: the HITL state machine is a direct mirror of the `pseti session-start` production boot sequence. Every primitive in the state machine must delegate to the same `control.config` function that `session-start` uses — never re-implement hardware control logic in `driver_ops.py`. This guarantees the test harness exercises exactly the same code path as production.

The `pseti session-start` sequence:
1. `pseti power on` → WPS outlet on
2. `pseti uids` → TFTP-fetch hardware UIDs from each quabo (Q0→Q1→Q2→Q3 within module, parallel across modules), save to `tmp/quabo_uids.json`
3. `pseti reboot` → TFTP reboot in the same Q0→Q1→Q2→Q3 order, wait for each quabo to ping-respond before moving to next
4. `pseti cfg hk-dest` → route housekeeping packets to head node
5. `pseti cfg maroc` → program MAROC registers (uses per-quabo calibration from `quabo_info.json`, keyed by UID — requires UIDs discovered first)
6. `pseti cfg masks` → write trigger masks and GOE masks
7. `pseti cfg calibrate-ph` → run PH baseline calibration

**Critical ordering constraints:**
- Quabos within a module must be rebooted Q0→Q1→Q2→Q3 (Q0 sets the timing reference).
- UIDs must be discovered (step 2) before MAROC configuration (step 5) — `do_maroc_config` looks up per-quabo calibration data by UID.
- `quabo_info.json` must contain a `"default"` entry for any UID not explicitly listed; missing UIDs cause an interactive prompt that blocks non-interactive runs.

```mermaid
stateDiagram-v2
    [*] --> UNPOWERED

    UNPOWERED --> POWERED : wps_power_on
    POWERED --> BOOTED : boot_verify (do_reboot + pseti uids)

    BOOTED --> HK_ROUTED : route_hk
    HK_ROUTED --> MAROC_CONFIGURED : configure_maroc

    MAROC_CONFIGURED --> MASKS_CONFIGURED : configure_masks
    MASKS_CONFIGURED --> PH_CALIBRATED : calibrate_ph

    PH_CALIBRATED --> HV_OFF_READY : prepare_hv_off
    PH_CALIBRATED --> HV_ON_READY : prepare_hv_on

    %% Interleave / Reconfig Loops (skipping calibration)
    HV_OFF_READY --> MAROC_CONFIGURED : configure_maroc (reconfig)
    HV_ON_READY --> MAROC_CONFIGURED : configure_maroc (reconfig)
    MASKS_CONFIGURED --> HV_OFF_READY : prepare_hv_off (reconfig)
    MASKS_CONFIGURED --> HV_ON_READY : prepare_hv_on (reconfig)

    %% Acquisition
    HV_OFF_READY --> ACQUIRING_HV_OFF : start_acq (--no-hv)
    ACQUIRING_HV_OFF --> HV_OFF_READY : stop_acq

    HV_ON_READY --> ACQUIRING_HV_ON : start_acq
    ACQUIRING_HV_ON --> HV_ON_READY : stop_acq

    %% Recovery
    ACQUIRING_HV_OFF --> BOOTED : soft_reset
    ACQUIRING_HV_ON --> BOOTED : soft_reset
    BOOTED --> BOOTED : tftp_reboot
```

**Key features:**
- **Golden path delegation**: each primitive in `driver_ops.py` calls the corresponding `control.config.do_*` function used by `session-start`.
- **Robust booting (`boot_verify`)**: delegates to `config.do_reboot` (handles Q0→Q1→Q2→Q3 ordering), followed by `pseti uids` to cache hardware UIDs before later steps need them.
- **Granular initialization**: explicitly models `HK_ROUTED`, `MAROC_CONFIGURED`, and `MASKS_CONFIGURED` so tests can target exact configuration phases.
- **Optional HV paths**: the graph branches after `PH_CALIBRATED` — tests can require `HV_OFF_READY` (pulse generator) or `HV_ON_READY` (physical detectors).
- **Cyclic reconfiguration**: supports interleaved observing mode natively — loops from a `READY` state back to `MAROC_CONFIGURED` and back to `READY` without dropping HV or requiring recalibration.

#### Telemetry co-existence

To allow test sockets and the `capture_hk.py` daemon to receive the same UDP/60002 packets, both set `SO_REUSEPORT`/`SO_REUSEADDR`. The `hk_socket` fixture and `capture_hk.py` are both patched for this cooperative binding.

#### Test markers & timeouts

- `@pytest.mark.timeout(N)`: overrides the global default for long-running hardware operations (booting, HV ramping, data transfers).
- `@pytest.mark.slow_hw`: marks tests taking >60 seconds — run a fast subset with `pytest -m "not slow_hw"`.

### 5. Teardown

```bash
pseti test hw down          # stop the stack (preserves volumes unless -v is given)
pseti test hw safe-down     # emergency teardown: drive hardware to safe/UNPOWERED state
```

Always tear down after a run to avoid disk exhaustion on the physical SSD mount.

## Configuration details

Gold-standard configurations for the HITL environment live in `control/src/ci/hardware_software/configs/`:

- `obs_config.json` — defines the 4-Quabo module and site coordinates.
- `network_config.json` — maps the router and port-forwarding rules.
- `daq_config.json` — configures `/mnt/panoseti-test/` as the primary SSD storage path.
- `firmware.json` & `quabo_uids.json` — hardware-level metadata for the physical Quabos.
- `data_config.json` — a symlink using a variant-swapping scheme (`data_config.json -> ../core_obs_configs/<variant>.json`); the sibling `core_obs_configs/` directory holds the actual variant files. This is HITL/CI-specific — production site configs (`control/configs/<site>/`) don't use this scheme. If you mount just `configs/` without its `core_obs_configs/` sibling (e.g. via `docker-compose.headnode.yml` outside the HITL compose file), this symlink dangles inside the container.

## Safety & stability

- **Disk exhaustion**: always run `pseti test hw down` after a run.
- **Network isolation**: the DAQ node is isolated behind the router; all head-node communication goes through the configured `gw_ip`.
- **No-HV**: HW-SW tests should be initialized with `--no-hv` (handled by the test runner) to protect physical detectors during automated testing.
- **Resource contention**: HITL deliberately does not isolate `PSETI_*` env vars or use ephemeral containers — it drives the real physical rig. Running a manual `pseti admin deploy`/`build` against the same physical DAQ node concurrently with an automated HITL run will make both compete for the same hardware and can produce a spurious `hashpipe exited during stabilization` failure with no actual code bug behind it. Free the hardware (tear down any manually-deployed containers) before triggering HITL CI.

## Shared helpers with the software-only tree

Some assertion helpers from `software_only/` are useful in HITL tests:

- **`StateProbe`** (`ci/software_only/infra/workspace.py`): wraps ledger status assertions (`assert_ledger_status`, `current_run_name`, `any_pff_files`) and manifest verification over `PanoPaths`.
- **gRPC client builders** (`ci/software_only/fixtures/fleet.py`): `daq_control_client(idx)` / `daq_data_client(idx)` construct typed gRPC clients given a host/port.

HITL deliberately does **not** isolate `PSETI_*` env vars (it reads real configs), so `pseti_workspace`, `FleetSpec`, and the testcontainer orchestration from the software-only tree aren't applicable here.
