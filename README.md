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
  <a href="#install-and-run"><img src="https://img.shields.io/badge/CLI-s2grits-FE7402" alt="s2grits CLI"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-PolyForm%20NC-27864B" alt="PolyForm Noncommercial 1.0.0"></a>
</p>
<p align="center">
  <a href="#native-grid-legend"><img src="https://img.shields.io/badge/Sentinel--2-L2A-042566" alt="Sentinel-2 L2A"></a>
  <a href="#native-bands-and-storage"><img src="https://img.shields.io/badge/Zarr-v3-117971" alt="Zarr v3"></a>
  <a href="#native-bands-and-storage"><img src="https://img.shields.io/badge/Parquet-6B51A3" alt="Parquet"></a>
</p>
<p align="center">
  <a href="#surface-change-at-hong-kong-international-airport">Hong Kong airport</a> · <a href="#shenzhen-bay-through-sentinel-2">Shenzhen Bay</a><br>
  <a href="#install-and-run">Quick start</a> · <a href="#read-one-scene">Read</a> · <a href="#native-grid-legend">Grids</a> · <a href="#optional-scl-companion">Quality</a>
</p>

---

🛰️ **[S2-GRiTS](https://github.com/ottoKae/S2-GRiTS)** is part of [GRiTS Data Cubes](https://github.com/ottoKae#-grits-data-cubes). Get Sentinel-2 Collection 1 surface reflectance from [Element 84 Earth Search](https://earth-search.aws.element84.com/v1/collections/sentinel-2-c1-l2a) without signing in.

🌍 Filter by MGRS tile, date and scene cloud cover. Resume interrupted downloads and reuse cached files.<br>
📦 Store native 10, 20 and 60 m data in Zarr v3. Index grids and sources in Parquet.<br>
📈 Read the same window across scenes and filter pixels with the Scene Classification Layer (SCL).<br>
🤖 Ask a terminal-enabled [AI agent](#use-a-coding-agent) to check the selection and output paths before downloading.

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

## Install and run

S2-GRiTS 0.2.0 requires **Python 3.12** (`>=3.12,<3.13`). From the repository root, create the environment, activate it for your shell and install the package.

```sh
python -m venv .venv
# PowerShell  .\.venv\Scripts\Activate.ps1
# Bash        source .venv/bin/activate
python -m pip install -e .
```

Alternatively, run `conda env create -f environment.yml`, `conda activate py312_s2grits` and `python -m pip install -e .`.

### Check a one-scene job

Try the [Ecuador example](config/ecuador_17mpu_native_test.yaml). It selects at most one scene on tile `17MPU` for 2024-07-22 UTC with at most 20% scene cloud cover. It requests 12 spectral bands, SCL and cloud probability. This exercises the workflow in one scene. The Hong Kong archive is separate.

```sh
s2grits doctor --config config/ecuador_17mpu_native_test.yaml
```

Look for `Doctor: OK`. The check validates the configuration, creates directories and tests write access. Add `--network` to check Earth Search connectivity. Neither check searches for scenes or downloads imagery.

### Download and check the result

**The next command downloads real data.** Allow disk space for cached files and Zarr arrays for all 14 full-tile assets. The cloud threshold filters scene metadata. This job applies no pixel cloud mask or monthly compositing.

```sh
s2grits process_scenes --config config/ecuador_17mpu_native_test.yaml
```

Check for exit code `0` and `audit_report.ok` set to `true` in the JSON result. Inspect `status`, `items_found`, `written`, `skipped` and `failed` under `results.17MPU`. Continue only after writing or reusing one scene. If a successful search finds no eligible scene, check the date and cloud filter first.

The job writes `catalog.parquet` and the tile directory under `outputs/ecuador_17mpu_native_test/`. For other areas, copy the template into `config/local/`, change the tile, dates and `output.base_dir`, and update both commands and the read path. Relative output roots resolve from the working directory.

## Read one scene

Run from the repository root. Select a committed scene by `item_id` and read a 64 × 64 window of native pixels. The first output line shows the item ID, shape `(64, 64)` and number of covered B08 pixels.

```python
from pathlib import Path
import numpy as np
from s2grits.reader import list_scenes, read_scene

root = Path("outputs/ecuador_17mpu_native_test")
store = (root / "17MPU/scenes_L2A_native/zarr"
         / "s2grits_scenes_17MPU_L2A_native.zarr")
scenes = list_scenes(store)
if len(scenes) != 1:
    raise ValueError("Expected one committed scene. Check the selection and output root.")
item = scenes[0]["item_id"]
patch = read_scene(store, "10m", item_id=item, variables=["red", "nir_broad"],
                   window=(5400, 5400, 64, 64))
nir = patch["data"]["nir_broad"]
covered = patch["valid"]["nir_broad"]
print(item, nir.shape, int(covered.sum()))
```

The zero-based `window` is `(row, column, height, width)` in the selected native group. The values in `nir` require per-scene calibration for reflectance. The `covered` mask indicates source coverage only. In the same session, read the matching 20 m SCL window and count pixels passing the Hong Kong class filter alongside the total.

```python
quality = read_scene(store, "20m", item_id=item, variables=["scl"],
                     window=(2700, 2700, 32, 32))
scl = quality["data"]["scl"].repeat(2, axis=0).repeat(2, axis=1)
keep = covered & np.isin(scl, [4, 5, 6])
print(int(keep.sum()), keep.size)
```

These windows share a footprint and scene in one store. Each 20 m class covers 2 × 2 aligned 10 m pixels. A [separate quality archive](#optional-scl-companion) requires matching by scene identity.

Use the same scene’s `nir` calibration to calculate B08 reflectance. As in the Hong Kong example, leave a gap when fewer than 80% of pixels pass. If calibration metadata is missing, check the source asset before proceeding. Avoid borrowing another scene’s calibration.

```python
import json
import pyarrow.parquet as pq

row, = pq.read_table(
    root / "17MPU/catalog.parquet", columns=["source_assets_json"],
    filters=[("item_id", "=", item), ("zarr_group", "=", "10m")],
).to_pylist()
meta = json.loads(row["source_assets_json"])["nir"]["raster:bands"][0]
if keep.mean() >= 0.80:
    rho = nir[keep].astype(float) * meta["scale"] + meta["offset"]
    print(f"B08 median {np.median(rho):.2%}")
else:
    print("B08 coverage below 80%")
```

<details>
<summary>Multiple tracks, cloud probability and xarray</summary>

For a larger store, inspect `s2grits.reader.list_tracks(store)`, filter with `list_scenes(store, relative_orbit=...)` and choose an exact `item_id`. Select by item ID for older records with unknown orbits. The reader leaves gaps untouched across dates and tracks. See [single-scene reading (Chinese)](docs/SINGLE_SCENE_READING_ZH.md).

A cloud probability of 0% can be valid. The reader uses same-scene SCL to identify coverage where possible. Without SCL, if the source declares `nodata=0`, it conservatively excludes zeros and flags the ambiguity in `band_metadata`.

With a separately installed Zarr v3-compatible xarray, open each group independently in the same session. Reuse this index only within the same store.

```python
import xarray as xr

options = dict(consolidated=False, mask_and_scale=False,
               use_zarr_fill_value_as_mask=False)
index = scenes[0]["time_index"]
with xr.open_zarr(store, group="10m", **options) as ds:
    rgb = ds[["red", "green", "blue"]].isel(
        time=index, y=slice(5400, 5464), x=slice(5400, 5464)
    ).load()
with xr.open_zarr(store, group="20m", **options) as ds:
    classes = ds["scl"].isel(
        time=index, y=slice(2700, 2732), x=slice(2700, 2732)
    ).load()
```

</details>

## Use a coding agent

After installation, open this checkout in a terminal-enabled agent. In Codex, use `$s2-grits-download` to invoke the [download skill](.agents/skills/s2-grits-download/SKILL.md). Start with a local check.

> Run doctor offline with `config/ecuador_17mpu_native_test.yaml`. Report the date, cloud threshold, maximum scene count, bands and output path for 17MPU. Do not access the network or download imagery.

## Native grid legend

Each layer of the logo covers the same 60 × 60 m patch. From top to bottom it contains a single pixel, 3 × 3 pixels or 6 × 6 pixels. S2-GRiTS writes only the requested assets from [Element 84 Earth Search Collection 1 L2A](https://earth-search.aws.element84.com/v1/collections/sentinel-2-c1-l2a).

| Logo layer | Native group | Sentinel-2 bands or quality layers | Zarr variables |
| --- | --- | --- | --- |
| Top · light blue | `60m` | B01 (coastal aerosol), B09 (water-vapour absorption) | `coastal`, `water_vapor` |
| Middle · medium blue | `20m` | B05, B06, B07, B8A, B11, B12 | `red_edge_1`, `red_edge_2`, `red_edge_3`, `nir_narrow`, `swir_1`, `swir_2` |
| Middle · medium blue | `20m` | Optional scene classification (SCL) and cloud probability | `scl`, `cloud_probability` |
| Bottom · deep blue | `10m` | B02, B03, B04, B08 | `blue`, `green`, `red`, `nir_broad` |

## Native bands and storage

Configuration uses Earth Search asset keys. Each Zarr variable retains its
`source_band` and `source_asset`. Arrays use `(time, y, x)` on each group's
native grid. Ingestion copies stored source values directly. For quantitative analysis, check
the scale, offset and nodata in each scene’s catalog entry. Resampling, harmonization and
applying scale and offset are left to downstream processing. Consult each
archive's processing records to establish which upstream transformations it received.

The canonical Parquet catalog identifies each native grid using schema v7.
[GRiTS-Resolver 0.4.0rc1](https://github.com/ottoKae/GRiTS-Resolver) reads these
groups alongside S1-GRiTS 4.0.0 catalogs. It maps selected scenes to an explicit
S1 10/30 m target and supports UTC or same-month matching. Source grids stay native.
[Alignment guide](https://github.com/ottoKae/GRiTS-Resolver/blob/main/docs/S1_S2_ALIGNMENT_ZH.md).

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

Only requested groups are written. The provenance directory is optional.
New arrays use Zarr v3, Blosc/Zstd level 5, byte shuffle and nominal
`(1,512,512)` chunks. Compression is lossless. Existing arrays retain their
recorded codec on resume. Editing metadata alone cannot recompress them.
Logs and cache default to `../logs` and `../_cache`, resolved relative to
`output.base_dir`. Native downloading may use temporary TIFFs before writing
Zarr, even with `formats.cog: false`.

## Optional SCL companion

SCL (Scene Classification Layer) records a categorical quality code for each pixel. Use it separately from reflectance and cloud probability. Avoid using SCL as land-cover ground truth.
For a new archive, request `scl` in `assets.bands`. See the
[ten-band plus SCL example](config/tessera10_scl_native.example.yaml).

For an existing spectral archive, store SCL in an **independent quality Zarr** as
`20m/scl(time,y,x)`, native 20 m, `uint8`, categories 0–11. Do not add bands to
an existing spectral store using ordinary resume.

1. Prepare a frozen scene manifest and source-asset manifest matching the existing
   archive. Fill the paths and digests in the
   [quality job template](config/quality_companion.example.yaml). Manifest
   creation is manual. Replace all placeholder digests before use.
2. Use Python **3.12.13** and install the [locked dependencies](config/quality_environment.lock.json) with
   `python -m pip install -r config/requirements-quality.txt -e ".[dev]"`.
3. Save the [pipeline template](config/pipeline_scl.example.yaml) as `config/local/pipeline_scl.yaml`. Set the archive root and the path to your completed SCL job configuration.

```yaml
workflow: pipeline
spectral:
  root: ./S2-native
  job_config: null
companions:
  scl:
    enabled: true
    job_config: ./scl_companion.yaml
```

```sh
s2grits process_pipeline --config config/local/pipeline_scl.yaml --dry-run
s2grits process_pipeline --config config/local/pipeline_scl.yaml --max-new-scenes 8
```

Set `enabled: false` to skip companion production without deleting data.
Parent and companion job paths are resolved relative to their respective YAML
files. Dry-run checks identities and configuration without testing live HTTPS transport.
The second command performs real downloads. With unchanged bindings, reruns skip
accepted scenes. `partial` means that the frozen selection is not yet complete.
For a new spectral archive, first run with the companion disabled, freeze the
completed selection, then enable the companion with `spectral.job_config: null`.

Each SCL scene is reread from disk and compared against **every source pixel**
before acceptance and release of that job's TIFF cache. The stable delivery
includes quality Zarr, catalogs, `quality_links.parquet` and `companion.json`.
Pairing uses collection, tile and item identity, with separate indices for
10 m spectra, 20 m spectra and SCL. SCL must match the spectral **20 m** grid.

Treat an absent quality record as unknown. SCL `0`
remains raw nodata. Cloud categories retain their original values. A validity
mask indicates coverage only. Apply the chosen quality
policy before downstream aggregation. Downloading SCL does not automatically
produce clear monthly inputs. See the [detailed Chinese guide](docs/SCL_USAGE_ZH.md).

## Processing records, append and replacement

Enable `metadata.provenance.enabled` using the
[native provenance example](config/provenance_native.example.yaml). Records in
`provenance/` associate outputs with source metadata, source checksums, actual
numeric operations, code digests, grid/time indices and write generations.
STAC declarations, observed source-file properties and executed operations are
recorded separately. Missing historical evidence remains unknown.

The workflow with provenance enabled supports native grouped Zarr, local source
caching and serial scene processing. Disable monthly compositing, cloud masking,
previews and additional TIFF outputs. Band downloads may run concurrently.

- **Append** — use a new `run_id`, retain `dataset_id`, and keep
  `output.existing_item: skip`. Existing scenes are neither redownloaded nor
  assigned invented production records.
- **Replace** — explicitly use `output.existing_item: overwrite` with a new `run_id`.
  Only compatible, same-identity scenes can be replaced. This changes pixels.
  No image backup is made automatically.
- **Resume** — reuse the same run ID, configuration, code and environment. A
  committed write with a reliable receipt can finish metadata publication without
  rewriting pixels. Unresolved pending writes must not be cleared manually.
- **Rebind SCL** — after a spectral update, `rebind_quality --config ... --run-id ...`
  verifies reuse and publishes an independent pairing version without downloading
  or rewriting quality pixels. Use `--dry-run` first. Legacy frozen quality jobs
  cannot simply resume with changed code or configuration.

For new pairings, a compatible GRiTS-Resolver must explicitly select
`s2_quality_pairing="current"`. Its legacy mode does not automatically switch.
See [production details (Chinese)](docs/PROVENANCE_PRODUCTION_ZH.md) and the
[Resolver reading contract](https://github.com/ottoKae/GRiTS-Resolver/blob/main/docs/PROVENANCE_READING_ZH.md).
Hand over the dataset, catalogs and associated provenance/quality records with
their relative structure intact. Current metadata cannot verify every archived pixel or undocumented historical transformations.

## Recovery and limits

Scene commits cover all selected resolution groups. Failed, uncommitted appends
roll back their tails. A missing/corrupt commit record on a nonempty store stops
resume rather than truncating data. Restore trusted records or use another output
root. Do not fabricate commit state. Ordinary resume cannot add/remove bands.

Cached TIFFs and partial downloads are bound to their sources and validated
before reuse. A local checksum detects changes to cached files. It cannot detect silent
replacement at the same upstream URL. `process_scenes` exits nonzero for failed/partial tiles or
failed audit. Batch automation must inspect this status. Read stable archives
between production batches. Wait for any pending write or recovery to finish.

## Development and public-release checks

```sh
python -m pip install -e ".[dev]"
python tools/check_public.py
python -B tests/run.py
```

The public-file check reports locations and categories without printing matched values. It checks local documentation links, prohibited files, common credential
patterns and workstation paths in tracked and nonignored files. It is a review
aid. Review the diff and Git history separately.

The test runner isolates scratch data in `.test-tmp/` and saves reports under
`tests/reports/`. Optional integration tests require a compatible
[GRiTS-Resolver checkout](https://github.com/ottoKae/GRiTS-Resolver).
The tested candidate is 0.4.0rc1. The contract tests pin the following commit.

```sh
python -m pip install "grits-resolver @ git+https://github.com/ottoKae/GRiTS-Resolver.git@32a8d51e66dc1ce896fe27681ef498e5cdffb1d7"
python tools/verify_grits_resolver.py --expected-version 0.4.0rc1
```

For local development, install the intended checkout with `python -m pip install -e ./path/to/GRiTS-Resolver`.
Install it with the same interpreter used
for testing, then run `python -B tests/run.py --integration` for required reader
integration acceptance. This mode fails if dependencies are missing. A skip in
the default standalone run does not establish integration compatibility.
The new provenance and pairing interface requires a compatible Resolver. Tests under ignored `tests/local/` depend on local
operational helpers and are not part of the public checkout.

Keep portable templates in `config/`, private jobs in `config/local/`, public
guides in `docs/`, and operational evidence in ignored `docs/reports/` or
`tooling/diagnostics/`. Source-package exclusions also apply. `.gitignore` alone
does not protect an sdist. Before publishing, inspect both sdist and wheel,
install the wheel in a clean environment and run `s2grits --help`.
Do not upload dataset files, signed URLs, credentials or raw operational logs to
issues. Report ordinary bugs with a small reproducible example and sanitized
configuration. Ignoring a file does not remove it from existing Git history.

## Further documentation

- [Native storage implementation](docs/NATIVE_IMPLEMENTATION.md) — English.
- [SCL companion](docs/SCL_USAGE_ZH.md), [processing records](docs/PROVENANCE_PRODUCTION_ZH.md),
  [compression](docs/LOSSLESS_COMPRESSION_ZH.md), [scene reading](docs/SINGLE_SCENE_READING_ZH.md)
  and [MGRS grid generation](docs/GLOBAL_MGRS_GRID_10M_ZH.md) — Chinese detailed guides.
- [Chinese README](README.zh-CN.md) — companion overview.

## License

Copyright 2026 ottoKae.

S2-GRiTS is available under the [PolyForm Noncommercial License 1.0.0](LICENSE).
Commercial use outside that license's permissions requires a separate agreement.
See [commercial licensing](LICENSE-COMMERCIAL.md). These terms govern software
use and distribution. Satellite data and third-party dependencies have separate terms. There are no license-based restrictions in the code.
