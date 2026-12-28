# Working with a Sentinel-2 cube

[Quick start](../README.md#quick-start) · [Reading scenes](../README.md#read-one-scene) · [Time series](../README.md#from-one-scene-to-a-time-series) · [Tests and contributions](../CONTRIBUTING.md)

## Planning a longer series

Start with the [one-scene job](../config/ecuador_17mpu_native_test.yaml). For a longer run, copy the [annual example](../config/ecuador_17mpu_native_2024.yaml) to `config/local/` and edit it before use. The annual example leaves `runtime.max_scenes_per_tile` unset (`null`). Set a small limit to budget disk space and traffic. The limit applies to each tile. A long date range alone cannot overcome a one-scene cap.

1. Set `roi.manual_mgrs_tiles`, the UTC date range and `source.cloud_cover_max`. Use a fresh `output.base_dir` for a different band set. Keep all bands needed for analysis, including `scl` for the README filter.
2. Run `s2grits doctor --config config/local/job.yaml` with your actual filename. Check the destination and the selection. Run `process_scenes` with the same file when ready for real downloads.
3. Inspect the exit code, `audit_report.ok` and each tile’s `status`, `items_found`, `written`, `skipped` and `failed`. A successful search can be empty. Confirm the committed items with `list_scenes` before reading.
4. Point `tile` in the README at the new tile directory. Choose a known relative orbit with `list_tracks` and use one window throughout. Tile ID alone cannot identify an acquisition. An unknown orbit on a legacy item calls for explicit selection by `item_id`.

The [airport example](../README.md#surface-change-at-hong-kong-international-airport) uses a separate SCL archive. The [Ecuador walkthrough](../README.md#from-one-scene-to-a-time-series) reads both groups from one store. Both apply calibration per scene and keep observations separate. Catalog availability alone cannot establish pixel coverage.

## Reading native groups with xarray

Install a Zarr v3-compatible version of xarray separately if needed. Continue after [reading one scene](../README.md#read-one-scene) with the original Ecuador job. The example assumes the same store and scene, a common grid origin and even 10 m window offsets and sizes. Each 20 m class spans 2 × 2 aligned 10 m pixels.

```python
import xarray as xr

options = dict(consolidated=False, mask_and_scale=False,
               use_zarr_fill_value_as_mask=False)
index = scenes[0]["time_index"]
row, col, height, width = window
with xr.open_zarr(store, group="10m", **options) as ds:
    rgb = ds[["red", "green", "blue"]].isel(
        time=index, y=slice(row, row + height), x=slice(col, col + width)
    ).load()
with xr.open_zarr(store, group="20m", **options) as ds:
    classes = ds["scl"].isel(
        time=index, y=slice(row // 2, (row + height) // 2),
        x=slice(col // 2, (col + width) // 2)
    ).load()
print(rgb["red"].shape, classes.shape)
```

Expect `(64, 64)` and `(32, 32)`. These are raw values. For reflectance, mask source nodata and apply each asset’s `raster:bands[0]` scale and offset in the corresponding catalog row. Preserve the sign of calibrated reflectance. Apply any display stretch only to the rendered image.

When reading with `read_scene`, `valid` indicates source coverage. A cloud probability of 0% can be valid. The reader uses same-scene SCL coverage where possible. Without SCL, if the source declares `nodata=0`, the reader conservatively excludes zeros and flags the ambiguity in `band_metadata`. Use SCL as a quality flag. It does not establish land cover. See [scene identity and masks in Chinese](SINGLE_SCENE_READING_ZH.md).

Some Zarr clients warn that `s2grits_resume_state.json` is outside the Zarr hierarchy when enumerating a store. Keep this file. It records scene commits. If the scene reader reports missing or inconsistent commit state, follow [recovery and limits](#recovery-and-limits).

## Storage and S1 alignment

Each Zarr variable records a Sentinel-2 `source_band` and an Earth Search `source_asset`. Copying native values preserves their original dtype and nodata. Check the processing history of the source before applying calibration or harmonization. New arrays use lossless compression. Existing arrays retain their recorded codec on resume. Editing metadata cannot recompress pixels.

The dataset and tile catalogs use schema v7. [GRiTS-Resolver 0.4.0rc1](https://github.com/ottoKae/GRiTS-Resolver) reads native groups alongside S1-GRiTS 4.0.0 catalogs. It maps selected scenes to an explicit S1 10 or 30 m target at read time. UTC and same-month matching preserve the original grids and do not create monthly composites. See the [alignment guide in Chinese](https://github.com/ottoKae/GRiTS-Resolver/blob/main/docs/S1_S2_ALIGNMENT_ZH.md).

## Adding SCL to an existing cube

For a new archive, request `scl` in `assets.bands` as in the [ten-band plus SCL example](../config/tessera10_scl_native.example.yaml). For an existing spectral archive without SCL, create an independent quality Zarr with `20m/scl(time, y, x)`. It preserves the native 20 m grid and `uint8` codes 0–11. Ordinary resume cannot add bands.

1. Freeze the scene and source-asset manifests for the existing archive. Supply paths and digests in a local copy of the [quality job template](../config/quality_companion.example.yaml). Prepare these manifests manually and replace every placeholder digest.
2. Use Python **3.12.13** with the [locked dependencies](../config/quality_environment.lock.json). In a dedicated environment, run `python -m pip install -r config/requirements-quality.txt -e ".[dev]"`.
3. Save the [pipeline template](../config/pipeline_scl.example.yaml) as `config/local/pipeline_scl.yaml`. Set the spectral root and the path to the completed quality job. Relative paths in these pipeline and quality files resolve from their respective YAML directories.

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

Check the identities and configuration first. The dry run does not test live HTTPS transport.

```sh
s2grits process_pipeline --config config/local/pipeline_scl.yaml --dry-run
```

The following command **downloads real data** for up to eight new scenes.

```sh
s2grits process_pipeline --config config/local/pipeline_scl.yaml --max-new-scenes 8
```

With unchanged bindings, reruns skip accepted scenes. A deliberately limited companion batch can return `partial` while the frozen selection is incomplete. Set `enabled: false` to skip the companion without deleting data. When building spectra first, keep the companion disabled until selection is complete and frozen. Then set `spectral.job_config: null` and enable SCL.

The workflow compares every stored SCL pixel with its source before accepting a scene and releasing its TIFF cache. Keep the quality Zarr, catalogs, `quality_links.parquet` and `companion.json` together. Match collection, tile and item ID. Resolve separate indices for 10 m spectra, 20 m spectra and SCL. Check the SCL grid against the **20 m spectral grid**. Code 0 denotes nodata. Missing records remain unknown. Apply an explicit quality policy before aggregating. See [SCL operations in Chinese](SCL_USAGE_ZH.md).

## Updating a cube

The [provenance example](../config/provenance_native.example.yaml) enables `metadata.provenance.enabled`. Use native grouped Zarr, local source caching and serial processing of scenes. Band downloads may run concurrently. Disable monthly compositing, cloud masking, previews and extra TIFF outputs. Keep the dataset, catalogs, quality links and `provenance/` in their relative locations.

Provenance links sources, checksums, executed numeric operations, code digests, grid and time indices, and write generations. It distinguishes STAC declarations from observed source properties and executed operations. Missing historical evidence remains unknown.

| Task | Action with provenance enabled |
| --- | --- |
| Append | Keep `dataset_id`, choose a new `run_id` and use `output.existing_item: skip`. Existing items keep their own records. |
| Resume | Reuse the same run ID, configuration, code and environment. A reliable receipt can allow metadata publication to finish without rewriting committed pixels. Never clear unresolved pending writes manually. |
| Replace | Back up the original data first. Use a new `run_id` and `output.existing_item: overwrite` only for compatible scenes with the same identity. **Pixels change and no backup is made automatically.** |
| Rebind SCL | After a spectral change, check `rebind_quality --config ... --run-id ... --dry-run`. Rebinding verifies reuse and publishes a new pairing version without rewriting quality pixels. A frozen job cannot simply resume with changed code or configuration. |

Select `s2_quality_pairing="current"` explicitly in a compatible Resolver to read a new pairing. Legacy mode retains the old pairing. See [production details in Chinese](PROVENANCE_PRODUCTION_ZH.md) and the [Resolver reading contract](https://github.com/ottoKae/GRiTS-Resolver/blob/main/docs/PROVENANCE_READING_ZH.md).

## Recovery and limits

- **Read between batches.** Wait for pending writes or recovery to finish. Each scene commits across all selected groups. A failed, uncommitted append rolls back its array tails. If the commit record of a nonempty store is missing or corrupt, restore a trusted backup or use a fresh output root. Never fabricate commit state.
- **Keep the cache for retries.** The scene job resolves `../logs` and `../_cache` relative to `output.base_dir` by default. Even with `formats.cog: false`, ingestion may cache source TIFFs. Cached files and partial downloads are tied to their sources. A local checksum detects changes to a cached file. Without upstream checksums it cannot reveal an undeclared replacement behind the same URL.
- **Check the exit code.** `process_scenes` exits nonzero for failed or partial tiles and failed audits. Inspect the result JSON before treating an archive as complete. Current metadata cannot verify every archived pixel or reconstruct undocumented historical processing.
