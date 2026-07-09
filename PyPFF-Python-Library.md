# pypff — Python PFF I/O Library

`pypff` ([panoseti/pypff](https://github.com/panoseti/pypff), submodule `pypff/`) is a high-performance Python package for reading and analyzing [PANOSETI File Format (PFF)](Data-file-format) data files. It's the primary way to load PFF data for analysis outside the live gRPC stream — see [DAQ Data Service](https://github.com/panoseti/panoseti/wiki/gRPC-DAQ-Data-Service) for the real-time equivalent of the same data.

> New to pypff? The [interactive notebook walkthrough](https://github.com/panoseti/pypff/blob/master/example/pypff_io2_demo.ipynb) (`example/pypff_io2_demo.ipynb`) covers streaming, metadata extraction, time navigation, and interactive exploration on live data.

---

## Features

- **Streaming by default**: `iter_batches(size=256)` and `__iter__` yield zero-copy views without materializing the full sequence into RAM — safe for Jupyter and HPC pipelines alike.
- **Distributed chunked reads**: `iter_byte_range(file_idx, byte_start, byte_end)` lets Dask/Nextflow workers parse frame-aligned byte ranges in parallel without coordination.
- **Zero-copy random access**: `seq[i]` returns a strided mmap view; slicing and `read_images(indices)` use a sort + inverse-permutation for disk locality.
- **Single-pass metadata**: `get_metadata_arrays(keys)` and `timestamps_at(indices)` extract header fields in one `np.frombuffer` pass per file via a composite NumPy structured dtype. Supports a virtual `unix_t_ns` key.
- **Nanosecond-precise timestamps**: `timestamps()` returns `int64` ns (no float precision loss); `timestamps(as_datetime=True)` returns a zero-copy `datetime64[ns]` view for matplotlib/pandas.
- **PFF → Zarr v3 conversion**: the `pypff[zarr]` extra converts any `.pffd` run to Zarr v3 stores readable by xarray, dask, numpy, TensorStore, and Julia — lossless, compressed, HPC/ML-ready. See the [PFF to Zarr v3 Specification](https://github.com/panoseti/pypff/blob/main/docs/zarr_v3_spec.md).
- **Bounded resources**: LRU mmap handle cache (default 16 files); `PFFSequence` is a context manager.
- **Multiprocessing-safe**: pickle-compatible — file handles are dropped on serialisation and lazily reopened in workers.
- **Pydantic validation**: strict schema validation for all PFF headers and PANOSETI config files.
- **Run discovery**: `PanosetiRun` lazily scans a `.pffd` directory and exposes typed configs, housekeeping, and data products.

---

## Installation

Uses `uv` for dependency management.

```bash
# User install
pip install pypff
uv add pypff              # into an existing uv environment

# Development install
cd pypff
uv sync                   # core library
uv sync --extra zarr      # + Zarr v3 conversion (zarr-python, xarray, dask)
```

---

## Quick Start

### Run discovery

```python
from pypff import PanosetiRun

run = PanosetiRun("path/to/run_directory.pffd")
run.show()                          # pretty-print structure

print(run.list_products())          # ['dp_img16.bpp_2.module_1', ...]
seq = run.get_product("dp_img16.bpp_2.module_1")

obs_cfg  = run.get_config("obs_config")   # returns Pydantic model
data_cfg = run.get_config("data_config")
hk       = run.get_hk()                   # dict[device, dict[field, np.ndarray]]
```

### Streaming (memory-bounded)

```python
# Iterate frame-by-frame (zero-copy views into mmap)
for img in seq:
    process(img)

# Batch iteration -- never holds more than one batch in RAM
for batch in seq.iter_batches(size=256):
    batch  # shape (256, H, W), dtype matches file

# With timestamps and headers in one pass
for batch, ts in seq.iter_batches(size=256, with_timestamps=True):
    ts  # int64 nanoseconds, shape (256,)

# Distributed byte-range reads (Dask / Nextflow workers)
for batch in seq.iter_byte_range(file_idx=0, byte_start=0, byte_end=size):
    ...
```

### Random access and slicing

```python
img   = seq[42]            # zero-copy view, shape (H, W)
imgs  = seq[0:100:2]       # every other frame, shape (50, H, W)
imgs  = seq.read_images(np.array([5, 0, 3]))   # unsorted -- sorted internally for locality
imgs  = seq.read_images_range(start=0, count=500)
```

### Timestamps — always `int64` nanoseconds

```python
# Full cached array -- int64 ns, no float precision loss
ts = seq.timestamps()                      # np.ndarray[int64]

# Zero-copy datetime64[ns] view for matplotlib / pandas
ts_dt = seq.timestamps(as_datetime=True)   # np.ndarray[datetime64[ns]]

# Indexed subset
ts_sub = seq.timestamps(indices=np.arange(0, len(seq), 100))

# Single frame
t_ns = seq.timestamp_at(42)               # int, nanoseconds

# Batch random access -- vectorized, one np.frombuffer pass per file group.
# Much faster than calling timestamp_at() in a loop.
ts_batch = seq.timestamps_at(np.arange(0, len(seq), 1000))  # np.ndarray[int64]

# Time-based navigation
idx = seq.seek_time(t_ns + 1_000_000_000)  # 1 s later

# Arithmetic rule: subtract epoch in integer space before dividing
rel_s = (ts - ts[0]) / 1e9               # CORRECT -- small values, no precision loss
# ts / 1e9 - t0_s                        # WRONG -- loses ns precision at ~1.7e9 s
```

Float64 has only ~15-16 significant digits; a Unix timestamp in nanoseconds is ~19 digits, so `float(ns) / 1e9` loses nanosecond precision at the point of division — always subtract a reference epoch in integer (`int64`) space first, then divide.

### Metadata extraction (single pass)

```python
# One np.frombuffer call per file regardless of number of keys
meta = seq.get_metadata_arrays(["pkt_num", "tv_sec", "unix_t_ns"])
meta["unix_t_ns"]   # int64 ns, same as timestamps()
meta["pkt_num"]     # int64

# All fields at once
all_meta = seq.get_all_metadata()
```

### Headers and Pydantic validation

```python
# Fast path -- raw dict, no Pydantic overhead
header, img = seq.get_frame(0)
header["pkt_num"]                 # quabo file
header["quabo_0"]["pkt_tai"]      # module file

# Validated path -- full Pydantic model
from pypff.models import ModuleHeader
hdr, img = seq.get_frame_validated(0)
assert isinstance(hdr, ModuleHeader)
```

### Context manager and multiprocessing

```python
# Deterministic handle cleanup
with run.get_product("dp_ph256.bpp_2.module_254") as seq:
    data = seq.read_images_range(0, 1000)

# PFFSequence is pickle-safe -- handles are dropped on serialisation
import concurrent.futures
with concurrent.futures.ProcessPoolExecutor() as ex:
    futures = [ex.submit(lambda s, i: s[i].sum(), seq, i) for i in range(len(seq))]
```

---

## PFF → Zarr v3 Conversion (`pypff[zarr]`)

Converts a `.pffd` observation run to Zarr v3 stores readable by xarray, dask, numpy, TensorStore, Julia, and Rust. Full store layout: [PFF to Zarr v3 Specification](https://github.com/panoseti/pypff/blob/dev/docs/zarr_v3_spec.md).

### Write

```python
from pypff.io2 import PanosetiRun
from pypff.zarr import convert_run

run = PanosetiRun("path/to/obs.pffd")
stores = convert_run(run, "output/L0_zarr")
# → one .zarr per (data_product, module)
# → one .panoseti-meta/ sidecar bundle (configs, logs, hk.pff)
```

Or via the CLI:
```bash
uv run pypff zarr path/to/obs.pffd output/L0_zarr
```

### Read

```python
from pypff.zarr import PanosetiZarrRun
import xarray as xr

# High-level wrapper (mirrors PanosetiRun)
zrun = PanosetiZarrRun("output/L0_zarr")
store = zrun.get_product("dp_ph256.bpp_2.module_254")
ts    = store.timestamps()           # int64 ns array
ds    = store.to_dataset()           # xarray.Dataset
cfgs  = zrun.configs                 # parsed run configs

# Or open directly with xarray -- all arrays visible as variables
ds = xr.open_zarr(str(stores[0]), consolidated=False)
# ds.images      (T, H, W)   int16 / uint16
# ds.unix_t_ns   (T,)        int64  -- nanosecond timestamps
# ds.pkt_num     (T,)        uint32 ─┐ per-frame header fields
# ds.pkt_nsec    (T,)        uint32  │ (single-level: ph256)
# ds.quabo_num   (T,)        uint8  ─┘
# ds.quabo_0_pkt_num  (T,)   uint32 ─┐ module-level headers
# …                                  ─┘ (img16, ph1024)
```

### Zarr store layout

All arrays live at the **root** of each store (no sub-groups), so `xr.open_zarr(store)` surfaces every variable — images, timestamps, and all header fields — as a single Dataset aligned on the shared `time` dimension. Logical grouping of headers is expressed via `header_fields` and `quabo_fields` root attributes.

Key design decisions (see the [full spec](https://github.com/panoseti/pypff/blob/main/docs/zarr_v3_spec.md) for rationale):
- **Flat root layout** — sub-groups are invisible to `xr.open_zarr` without an explicit `group=`, so the hierarchical layout was rejected.
- **Module-level header naming**: `quabo_0.pkt_num` → `quabo_0_pkt_num` (dots replaced by underscores) for xarray compatibility.
- **No consolidated metadata** — `zarr.consolidate_metadata()` isn't called by default (non-spec for Zarr v3, emits a warning); use `xr.open_zarr(store, consolidated=False)`.
- **Sidecar bundle** — `convert_run` writes a sibling `<run>.panoseti-meta/` directory with all non-PFF ancillary files (configs/, logs/, hk.pff, sentinels/). Run configs are also embedded in each store's root attrs under `run_configs`.

---

## Architecture

### Two-layer I/O design

- **Legacy layer** (`src/pypff/io.py`): original byte-offset based reader using hardcoded byte positions (`loc_arr`) to extract metadata from fixed-format PFF JSON headers. Exposes `datapff`, `hkpff`, `qconfig`. Kept for backward compatibility.
- **Modern layer** (`src/pypff/io2.py`): `PFFSequence` and `PanosetiRun` — the primary API described above.

### Models (`src/pypff/models.py`)

Pydantic v2 models validate all PFF headers and PANOSETI config JSON files. `BaseStrictModel` (`extra='forbid'`) is the base for all models, to catch config key typos. Key models: `PFFHeader`, `QuaboHeader`, `ModuleHeader`, `FrameConfig`.

### Pixel maps

`src/pypff/pixelmap.py` and four `pixelmap_*.py` files provide MAROC↔physical pixel coordinate conversions for BGA and QFP package variants — static lookup tables.

### CLI (`src/pypff/cli.py`, `src/pypff/_cli/`)

Built with Typer; entry point is `pypff`. The `test` subcommand delegates to `pytest` via `subprocess`; the `zarr` subcommand wraps `convert_run`.

---

## Testing

```bash
uv run pypff test all            # full suite (unit + logic + legacy)
uv run pypff test unit           # Tier 1 unit tests only
uv run pypff test logic          # Tier 2 logic/IO tests only
uv run pypff test legacy         # legacy integration tests only
uv run pypff test all --lint     # also run Ruff + MyPy
uv run pypff test all --cov      # with coverage reporting
```

Run a single test file directly:
```bash
uv run pytest src/ci/tier1_unit/test_utils.py
uv run pytest src/ci/tier2_logic/test_io.py::test_name
```

Lint manually:
```bash
uv run ruff check .
uv run mypy src
```

### Test tiers

| Tier | Path | What it covers |
|---|---|---|
| 1 — unit | `src/ci/tier1_unit/` | Models, utils — fast, no file I/O |
| 2 — logic | `src/ci/tier2_logic/` | IO correctness, slicing, timestamps, concurrency |
| legacy | `src/ci/legacy_tests/` | Original test suite against sample `.pff` files |

Key Tier 2 files: `test_io2_streaming.py` (`iter_batches`, `iter_byte_range`, `timestamps_at`, LRU, context manager), `test_io2_new_features.py` (slicing, multiprocessing, `seek_time`), `test_io2_vectorization.py` (module-header metadata, housekeeping parsing), `test_io2_comprehensive.py` (end-to-end against real example data), `test_io_comparison.py` (`io.py` vs `io2.py` parity).

Test data for legacy tests lives alongside the tests in `src/ci/legacy_tests/{hk-data,sci-data,config-data}/`.

### Dockerized CI

```bash
docker build -t pypff-ci -f src/ci/Dockerfile.ci .
```

---

## Key Conventions

- `ruff` is the linter/formatter; `mypy` runs in strict mode with the Pydantic plugin.
- Line length limit is 100 (ruff), but `E501` is ignored so mypy drives strictness.
- `orjson` (not `json`) is used for all JSON parsing in the hot path — faster, and handles bytes directly.
- Data product names follow `dp_<type>.bpp_<bits>.module_<id>`, e.g. `dp_img16.bpp_2.module_1`.
