# gRPC Port Reconfiguration — Testing Log

**Status:** Draft, in progress. UCB section reflects tests actually executed and their real output (re-verified fresh on 2026-07-16, see [Test 3](#test-3-fresh-re-verification-2026-07-16-pr-257-merge-verification) — identical result to Test 1/Test 2 below). Lick section is a replication procedure — not yet executed on real Lick hardware. More detail and figures to follow.

This log documents testing of the env-driven gRPC port single source of truth (`HEADNODE_GRPC_PORT` / `DAQNODE_GRPC_PORT` — see [`pseti` CLI Reference §gRPC port overrides](PSETI-CLI-Reference#grpc-port-overrides-headnode_grpc_port--daqnode_grpc_port)) across the two node topologies PANOSETI actually deploys on: separate head/DAQ nodes (UCB, mirroring Palomar) and a single co-located head+DAQ machine (Lick). Intended to accompany a pull request from `test-pseti`.

---

## Environment Setup (fresh account)

These steps assume a brand-new user account with no prior PANOSETI software installed. Both the UCB and Lick sections below build on this.

### 1. Install `uv`

```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
# Restart your terminal session, or:
source ~/.bashrc
```

Conda is **not** needed — `uv tool install -e .` installs `pseti` as a global, editable tool linked directly to your checkout, without a separate environment manager.

### 2. Clone the repository and check out `test-pseti`

```bash
git clone https://github.com/panoseti/panoseti.git
cd panoseti
git checkout test-pseti
git submodule init
git submodule update
```

### 3. Install the `pseti` CLI

```bash
cd control
uv tool install -e .
pseti --install-completion    # optional: enable tab completion
pseti -h                      # verify it works
```

### 4. SSH access to every DAQ node

```bash
ssh-keygen                              # skip if you already have a keypair
ssh-copy-id <user>@<daq-node-ip>        # repeat for every DAQ node
```

The test user (e.g. `panoseti`) must also be in the remote node's `docker` group, so `pseti admin`/`pseti test hw` commands work without `sudo` on either end:

```bash
# on the DAQ node
sudo usermod -aG docker $USER
# log out and back in for the group change to take effect
```

### 5. Docker context per DAQ node

`pseti admin`/`pseti test hw` drive each DAQ node's container stack remotely over a [Docker context](https://docs.docker.com/engine/manage-resources/contexts/) — no local Docker daemon needed for the DAQ nodes themselves.

```bash
docker context create pseti-daq-192-168-0-228 --docker "host=ssh://panoseti@192.168.88.152"
```

Use the node's real reachable address here — if it's behind a gateway (see UCB topology below), that's the gateway's SSH endpoint, not the DAQ node's own internal IP.

Then set that context name explicitly on the node's entry in `daq_config.json`'s `docker_context` field (falls back to an auto-generated `pseti-daq-<ip-with-dashes>` if left unset, but naming it explicitly keeps `docker context ls` self-documenting as the fleet grows):

```json
{
  "ip_addr": "192.168.0.228",
  "docker_context": "pseti-daq-192-168-0-228",
  ...
}
```

### 6. Point at the right config directory

```bash
pseti paths                                          # verify which configs/ directory is active
export PSETI_CONFIG="/absolute/path/to/your/config/directory"   # if you need a different one
pseti paths                                          # verify the override took effect
```

Config files relevant to this test live under `control/src/ci/hardware_software/configs/` for HITL/CI testing, or `control/configs/<site>/` for a real site deployment. Update `network_config.json` (port forwarding, WPS) and `daq_config.json` (DAQ node list, `docker_context`) to reflect your actual DAQ system before proceeding.

### 7. Validate

```bash
pseti val network
```

Runs a parallel TCP reachability sweep against every configured IP. If the Quabos haven't been power-cycled yet, it's expected to report them unreachable — that's not a failure of this step.

### 8. Bring the system up

For a real observing session:
```bash
pseti session-start
```

For hardware-software (HITL) testing instead:
```bash
pseti test hw build
pseti test hw deploy
pseti test hw attach
# inside the container:
pseti test hw run
```

`pseti test hw run` starts the full HITL sequence (roughly 20 minutes), beginning with a power-off command. See [Hardware-in-the-Loop Testing](Hardware-in-the-Loop-Testing) for the state machine and CLI details.

---

## UCB Testing — separate head + DAQ nodes (mirrors Palomar topology)

### Topology

Two physical machines, the same shape as the real Palomar deployment: a head node and a DAQ node reached through a router that also NATs/port-forwards specific ports.

```
Head Node (192.168.88.103, "panoseti-headnode-ucb")
  │
  ├── local: headnode-server (unified gRPC: telemetry + daq_data gateway)
  │
  └── SSH / docker context "pseti-daq-ucb1" ──► Router/Gateway (192.168.88.152)
                                                       │  port-forwards SSH (22) and
                                                       │  gRPC (network_config.json's
                                                       │  port_forwarding.grpc_port)
                                                       ▼
                                          DAQ Node (192.168.0.228)
                                            daqnode-server (unified gRPC:
                                            daq_data edge + daq_control)
```

`network_config.json`'s `daq_nodes[0].port_forwarding` block describes this: `status: true`, `gw_ip: 192.168.88.152`, `grpc_port: 50051` (before/after this test — see findings below).

### Baseline (before test)

```bash
pseti health --skip-quabos
```

| Check | Result |
|---|---|
| Config validation | ✔ UP |
| gRPC headnode (`localhost:50051`) | ✔ UP — telemetry=up, daq_data(gateway)=up |
| gRPC DAQ 192.168.0.228 | ✔ UP — daq_control=up, daq_data=up |
| Containers DAQ 192.168.0.228 | ✔ UP — grpc=up, alloy=up |
| Transfer Daemon | ✔ UP |

Confirmed via container logs that both servers bind exactly what `pseti health` expects:
```
headnode-server:  Binding port 50051 (--port=None --port-env=HEADNODE_GRPC_PORT -> None)
daqnode-server:   Binding port 50051 (--port=None --port-env=DAQNODE_GRPC_PORT -> None)
```

### Test 1 — fleet-wide port move, `.env` only (50051 → 50055)

Set in `.env`:
```
HEADNODE_GRPC_PORT=50055
DAQNODE_GRPC_PORT=50055
```

```bash
pseti admin deploy all
```

**Result:**
- Both containers redeployed cleanly (`Deploy summary: [192.168.0.228] OK  [headnode] OK`).
- Both servers correctly bound 50055 — confirmed via container logs (`Binding port 50055 (--port-env=HEADNODE_GRPC_PORT)`, same for `DAQNODE_GRPC_PORT`).
- `pseti health`'s own client-side check for the **headnode** correctly followed the new port automatically: `gRPC headnode (localhost:50055) ✔ UP` — no config file edits needed.
- `pseti health`'s check for the **DAQ node** reported `✖ DOWN` (`daq_control=down daq_data=down`).

**Root cause of the DAQ node DOWN**: `network_config.json` has an **explicit** `port_forwarding.grpc_port: 50051` pin for this node. Per the documented resolution precedence (explicit per-node config > role env var > legacy env var > default), that pin does **not** silently follow `DAQNODE_GRPC_PORT` — it's meant to be a deliberate, sticky override. Confirmed the client-side resolver (`daq_grpc_endpoint()`) correctly still targeted `192.168.0.228:50051` (well, more precisely — once port forwarding is attached, it correctly targets `192.168.88.152:50051`, the gateway) while the DAQ node's actual server had moved to 50055. This is the *intended* behavior (a config pin should never drift silently), and `pseti health` correctly reported it as a hard failure rather than silently succeeding or hanging — but it means **changing `DAQNODE_GRPC_PORT` fleet-wide requires also updating any per-node `port_forwarding.grpc_port` pins**, or that node goes dark. This exact field is easy to miss — flagged independently during manual testing as well: `network_config.json` accepting a `grpc_port` field under `port_forwarding` is not obviously documented anywhere a first-time reader would look.

Reverted `.env` to 50051/50051, redeployed, confirmed `pseti health` returned to the exact baseline above.

### Test 2 — matching per-node override (50051 → 50055, `network_config.json` updated too)

Updated `network_config.json`'s `daq_nodes[0].port_forwarding.grpc_port` to `50055` to match `.env`, then:

```bash
pseti admin deploy all
```

**Result:**
- Both servers again correctly bound 50055 (confirmed via logs, as above).
- Client-side resolution (`daq_grpc_endpoint()`, with `network_config.json`'s port-forwarding data properly attached via `attach_daq_config()`) now correctly resolved to `('192.168.88.152', 50055)` — the gateway IP with the *updated* port. This is exactly correct: the software-side single source of truth is fully consistent front-to-back.
- `pseti health` **still reported the DAQ node `✖ DOWN`**.

**Root cause**: this is a **physical router limitation, not a software bug**. A raw socket test from the head node to the gateway showed asymmetric behavior:
```
192.168.88.152:50051 → connection refused  (errno 111 — router has a rule here)
192.168.88.152:50055 → times out           (errno 11  — router has no rule here)
```
The router's NAT/port-forwarding configuration is a separate, external piece of infrastructure `pseti`/`network_config.json` doesn't control — it currently only forwards external port 50051 to the DAQ node. Moving a gateway-forwarded node to a genuinely new port requires updating the router's own forwarding rule to match, in addition to the software config. **This is the one case where the "single source of truth" env vars are necessary but not sufficient** — everything downstream of the router (the DAQ node's own bind port, the software's resolved client endpoint) tracked the change correctly; the router itself is out of band.

Reverted both `network_config.json` and `.env` back to 50051, redeployed, confirmed `pseti health` returned to the exact original baseline (verified via container logs showing both servers back on 50051, and the full health table matching Test 0's results exactly).

### Findings summary

| Scenario | Works via env var alone? |
|---|---|
| Headnode (not gateway-forwarded) | ✅ Yes — server bind + every client's connect port move together automatically |
| Direct-connect DAQ node (no `port_forwarding`, or `port_forwarding.status: false`) | ✅ Yes, by the same mechanism (not separately tested here — same code path as headnode; see [`pseti` CLI Reference](PSETI-CLI-Reference)) |
| Gateway-forwarded DAQ node, software config only | ⚠️ Partial — everything in `pseti`'s own resolution chain moves correctly (server bind, `network_config.json`'s `port_forwarding.grpc_port`, client resolution), but the **physical router's NAT rule must also be manually updated** to actually complete the path |

**Operational takeaway for anyone reconfiguring `DAQNODE_GRPC_PORT` fleet-wide**: check every node's `network_config.json` entry for an explicit `port_forwarding.grpc_port` pin and update it to match — and if that node is reached through a real router/NAT device (not just a Docker network), the router's own forwarding rule needs the matching update too, outside of anything `pseti` can automate.

---

### Test 3 — fresh re-verification (2026-07-16, PR #257 merge verification)

Re-ran the same fleet-wide move (50051 → 50055, matching per-node
`network_config.json` pin) on a fresh branch (`verify/pr-257-ucb`) ahead of
the `test-pseti` → `master` merge, to confirm nothing regressed since Test 1/
Test 2 above. Full context and the rest of that branch's verification: see
[PR #257 Merge Verification Runbook §5](PR-257-Merge-Verification-Runbook#5-grpc-port-reconfiguration-to-a-non-default-port).

**Result: identical to Test 2.** Both servers correctly bound `50055`
(container logs), `pseti grpc --port 50055 stat` reported SERVING, `pseti
health` followed the headnode's new port automatically, and the DAQ node
still reported DOWN for the same reason — confirmed again with a fresh raw
socket probe:
```
192.168.88.152:50051 → connection refused
192.168.88.152:50055 → times out
```
Same asymmetric signature as Test 2: the router still only forwards external
port 50051 to the DAQ node; nothing in `pseti`'s own resolution chain
regressed. Reverted `.env` and `network_config.json` to `50051`, redeployed,
confirmed the exact original baseline restored.

**Open item closed:** the "confirm whether the UCB router's NAT rule can be
updated" item below remains open (still requires updating physical router
config, outside `pseti`'s control) — but the software-side behavior this test
suite exists to verify is now confirmed stable across two independent test
passes on two different dates.

---

## Lick Testing — co-located head + DAQ node (single machine)

**Not yet executed against real Lick hardware.** This section is a replication procedure built from setup notes for the single-node case; please fill in actual results as you run it.

### Topology

Both the headnode-server and daqnode-server processes run on the **same physical machine**, each on `network_mode: host`. There is no router/gateway in the loop — `port_forwarding` in `network_config.json` should be `status: false` (or absent) for this DAQ node entirely.

```
Single Machine
  ├── headnode-server  (unified gRPC: telemetry + daq_data gateway) — port 50051 (default)
  └── daqnode-server   (unified gRPC: daq_data edge + daq_control)  — port 50052 (must differ!)
```

### Why the ports must differ here

Both processes bind `network_mode: host` on the *same* machine — if both resolve to port 50051, the second one to start fails outright (or worse, silently binds nothing useful). `pseti health`'s co-location collision check exists specifically to catch this *before* it manifests as a container restart loop:

```bash
pseti health   # the port/data-dir collision check runs first, before any network I/O
```

### Setup specific to co-located head + DAQ node

1. **SSH self-to-self**: even though head and DAQ node are the same machine, the same-user SSH keypair setup from the shared Environment Setup section still applies — `pseti admin`/`pseti test hw` SSH to "the DAQ node" regardless of whether that happens to be `localhost`.
   ```bash
   ssh-keygen                       # if not already done
   ssh-copy-id <user>@localhost
   ```
2. **Distinct gRPC ports**: set in `.env`:
   ```
   HEADNODE_GRPC_PORT=50051
   DAQNODE_GRPC_PORT=50052
   ```
   Do **not** hand-edit `server_headnode.toml`'s port directly — that was the old (pre-single-source-of-truth) way and an explicit TOML value would silently win over the env var, desyncing server and client again. Use the env vars.
3. **Check `network_config.json` for a stray `grpc_port` field.** This field lives under a DAQ node's `port_forwarding` block and is easy to miss — it isn't prominently documented and, per the UCB findings above, an explicit value there overrides the fleet-wide env var and does not track it automatically. For a co-located setup this node shouldn't have `port_forwarding.status: true` at all (there's no gateway to forward through), but if a config was copied from a forwarded-site template, verify this field isn't silently pinning a stale port.
4. **Data directory group/permissions**: the user account running the containers must be a member of the group that owns the shared data directory, with write permission — otherwise Hashpipe/manifest-generation writes fail with permission errors that can look like unrelated gRPC failures.
   ```bash
   sudo usermod -aG <data-dir-group> $USER
   mkdir -p /mnt/path/to/data/panoseti-test   # both roles read/write here on one machine
   ```
5. **Compile `hashpipe.so` from the `dev` branch** of [`panoseti_daq`](https://github.com/panoseti/panoseti_daq/tree/dev):
   ```bash
   git clone -b dev https://github.com/panoseti/panoseti_daq.git
   cd panoseti_daq && make
   # copy the compiled binary to each DAQ node's data directory:
   pseti cfg init-daq-nodes
   ```
   Ensure `hashpipe` itself is installed and linked first — see `grpc/deploy/Dockerfile.daqnode`'s `hashpipe-builder` stage for the exact build steps if doing this bare-metal instead of via the Docker image.

### Test procedure (to replicate)

1. Deploy: `pseti admin deploy headnode --mode docker` then `pseti admin deploy 127.0.0.1 --mode docker` (or `all`, once `daq_config.json` lists the co-located node correctly).
2. `pseti health` — confirm the co-location collision check passes (ports differ, data dirs don't overlap) and both gRPC endpoints report UP.
3. Repeat UCB's Test 1/Test 2 shape: move `DAQNODE_GRPC_PORT` to a third value (e.g. 50056), redeploy, confirm both server and client follow without a router in the loop to complicate things — this should be the **clean** case with no external NAT rule to also update.
4. Record actual results here.

### Alternative: manual (non-Docker) server startup

For a quick bare-metal check without going through `pseti admin` at all:

```bash
cd ~/panoseti

# Headnode
uv run --project grpc pseti-grpc server --config grpc/src/panoseti_grpc/config/server_headnode.toml --port-env HEADNODE_GRPC_PORT

# DAQ node
uv run --project grpc pseti-grpc server --config grpc/src/panoseti_grpc/config/server_daq_node.toml --port-env DAQNODE_GRPC_PORT
```

`--port-env` is required even here — without it the server falls back to whatever the TOML/`GRPC_PORT` resolves to, bypassing the role-specific env var entirely (see `resolve_bind_port()` in `grpc/src/panoseti_grpc/unified_main.py`).

---

## Open items

- [ ] Execute the Lick procedure above against real co-located hardware; fill in actual results.
- [ ] Figures/screenshots for both topologies (to be added).
- [ ] Confirm whether the UCB router's NAT rule can be updated as part of a future test, to verify the full end-to-end path once the forwarding rule matches.
