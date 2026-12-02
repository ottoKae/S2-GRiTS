---
name: s2-grits-download
description: Download, resume and inspect native-resolution Sentinel-2 L2A scene archives by MGRS tile and date with S2-GRiTS. 适用于哨兵二号逐景下载、续跑、原生分辨率归档和逐景查询。
---

# Download and inspect Sentinel-2 scenes

Use the S2-GRiTS checkout and its Python 3.12 environment. For a request about an existing archive, start with its catalog and the [scene reader](../../../README.md#read-one-scene). A plan-only request stops before fetching imagery.

## Prepare the scene job

- Copy the [one-scene template](../../../config/ecuador_17mpu_native_test.yaml) to `config/local/job.yaml`. Set `roi.manual_mgrs_tiles`, the inclusive UTC dates in `time.start_date` and `time.end_date`, and the user's `output.base_dir`. A relative base directory resolves from the working directory. Relative `logs_dir` and `cache_dir` resolve from that base. Keep the job, logs and cache private.
- Set `assets.bands` to the requested Earth Search keys. Keep `resolution_mode: native_groups`, `resampling: none`, and the template's disabled monthly composite and pixel mask. Set `source.cloud_cover_max` to the requested **scene** cloud percentage. For all cloud conditions use 100. The pilot selects at most one tile and one scene per tile. For all eligible scenes in the requested tiles and dates, remove both `runtime.max_tiles` and `runtime.max_scenes_per_tile` from the pilot config.
- Use the existing archive's band contract for a resume. For a new archive, include `scl` when the user requests the native 20 m scene classification layer. Adding SCL to an existing spectral archive uses a separate frozen-scene [SCL companion](../../../README.md#optional-scl-companion).

## Run and verify

1. From the checkout root, run `s2grits doctor --config config/local/job.yaml`. It checks configuration and directory write access. Append `--network` to check the public Earth Search endpoint. The default collection is `sentinel-2-c1-l2a`. For a plan with candidate counts, query metadata with [`search_items`](../../../src/s2grits/stac.py) using the job's tiles, dates, bands and cloud filter. Distinguish eligible scenes from the number selected by the job's caps.
2. For an authorized download, run `s2grits process_scenes --config config/local/job.yaml`. Keep `output.existing_store: resume` and `output.existing_item: skip`. After an interruption, rerun the same job against the same archive and cache. Preserve `s2grits_resume_state.json`. If a nonempty store reports missing commit state or an incompatible band set, stop and report the mismatch. For jobs with provenance enabled, follow the [run-ID rules](../../../README.md#processing-records-append-and-replacement).
3. Check the exit status, `audit_report.ok`, and each tile's `status`, `items_found`, `written`, `skipped` and `failed`. Report counts per tile, filters and caps used, plus the archive and catalog locations. Search omits items lacking a requested supported asset. A successful zero count means no eligible scenes under this selection. A failed query leaves coverage unknown.
4. To verify a nonempty archive, open each relevant tile's Zarr with `s2grits.reader.list_scenes`. Use a returned `item_id` with `read_scene` on a small window and a requested group. Count unique scenes by collection, tile and item ID. Each scene can contribute multiple catalog rows, one per resolution group. The arrays retain source stored values and each group's native grid.
