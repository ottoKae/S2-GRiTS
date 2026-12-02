<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/logo-dark.svg">
    <img src="assets/logo.svg" width="224" height="189" alt="S2-GRiTS，橙色轨道环绕三层原生分辨率网格">
  </picture>
</p>
<p align="center"><em>可供智能体直接访问的 Sentinel-2 时空数据立方体。</em><br>
<em>按 MGRS 瓦片组织 Zarr 数组，分别保留 10、20 和 60 m 原生格网。</em></p>
<p align="center"><a href="README.md">English</a> | <strong>简体中文</strong></p>
<p align="center">
  <a href="pyproject.toml"><img src="https://img.shields.io/badge/Python-3.12-3776AB?logo=python&amp;logoColor=white" alt="Python 3.12"></a>
  <a href="pyproject.toml"><img src="https://img.shields.io/badge/package-0.2.0-orange" alt="软件包版本 0.2.0"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-PolyForm%20NC-green" alt="PolyForm Noncommercial 1.0.0 非商业许可证"></a>
</p>
<p align="center"><a href="#原生网格图例">网格图例</a> · <a href="#用自然语言下载">用自然语言下载</a> · <a href="#配置与运行">配置与运行</a> · <a href="#读取-zarr">逐景读取</a></p>

---

## 原生网格图例

标志的三层都表示同一块 60 × 60 m 的地面。自上而下，这块地分别由 1 个、3 × 3 和 6 × 6 个像元覆盖。归档时只写入用户从 [Element 84 Earth Search Collection 1 L2A](https://earth-search.aws.element84.com/v1/collections/sentinel-2-c1-l2a) 中选定的资产。

| 标志图层 | 原生分辨率组 | Sentinel-2 波段或质量层 | Zarr 变量 |
| --- | --- | --- | --- |
| 上层 · 浅蓝 | `60m` | B01（海岸气溶胶）、B09（水汽吸收） | `coastal`、`water_vapor` |
| 中层 · 中蓝 | `20m` | B05、B06、B07、B8A、B11、B12 | `red_edge_1`、`red_edge_2`、`red_edge_3`、`nir_narrow`、`swir_1`、`swir_2` |
| 中层 · 中蓝 | `20m` | 可选的场景分类层（SCL）和云概率层 | `scl`、`cloud_probability` |
| 下层 · 深蓝 | `10m` | B02、B03、B04、B08 | `blue`、`green`、`red`、`nir_broad` |

## 用自然语言下载

安装 S2-GRiTS 后，用具备终端执行能力的助手打开本仓库，就可以通过[下载技能](.agents/skills/s2-grits-download/SKILL.md)提出请求。在 Codex 中也可以直接输入 `$s2-grits-download`。

> 下载 17MPU 瓦片在 2024-07-22 当天整景云量不超过 20% 的影像，最多一景。把 10 m 红光、宽近红外和 20 m SCL 存到仓库旁的 `../s2-grits-data`，复用已归档的场景，最后报告写入和跳过的景数。

## 波段与变量命名

配置文件使用 Earth Search 资产键。Zarr 保留源数据的存储值，并为每个变量记录 `source_band`（Sentinel-2 波段号）和 `source_asset`（STAC 资产键）。B08 和 B8A 分别对应宽近红外 `nir_broad` 和窄近红外 `nir_narrow`。

Parquet 目录使用 schema v7，按分辨率登记独立网格。[GRiTS-Resolver 0.4.0rc1](https://github.com/ottoKae/GRiTS-Resolver) 可同时读取这些原生组及 S1-GRiTS 4.0.0 的目录，在读取阶段映射到明确选定的 S1 10/30 m 格网，并按 UTC 或同月匹配；源格网保持不变。标准波段别名为 `blue`、`green`、`red`、`nir_narrow`、`swir_1`、`swir_2`，详见[对齐指南](https://github.com/ottoKae/GRiTS-Resolver/blob/main/docs/S1_S2_ALIGNMENT_ZH.md)。

按景下载分类层由 `assets.bands` 中的 `scl` 控制。新库可使用[十光谱＋SCL 配置](config/tessera10_scl_native.example.yaml)同库保存。已有光谱库的历史补齐使用下面的独立质量库。

## SCL 独立配套质量层

**原光谱库保持不变，SCL 单独保存为质量 Zarr 的 `20m/scl(time,y,x)`**，保留原生 20 m、`uint8` 和类别 0—11。它相当于每景的一张质量图，不增加 Tessera 的光谱通道数。

1. 用原入选场景的冻结清单准备 [专用配置](config/quality_companion.example.yaml)，填写来源摘要、光谱根、独立质量根及专用缓存。模板的路径和摘要占位值必须替换，不能直接生产；环境须符合 [版本锁](config/quality_environment.lock.json)。
2. 使用新增的 **`process_pipeline`＋`companions.scl.enabled`** 选择是否补齐；也可直接调用 `backfill_quality`。不能给旧光谱配置加上 `scl` 后普通 resume。父任务及专用质量配置的相对路径按各自 **YAML 所在目录**解析。

可选开关配置（完整模板见 [pipeline_scl.example.yaml](config/pipeline_scl.example.yaml)）：

```yaml
workflow: pipeline
spectral:
  root: D:/data/S2-native
  job_config: null  # 复用已有光谱库
companions:
  scl:
    enabled: true  # false：跳过配套生产，不访问或删除质量库
    job_config: ./scl_companion.yaml  # 原冻结质量任务配置
```

```powershell
# 在仓库根运行；先按模板准备本地父任务与质量任务配置
s2grits process_pipeline --config config/local/pipeline_scl.yaml --dry-run
# 以下会实际补齐；同一绑定下重跑跳过已接受景，每次最多新增 64 景
s2grits process_pipeline --config config/local/pipeline_scl.yaml --max-new-scenes 64
```

开关只控制独立质量任务，同库 SCL 仍由 `assets.bands` 控制。新建光谱库须先在开关关闭时运行 `spectral.job_config`，完成并冻结选景后再设为 `null`、开启SCL；当前不自动生成冻结清单。批次输出 `partial` 表示仍有未补齐场景，不能当成全量完成。

3. 每景依次经过源 COG 校验、写 Zarr、重新读取落盘 Zarr 与源 TIFF 的全像元比较、接受后释放本任务 TIFF。最终保留质量 Zarr、Catalog、`quality_links.parquet` 与 `companion.json`；仍存在 TIFF→Zarr 转换，但不长期保留第二套任务 TIFF。
4. 任务暂停并发布稳定版本后，由 [GRiTS-Resolver](https://github.com/ottoKae/GRiTS-Resolver) 的 `s2_quality_root` 按 **collection＋tile＋item_id** 配对读取；10 m 光谱、20 m 光谱、20 m SCL 分别解析时间索引。`quality_valid` 表示质量覆盖有效，**不等于晴空**；缺质量不能当晴空。原生质量筛选应在光谱汇总前完成，月度合成由下游负责。

截至 2026-10-14 核对，Ecuador 案例已完成 **2,430 景／39 瓦片**，稳定发布 `generation=42, complete=true`；这是冻结清单补齐完成，不表示所有月份都有晴空观测。新 pipeline 另完成一景真实 SCL 下载：30,140,100 个像元全量比对零差异，重复执行未重下，任务 TIFF 已释放；另有 15 景生产瓦片的独立重压缩副本通过验证，生产原件未变。随后在全新环境安装公开代码，S2 测试 151 项通过，配套 Resolver 7 项通过、3 项历史数据测试明确跳过；默认 HTTPS 下载器在不注入本地适配器时也通过测试景下载与哈希验证。详细操作、读取示例、恢复规则与本地验收依据见 [SCL 使用说明](docs/SCL_USAGE_ZH.md)。

## 可选生产记录与增量更新

新增 [S2/SCL 生产记录](docs/PROVENANCE_PRODUCTION_ZH.md)：在原生光谱配置中开启 `metadata.provenance.enabled`，即可把来源、实际数值处理、代码摘要、场景／分辨率组索引和写入代次保存在数据根的 `provenance/`。见 [可运行配置模板](config/provenance_native.example.yaml)；填写自己的区域和路径后使用原 `process_scenes` 入口。

默认跳过已有场景；明确的同身份替换需新 `run_id` 及 `output.existing_item: overwrite`。仅增加记录不会改历史像元；真正替换会修改目标场景。中断后按收据恢复 Catalog／元数据，未确认写入保留 pending，避免重复下载或冒认成功。

SCL 仍是独立质量库。光谱更新后可用 `rebind_quality --config ... --run-id ...` 重新核验旧 SCL，生成独立配对发布，保留旧绑定和像元。**配套 Resolver 已支持新配对，需显式设置 `s2_quality_pairing="current"`，默认仍为旧 v1。** 读取和迁移用法见 [Resolver 说明](https://github.com/ottoKae/GRiTS-Resolver/blob/main/docs/PROVENANCE_READING_ZH.md)。支持范围与恢复限制见上方的生产记录说明；运行验收报告仅保存在本地 `docs/reports/`。

## 最简数据结构

数据根目录只保存事实数据和 canonical 目录：

```text
{dataset}/
├── {MGRS_TILE}/
│   ├── catalog.parquet
│   └── scenes_L2A_native/
│       ├── zarr/s2grits_scenes_{MGRS_TILE}_L2A_native.zarr/
│       │   ├── s2grits_resume_state.json
│       │   ├── 10m/{time,x,y,blue,green,red,nir_broad,...}
│       │   ├── 20m/{time,x,y,red_edge_1,...,nir_narrow,swir_1,swir_2,...}
│       │   └── 60m/{time,x,y,coastal,water_vapor,...}
│       └── preview/*.jpg                 # 可选
└── catalog.parquet
```

日志和缓存由配置指定为数据集旁的独立目录：

```text
logs/                                      # 可供多个任务共享
├── S2-GRiTS__dataset-{name}__workflow-scenes-L2A-native__started-{UTC}__pid-{PID}.log
└── S2-GRiTS__dataset-{name}__retry-scenes.parquet # 仅发现缺失时生成
_cache/                                   # 可供多个任务共享
└── {STAC_ITEM_ID}/{asset}.tif
```

默认关闭生产记录的通用场景工作流不生成 `download_manifest`、`download_events`、`run_status`、`run_summary` 或独立审计 JSON。完整过程和错误写入正式日志；`catalog.parquet` 只记录已经成功提交、可供下游读取的产品。缓存负责下载复用，Zarr 内的 `s2grits_resume_state.json` 负责事务提交和场景级断点续传。独立质量补齐入口另存绑定、逐景验收收据及最终发布标识，以保证跨库关联和缓存安全释放。

## Python 3.12 环境

项目严格要求 Python `>=3.12,<3.13`：

```powershell
conda env create -f environment.yml
conda activate py312_s2grits
python -m pip install -e .
```

也可使用 Python 3.12 创建虚拟环境：

```powershell
py -3.12 -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install -e .
```

## 配置与运行

**独立 SCL 质量库另外要求精确环境锁**，普通光谱环境安装不能替代它。使用 Python **3.12.13** 创建环境后，在仓库根执行：

```powershell
python -m pip install -r config/requirements-quality.txt -e ".[dev]"
```

该文件与 `config/quality_environment.lock.json` 对齐；不要修改锁文件绕过旧库的绑定检查。需要配对读取或运行完整集成测试时，另安装下方指定的兼容 Resolver。`backfill_quality --dry-run` 会核对实际版本、清单和数据身份；它不测试实时 HTTPS。

关键配置示例：

```yaml
output:
  base_dir: "D:/data/S2-native"
  logs_dir: "../logs"
  cache_dir: "../_cache"
  existing_store: resume
  zarr_compression:
    cname: zstd
    clevel: 5
    shuffle: shuffle  # byte shuffle
  formats:
    zarr: true
    cog: false
    preview: true
    raw_assets: false
```

相对的 `logs_dir/cache_dir` 以 `output.base_dir` 为基准解析，因此 `../logs` 和 `../_cache` 表示数据集旁的共享目录，不依赖代码仓库或当前工作目录。缓存也可以显式指向独立高速盘。日志文件名包含数据集、工作流、正式启动 UTC 时间与 PID；缓存以全局 STAC Item ID 和资产键组织。若省略配置，默认值就是上述两个相对路径。

新建数据变量默认采用 **Zarr v3 + Blosc/Zstd level 5 + byte shuffle**，保持原生 DN、dtype、nodata 和 `(1,512,512)` 分块（小图幅按边界缩小）。压缩参数省略时仍采用上述默认值。旧数组续写沿用原 codec，并在与配置不同时记录警告；不能通过修改旧数组的 `zarr.json` 转换数据。

压缩配置、旧库副本转换和 resolver 用法见 [无损压缩使用说明](docs/LOSSLESS_COMPRESSION_ZH.md)。压缩倍数取决于内容；相对未压缩数组的倍数不等于相对现有 Zstd 库的额外收益。

```powershell
s2grits doctor --config config/ecuador_17mpu_native_test.yaml --network
s2grits process_scenes --config config/ecuador_17mpu_native_test.yaml
```

仓库中的配置使用通用相对路径。个人数据位置和运行配置放在忽略的 `config/local/` 下，并通过 `--config config/local/<配置名>.yaml` 显式选择。PowerShell 启动脚本按自身位置定位仓库，默认使用当前环境的 `python`，也可用 `-PythonExe` 指定解释器。

## 读取 Zarr

**先选相对轨道，再选具体场景。** 同一 MGRS 瓦片可以有多个轨道；同一轨道也有多个日期和场景。参照 GRiTS-Resolver 的 S1 读取原则，S2 保留这些独立观测，缺测像元不从其他轨道或日期补齐。

```python
from s2grits.reader import list_tracks, list_scenes, read_scene

store = "outputs/pilots/49QHE-20261021/49QHE/scenes_L2A_native/zarr/s2grits_scenes_49QHE_L2A_native.zarr"
print(list_tracks(store))
print(list_scenes(store, relative_orbit=132))
patch = read_scene(
    store, "10m", item_id="S2B_T49QHE_20241126T025722_L2A", relative_orbit=132,
    variables=["red", "green", "blue"], window=(100, 100, 256, 256),
)
red, valid = patch["data"]["red"], patch["valid"]["red"]  # 原生 DN 与源 nodata 掩膜
```

`window` 是该分辨率组的 `(行, 列, 高, 宽)`，返回数组为 `(y,x)`。未指定窗口时读完整单景；多个候选场景时必须提供 `item_id`，不会自动选第一景、取均值或拼接。`valid` 表示数据有效性，不表示无云。云概率 `0%` 是有效值：`cloud_probability` 按同景 SCL 确定覆盖，并保留 `0–100`；缺少同景 SCL 且源声明 `nodata=0` 时保守排除零值，并在 `band_metadata` 中明确报告歧义。新归档把相对轨道、平台和 datatake 身份写入逐景提交记录；旧归档缺少轨道信息时标为未知，仍可按明确的 `item_id` 读取。

完整规则与深圳大学粤海校区 `49QHE` 双轨道测试见 [单轨道单景读取](docs/SINGLE_SCENE_READING_ZH.md)。
当前公开 GRiTS-Resolver 提供明确选景、空间映射和时间匹配；`same_month` 只关联同月观测，不生成日/月合成。`OpticalDailyResolver` 尚未公开发布，不作为本仓库的安装依赖。
三个原生组空间网格不同，直接使用 xarray 时也应分别打开并明确选景：

```python
import xarray as xr

ds10 = xr.open_zarr(store, group="10m", consolidated=False,
                    mask_and_scale=False, use_zarr_fill_value_as_mask=False)
ds20 = xr.open_zarr(store, group="20m", consolidated=False,
                    mask_and_scale=False, use_zarr_fill_value_as_mask=False)

# time_index 来自 list_scenes() 的同一 item_id，不能仅按日期猜测。
scene = next(s for s in list_scenes(store) if s["item_id"] == "S2B_T49QHE_20241126T025722_L2A")
rgb = ds10[["red", "green", "blue"]].isel(time=scene["time_index"])
analysis = ds20[["nir_narrow", "swir_1", "swir_2"]].isel(time=scene["time_index"])
```

不要直接 `xr.merge()` 三个组。跨传感器 resolver 将依据 canonical Parquet 的 `grid_id` 判断完全同网格或需要虚拟重投影，再对时间轴执行显式连接。

## 断点续传

- 缓存通过 `*.tif.source.json` 绑定 collection、item、资产及稳定 URL，复用前核对大小和 SHA-256；上游声明的 `file:size`、SHA-256 multihash 也会校验。临时签名更新不影响复用，版本查询参数仍参与来源判断。来源改变、文件损坏或旧缓存没有收据时重新下载；这会增加本地读盘和首次升级的下载量。
- `.part` 断点同样绑定来源，不会把未知或其他版本的半成品接到新下载上。源站未提供校验和时，本地 SHA-256 只证明缓存未变，不能发现同一稳定 URL 背后的未声明替换。
- 一场景的所有分辨率组共同提交；任一波段失败会回滚该场景的数组尾部。
- 只有全部波段成功后才更新时间轴和 `s2grits_resume_state.json`。
- 兼容读取旧 store 的 `s2grits_metadata.json`，新写入统一使用新名称。
- 已有非空数组但提交记录缺失或损坏时，续写直接拒绝，不截断影像。请先从可信备份恢复记录；恢复不到时保留原库，另建输出目录。
- 每个归档的波段和分辨率组在首次写入后固定。普通续写不允许增删波段；补齐 SCL 使用独立质量库。检查会覆盖库内实际存在的全部波段，不能用缩小配置隐藏不一致。
- `process_scenes` 先输出结果 JSON，再在审计不通过或瓦片 `failed/partial` 时以退出码 `1` 结束；批处理应检查该退出码。独立质量补齐显式限量产生的 `partial` 仍表示已发布一个完整批次、全量尚未完成。

历史回归报告保存在本地 `docs/reports/`，不随仓库发布；可复用的验收逻辑保留在 `tests/`，测试数量应以当前运行结果为准。

## 测试

可复用测试源码保留在 `tests/test_*.py`，纳入版本管理；`tests/data/`、`tests/reports/` 和依赖历史诊断脚本的 `tests/local/` 忽略。安装兼容的 GRiTS-Resolver 后运行：

```powershell
python -B tests/run.py
python tools/check_public.py
```

入口为每次运行创建独立的临时目录，禁用 pytest 缓存和 Python 字节码，报告保存到 `tests/reports/<run-id>/`。`docs/plans/`、`docs/reports/` 和 `tooling/diagnostics/` 中的计划、测试与诊断报告也仅保留本地；公共使用说明放在 `docs/`。

仓库目录职责：`src/` 放包代码，`config/` 放可移植模板，`config/local/` 放工作站配置，`docs/` 放公共说明，`tools/` 放可复用命令工具。历史冻结配置 `config/ecuador40_scl_companion.example.yaml` 为保证生产断点绑定原位保留并单独忽略；不复制或改写其内容。忽略文件不等于删除文件，真实验收记录仍留在本地归档目录。

共同的只读多传感器解析逻辑位于独立 `GRiTS-Resolver` 仓库；S2-GRiTS 继续只负责事实数据生产和安全提交。

并发写入使用共享 `logs/locks/` 中的跨进程锁：缓存按 `STAC item/asset` 加锁，Zarr 按瓦片加锁，tile/global catalog 分别加锁。catalog 通过临时文件加原子替换提交。锁文件是可复用的协调点，不是运行状态或下载清单。

契约测试使用 Resolver 0.4.0rc1，支持原生组读取、同月匹配、生产记录和独立质量配对。固定提交安装与本地联调入口如下：

```powershell
python -m pip install "grits-resolver @ git+https://github.com/ottoKae/GRiTS-Resolver.git@32a8d51e66dc1ce896fe27681ef498e5cdffb1d7"
python tools/verify_grits_resolver.py --expected-version 0.4.0rc1
# 本地联调：
python -m pip install -e ./path/to/GRiTS-Resolver
python tools/verify_grits_resolver.py
python -B tests/run.py --integration
```

Resolver 必须安装到执行测试的同一个 Python 环境；仅有相邻源码文件夹不等于已经安装。`--integration` 会显示实际解释器、Resolver 版本与源码位置，缺依赖直接失败。默认独立测试允许可选依赖缺失时跳过，但这种结果不能替代 S2/SCL 配套读取验收。安装脚本也不再默认选择旧 `v0.1.0`，必须显式指定 `-LocalPath` 或 `-Version`。

## 授权状态

Copyright 2026 ottoKae。

S2-GRiTS 采用 [PolyForm Noncommercial License 1.0.0](LICENSE)。超出该许可证授权范围的商业使用需另行取得授权，见 [商业授权说明](LICENSE-COMMERCIAL.md)。这些条款针对软件的使用和分发；上游卫星数据与第三方依赖仍遵循各自条款。代码不按授权类别限制功能。
