<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/logo-dark.svg">
    <img src="assets/logo.svg" width="224" height="189" alt="S2-GRiTS — an orange orbit around three native-resolution grids">
  </picture>
</p>
<p align="center">
  <strong>Build a local Sentinel-2 L2A data cube.</strong><br>
  <em>Track change on each band’s native grid.</em>
</p>
<p align="center"><strong>English</strong> | <a href="README.zh-CN.md">简体中文</a></p>
<p align="center">
  <a href="pyproject.toml"><img src="https://img.shields.io/badge/Python-3.12-3776AB?logo=python&amp;logoColor=white" alt="Python 3.12"></a>
  <a href="#quick-start"><img src="https://img.shields.io/badge/CLI-s2grits-FE7402" alt="s2grits CLI"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-GRiTS%20NC%201.0-226476" alt="GRiTS Noncommercial Software License 1.0"></a>
</p>
<p align="center">
  <a href="#native-grids-and-storage"><img src="https://img.shields.io/badge/Sentinel--2-L2A-042566" alt="Sentinel-2 L2A"></a>
  <a href="#native-grids-and-storage"><img src="https://img.shields.io/badge/Zarr-v3-117971" alt="Zarr v3"></a>
  <a href="#native-grids-and-storage"><img src="https://img.shields.io/badge/Parquet-6B51A3" alt="Parquet"></a>
</p>
<p align="center">
  <a href="#shenzhen-bay-through-sentinel-2">Shenzhen Bay</a> · <a href="#surface-change-at-hong-kong-international-airport">Hong Kong airport</a><br>
  <a href="#quick-start">Quick start</a> · <a href="#read-one-scene">Read</a> · <a href="#from-one-scene-to-a-time-series">Series</a> · <a href="#native-grids-and-storage">Grids</a> · <a href="#quality-control-and-updates">Quality</a>
</p>

---

🛰️ **[S2-GRiTS](https://github.com/ottoKae/S2-GRiTS)** is part of [GRiTS Data Cubes](https://github.com/ottoKae/GRiTS_Data_Cubes_Agent). Get Sentinel-2 Collection 1 surface reflectance from [Element 84 Earth Search](https://earth-search.aws.element84.com/v1/collections/sentinel-2-c1-l2a) without signing in.

🌍 Filter by MGRS tile, date and scene cloud cover. Resume interrupted downloads and reuse cached files.<br>
📦 Store native 10, 20 and 60 m data in Zarr v3. Index grids and sources in Parquet.<br>
📈 Read the same window across scenes and filter pixels with the Scene Classification Layer (SCL).<br>
🤖 Ask a terminal-enabled [AI agent](#quick-start) to check the selection and output paths before downloading.

## Shenzhen Bay through Sentinel-2

Which months have imagery for Shenzhen Bay? From December 2017 to December 2026, Earth Search lists **550 scenes** that intersect the area shown, spanning **547 distinct UTC dates** in **94 months**.

<p align="center">
  <a href="assets/shenzhen-bay-s2.png">
    <picture>
      <source media="(max-width: 600px)" srcset="assets/shenzhen-bay-s2-mobile.png">
      <img src="assets/shenzhen-bay-s2.png" width="100%" alt="False-colour views of the same area in Shenzhen Bay in December 2017, 2020, 2022 and 2025. Monthly catalogue coverage below totals 218 S2A, 261 S2B and 71 S2C scenes.">
    </picture>
  </a>
</p>

The four December views use a fixed stretch for near-infrared, red and green. Vegetation appears red. Compare the same window in [LandSat-GRiTS](https://github.com/ottoKae/LandSat-GRiTS#shenzhen-bay-through-landsat). Its 8 December 2025 image precedes the last Sentinel-2 view by one day.

Each row represents a satellite and each cell a month. Cyan marks at least one intersecting scene. Orange highlights the four months shown above. Dark cells have no match. **A listed scene may be cloudy or cover only part of the window.**

<details>
<summary>Scene IDs, fixed stretch and how to check the catalogue</summary>

- **Window**　On tile `49QHE` (EPSG:32649), [read the 10 m group](#read-one-scene) with `window=(0, 0, 1536, 1536)` in zero-based row, column, height and width order. The 15.36 km square runs from `(799980, 2500020)` at the upper left to `(815340, 2484660)` at the lower right, in metres. Grid north is up.
- **Selection**　The four views come from a local cube. In each matching 20 m window `(0, 0, 768, 768)`, more than 99.8% of the 589,824 pixels fall in SCL classes 4, 5 or 6. The table counts these pixels. SCL guides scene selection. Only pixels with source nodata in any of the three bands take the background colour.
- **Display**　Use each asset’s `scale` and `offset` to convert the stored values to surface reflectance `ρ`. Assign B08, B04 and B03 to red, green and blue. Use ranges `[0.008, 0.400]`, `[0.016, 0.260]` and `[0.022, 0.230]` respectively, with `clip((ρ − min) / (max − min), 0, 1) ^ 0.82` for every scene. Tides, atmospheric conditions and sensor differences affect the colours. Use the cross-sensor comparison for visual interpretation only.

| Earth Search item ID | SCL 4–6 |
| --- | ---: |
| `S2A_T49QHE_20171201T031127_L2A` | 589,768 |
| `S2A_T49QHE_20201205T030109_L2A` | 589,717 |
| `S2B_T49QHE_20221230T031052_L2A` | 589,744 |
| `S2C_T49QHE_20251209T030126_L2A` | 589,216 |

**Check the monthly grid using metadata alone.** Send `POST /search` to the [Earth Search STAC API](https://earth-search.aws.element84.com/v1) with collection `sentinel-2-c1-l2a`, `datetime` set to `2015-01-01T00:00:00Z/2026-12-28T06:30:00Z` and `query` set to `{"grid:code":{"eq":"MGRS-49QHE"}}`. Transform the four corners above to WGS84 longitude and latitude, close the polygon and pass it as `intersects`. Leave cloud cover unfiltered. Follow all `next` links, deduplicate by item ID and group by satellite and UTC month.

The full tile returned 1,115 scenes. Of these, 550 intersected the window, with dates from 2017-12-01 to 2026-12-26. The monthly grid reflects this online catalogue snapshot. Counts may change as the catalogue is updated.

Contains modified Copernicus Sentinel data 2017–2026.

</details>

## Surface change at Hong Kong International Airport

How did near-infrared reflectance change as water gave way to land? In the white square north of the airport, the median rose from **6.32%** in March 2018 to **31.42%** in February 2021, then fell to **21.45%** in January 2026.

<p align="center">
  <a href="assets/hong-kong-s2.png">
    <picture>
      <source media="(max-width: 600px)" srcset="assets/hong-kong-s2-mobile.png">
      <img src="assets/hong-kong-s2.png" width="100%" alt="Three true-colour views north of Hong Kong International Airport in 2018, 2021 and 2026. The white square marks the area used for 63 near-infrared observations. The strip shows coverage by month.">
    </picture>
  </a>
</p>

All three true-colour views use the same stretch. A, B and C mark the same-day B08 medians inside the square. Each cell in the strip represents one month. Of 78 archived scenes, **63** passed and **15** had too few usable pixels. Another **25** months had no local scene. Lines join only adjacent months with retained observations. Gaps are left open.

<details>
<summary>Sample window, per-scene calibration and screening</summary>

- **Coverage**　The local Greater Bay Area archive contains 78 scenes from `sentinel-2-c1-l2a` tile `49QGE` between 2017-12-01 and 2026-06-22 UTC. It retains at most one scene per month over 103 calendar months. The sole 2022 scene is from December 25. Each point represents one overpass. The archive cannot establish the full revisit rate or the exact date of a change.
- **Catalogue check**　On 2026-12-28, [Earth Search](https://earth-search.aws.element84.com/v1/collections/sentinel-2-c1-l2a) returned 506 scenes across 89 months for the same 400 × 400 m square, tile and period, with no cloud filter. Of the 25 months absent from the local archive, 11 had catalogue entries and 14 had none. Only locally measured observations that passed screening appear on the curve.
- **Windows**　On the native 10 m grid (EPSG:32649), use zero-based `(row, column, height, width)` windows `(2532, 9512, 630, 1062)` for the maps and `(2750, 10020, 40, 40)` for the sample. The centre is near 113.91578°E, 22.33055°N. Grid north is up.
- **Calibration and display**　Exclude source nodata. For each scene and asset, read `raster:bands[0]` from `source_assets_json` in the 10 m catalog row. Compute reflectance as `ρ = DN × scale + offset`. Only the B04/B03/B02 display uses `clip((ρ − 0.015) / 0.25, 0, 1) ^ 0.72`. B08 statistics retain the full calibrated range, including negative values.
- **Screening**　Match the separate SCL archive by collection, tile and `item_id` in `quality_links.parquet`. Check alignment and read the 20 m window `(1375, 5010, 20, 20)`. Repeat each class across its 2 × 2 block of 10 m pixels. This example keeps covered B08 pixels with SCL 4, 5 or 6, including water. Plot median reflectance × 100% only if at least 1,280 of 1,600 pixels pass.
- **Scene lookup**　A, B and C are `S2A_T49QGE_20180321T030131_L2A`, `S2A_T49QGE_20210223T031123_L2A` and `S2C_T49QGE_20260108T030118_L2A`, with 1,600, 1,600 and 1,584 usable pixels. Only static figures are included. Exact reproduction of the full series requires the same scene selection and quality layers.

Contains modified Copernicus Sentinel data 2017–2026.

</details>

## Quick Start

**1. Install and check the job.** From the repository root, create a **Python 3.12** environment with `python -m venv .venv`. Activate it with `.\.venv\Scripts\Activate.ps1` in PowerShell or `source .venv/bin/activate` in Bash.

```sh
python -m pip install -e .
s2grits doctor --config config/ecuador_17mpu_native_test.yaml
```

Look for `Doctor: OK`. This local check validates the configuration, creates directories and tests write access. The [Ecuador example](config/ecuador_17mpu_native_test.yaml) selects at most one scene on tile `17MPU` on 22 July 2024 UTC with up to 20% scene cloud cover.

<details>
<summary>Conda, connectivity and an optional AI agent</summary>

For Conda, use `conda env create -f environment.yml` and `conda activate py312_s2grits` before the two commands above. Add `--network` to `doctor` to check Earth Search connectivity without searching for scenes or downloading imagery.

In Codex, open the checkout and invoke the [download skill](.agents/skills/s2-grits-download/SKILL.md) with `$s2-grits-download`. Try this prompt after installation.

> Run doctor offline with `config/ecuador_17mpu_native_test.yaml`. Report the date, cloud threshold, maximum scene count, bands and output path for 17MPU. Do not access the network or download imagery.

</details>

**2. Download one full tile.** Allow space for cached TIFFs and Zarr arrays for 12 spectral bands, SCL and cloud probability. The command below downloads real data. The cloud threshold filters whole scenes. Pixel masking and monthly compositing are off.

```sh
s2grits process_scenes --config config/ecuador_17mpu_native_test.yaml
```

Check for exit code `0` and `audit_report.ok` set to `true`. Under `results.17MPU`, confirm one scene was written or reused. If `items_found` is zero, check the date and cloud limit.

Find `catalog.parquet` and the `17MPU/` tile in `outputs/ecuador_17mpu_native_test/`. The two figures above use separate archives.

## Reading the Data Cube

### Read one scene

Run the Python snippets in order from the repository root. Select a scene by `item_id`. The 10 m window uses zero-based `(row, column, height, width)`.

```python
from pathlib import Path
from s2grits.reader import list_scenes, read_scene

tile = Path("outputs/ecuador_17mpu_native_test/17MPU")
store = (tile / "scenes_L2A_native/zarr"
         / f"s2grits_scenes_{tile.name}_L2A_native.zarr")
scenes = list_scenes(store)
window = (5400, 5400, 64, 64)
item = scenes[0]["item_id"]
patch = read_scene(store, "10m", item_id=item,
                   variables=["nir_broad"], window=window)
nir = patch["data"]["nir_broad"]
covered = patch["valid"]["nir_broad"]
print(item, nir.shape, int(covered.sum()))
```

The output shows the item ID, shape `(64, 64)` and the count of B08 pixels with source coverage. Cloudy pixels can still count. The stored values are digital numbers (DN).

### From one scene to a time series

Keep the window fixed and compare observations from one relative orbit. List the available orbits and their scene counts first.

```python
from s2grits.reader import list_tracks

for track in list_tracks(store):
    orbit = track["relative_orbit"]
    count = len(track["item_ids"])
    print(orbit, count)
```

**The test job gives one observation.** To build a longer series, copy the [annual template](config/ecuador_17mpu_native_2024.yaml) into `config/local/`.

1. Set `roi.manual_mgrs_tiles`, `time.start_date`, `time.end_date` and a new `output.base_dir` relative to the working directory.
2. Set a small `runtime.max_scenes_per_tile` for the first run. The annual template has no cap.
3. Run `doctor` and `process_scenes` with the new config path. Update `tile` and rerun the Python snippets above.

<details>
<summary>Extract a B08 time series with SCL screening</summary>

Continue in the same session with B08 and SCL in **one store**. This example selects the first scene’s relative orbit. Choose another known orbit from the list if needed. For older scenes with unknown orbits, select each item by ID. A [separate SCL store](#optional-scl-companion) needs its own index.

The example checks grid alignment, maps each 20 m class to its 2 × 2 block of 10 m pixels and keeps SCL 4, 5 or 6 (including water). It applies each scene’s B08 scale and offset. If either is missing, check that asset’s metadata before continuing.

```python
import json
from datetime import datetime

import numpy as np
import pyarrow.parquet as pq
from affine import Affine

orbit = scenes[0]["relative_orbit"]
if orbit is None:
    raise ValueError("Choose a known relative orbit from list_tracks(store).")
if any(n % 2 for n in window):
    raise ValueError("Choose even offsets and sizes on the 10 m grid.")
half = tuple(n // 2 for n in window)

def measure(scene):
    key = scene["item_id"]
    p = read_scene(store, "10m", item_id=key,
                   variables=["nir_broad"], window=window)
    q = read_scene(store, "20m", item_id=key,
                   variables=["scl"], window=half)
    grid = Affine(*p["transform"]) * Affine.scale(2)
    if p["crs"] != q["crs"] or not grid.almost_equals(Affine(*q["transform"])):
        raise ValueError(f"Misaligned SCL grid for {key}")
    scl = q["data"]["scl"].repeat(2, axis=0).repeat(2, axis=1)
    keep = p["valid"]["nir_broad"] & np.isin(scl, [4, 5, 6])
    median = np.nan
    if keep.mean() >= 0.80:
        row, = pq.read_table(
            tile / "catalog.parquet", columns=["source_assets_json"],
            filters=[("item_id", "=", key), ("zarr_group", "=", "10m")],
        ).to_pylist()
        band = json.loads(row["source_assets_json"])["nir"]["raster:bands"][0]
        dn = p["data"]["nir_broad"][keep].astype(float)
        median = float(np.median(dn * band["scale"] + band["offset"]))
    return scene["datetime"], key, int(keep.sum()), median

track = list_scenes(store, relative_orbit=orbit)
track.sort(key=lambda s: (datetime.fromisoformat(s["datetime"]), s["item_id"]))
series = [measure(scene) for scene in track]
for record in series:
    print(*record)
```

Each row gives acquisition time, item ID, retained pixel count and median reflectance as a fraction (`0.30` means 30%). With fewer than 80% of pixels retained, the value is `NaN`. These classes and the cutoff are example choices. The series keeps same-time products separate and leaves gaps unfilled. See [xarray and quality flags](docs/WORKFLOWS.md#reading-native-groups-with-xarray).

</details>

## Native Grids and Storage

From top to bottom, the logo shows one 60 × 60 m patch as 1, 3 × 3 and 6 × 6 pixels. Each selected group stores `(time, y, x)` in Zarr v3 on its native grid.

| Grid | Bands | Variables |
| --- | --- | --- |
| 10 m | B02, B03, B04, B08 | `blue`, `green`, `red`, `nir_broad` |
| 20 m | B05, B06, B07 | `red_edge_1`, `red_edge_2`, `red_edge_3` |
| 20 m | B8A, B11, B12 | `nir_narrow`, `swir_1`, `swir_2` |
| 20 m | SCL, cloud probability | `scl`, `cloud_probability` |
| 60 m | B01, B09 | `coastal`, `water_vapor` |

Use Earth Search asset keys in YAML. For example, `nir` selects B08 and `nir08` selects B8A. The dataset and tile `catalog.parquet` files index scenes by grid. Count unique combinations of collection, tile and `item_id` to avoid counting one scene several times.

<details>
<summary>Directory layout, chunks and source metadata</summary>

```text
dataset/
  catalog.parquet
  TILE/
    catalog.parquet
    scenes_L2A_native/zarr/s2grits_scenes_TILE_L2A_native.zarr/
      s2grits_resume_state.json
      10m/...
      20m/...
      60m/...
  provenance/...
```

Only requested groups are written. New arrays use lossless Blosc/Zstd level 5, byte shuffle and typically `(1, 512, 512)` chunks. Each variable records `source_band` and `source_asset`. Check `source_assets_json` in the schema v7 catalog for per-scene calibration and nodata. The optional `provenance/` directory holds processing records.

[Storage and S1 alignment](docs/WORKFLOWS.md#storage-and-s1-alignment) · [Native implementation](docs/NATIVE_IMPLEMENTATION.md)

</details>

## Quality Control and Updates

### Optional SCL companion

For a new cube, include `scl` in [the band list](config/tessera10_scl_native.example.yaml). Ordinary resume keeps the original band set. For an existing spectral cube, use a [separate quality store](docs/WORKFLOWS.md#adding-scl-to-an-existing-cube). Pair scenes by collection, tile and `item_id` through `quality_links.parquet`. Never copy time indices between stores. Treat missing quality as unknown.

### Processing records, append and replacement

- **Append** with `output.existing_item: skip`. With [provenance enabled](config/provenance_native.example.yaml), retain `dataset_id` and start a new `run_id`.
- **Resume** the same interrupted job. Keep its configuration, code, environment and run ID. Preserve pending writes and `s2grits_resume_state.json`. Read between batches.
- **Back up before replacing a scene.** `overwrite` changes pixels without making a backup. Review [recovery and SCL rebinding](docs/WORKFLOWS.md#updating-a-cube) before modifying an archive.

## Documentation

- [Reading, SCL and updates](docs/WORKFLOWS.md) · [Storage internals](docs/NATIVE_IMPLEMENTATION.md) · [Contributing and tests](CONTRIBUTING.md)
- In Chinese · [Scene reading](docs/SINGLE_SCENE_READING_ZH.md) · [SCL](docs/SCL_USAGE_ZH.md) · [Provenance](docs/PROVENANCE_PRODUCTION_ZH.md) · [Compression](docs/LOSSLESS_COMPRESSION_ZH.md) · [MGRS grids](docs/GLOBAL_MGRS_GRID_10M_ZH.md)

## License

Copyright 2026 ottoKae.

**[GRiTS Noncommercial Software License 1.0](LICENSE)**　Starting with `0.2.1`, project-owned code is free for noncommercial research, teaching and personal projects. **Commercial use and paid delivery are prohibited**, including paid client work by universities, internal business use and paid APIs. Earlier versions and third-party materials retain their original terms. [Examples](LICENSE-COMMERCIAL.md)

Satellite data and dependencies have separate terms.
