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
  <a href="#配置与运行"><img src="https://img.shields.io/badge/CLI-s2grits-FE7402" alt="s2grits CLI"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-PolyForm%20NC-27864B" alt="PolyForm Noncommercial 1.0.0 非商业许可证"></a>
</p>
<p align="center">
  <a href="#原生网格图例"><img src="https://img.shields.io/badge/Sentinel--2-L2A-042566" alt="Sentinel-2 L2A"></a>
  <a href="#最简数据结构"><img src="https://img.shields.io/badge/Zarr-v3-117971" alt="Zarr v3"></a>
  <a href="#最简数据结构"><img src="https://img.shields.io/badge/Parquet-6B51A3" alt="Parquet"></a>
</p>
<p align="center">
  <a href="#香港国际机场北侧的地表变化">香港机场时序</a> · <a href="#sentinel-2-看深圳湾">深圳湾月历</a><br>
  <a href="#配置与运行">快速开始</a> · <a href="#读取-zarr">逐景读取</a> · <a href="#原生网格图例">网格</a> · <a href="#scl-独立配套质量层">质控</a>
</p>

---

🛰️ **[S2-GRiTS](https://github.com/ottoKae/S2-GRiTS)** 是 [GRiTS Data Cubes](https://github.com/ottoKae#-grits-data-cubes) 系列的多光谱工具。从 [Element 84 Earth Search](https://earth-search.aws.element84.com/v1/collections/sentinel-2-c1-l2a) 获取 Sentinel-2 Collection 1 地表反射率，无需登录。

🌍 按 MGRS 瓦片、日期和整景云量筛选影像，支持断点续传和缓存复用。<br>
📦 将 10、20、60 m 原始数值分组写入 Zarr v3，用 Parquet 索引每景的网格与来源。<br>
📈 逐景读取同一窗口，结合场景分类层（SCL）筛选像元，提取光谱时序。<br>
🤖 用有终端权限的 [AI Agent](#用自然语言下载) 预检下载任务。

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

## 配置与运行

### Python 3.12 环境

S2-GRiTS 0.2.0 要求 **Python 3.12**（`>=3.12,<3.13`）。在仓库根目录创建环境，按终端选择一条激活命令，再安装软件包。

```sh
python -m venv .venv
# PowerShell  .\.venv\Scripts\Activate.ps1
# Bash        source .venv/bin/activate
python -m pip install -e .
```

也可以依次运行 `conda env create -f environment.yml`、`conda activate py312_s2grits` 和 `python -m pip install -e .`。

### 先检查单景配置

用[厄瓜多尔单景配置](config/ecuador_17mpu_native_test.yaml)试跑。程序在 `17MPU` 查找 2024-07-22（UTC）整景云量不超过 20% 的影像，最多下载一景，包括 12 个光谱波段、SCL 和云概率层。这个练习只演示读写流程，香港多年数据需自行准备。

```sh
s2grits doctor --config config/ecuador_17mpu_native_test.yaml
```

看到 `Doctor: OK` 表示配置及目录写入检查通过。预检会创建目录和临时探针。加 `--network` 可检查 Earth Search 连通性，仍不会搜索或下载影像。

### 下载并核对结果

**下一条命令会联网下载真实数据。** 单景也会读取整块瓦片的 14 项资产，请预留下载缓存与 Zarr 的磁盘空间。整景云量只用于选景，示例不做像元去云或月合成。

```sh
s2grits process_scenes --config config/ecuador_17mpu_native_test.yaml
```

检查退出码为 `0`、结果 JSON 的 `audit_report.ok` 为 `true`。在 `results.17MPU` 核对 `status`、`items_found`、`written`、`skipped` 与 `failed`。新写入一景或复用同一景后再读取。成功查询却找不到合格场景时，先调整日期或云量条件。

默认输出为 `outputs/ecuador_17mpu_native_test/`，包含 `catalog.parquet` 和瓦片目录。要换区域，请把模板复制到 `config/local/`，在副本中修改瓦片、日期和 `output.base_dir`，并同步修改命令与读取路径。相对输出目录从运行命令的工作目录解析。

## 读取 Zarr

在仓库根目录执行。按 `item_id` 从已提交的场景读取 64 × 64 个原生像元。第一行输出场景标识、形状 `(64, 64)` 和有数据覆盖的 B08 像元数。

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

`window` 的顺序是该原生组的 `(行, 列, 高, 宽)`，从零开始。`nir` 为原始数值，计算反射率前需逐景定标。`covered` 只表示源数据覆盖。下面在同一会话中读取相同范围的 20 m SCL，按香港案例的类别规则输出通过筛选的像元数和总数。

```python
quality = read_scene(store, "20m", item_id=item, variables=["scl"],
                     window=(2700, 2700, 32, 32))
scl = quality["data"]["scl"].repeat(2, axis=0).repeat(2, axis=1)
keep = covered & np.isin(scl, [4, 5, 6])
print(int(keep.sum()), keep.size)
```

该示例的两个组同库、同景，窗口边界对齐。每个 20 m 类别对应 2 × 2 个 10 m 像元。另存的质量库需[按场景身份配对](#scl-独立配套质量层)。

用同一景目录中 `nir` 的定标参数计算 B08 反射率。沿用香港案例的 80% 规则，有效像元不足时保留空档。如果缺少定标参数，先核对源资产元数据，避免套用其他日期的参数。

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
<summary>多轨道、云概率与 xarray 读取</summary>

多景库先用 `s2grits.reader.list_tracks(store)` 查看相对轨道，用 `list_scenes(store, relative_orbit=...)` 筛选，再指定具体 `item_id`。旧库轨道未知时直接按标识读取。读取器不会从其他日期或轨道填补像元。见[单轨道单景读取](docs/SINGLE_SCENE_READING_ZH.md)。

云概率 0% 可能有效。`read_scene` 优先用同景 SCL 判断云概率覆盖。若 SCL 缺失且来源声明 `nodata=0`，读取器会保守地排除零值，并在 `band_metadata` 记录歧义。

另装支持 Zarr v3 的 xarray 后，可以在同一会话按原生组分别读取。下例索引只用于同一光谱库，不能直接用于独立质量库。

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

## 用自然语言下载

安装完成后，用可执行终端命令的助手打开本仓库。在 Codex 中可以用 `$s2-grits-download` 调用[下载技能](.agents/skills/s2-grits-download/SKILL.md)，先做本地预检。

> 用 `config/ecuador_17mpu_native_test.yaml` 离线运行 doctor。报告 17MPU 的日期、云量阈值、最多下载景数、波段和输出位置。不要联网或下载影像。

## 原生网格图例

标志的三层都表示同一块 60 × 60 m 的地面。自上而下，这块地分别由 1 个、3 × 3 和 6 × 6 个像元覆盖。归档时只写入用户从 [Element 84 Earth Search Collection 1 L2A](https://earth-search.aws.element84.com/v1/collections/sentinel-2-c1-l2a) 中选定的资产。

| 标志图层 | 原生分辨率组 | Sentinel-2 波段或质量层 | Zarr 变量 |
| --- | --- | --- | --- |
| 上层 · 浅蓝 | `60m` | B01（海岸气溶胶）、B09（水汽吸收） | `coastal`、`water_vapor` |
| 中层 · 中蓝 | `20m` | B05、B06、B07、B8A、B11、B12 | `red_edge_1`、`red_edge_2`、`red_edge_3`、`nir_narrow`、`swir_1`、`swir_2` |
| 中层 · 中蓝 | `20m` | 可选的场景分类层（SCL）和云概率层 | `scl`、`cloud_probability` |
| 下层 · 深蓝 | `10m` | B02、B03、B04、B08 | `blue`、`green`、`red`、`nir_broad` |

## 波段与变量命名

配置文件使用 Earth Search 资产键。Zarr 保留源数据的存储值，并为每个变量记录 `source_band`（Sentinel-2 波段号）和 `source_asset`（STAC 资产键）。B08 和 B8A 分别对应宽近红外 `nir_broad` 和窄近红外 `nir_narrow`。

Parquet 目录使用 schema v7，按分辨率登记独立网格。[GRiTS-Resolver 0.4.0rc1](https://github.com/ottoKae/GRiTS-Resolver) 可同时读取这些原生组及 S1-GRiTS 4.0.0 的目录，在读取阶段映射到明确选定的 S1 10/30 m 格网，并按 UTC 或同月匹配。源格网保持不变。标准波段别名为 `blue`、`green`、`red`、`nir_narrow`、`swir_1`、`swir_2`，详见[对齐指南](https://github.com/ottoKae/GRiTS-Resolver/blob/main/docs/S1_S2_ALIGNMENT_ZH.md)。

## 最简数据结构

每个原生组按 `(time, y, x)` 存储。只写入选中的组，开启生产记录后才生成 `provenance/`。同一景可在目录中占多行，统计景数时按集合、瓦片和 `item_id` 去重。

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

新数组默认采用 **Zarr v3、Blosc/Zstd level 5 和 byte shuffle**，分块通常为 `(1, 512, 512)`。无损压缩保留原始数值、类型和 nodata。旧数组续写沿用原有编码。压缩配置与旧库副本转换见[无损压缩说明](docs/LOSSLESS_COMPRESSION_ZH.md)。

默认的 `logs_dir` 和 `cache_dir` 分别是相对于 `output.base_dir` 的 `../logs` 和 `../_cache`。即使设置了 `formats.cog: false`，建库时也可能缓存源 TIFF。日志记录过程和错误，`catalog.parquet` 登记已经提交的产品，Zarr 内的 `s2grits_resume_state.json` 保存场景提交状态。

## SCL 独立配套质量层

SCL 是逐景的场景分类层，保留原生 20 m、`uint8` 和 0 至 11 的类别编码。它与反射率、云概率有不同的含义，不能直接当作地物真值。新库在 `assets.bands` 选择 `scl` 即可同库归档，参见[十个光谱波段与 SCL 配置](config/tessera10_scl_native.example.yaml)。

已有光谱库要补齐 SCL，请单独保存为质量 Zarr 的 `20m/scl(time,y,x)`。普通续写不能改变原有波段集合。

1. 冻结已选场景与源资产清单，按[质量任务模板](config/quality_companion.example.yaml)填写光谱根目录、质量目录、专用缓存和清单摘要。任务不会自动生成冻结清单，模板占位符必须替换。
2. 在独立的 **Python 3.12.13** 环境按[版本锁](config/quality_environment.lock.json)执行 `python -m pip install -r config/requirements-quality.txt -e ".[dev]"`。保留原有版本绑定。
3. 将[父任务模板](config/pipeline_scl.example.yaml)另存为 `config/local/pipeline_scl.yaml`，根据实际位置填写光谱库与质量任务配置路径。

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

父任务和质量任务的相对路径分别以各自 YAML 所在目录为准。`--dry-run` 核对配置和身份，不发起实时下载。**第二条命令会联网，每批最多新增 8 景**。绑定不变时重跑会跳过已接受景，`partial` 表示仍有未补齐场景。也可直接调用 `backfill_quality`。

设 `enabled: false` 可跳过配套生产并保留已有数据。新建光谱库应先关闭配套任务，运行 `spectral.job_config`，完成并冻结选景后将其设为 `null` 并启用 SCL。

每景写入后重新读取 Zarr，与源 TIFF **逐像元比较**，验收通过后释放本任务的 TIFF 缓存。最终保留质量 Zarr、目录、`quality_links.parquet` 和 `companion.json`。

在稳定批次上，用 GRiTS-Resolver 的 `s2_quality_root` 按集合、瓦片和 `item_id` 配对，分别解析 10 m 光谱、20 m 光谱和 20 m SCL 的索引。SCL 应与 20 m 光谱网格一致。缺少质量记录时保留未知状态，SCL 0 为无数据。`quality_valid` 只表示质量覆盖，判断晴空或按月合成前仍须按用途筛选像元。见 [SCL 使用说明](docs/SCL_USAGE_ZH.md)。

## 可选生产记录与增量更新

参照 [S2/SCL 生产记录](docs/PROVENANCE_PRODUCTION_ZH.md)，在原生光谱配置中开启 `metadata.provenance.enabled`，即可把来源、实际数值处理、代码摘要、场景／分辨率组索引和写入代次保存在数据根的 `provenance/`。见 [可运行配置模板](config/provenance_native.example.yaml)。填写自己的区域和路径后使用原 `process_scenes` 入口。

追加时保留 `dataset_id`，使用新 `run_id` 和 `output.existing_item: skip`。同身份替换需新 `run_id` 及 `output.existing_item: overwrite`。新增记录保留历史像元。替换会直接修改目标场景，系统不会自动备份原影像。中断后沿用原运行标识、配置、代码和环境，按收据恢复 Catalog／元数据，未确认写入保留 pending，避免重复下载或冒认成功。

使用独立 SCL 库时，建议先用 `--dry-run` 检查绑定。光谱更新后可用 `rebind_quality --config ... --run-id ...` 重新核验旧 SCL，生成独立配对发布，保留旧绑定和像元。**配套 Resolver 支持新配对，需显式设置 `s2_quality_pairing="current"`，默认仍为旧 v1。** 读取和迁移用法见 [Resolver 说明](https://github.com/ottoKae/GRiTS-Resolver/blob/main/docs/PROVENANCE_READING_ZH.md)。支持范围与恢复限制见上方的生产记录说明。验收报告只保存在本地 `docs/reports/`。

启用生产记录时，使用本地源缓存，按景串行写入原生分组 Zarr，可并发下载波段。关闭月合成、像元去云、预览和额外 TIFF 输出。交付时保持数据、目录、生产记录及质量配对的相对结构。历史缺失记录保持未知，现有元数据无法代替全库像元校验。

## 断点续传

- 缓存通过 `*.tif.source.json` 绑定 collection、item、资产及稳定 URL，复用前核对大小和 SHA-256。上游声明的 `file:size`、SHA-256 multihash 也会校验。临时签名更新不影响复用，版本查询参数仍参与来源判断。来源改变、文件损坏或旧缓存没有收据时重新下载。这会增加本地读盘和首次升级的下载量。
- `.part` 断点同样绑定来源，不会把未知或其他版本的半成品接到新下载上。源站未提供校验和时，本地 SHA-256 只证明缓存未变，不能发现同一稳定 URL 背后的未声明替换。
- 每景的所有分辨率组共同提交。任一波段失败会回滚该场景的数组尾部。
- 只有全部波段成功后才更新时间轴和 `s2grits_resume_state.json`。
- 兼容读取旧 store 的 `s2grits_metadata.json`，新写入统一使用新名称。
- 已有非空数组但提交记录缺失或损坏时，续写直接拒绝，不截断影像。请先从可信备份恢复记录。恢复不到时保留原库，另建输出目录。
- 每个归档的波段和分辨率组在首次写入后固定。普通续写不允许增删波段。补齐 SCL 使用独立质量库。检查会覆盖库内实际存在的全部波段，不能用缩小配置隐藏不一致。
- `process_scenes` 先输出结果 JSON，再在审计不通过或瓦片 `failed/partial` 时以退出码 `1` 结束。批处理应检查该退出码。独立质量补齐显式限量产生的 `partial` 仍表示已发布一个完整批次、全量尚未完成。

## 测试

```sh
python -m pip install -e ".[dev]"
python tools/check_public.py
python -B tests/run.py
```

公开文件检查会核对本地链接、禁止发布的文件、常见凭据和工作站路径，只报告位置与类别。发布前另行复核差异、Git 历史、源码包及 wheel 内容，独立安装 wheel 后执行 `s2grits --help`。反馈问题请提供脱敏配置和最小示例。真实数据、签名链接、凭据和运行日志请留在本机。

测试入口会隔离临时数据，报告写入 `tests/reports/`。公开测试放在 `tests/`，依赖历史材料的 `tests/local/` 不随仓库发布。通用模板放在 `config/`，私有配置放在 `config/local/`，公共指南放在 `docs/`，诊断与验收记录仅保存在本地。

契约测试采用 GRiTS-Resolver 0.4.0rc1。在同一个 Python 环境安装固定提交并检查版本。

```sh
python -m pip install "grits-resolver @ git+https://github.com/ottoKae/GRiTS-Resolver.git@32a8d51e66dc1ce896fe27681ef498e5cdffb1d7"
python tools/verify_grits_resolver.py --expected-version 0.4.0rc1
```

本地联调也可用 `python -m pip install -e ./path/to/GRiTS-Resolver` 指定兼容源码目录。执行 `python -B tests/run.py --integration` 验收配套读取。该模式缺少依赖会直接失败，默认测试中的跳过项不能证明集成兼容。

## 更多文档

[原生存储实现（英文）](docs/NATIVE_IMPLEMENTATION.md) · [SCL 质量层](docs/SCL_USAGE_ZH.md) · [生产记录](docs/PROVENANCE_PRODUCTION_ZH.md) · [无损压缩](docs/LOSSLESS_COMPRESSION_ZH.md) · [逐景读取](docs/SINGLE_SCENE_READING_ZH.md) · [MGRS 网格生成](docs/GLOBAL_MGRS_GRID_10M_ZH.md)

## 授权状态

Copyright 2026 ottoKae。

S2-GRiTS 采用 [PolyForm Noncommercial License 1.0.0](LICENSE)。超出该许可证授权范围的商业使用需另行取得授权，见 [商业授权说明](LICENSE-COMMERCIAL.md)。这些条款针对软件的使用和分发。上游卫星数据与第三方依赖仍遵循各自条款。代码不按授权类别限制功能。
