# Coexisting with Legacy Software

How the modernized `pseti` stack (`test-pseti` branch and later) and the old
(`mount-metadata`-branch) software can be installed and, if needed, run on the same
machine at the same time — and the fallback path for stopping an active recording
with the old software if the new stack's gRPC control path is ever unavailable.
Everything on this page was verified live against real hardware (UCB test rig), not
just designed on paper.

This matters during the transition period at every site: the new stack is what
observers should use day to day, but old software has years of field testing behind
it, and the goal is for it to remain a safe, low-friction fallback until the new
stack has proven itself at each site's real scale (see
[Deploying the Modernized Control System §9](Deploying-the-Modernized-Control-System#9-co-locating-head-node-and-daq-node-single-node-deployments)
for the co-located-node case specifically, and the rollout checklist on the
`test-pseti` → `master` pull request for the current per-site status).

## The four things that have to not collide

### 1. Python packaging

Old software has no `pyproject.toml`/`setup.py` at all — it's bare scripts
(`./start.py`, `./stop.py`, ...) run from inside `control/`, importing top-level
modules (`util`, `config_file`) with no package namespace. It requires **Python
3.9, exclusively**. The new stack is the `pseti-ctl` package (import namespace
`control.*`), requires **Python ≥3.14**, and installs a single `pseti` console
script via `uv tool install -e .`.

The version requirements alone force two separate interpreters/environments, which
is what actually prevents any import or site-packages collision — there's no
overlap to accidentally create. Practically: a dedicated `conda create -n
<name> python=3.9` (or equivalent) environment for old software, kept entirely
separate from the `uv`-managed environment `pseti` installs into.

### 2. Config files — read the same ones, don't fork a second copy

Old software's config loader (`control/utils/pydantic_config_models.py`) originally
rejected any config file it didn't recognize every field of (`extra='forbid'`) —
so it couldn't read the new stack's config files at all; they carry fields the old
schema never had (`docker_context`, `grpc_port`, `port_forwarding.grpc_port`, ...).

The fix applied for coexistence: the three models that gained fields
(`DaqNodeValidator`, `DaqConfigValidator`, `PortForwarding`) are patched to
`extra='ignore'` instead — unknown fields are silently dropped rather than
aborting. The result: old software can read **the exact same live config files**
the new `pseti` CLI does, via `PSETI_CONFIG` — no separate config directory to
keep in sync by hand, and no reconfiguration step at the moment the fallback is
actually needed. See [Configuration files](Configuration-files) for the full config
schema.

### 3. Network — the gRPC port collision gotcha

Both the new stack's unified gRPC server and old software's telemetry gRPC service
default to port 50051. Setting `HEADNODE_GRPC_PORT` explicitly moves the new
stack's server+every client together (see
[PSETI CLI Reference §gRPC port overrides](PSETI-CLI-Reference#grpc-port-overrides-headnode_grpc_port--daqnode_grpc_port)) — but there's a real footgun: **both
sides also share a legacy `GRPC_PORT` env-var fallback.** If you set `GRPC_PORT`
intending it only for old software, and don't *also* set `HEADNODE_GRPC_PORT`
explicitly, the new stack's client resolver *and* server bind both fall through to
that same `GRPC_PORT` value too — silently colliding both stacks onto one port
instead of separating them. Confirmed empirically: `resolve_grpc_port('headnode')`
with only `GRPC_PORT=50055` set (no `HEADNODE_GRPC_PORT`) resolves the new stack's
headnode port to 50055 as well.

Verified live (2026-07-16, UCB rig): redeployed the new stack's headnode-server on
`HEADNODE_GRPC_PORT=50061` while a real gRPC server occupied old software's actual
default (`GRPC_PORT` unset → 50051, the exact line
`capture_telemetry_service.py` uses) — confirmed both simultaneously reachable and
fully independent (`pseti grpc --port 50061 stat` reported `SERVING`; a plain gRPC
health check against 50051 reported `SERVING`), then reverted cleanly. The tested,
safe pattern is packaged as a ready-to-copy `.env` template in the `panoseti` repo:
`.env.example.coexist-with-legacy`.

### 4. Containers/processes — don't leave two daqnode-servers running

This one isn't a design question, it's an operational discipline one, and it bit a
real debugging session before being caught: **`pseti admin deploy`** and any other
mechanism that also deploys a `daqnode-server` (e.g. the hardware-in-the-loop CI
orchestrator's own compose project) will happily run **two separate containers**
bound to the same DAQ node's gRPC port simultaneously if one isn't torn down before
the other starts — both use `network_mode: host`, so nothing at the Docker level
stops this. Live-confirmed symptom: intermittent `DEADLINE_EXCEEDED`/stuck-thread
failures that looked exactly like application-level bugs (and *some* were —
see the `test-pseti` PR's "Testing status" for the real `daq_control` fixes that
came out of the same investigation) but were **also**, independently, caused by a
leftover `pseti admin`-deployed container never torn down, still fighting a fresh
HITL-deployed container for the same port. One of the two Alloy log-shipping
containers was visibly crash-looping (`Restarting (1)...`) the whole time as a
symptom.

**Rule of thumb**: `pseti admin down <node>` any manually-deployed DAQ node before
and after ad hoc testing on a machine that also runs automated hardware-in-the-loop
CI, or that old software might independently be deploying to. `docker compose ls`
(or `docker ps -a` on the DAQ node directly) shows every compose project currently
running — if you see more than one project with a `daqnode-server`-shaped
container, that's this bug.

## The fallback: `control/legacy/`

A minimal, vendored subset of old software — just enough to stop an active
recording without any gRPC dependency: SSH-based hashpipe kill
(`daq_scripts/stop_daq.py`, reused as-is) plus raw-UDP Quabo data-flow stop
(`driver/quabo_driver.py`). Not a second way to run full observing sessions — it
does one job, getting the observatory from "recording, new stack unresponsive"
back to a session-start-like state so an operator can bring up a session on either
stack afterward.

Setup and usage: `control/legacy/README.md` in the `panoseti` repo (not
duplicated here — it covers the one-time `stage_daq_nodes.py` SCP step and the
`emergency_stop.py` entry point in full).

**Verified end-to-end** (UCB rig): started a real recording via the new stack
(`pseti admin attach headnode` → `pseti start`, hashpipe running inside the DAQ
node's container), then killed it using only `control/legacy/emergency_stop.py`
over plain SSH. Confirmed dead via three independent signals — host-side `ps`/
`pgrep` on the DAQ node, and the new stack's own `pseti stat` (which itself queries
the DAQ node's `StatusDaq` RPC) — with the `daqnode-server` container itself
untouched the whole time. Separately confirmed the Quabo data-flow stop sends real
UDP commands (flash/STIM off) to all 4 configured quabos.

**Re-verified 2026-07-16** (PR #257 merge verification, branch
`verify/pr-257-ucb`) against a fresh docker-mode recording, with the exact
same three-signal result (host `pgrep -a hashpipe` empty, `docker top` on the
`daqnode-server` container showing only the gRPC server process, `pseti stat`
reporting `HP: STOPPED`, container never restarted). Full run log: [PR #257
Merge Verification Runbook §2](PR-257-Merge-Verification-Runbook#2-legacy-stop-vs-a-docker-mode-recording).

**Why this works despite no `pid: host`** — worth spelling out, since it looks
surprising on paper: `grpc/deploy/docker-compose.daqnode.yml` sets
`network_mode: host` but does **not** set `pid: host`, so the container has
its own private PID namespace. The natural worry is that `stop_daq.py`'s
`kill_hashpipe()` (matching by process name via `psutil`, run over plain SSH
— never `docker exec`) shouldn't be able to see into that namespace at all.
That worry doesn't hold, because Linux PID namespaces are **hierarchical, not
symmetric**: a process inside a child (container) PID namespace still has a
real, host-assigned PID visible in the *ancestor* (host root) namespace's
`/proc`, and any host-level tool can see and signal it directly by that PID
(same-user permissions permitting) without ever entering the container.
`pid: host` only matters for the *reverse* direction — letting the
**container** see host or sibling-container processes — it is not required
for the **host** to reach into and kill a container's process. Confirmed
directly in the 2026-07-16 re-run: a plain `ssh <gateway> pgrep -a hashpipe`
(no `docker exec`) returned the exact same PID `docker top` reported for the
container's hashpipe process, both before and immediately after the kill.

**Also verified live against a bare-metal recording** (2026-07-17, same
branch, after bringing the DAQ node's bare-metal `panoseti_grpc.service` up —
see [PR #257 Merge Verification Runbook §4](PR-257-Merge-Verification-Runbook#4-bare-metal-deploy---dry-run-new--full-live-execution)
for the provisioning details): started a recording, ran
`emergency_stop.py` against it, and confirmed the same clean result via three
signals — host `pgrep -a hashpipe` empty, `systemctl is-active panoseti_grpc`
still `active` (the service itself untouched, mirroring "container itself
never restarted" above), `pseti stat` reporting `HP: STOPPED`. This is, if
anything, the simpler case: a bare-metal hashpipe process has no container
PID-namespace boundary to reason about at all, so the same host-level
`pgrep`/`kill`-by-name mechanism applies even more directly than in the
docker-mode case.

## Quick checklist for standing up coexistence at a new site

1. Separate Python environments: `uv tool install -e .` for `pseti` (≥3.14), a
   dedicated Python-3.9 env for old software.
2. Point old software's `control/configs` at the *same* directory the new stack's
   `PSETI_CONFIG` resolves to (a symlink, or `control/legacy/`'s own
   `_config_bridge.py` if using the vendored fallback specifically).
3. Copy `.env.example.coexist-with-legacy` to `.env`, fill in real values. Do
   **not** set `GRPC_PORT` thinking it only affects old software — see §3 above.
4. Stage the fallback: `python3 control/legacy/stage_daq_nodes.py` (one-time, SCPs
   `stop_daq.py`/`util.py`/etc. onto each DAQ node's `data_dir`).
5. Before any ad hoc `pseti admin deploy` testing on a machine that also runs
   automated hardware tests: know what's already deployed (`docker compose ls`),
   and `pseti admin down` it when you're done — see §4 above.
