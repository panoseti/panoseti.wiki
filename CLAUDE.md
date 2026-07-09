# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## About This Repository

This is the **PanoSETI software documentation wiki** — a collection of markdown files mirroring the GitHub wiki for the [panoseti/panoseti](https://github.com/panoseti/panoseti) repository. There is no build system, test suite, or application code here. All files are `.md` documentation.

## Repository Conventions

- File names use title-case with hyphens (e.g., `DAQ-system-overview.md`, `White-Rabbit-introduction.md`).
- Internal wiki links use the pattern `wiki/Page-Name` or `(wiki/page-name)` — these resolve on GitHub Wiki, not as local file paths.
- Cross-references to the main codebase point to `https://github.com/panoseti/panoseti/`.

## System Architecture (for documentation context)

Understanding the system described in these docs is essential for editing them accurately:

**Observatory topology:**
- **Head node**: Central control computer. Users run the unified `pseti` CLI from anywhere (installed via `uv tool install -e .` in `control/`) — `pseti session-start` / `pseti session-stop` / `pseti start` / `pseti stop`, not the old direct `session_start.py`/`start.py` script invocation. Also runs `pseti admin deploy` to manage the containerized gRPC/Hashpipe stack on itself and every DAQ node. See [`pseti` CLI Reference](PSETI-CLI-Reference).
- **DAQ nodes**: One or more data-recording computers that run `hashpipe` (a C multithreaded pipeline) to capture UDP packets from quabos and write PFF data files, managed remotely via a unified `panoseti_grpc` server (DAQ Control + DAQ Data services) rather than SSH.
- **Modules**: Hardware units each containing a mobo + 1–4 quabo boards. Each module has a base IP; quabo IPs are consecutive from that base. Module ID = bits 2..9 of the base IP.

**Data flow:**
1. Quabos emit UDP packets (image/pulse-height data) → DAQ nodes
2. `hashpipe` on each DAQ node: net thread → shared input buffer → compute thread → shared output buffer → output thread → PFF files on disk
3. Metadata (housekeeping, GPS, White Rabbit) → Redis (current values) → InfluxDB (time series) → Grafana (visualization), with structured logs shipped by Grafana Alloy to Loki

**Configuration files** (JSON, in `control/configs/<site>/`, six canonical files):
- `obs_config.json` — observatory layout: domes, modules, GPS port, power supply URLs
- `daq_config.json` — DAQ node assignments, user accounts, data directories
- `data_config.json` — data products: image integration time, pulse-height triggers, interleaving schedule
- `network_config.json` — port forwarding for VPN/gateway access (including each DAQ node's optional `port_forwarding.grpc_port` override — see [`pseti` CLI Reference §gRPC port overrides](PSETI-CLI-Reference#grpc-port-overrides-headnode_grpc_port--daqnode_grpc_port))
- `daemons.json` — which background daemons to enable
- `firmware.json` — Quabo firmware binary mappings by hardware version

`quabo_uids.json` (discovered hardware UIDs, not one of the six) is a separate generated file.

**Data format (PFF — PanoSETI File Format):**
- Not self-describing; file name encodes content type (8-bit vs 16-bit image, ph256 vs ph1024, etc.)
- Files are sequences of fixed-size JSON header blocks followed by binary image data
- Run directory contains static metadata (JSON), dynamic metadata (PFF), and data product files per (product type, module) pair
- Files roll over at ~1 GB

**Interleaving mode:** `data_config.json` can define multiple `image_*` / `pulse_height_*` keys and an `interleave` block to cycle through observing states. Activated via `pseti cfg start-interleave` / `pseti cfg stop-interleave` / `pseti cfg dry-run-interleave`. Validated via `pseti val`.

**Timing:** White Rabbit provides sub-nanosecond synchronization across modules. GPS provides absolute time. Both feed into per-packet timestamps (`pkt_tai`, `pkt_nsec`).

**Analysis framework:** Results stored under `analysis/<type>/<run>/<datetime>/` with `summary.json` (parameters, version) and `comments.json`. Web interface (PHP) + Python CLI both write to this hierarchy.
