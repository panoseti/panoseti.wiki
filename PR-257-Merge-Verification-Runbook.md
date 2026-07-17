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
2026-07-16/17, branch `verify/pr-257-ucb`.

Every step below was executed against real hardware (UCB test rig: head node
`192.168.88.103`, DAQ node `192.168.0.228` behind gateway `192.168.88.152`,
module 254 / 4 quabos at `192.168.3.248`–`251`). Both the containerized *and*
bare-metal DAQ node paths were run to completion live — the bare-metal path
surfaced several real, previously-latent provisioning gotchas on this specific
machine (§4 below), none of which turned out to be code bugs in this PR.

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

## 4. Bare-metal deploy: `--dry-run` (new) + full live execution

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

### Live execution: what actually happened

The operator ran the printed block themselves (interactive sudo, never
shared with or handled by any automated agent). The first real attempt
failed — and unwinding *why* surfaced several genuine, previously-latent
provisioning gaps on this specific machine. None of them were bugs in this
PR's code; all were pre-existing local drift on this one DAQ node, now fixed.

1. **Stale `~/panoseti_grpc` checkout.** `sudo systemctl restart
   panoseti_grpc` failed with `Unit panoseti_grpc.service not found`. The
   DAQ node's separate `~/panoseti_grpc` clone (used to run
   `setup_panoseti_grpc.sh`) was sitting on an old feature branch
   (`add-linting`, commit `b0e7efa`, ~216 commits behind `main`) with an
   uncommitted local patch to `scripts/start_grpc.sh`. Its version of
   `setup_panoseti_grpc.sh` (dated Jan 25, 792 bytes) hardcoded
   `SERVICE_NAME="panoseti_grpc_daemon"` — a naming convention that predates
   the current `panoseti_grpc.service` name, the `EnvironmentFile=`
   support, and Alloy unit installation entirely. Re-running it just
   recreated the same old unit under the old name. **Fix**: `git stash`
   the local patch (recoverable, not discarded) and `git checkout` the exact
   commit the main repo's `grpc/` submodule is pinned to
   (`b2d79241ecbeac8464f89b9c440a0a339dc350f7`) — a plain git operation,
   no sudo needed. This is a real deployment-hygiene gap worth closing: the
   bare-metal path has no equivalent of `--mode docker`'s "build from local
   source" guarantee for the *shell scripts* themselves (only the Python
   package is pinned-commit-installed) — a fleet with several bare-metal
   nodes could easily have some running against stale `scripts/`.
2. **`pseti-grpc` not on the PATH systemd uses.** After fixing (1) and
   re-running `setup_panoseti_grpc.sh`, `panoseti_grpc.service` still
   failed (`status=2`, reproduced directly by running `start_grpc.sh`
   outside systemd: `No such option: --port-env`). Root cause: **two
   separate, differently-stale installs** of `pseti-grpc` existed on this
   node — a `uv tool install`ed copy at `~/.local/bin/pseti-grpc` (v0.4.9)
   and a `pip install`ed copy inside the `grpc-py314` conda env (nominally
   v0.4.12) — and **neither directory is on the default PATH systemd uses**
   for a non-interactive unit (`echo $PATH` under SSH: no `~/.local/bin`,
   no conda env `bin/`). `start_grpc.sh`'s current version calls bare
   `pseti-grpc` with no path/conda-activation, assuming it's already
   resolvable. **Fix**: `sudo ln -sf
   ~/miniconda3/envs/grpc-py314/bin/pseti-grpc /usr/local/bin/pseti-grpc` —
   safe because that script's shebang embeds the absolute interpreter path
   (`#!/home/.../grpc-py314/bin/python3.14`), so a symlink from a
   PATH-visible location works without needing conda activation.
3. **`pip install --upgrade git+...@<sha>` silently no-op'd.** Even after
   (2)'s PATH fix, `--port-env` was still missing
   (`grep port_env installed/_cli/server.py` → no matches). The earlier
   `pip install --upgrade` (run before this session) had reported
   "Requirement already satisfied: panoseti-grpc==0.4.12" — pip's version-
   string matching treated an already-installed `0.4.12` (built from an
   older source, predating the `--port-env` fix) as satisfying the `git+
   ...@<sha>` spec, and silently skipped rebuilding from that exact commit.
   **This is a real, generally-applicable pitfall for any bare-metal deploy
   step that does `pip install --upgrade git+...@<sha>` without
   `--force-reinstall`**: if a package with a matching version string is
   already present (from a previous git ref, or even a PyPI release sharing
   the same version number), pip does not verify the *source commit*
   matches, only the version string. **Fix**: `pip install --force-reinstall
   --no-deps git+...@<sha>` — confirmed this actually rebuilds from the
   named commit regardless of the installed version string. Worth
   considering as a change to `admin/cli.py`'s real (non-dry-run) bare-metal
   pip install step, not just this one-off manual fix.
4. **Native Grafana Alloy is not installed on this host at all** — it has
   only ever run via the Docker container path here. Installing it (`apt`
   from Grafana's repo) hit two *unrelated* stuck background processes in a
   row: a month-old hung `apt-daily.service` job (zero CPU progress across
   35 days — genuinely dead, safely stopped via `systemctl stop
   apt-daily.service apt-daily.timer`), then a fresh `unattended-upgrades`
   process that also stalled holding `/var/lib/dpkg/lock-frontend` (state
   `S`, not `D`, no CPU progress, no child `dpkg` process — confirmed safe
   to `kill -9` before retrying). After clearing both, a **second**
   `unattended-upgrades` instance immediately took the same lock again.
   Given Alloy (log shipping) is orthogonal to the DAQ control/data path
   this PR's bare-metal claim needs to prove, and further diagnosis needed
   sudo-level log access, **this was intentionally descoped** for this
   verification pass rather than continuing to chase a machine-specific
   apt/unattended-upgrades health issue. `panoseti_alloy.service` was
   stopped (not deleted) to end its restart-loop. This is a standing gap on
   this specific machine, not a code issue — worth a follow-up outside this
   PR (likely: investigate why `unattended-upgrades` repeatedly stalls on
   this specific host).

### Verified live once `panoseti_grpc.service` was healthy

```bash
pseti admin down 192.168.0.228 --mode docker   # avoid a port collision (both use network_mode: host)
pseti admin status 192.168.0.228 --mode bare-metal   # active / inactive (alloy stopped, expected)
pseti grpc --host 192.168.88.152 --port 50051 stat   # via the gateway
pseti health --skip-quabos
pseti start -y --no-hv --nsecs 30
pseti stat
pseti show pff <run_dir> --details
```

- `pseti grpc --host 192.168.88.152 --port 50051 stat` — `daq_data` SERVING,
  `daq_control` `StatusDaq OK (hashpipe not running)`.
- `pseti health` — DAQ node **gRPC** UP (`daq_control=up daq_data=up`);
  DAQ node **Containers** correctly reported DOWN (`no running containers`)
  — accurate, not a bug, since the docker containers were deliberately torn
  down for this test.
- Full `--no-hv` happy path: hashpipe ran as a genuine host process
  (confirmed via `pgrep`, a real PID, not inside any container), recorded
  and archived a real run — `3,317` img16 frames + `6,328` ph1024 frames,
  matching the docker-mode result almost exactly.

**Legacy stop vs. a bare-metal recording** — the counterpart to §2, now
executed live (previously only reasoned a-fortiori from §2's proof): started
another recording, ran `python3 control/legacy/emergency_stop.py` against
it, confirmed via the same three signals:

| Signal | Before | After |
|---|---|---|
| Host-side `pgrep -a hashpipe` | real PID present | empty |
| `systemctl is-active panoseti_grpc` | active | **still active, untouched** |
| `pseti stat` | `HP: RUNNING [4/4 threads]` | `HP: STOPPED` |

Clean pass, as expected — a bare-metal hashpipe process has no container PID
namespace boundary at all, so this is if anything a simpler case than §2's
already-proven container scenario. `pseti stop -y` afterward reconciled the
ledger idempotently, same as §2.

---

## 5. `PSETI_HEADNODE_DISABLE_SERVICES` live test

Verifies the documented use case in `admin/cli.py`
(`_headnode_enabled_services()`): an operator who already runs
Redis/InfluxDB/Grafana independently of `pseti admin` shouldn't have
`pseti admin deploy headnode` duplicate or disturb them.

```bash
pseti admin down headnode   # clean slate

# 1) Manually start only redis/influxdb/grafana, outside pseti admin entirely
docker compose -p pseti-headnode -f control/deploy/docker-compose.headnode.yml \
  up -d redis influxdb grafana
# (with the same env vars get_headnode_compose_env() would set)

# 2) Deploy the rest with the three "already running elsewhere" services disabled
PSETI_HEADNODE_DISABLE_SERVICES=redis,influxdb,grafana pseti admin deploy headnode --mode docker
```

**Result:**
- Printed `Skipping service(s) already running elsewhere: grafana, influxdb,
  redis`, and the actual `docker compose ... up -d --build` command line
  named only `loki alloy headnode-server` — confirming the three disabled
  services were never passed to compose at all, not just left alone by
  chance.
- Confirmed via container `CreatedAt` timestamps: `redis`/`influxdb`/
  `grafana` retained their original manual-start timestamp (untouched, not
  recreated); `loki`/`alloy`/`headnode-server` got a fresh timestamp from
  the `deploy` command.
- `pseti grpc stat` and `pseti health` both showed the headnode fully
  healthy afterward — the manually-started and `pseti admin`-managed
  services coexist correctly in the same compose project.
- Re-deployed **without** the env var afterward to confirm normal full-stack
  management re-absorbs the manually-started containers cleanly (all
  services showed `Running`, no recreation needed since nothing had
  drifted) — restoring the standard baseline state.

---

## 6. gRPC port reconfiguration to a non-default port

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

## 7. Secondary findings (not blocking, worth tracking)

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
4. **`pip install --upgrade git+...@<sha>` (without `--force-reinstall`) can
   silently skip reinstalling** if a same-version package is already present
   — see §4.3. Affects any bare-metal deploy tooling that relies on version
   strings rather than commit identity to decide whether to reinstall.
5. **Bare-metal `scripts/` (e.g. `setup_panoseti_grpc.sh`, `start_grpc.sh`)
   have no pinned-commit guarantee** the way the Python package does — a
   node's local checkout of these files can silently drift from the repo
   (as found in §4.1) with no automated check to catch it. Worth considering
   whether `pseti admin deploy --mode bare-metal` should also `git fetch` +
   `checkout` the pinned commit in a well-known scripts checkout path,
   rather than assuming the operator's local clone is current.
6. **`unattended-upgrades` intermittently stalls holding the `dpkg` lock on
   the UCB DAQ node** (`panoseti-mini`) — encountered twice in one session,
   unrelated to anything in this PR. Worth a follow-up outside this PR's
   scope; noted here so a future session doesn't have to rediscover it from
   scratch.

---

## Related documentation

- [Deploying the Modernized Control System](Deploying-the-Modernized-Control-System) — the base install/deploy guide this runbook builds on.
- [gRPC Port Reconfiguration Testing Log](gRPC-Port-Reconfiguration-Testing-Log) — the port-reconfig test history; §6 above is a fresh, dated re-run of its UCB section.
- [Coexisting with Legacy Software](Coexisting-with-Legacy-Software) — the legacy fallback; §2 above explains *why* the docker-mode case works.
- `control/legacy/README.md` — the vendored fallback's own setup/usage reference.
- `control/CLI.md` — full `pseti`/`pseti admin` command reference.
