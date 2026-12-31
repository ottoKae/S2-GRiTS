<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/logo-dark.svg">
    <img src="assets/logo.svg" width="224" height="189" alt="S2-GRiTS，橙色轨道环绕三层原生分辨率网格">
  </picture>
</p>
<p align="center">
  <strong>在本地构建 Sentinel-2 L2A 数据立方体。</strong><br>
  <em>保留原生网格，追踪同一地点的多年变化。</em>
</p>
<p align="center"><a href="README.md">English</a> | <strong>简体中文</strong></p>
<p align="center">
  <a href="pyproject.toml"><img src="https://img.shields.io/badge/Python-3.12-3776AB?logo=python&amp;logoColor=white" alt="Python 3.12"></a>
  <a href="#快速开始"><img src="https://img.shields.io/badge/CLI-s2grits-FE7402" alt="s2grits CLI"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-GRiTS%20NC%201.0-226476" alt="GRiTS 非商业软件许可 1.0"></a>
</p>
<p align="center">
  <a href="#原生网格与数据存储"><img src="https://img.shields.io/badge/Sentinel--2-L2A-042566" alt="Sentinel-2 L2A"></a>
  <a href="#原生网格与数据存储"><img src="https://img.shields.io/badge/Zarr-v3-117971" alt="Zarr v3"></a>
  <a href="#原生网格与数据存储"><img src="https://img.shields.io/badge/Parquet-6B51A3" alt="Parquet"></a>
</p>
<p align="center">
  <a href="#sentinel-2-看深圳湾">深圳湾月历</a> · <a href="#香港国际机场北侧的地表变化">香港机场时序</a><br>
  <a href="#快速开始">快速开始</a> · <a href="#读取-zarr">读取</a> · <a href="#从一景到时间序列">时序</a> · <a href="#原生网格与数据存储">网格</a> · <a href="#质量控制与增量更新">质控</a>
</p>

---

🛰️ **[S2-GRiTS](https://github.com/ottoKae/S2-GRiTS)** 是 [GRiTS Data Cubes](https://github.com/ottoKae/GRiTS_Data_Cubes_Agent/blob/main/README.zh-CN.md) 系列的多光谱工具。从 [Element 84 Earth Search](https://earth-search.aws.element84.com/v1/collections/sentinel-2-c1-l2a) 获取 Sentinel-2 Collection 1 地表反射率，无需登录。

🌍 按 MGRS 瓦片、日期和整景云量筛选影像，支持断点续传和缓存复用。<br>
📦 将 10、20、60 m 原始数值分组写入 Zarr v3，用 Parquet 索引每景的网格与来源。<br>
📈 逐景读取同一窗口，结合场景分类层（SCL）筛选像元，提取光谱时序。<br>
🤖 用有终端权限的 [AI Agent](#快速开始) 预检下载任务。

## Sentinel-2 看深圳湾

深圳湾哪些月份有影像可查？2017 年 12 月至 2026 年 12 月，Earth Search 在图示范围内共查到 **550 景**，覆盖 **94 个月**、**547 个 UTC 观测日**。

<p align="center">
  <a href="assets/shenzhen-bay-s2.zh-CN.png">
    <picture>
      <source media="(max-width: 600px)" srcset="assets/shenzhen-bay-s2-mobile.zh-CN.png">
      <img src="assets/shenzhen-bay-s2.zh-CN.png" width="100%" alt="深圳湾同一范围在 2017、2020、2022 和 2025 年 12 月的四幅假彩色影像。下方按月列出 S2A、S2B、S2C 的在线记录，分别为 218、261 和 71 景。">
    </picture>
  </a>
</p>

四景都取自 12 月，均用近红外、红、绿波段合成，色阶固定，植被呈红色。可与 [LandSat-GRiTS 的深圳湾案例](https://github.com/ottoKae/LandSat-GRiTS/blob/main/README.zh-CN.md#landsat看深圳湾) 对照。两组地图范围相同，Landsat 于 2025 年 12 月 8 日拍摄的影像与上图最后一景仅相隔一天。

下方每行代表一颗卫星，每格一个月。青色表示至少有一景与窗口相交，橙色标出上方四景所在的月份，深色表示未检索到。**目录中的影像可能有云，也可能只覆盖部分窗口。**

<details>
<summary>四景影像、固定色阶和在线目录的复查方法</summary>

- **窗口**　瓦片 `49QHE`，EPSG:32649，网格北向上。在 [10 m 组](#读取-zarr) 读取 `window=(0, 0, 1536, 1536)`，顺序为从零开始的行、列、高、宽。左上角为 `(799980, 2500020)`，右下角为 `(815340, 2484660)`，单位为米。窗口边长 15.36 km。
- **选景**　四景来自本地立方体。每个 20 m 窗口 `(0, 0, 768, 768)` 有 589,824 个像元，其中 SCL 类别 4、5、6 的像元占比均超过 99.8%。下表列出这三类像元的总数。SCL 用于选景，出图时仅将任一波段的源无效像元留为底色。
- **显示**　按各景资产的 `scale` 和 `offset` 将原始值换算为地表反射率 `ρ`。将 B08、B04、B03 依次映射到红、绿、蓝通道，分别取范围 `[0.008, 0.400]`、`[0.016, 0.260]`、`[0.022, 0.230]`，统一使用 `clip((ρ − min) / (max − min), 0, 1) ^ 0.82`。潮位、大气和传感器差异都会影响颜色，跨传感器对照仅用于目视解读。

| Earth Search 条目 ID | SCL 4–6 |
| --- | ---: |
| `S2A_T49QHE_20171201T031127_L2A` | 589,768 |
| `S2A_T49QHE_20201205T030109_L2A` | 589,717 |
| `S2B_T49QHE_20221230T031052_L2A` | 589,744 |
| `S2C_T49QHE_20251209T030126_L2A` | 589,216 |

**复核月历只需查询目录。** 向 [Earth Search 的 STAC 接口](https://earth-search.aws.element84.com/v1) 提交 `POST /search`，集合为 `sentinel-2-c1-l2a`，`datetime` 为 `2015-01-01T00:00:00Z/2026-12-28T06:30:00Z`，`query` 为 `{"grid:code":{"eq":"MGRS-49QHE"}}`。将上述窗口四角转成 WGS84 经纬度，组成闭合多边形传给 `intersects`。不设云量上限，跟随 `next` 读完各页，按条目 ID 去重，再按卫星和 UTC 月份统计。

这次查询中，整块瓦片有 1,115 景，与窗口相交的有 550 景。首末记录分别为 2017-12-01 和 2026-12-26。图中月历按在线目录统计，目录更新后结果可能变化。

Contains modified Copernicus Sentinel data 2017–2026.

</details>

## 香港国际机场北侧的地表变化

同一片海面变成陆地后，近红外反射率怎样变化？白框内的反射率中位数在 2018 年 3 月为 **6.32%**，2021 年 2 月升至 **31.42%**，2026 年 1 月回落到 **21.45%**。

<p align="center">
  <a href="assets/hong-kong-s2.zh-CN.png">
    <picture>
      <source media="(max-width: 600px)" srcset="assets/hong-kong-s2-mobile.zh-CN.png">
      <img src="assets/hong-kong-s2.zh-CN.png" width="100%" alt="香港国际机场北侧同一白框在 2018、2021 和 2026 年的真彩色影像。下图标出三个日期的近红外反射率、63 次通过筛选的观测及各月归档情况。">
    </picture>
  </a>
</p>

三幅真彩色影像共用色阶。A、B、C 分别对应三次过境时白框内的 B08 中位数。底部每格代表一个月，本地共归档 78 景，**63** 个月通过筛选，**15** 个月有效像元不足，**25** 个月本地没有归档影像。只连接相邻月份的有效观测，空档不插值。

<details>
<summary>样区、逐景定标与质量筛选</summary>

- **数据范围**　粤港澳大湾区本地归档，`sentinel-2-c1-l2a` 瓦片 `49QGE`，2017-12-01 至 2026-06-22（UTC）。103 个自然月，每月最多留一景，共 78 景。2022 年仅存 12 月 25 日一景。图中各点来自单次过境，不能据此推断完整的过境频率或变化发生的确切日期。
- **在线核对**　2026-12-28 用相同的 400 × 400 m 样区、瓦片和时段检索 [Earth Search](https://earth-search.aws.element84.com/v1/collections/sentinel-2-c1-l2a)，不限制云量，查到 506 景，分布在 89 个月。本地未归档的 25 个月中，11 个月在目录里有记录，14 个月未查到。曲线只使用实际读取并通过筛选的观测。
- **空间窗口**　EPSG:32649，10 m 组。按从零开始的 `(行, 列, 高, 宽)` 读取地图 `(2532, 9512, 630, 1062)` 和样区 `(2750, 10020, 40, 40)`。样区中心约为 113.91578°E、22.33055°N。地图上方为网格北。
- **定标与显示**　先排除源无效值，再从 10 m 目录行的 `source_assets_json` 按景、按资产读取 `raster:bands[0]`。反射率 `ρ = DN × scale + offset`。仅在显示 B04/B03/B02 时使用 `clip((ρ − 0.015) / 0.25, 0, 1) ^ 0.72`。B08 统计保留原始定标范围，包括负值。
- **质量筛选**　按集合、瓦片和 `item_id` 在 `quality_links.parquet` 匹配独立 SCL 库。核对网格后，取 20 m 窗口 `(1375, 5010, 20, 20)`，将每个类别复制到对应的 2 × 2 个 10 m 像元。保留 B08 有覆盖且 SCL 为 4、5 或 6 的像元，含水体。每景至少 1,280 / 1,600 个像元通过时，绘制其反射率中位数 × 100%。这是本例的分析规则。
- **查找原景**　A、B、C 的场景标识依次为 `S2A_T49QGE_20180321T030131_L2A`、`S2A_T49QGE_20210223T031123_L2A`、`S2C_T49QGE_20260108T030118_L2A`。有效像元数分别为 1,600、1,600 和 1,584。仓库仅附静态图，精确复算完整曲线需相同的选景清单和质量层。

Contains modified Copernicus Sentinel data 2017–2026.

</details>

## 快速开始

**1. 安装并预检。** 在仓库根目录用 **Python 3.12** 执行 `python -m venv .venv`。在 PowerShell 中运行 `.\.venv\Scripts\Activate.ps1`，在 Bash 中运行 `source .venv/bin/activate` 激活环境。

```sh
python -m pip install -e .
s2grits doctor --config config/ecuador_17mpu_native_test.yaml
```

看到 `Doctor: OK` 表示配置、目录创建和写入权限通过本地检查。[厄瓜多尔示例](config/ecuador_17mpu_native_test.yaml)在瓦片 `17MPU` 上选取 2024 年 7 月 22 日（UTC）整景云量不超过 20% 的影像，最多一景。

<details>
<summary>Conda、网络检查与 AI Agent 预检</summary>

使用 Conda 时，先执行 `conda env create -f environment.yml` 和 `conda activate py312_s2grits`，再运行上面的两条命令。给 `doctor` 加上 `--network` 可检查 Earth Search 连通性，不会检索场景或下载影像。

安装后，可在 Codex 中打开仓库，用 `$s2-grits-download` 调用[下载技能](.agents/skills/s2-grits-download/SKILL.md)，先做一次离线预检。

> 用 `config/ecuador_17mpu_native_test.yaml` 离线运行 doctor。报告 17MPU 的日期、云量阈值、最多下载景数、波段和输出位置。不要联网或下载影像。

</details>

**2. 下载一景完整瓦片。** 下方命令会联网下载真实影像，请为 12 个光谱波段、SCL 和云概率的 TIFF 缓存及 Zarr 数组预留空间。云量阈值只用于整景筛选，示例未开启逐像元去云或月合成。

```sh
s2grits process_scenes --config config/ecuador_17mpu_native_test.yaml
```

检查退出码为 `0`、`audit_report.ok` 为 `true`，再到 `results.17MPU` 确认已写入或复用一景。若 `items_found` 为零，先检查日期和云量限制。

`outputs/ecuador_17mpu_native_test/` 下会生成 `catalog.parquet` 和瓦片目录 `17MPU/`。深圳湾和香港机场案例使用另外的归档数据。

## 读取数据立方体

### 读取 Zarr

从仓库根目录启动 Python，按顺序运行下方示例。用 `item_id` 选定一景，在 10 m 组读取窗口。`window` 依次为起始行、起始列、高、宽，行列从零开始。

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

输出依次为产品 ID、形状 `(64, 64)` 和 B08 有源数据覆盖的像元数。有云像元也可能计入。数组保存的是原始像元值（DN）。

### 从一景到时间序列

固定窗口，比较同一相对轨道上的多次观测。先列出库中的相对轨道和各自景数。

```python
from s2grits.reader import list_tracks

for track in list_tracks(store):
    orbit = track["relative_orbit"]
    count = len(track["item_ids"])
    print(orbit, count)
```

**单景配置只会得到一个观测点。** 要建立长时序，把[全年模板](config/ecuador_17mpu_native_2024.yaml)复制到 `config/local/`。

1. 设置 `roi.manual_mgrs_tiles`、`time.start_date`、`time.end_date` 和新的 `output.base_dir`。相对路径以工作目录为准。
2. 首次运行先给 `runtime.max_scenes_per_tile` 设置较小的上限。全年模板默认不限制景数。
3. 用新配置路径运行 `doctor` 和 `process_scenes`，再更新 `tile`，重新执行上方的 Python 示例。

<details>
<summary>用 SCL 筛选像元，提取 B08 反射率时序</summary>

沿用上面的 Python 会话。示例要求 **B08 和 SCL 存在同一个库中**，默认使用第一景的相对轨道，也可从上方列表中另选已知轨道。轨道未知的历史影像请逐个按 ID 读取。[独立 SCL 库](#scl-独立配套质量层)需单独查找索引。

代码先检查网格是否对齐，再把每个 20 m 类别对应到 2 × 2 个 10 m 像元，保留 SCL 4、5、6 类（含水体）。逐景使用 B08 自身的比例因子和偏移量。若定标字段缺失，请先核对对应的源资产。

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

每行依次输出采集时间、产品 ID、保留像元数和反射率中位数。`0.30` 表示 30%。保留像元不足 80% 时记为 `NaN`。类别与阈值可按用途调整。同一时刻的不同产品保留独立记录，缺口不插值。另见 [xarray 读取与质量标志](docs/SINGLE_SCENE_READING_ZH.md#用-xarray-读取原生组)。

</details>

## 原生网格与数据存储

标志自上而下用 1 个、3 × 3 个和 6 × 6 个像元表示同一片 60 × 60 m 的地面。所选波段按原生网格分组，每组在 Zarr v3 中按 `(time, y, x)` 存储。

| 网格 | 波段 | Zarr 变量 |
| --- | --- | --- |
| 10 m | B02、B03、B04、B08 | `blue`、`green`、`red`、`nir_broad` |
| 20 m | B05、B06、B07 | `red_edge_1`、`red_edge_2`、`red_edge_3` |
| 20 m | B8A、B11、B12 | `nir_narrow`、`swir_1`、`swir_2` |
| 20 m | SCL、云概率 | `scl`、`cloud_probability` |
| 60 m | B01、B09 | `coastal`、`water_vapor` |

配置文件使用 Earth Search 资产键，如 `nir` 对应 B08，`nir08` 对应 B8A。数据根目录和瓦片目录下的 `catalog.parquet` 按网格登记场景。统计景数时，按集合、瓦片和 `item_id` 的组合去重。

<details>
<summary>查看目录结构、分块和来源记录</summary>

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

只写入选中的组。新数组采用无损 Blosc/Zstd level 5 和 byte shuffle，分块通常为 `(1, 512, 512)`。每个变量记录 `source_band` 和 `source_asset`。逐景定标和无数据值见 schema v7 目录中的 `source_assets_json`。启用生产记录后才会写入 `provenance/`。

[无损压缩](docs/LOSSLESS_COMPRESSION_ZH.md) · [与 S1 对齐](https://github.com/ottoKae/GRiTS-Resolver/blob/main/docs/S1_S2_ALIGNMENT_ZH.md) · [原生存储实现（英文）](docs/NATIVE_IMPLEMENTATION.md)

</details>

## 质量控制与增量更新

### SCL 独立配套质量层

新库可在[波段列表](config/tessera10_scl_native.example.yaml)中加入 `scl`。普通续写不能改变已有波段集合。已有光谱库可补建[独立质量库](docs/SCL_USAGE_ZH.md)，通过 `quality_links.parquet` 按集合、瓦片和 `item_id` 配对。切勿跨库套用时间索引。缺少质量记录时保留未知状态。

### 可选生产记录与增量更新

- **追加**时使用 `output.existing_item: skip`。启用[生产记录](config/provenance_native.example.yaml)后，保留 `dataset_id`，使用新的 `run_id`。
- **恢复**中断任务时沿用原配置、代码、环境和运行标识。保留待确认写入和 `s2grits_resume_state.json`，等批次完成后再读库。
- **替换前先备份。** `overwrite` 会直接修改像元，程序不会自动备份。操作前查阅[恢复与 SCL 重新配对指南](docs/PROVENANCE_PRODUCTION_ZH.md)。

## 技术文档

- [逐景读取](docs/SINGLE_SCENE_READING_ZH.md) · [SCL 质量层](docs/SCL_USAGE_ZH.md) · [生产记录](docs/PROVENANCE_PRODUCTION_ZH.md) · [无损压缩](docs/LOSSLESS_COMPRESSION_ZH.md) · [MGRS 网格生成](docs/GLOBAL_MGRS_GRID_10M_ZH.md)
- [进阶操作（英文）](docs/WORKFLOWS.md) · [原生存储实现（英文）](docs/NATIVE_IMPLEMENTATION.md) · [贡献与测试](CONTRIBUTING.md)

## 软件许可

Copyright 2026 ottoKae。

**[GRiTS 非商业软件许可 1.0](LICENSE)**　自有代码从本版（`0.2.1`）起免费用于非商业科研、教学和个人项目。**禁止商用及有偿交付**，包括高校承接的有偿委托项目、企业内部商业运营和收费 API。旧版及第三方材料保留原有条款。 [适用示例](LICENSE-COMMERCIAL.md)

上游卫星数据与第三方依赖遵循各自条款。
