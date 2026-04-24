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
- **Head node**: Central control computer. Users SSH in and run `session_start.py` / `session_stop.py` / `start.py` / `stop.py` from the `control/` directory of the panoseti repo.
- **DAQ nodes**: One or more data-recording computers that run `hashpipe` (a C multithreaded pipeline) to capture UDP packets from quabos and write PFF data files.
- **Modules**: Hardware units each containing a mobo + 1–4 quabo boards. Each module has a base IP; quabo IPs are consecutive from that base. Module ID = bits 2..9 of the base IP.

**Data flow:**
1. Quabos emit UDP packets (image/pulse-height data) → DAQ nodes
2. `hashpipe` on each DAQ node: net thread → shared input buffer → compute thread → shared output buffer → output thread → PFF files on disk
3. Metadata (housekeeping, GPS, White Rabbit) → Redis (current values) → InfluxDB (time series) → Grafana (visualization)

**Configuration files** (JSON, managed in the repo with symlinks to active versions):
- `obs_config.json` — observatory layout: domes, modules, GPS port, power supply URLs
- `daq_config.json` — DAQ node assignments, user accounts, data directories
- `data_config.json` — data products: image integration time, pulse-height triggers, interleaving schedule
- `network_config.json`, `daemon_config.json`, `firmware_config.json`, `quabo_uids.json`, `quabo_calibration.json`, `pointing.json`

**Data format (PFF — PanoSETI File Format):**
- Not self-describing; file name encodes content type (8-bit vs 16-bit image, ph256 vs ph1024, etc.)
- Files are sequences of fixed-size JSON header blocks followed by binary image data
- Run directory contains static metadata (JSON), dynamic metadata (PFF), and data product files per (product type, module) pair
- Files roll over at ~1 GB

**Interleaving mode:** `data_config.json` can define multiple `image_*` / `pulse_height_*` keys and an `interleave` block to cycle through observing states. Activated via `config.py --start-interleave`. Validated using Pydantic models (`config.py --validate`).

**Timing:** White Rabbit provides sub-nanosecond synchronization across modules. GPS provides absolute time. Both feed into per-packet timestamps (`pkt_tai`, `pkt_nsec`).

**Analysis framework:** Results stored under `analysis/<type>/<run>/<datetime>/` with `summary.json` (parameters, version) and `comments.json`. Web interface (PHP) + Python CLI both write to this hierarchy.
