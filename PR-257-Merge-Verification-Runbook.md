# PR #257 Merge Verification Runbook

Consolidated runbook for verifying the modernized `pseti`/`panoseti_grpc` stack
end-to-end before merging `test-pseti` → `master` (tracked as PR #257). This page
answers "do we have a fresh-account/new-dome install-and-verify guide?" (short
answer: pieces existed across several pages — [Deploying the Modernized Control
System](Deploying-the-Modernized-Control-System), [gRPC Port Reconfiguration
Testing Log](gRPC-Port-Reconfiguration-Testing-Log),
[Coexisting with Legacy Software](Coexisting-with-Legacy-Software) — but no single
page walked through config → docker deploy → bare-metal deploy → happy path →
legacy fallback → port reconfiguration in one pass; this page is that pass) and
records the actual results of running it against the live UCB rig on
2026-07-16, branch `verify/pr-257-ucb`.

Every step below was executed against real hardware (UCB test rig: head node
`192.168.88.103`, DAQ node `192.168.0.228` behind gateway `192.168.88.152`,
module 254 / 4 quabos at `192.168.3.248`–`251`) unless explicitly marked as
**deferred to a manual step**.

---

## 0. Scope and starting state

- Reused the site's proven active config
  (`control/src/ci/hardware_software/configs/`, `sw-hw-gh-ucb`, selected via the
  repo-root `.env`'s `PSETI_CONFIG`) rather than the older, divergent
  `control/configs/ucb/` "UCB_lab" templates (different IPs, no
  `docker_context` — not wired to any live hardware on this rig).
- All hardware runs were done with **`--no-hv`** (no detector bias).
- A new docker context (`pseti-daq-ucb-verify`) was created and wired into
  `daq_config.json`'s `docker_context` field, to exercise the "point at a new
  context" flow described in [Deploying the Modernized Control System
  §2](Deploying-the-Modernized-Control-System#2-prerequisites) without
  disturbing the site's previously-working context.

```bash
git checkout -b verify/pr-257-ucb test-pseti
docker context create pseti-daq-ucb-verify --docker "host=ssh://panoseti@192.168.88.152"
# edit daq_config.json: "docker_context": "pseti-daq-ucb-verify"
pseti paths   # confirm active config dir
pseti val     # Tier-1 + Tier-2 validation — all green (one benign disk-space WARN)
```

---

## 1. Docker-mode deploy + `--no-hv` happy path

```bash
pseti admin deploy headnode --mode docker
pseti admin deploy 192.168.0.228 --mode docker     # under the new context
pseti admin status all --mode docker
pseti grpc stat
pseti health --skip-quabos
```

Both nodes deployed cleanly. `pseti health` showed the DAQ node's gRPC and
containers UP under the new context (WPS/quabos still down — expected,
not yet powered).

```bash
pseti session-start --no-hv
pseti uids
pseti start -y --no-hv --nsecs 30
pseti stat            # HP: RUNNING (PID:...) [4/4 threads]
pseti show sci        # live gateway stream
pseti stop -y
pseti show pff <run_dir> --details
```

**Result:** full bring-up succeeded — power-on, UID discovery (all 4 quabos),
sequential reboot, HK routing, daemon start, MAROC config, mask config, and PH
baseline calibration (with real per-quabo mean/median/stdev values) all
completed. `pseti start -y --no-hv --nsecs 30` recorded a real run that
auto-stopped and was fully archived within about a minute:

```
Data Products
├── dp_img16.bpp_2.module_254 (3,312 frames)
└── dp_ph1024.bpp_2.module_254 (6,319 frames)
Housekeeping: hk.pff (65.5 KB)
```

A second, longer run confirmed `pseti stat --hashpipe-detail` shows
`HP: RUNNING (PID:...) [4/4 threads]` with live-incrementing packet counters
(`NETRECV`, `NPACKETS`, `NPHEVENT`), and `pseti show sci` connects to the
gateway stream (`StreamImages(localhost:50051)`). `pseti stop -y` cleanly
tore the run down and enqueued it for transfer.

**Gotcha observed once, not a defect:** immediately after `StartDaq`, `pseti
stat` briefly showed `[STUCK: 2/4 threads]`, then self-resolved to `[4/4
threads]` within ~7 seconds on its own — this is the documented
stale-semaphore self-heal/retry path working as intended (see the "A live PID
is not enough evidence" note in [Deploying the Modernized Control
System](Deploying-the-Modernized-Control-System#readiness-checks)), not an
actual failure. Don't treat a single transient `STUCK` reading as cause to
intervene — re-check a few seconds later first.

**Operational gotcha for anyone scripting `session-start` unattended:**
`config.py`'s `ask_use_default_calibration()` prompt (shown when a quabo's UID
isn't yet in `quabo_info.json` — see [Deploying the Modernized Control System
§7](Deploying-the-Modernized-Control-System#7-adding-a-new-dome)) is a plain
`input()` call with no non-interactive bypass flag. If stdin is redirected
from `/dev/null` (e.g. a backgrounded/CI invocation), `session-start` aborts
immediately at this prompt instead of hanging or defaulting. Piping `yes Y |`
answers it (safe here — this rig's quabo UIDs are expected to be
unregistered, per the documented "fine for initial bring-up" fallback) and
resuming from `--stage maroc_config` avoids re-running the earlier
poweron/reboot stages.

---

## 2. Legacy stop vs. a docker-mode recording

Set up the one-time fallback environment, then stopped a **live, docker-mode**
recording using only the legacy path:

```bash
conda create -n panoseti-legacy python=3.9 -y
conda activate panoseti-legacy
pip install -r control/legacy/requirements-legacy.txt
export PSETI_CONFIG=/home/panoseti/panoseti/control/src/ci/hardware_software/configs
python3 control/legacy/stage_daq_nodes.py     # idempotent; scripts already staged
python3 control/legacy/emergency_stop.py
```

**Verified via three independent signals**, before vs. after:

| Signal | Before | After |
|---|---|---|
| Host-side `ssh ... pgrep -a hashpipe` | PID present | empty (`pgrep` exit 1) |
| `docker top <daqnode-server container>` | hashpipe listed alongside the gRPC server process | only the gRPC server process remains; **container itself never restarted** |
| `pseti stat` (`StatusDaq` RPC) | `HP: RUNNING [4/4 threads]` | `HP: STOPPED` |

**Result: legacy stop successfully kills docker-mode hashpipe.** This is
worth explaining precisely, because it looks surprising on paper:
`grpc/deploy/docker-compose.daqnode.yml` sets `network_mode: host` but does
**not** set `pid: host`, so the container has its own private PID namespace.
The natural (and, before this test, unverified) worry is that a host-level
`kill_hashpipe()` — matching by process name via `psutil`, run over plain SSH
from the head node, never `docker exec` — wouldn't be able to see into that
namespace at all.

That worry doesn't hold, because Linux PID namespaces are **hierarchical**,
not symmetric: a process inside a child (container) PID namespace still has a
real, host-assigned PID visible in the *ancestor* (host root) namespace's
`/proc`, and any host-level tool — `ps`, `pgrep`, `kill`, or `psutil` calling
the same — can see and signal it directly by that PID, same-user permissions
permitting. `pid: host` only matters for the **reverse** direction (letting
the *container* see host or sibling-container processes); it is not required
for the host to reach into and kill a container's process. Confirmed directly
in this test: a plain `ssh <gateway> pgrep -a hashpipe` (no `docker exec`)
returned the exact same PID `docker top` reported for the container's
hashpipe process.

This **confirms** rather than revises [Coexisting with Legacy
Software](Coexisting-with-Legacy-Software)'s existing "verified end-to-end"
claim — that claim holds for docker-mode hashpipe specifically, not only for
a bare-metal/host process, and the mechanism above is why. See that page for
the updated explanation.

After the legacy stop, `pseti stop -y` was run once to reconcile the modern
stack's ledger (the legacy path bypasses gRPC/the ledger entirely by design)
— it handled the already-dead hashpipe idempotently, no error.

---

## 3. Legacy `start` feasibility + config resolution

Confirmed by direct code read (not just the README's claim):

- `control/legacy/daq_scripts/start_daq.py` refuses to double-start
  regardless of which stack is already running: it raises if
  `util.daq_hashpipe_pid_filename` exists **or** if
  `util.is_hashpipe_running()` (a `psutil`-by-process-name check, using the
  same `hashpipe_name` constant as the modern stack) returns true. A legacy
  `start` cannot silently clobber a modern-stack run.
- No `start.py`/`session_start.py` is vendored under `control/legacy/` at
  all — the fallback is deliberately stop-only.
- `control/legacy/_config_bridge.py` resolves the exact same config the
  modern stack uses: `emergency_stop.py`'s own log output above showed
  `Real IP: 192.168.88.152` / `Port: 22`, matching this rig's
  `network_config.json` port-forwarding entry precisely — no separate config
  copy to keep in sync.

**Conclusion:** a legacy full `start` against a modernized system is not a
supported path (by design), and isn't needed — the fallback's job is to
return the observatory to a session-start-like state so an operator can bring
up a fresh session on either stack afterward.

---

## 4. Bare-metal deploy: `--dry-run` (new) + deferred live execution

The DAQ node's bare-metal path was only partially provisioned going in:
`grpc-py314` conda env present, `pseti-grpc` console script works,
`panoseti_grpc_daemon.service` enabled but inactive, `/etc/panoseti/grpc.env`
missing, and **no passwordless sudo** configured. The pre-existing bare-metal
deploy code (`control/src/control/admin/cli.py`) also had two real problems,
fixed on this branch:

1. It ran `echo <literal password> | sudo -S ...` over SSH — a hardcoded
   credential checked into source control, and an assumption that every
   operator's remote account uses that exact password.
2. It SSHed to the raw node argument (e.g. `192.168.0.228`) verbatim, which
   on this rig is **only reachable through the gateway** — a real bare-metal
   deploy attempt would have failed to connect outright.

**Fix:** added `--dry-run/-n` to `pseti admin deploy`/`status --mode
bare-metal`, which prints the exact per-node commands (env-file write via
`sudo tee`, pinned `pip install`, `sudo systemctl restart`) instead of
executing them, resolved through the same gateway/port-forwarding logic
`build_rsync_cmd()` already uses (new `_resolve_bare_metal_ssh_target()`
helper) — and dropped the hardcoded password entirely. Verified live:

```
$ pseti admin deploy 192.168.0.228 --mode bare-metal --dry-run
Dry-run bare-metal deployment on: 192.168.0.228 (concurrently)
[192.168.0.228] (dry-run) Would write /etc/panoseti/grpc.env:
    ssh -p 22 panoseti@192.168.88.152 'sudo mkdir -p $(dirname /etc/panoseti/grpc.env) && sudo tee /etc/panoseti/grpc.env >/dev/null' <<'EOF'
HEADNODE_IP=192.168.88.103
HEADNODE_GRPC_PORT=50051
DAQNODE_GRPC_PORT=50051
EOF
[192.168.0.228] (dry-run) Bare-metal deploy would run the following on this node -- copy/paste and run manually (needs interactive sudo):
    ssh -t -p 22 panoseti@192.168.88.152
    source ~/miniconda3/etc/profile.d/conda.sh
    conda activate grpc-py314
    pip install --upgrade 'git+https://github.com/panoseti/panoseti_grpc.git@<pinned commit>'
    sudo systemctl restart panoseti_grpc
    (sudo systemctl restart panoseti_alloy || echo 'panoseti_alloy not installed/active on this node, skipping')

Deploy summary:
  [192.168.0.228] OK
```

Note the resolved target is the **gateway** (`panoseti@192.168.88.152:22`),
not the internal `192.168.0.228` — the fix is real, not cosmetic. No SSH was
executed; a unit test (`test_admin_deploy_bare_metal_dry_run`) asserts the
same and that no hardcoded password string ever appears.

**Deferred to a manual step:** actually running the printed commands (which
needs interactive sudo on the DAQ node) and the subsequent bare-metal happy
path / legacy-stop test. An operator with shell access to the DAQ node can
run the block above directly; the CLI's job — proving *what* would run, and
that it targets the right host — is done and verified.

By the a-fortiori argument from §2 (a bare-metal hashpipe process has *no*
container PID-namespace boundary at all, so a host-level `pgrep`/`kill` by
name reaches it even more directly than the already-proven container case),
legacy stop against a bare-metal recording is expected to succeed cleanly —
this is a reasoned conclusion pending literal re-verification once the
bare-metal server is actually deployed.

---

## 5. gRPC port reconfiguration to a non-default port

Re-verified the single-source-of-truth port move
(`HEADNODE_GRPC_PORT`/`DAQNODE_GRPC_PORT`) end-to-end on this branch, same
result as [gRPC Port Reconfiguration Testing Log](gRPC-Port-Reconfiguration-Testing-Log)'s
existing Test 1/Test 2, reproduced fresh:

```bash
# .env: HEADNODE_GRPC_PORT=50055  DAQNODE_GRPC_PORT=50055
# network_config.json: daq_nodes[0].port_forwarding.grpc_port = 50055 (kept in sync)
pseti admin deploy all --mode docker
```

- Both servers correctly bound `50055` (confirmed via container logs:
  `Binding port 50055 (--port-env=HEADNODE_GRPC_PORT)` /
  `(--port-env=DAQNODE_GRPC_PORT)`).
- `pseti grpc --port 50055 stat` — `daq_data`/`telemetry` SERVING.
- `pseti health` correctly followed the headnode's new port automatically
  (`gRPC headnode (localhost:50055) ✔ UP`) with no config edit needed for
  that side.
- `pseti health` reported the **DAQ node DOWN** even with
  `network_config.json`'s `grpc_port` pin updated to match — root-caused via
  a raw socket test, exactly reproducing the router-limitation signature
  already on record:
  ```
  192.168.88.152:50051 → connection refused   (router forwards here; nothing's listening anymore)
  192.168.88.152:50055 → times out            (router has no rule for this port at all)
  ```
  This is the same **physical router NAT limitation** documented previously
  — the software-side chain (server bind, `network_config.json`, client
  resolution) is fully correct and consistent; only the router's own
  forwarding rule is out of band and unmoved. Not a regression, not a new
  finding — a clean reproduction.
- Reverted `.env` and `network_config.json` to `50051`, redeployed, and
  confirmed the exact original baseline restored (both gRPC endpoints UP,
  DAQ containers UP).

---

## 6. Secondary findings (not blocking, worth tracking)

1. **`pseti health`'s headnode container check has a false-negative.**
   `_check_headnode_containers()` (`control/src/control/health.py`) runs
   `docker compose -p pseti-headnode ... ps --format json` without the
   `--env-file`/`PSETI_ROOT_BUILD` environment `pseti admin` always passes
   (`_write_compose_env_file()`/`_compose_prefix()`). A resulting `"the
   PSETI_ROOT_BUILD variable is not set"` compose warning corrupts the JSON
   parse, and the check reports `DOWN` even when all 6 headnode containers
   are demonstrably `Up` (confirmed via `docker compose -p pseti-headnode
   ps` directly, repeatedly, throughout this session). Reproduced
   consistently and independently of the port-reconfig/legacy-stop work
   above — worth a follow-up fix reusing `get_headnode_compose_env()` the
   same way `admin/cli.py` does.
2. **Bare-metal SSH target resolution bug** — fixed on this branch (see §4).
   Worth confirming no other bare-metal call site (e.g. `pseti admin
   status`/`logs`) has the same unfixed assumption for a gateway-forwarded
   site.
3. **`session-start`'s calibration confirmation prompt has no
   non-interactive flag** — see the gotcha noted in §1.

---

## Related documentation

- [Deploying the Modernized Control System](Deploying-the-Modernized-Control-System) — the base install/deploy guide this runbook builds on.
- [gRPC Port Reconfiguration Testing Log](gRPC-Port-Reconfiguration-Testing-Log) — the port-reconfig test history; §5 above is a fresh, dated re-run of its UCB section.
- [Coexisting with Legacy Software](Coexisting-with-Legacy-Software) — the legacy fallback; §2 above explains *why* the docker-mode case works.
- `control/legacy/README.md` — the vendored fallback's own setup/usage reference.
- `control/CLI.md` — full `pseti`/`pseti admin` command reference.
