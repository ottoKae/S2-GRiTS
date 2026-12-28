# Contributing to S2-GRiTS

[English README](README.md) · [中文说明](README.zh-CN.md) · [GitHub issues](https://github.com/ottoKae/S2-GRiTS/issues)

## Reporting a problem · 反馈问题

Include the operating system, Python and package versions, the smallest command that reproduces the issue, a sanitized configuration and expected versus observed results. Keep datasets, raw logs, credentials, signed URLs and private paths out of issues, commits and packages.

请提供操作系统、Python 和软件版本、最小复现命令、脱敏配置、预期结果和实际结果。真实数据、原始日志、凭据、签名链接及个人路径请留在本机。

## Local checks · 本地检查

Use a Python 3.12 environment at the repository root. The runner isolates scratch data in `.test-tmp/` and saves reports under `tests/reports/`. Public tests live in `tests/`. Ignored tests in `tests/local/` may need private operational helpers.

在仓库根目录使用 Python 3.12 环境。测试入口将临时数据隔离在 `.test-tmp/`，报告写入 `tests/reports/`。公开测试位于 `tests/`，依赖本机材料的 `tests/local/` 不随仓库发布。

```sh
python -m pip install -e ".[dev]"
python tools/check_public.py
python -B tests/run.py
```

## GRiTS-Resolver

The integration tests use [GRiTS-Resolver](https://github.com/ottoKae/GRiTS-Resolver) 0.4.0rc1. Install the pinned commit with the same interpreter that runs the tests. For local development, you can instead install your compatible checkout with `python -m pip install -e ./path/to/GRiTS-Resolver`.

集成测试使用 GRiTS-Resolver 0.4.0rc1。请在同一 Python 环境安装下列固定提交，核对版本后执行集成测试。本地联调也可用 `python -m pip install -e ./path/to/GRiTS-Resolver` 安装兼容的源码目录。

```sh
python -m pip install "grits-resolver @ git+https://github.com/ottoKae/GRiTS-Resolver.git@32a8d51e66dc1ce896fe27681ef498e5cdffb1d7"
python tools/verify_grits_resolver.py --expected-version 0.4.0rc1
python -B tests/run.py --integration
```

Integration mode fails on missing dependencies. A skipped test in a standalone run leaves compatibility unverified. For SCL companion jobs, follow the [locked environment instructions](docs/WORKFLOWS.md#adding-scl-to-an-existing-cube) first.

集成模式缺少依赖会直接失败。默认测试中的跳过项不能证明集成兼容。独立 SCL 任务请先按[质量层指南](docs/SCL_USAGE_ZH.md)准备锁定环境。

## Before opening a pull request · 提交前检查

- Keep portable templates in `config/`, private jobs in `config/local/` and public guides in `docs/`. Keep local evidence in ignored `docs/reports/` or `tooling/diagnostics/`.
- Update both READMEs together. Check relative links, code examples and image layout. For a new example, document the source, grid, period and quality selection.
- Review the staged diff and Git history. `tools/check_public.py` checks local links, prohibited files, common credentials and workstation paths in tracked and nonignored files. It reports locations and categories without printing matches. Ignoring a file leaves its history intact.
- For packaging changes, review `MANIFEST.in`, build the source distribution and wheel, inspect both archives and install the wheel in a fresh environment. Run `s2grits --help`. Source packages have their own inclusion rules.

- 通用模板放在 `config/`，私有任务放在 `config/local/`，公共指南放在 `docs/`。本地证据放在已忽略的 `docs/reports/` 或 `tooling/diagnostics/`。
- 同步更新中英文 README，核对相对链接、可运行示例和图片排版。新增案例要说明来源、网格、时间范围和质控方法。
- 复核暂存差异和 Git 历史。`tools/check_public.py` 检查受跟踪及未忽略文件中的本地链接、禁止发布的文件、常见凭据和工作站路径，只报告位置与类别。忽略规则不会清除旧提交。
- 涉及打包时，检查 `MANIFEST.in`，构建并检查源码包和 wheel，再在独立环境安装 wheel 并执行 `s2grits --help`。源码包有独立的收录规则。
