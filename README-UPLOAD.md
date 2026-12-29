# OpenStarbound-HD 上传包（2026-12-29）

此目录只放上传用 ZIP 与校验文件。高清包 `hd-packs` 未包含，另行上传。
上游项目：[OpenStarbound/OpenStarbound](https://github.com/OpenStarbound/OpenStarbound)。

| 文件 | 内容 | 压缩后大小 | SHA-256 |
|---|---|---:|---|
| `OpenStarbound-HD-Client-20261229.zip` | 客户端运行文件（`winHD`）+ 引擎资产包 `assets/opensb.pak` + 手柄模组 `ControllerKit.pak`/`ControllerKit_CN.pak`；不含高清包/缓存/7 个非必需 DLL | 21,531,469 bytes | `27edc1beb2499ceba3ec5a78f62782d27a12a1bd1e4d750f011f9bac70182a0e` |
| `OpenStarbound-HD-Tools-20261229.zip` | 材质高清化工具：33 个核心脚本、17 个批处理入口、25 个 HD 配置、xBRZ 源码/预编译 DLL、2 个模型权重、手册 | 124,381,379 bytes | `91f4489fb5ee589365fc01cfa26154dcf4f288ceaf57d1134b113b9b9ec17774` |
| `OpenStarbound-HD-Localization-20261229.zip` | 汉化工具：`StarboundLocalization.exe`、16 个 Python 源码文件、测试、管理器/运行时 README、词库样例、分析报告 | 12,887,363 bytes | `a24852aa4275d739ff6fd7d1a3d708804a8dfc2dd36b1d2f0770b4c134f61988` |
| `OpenStarbound-HD-Source-20261229.zip` | 源码快照：客户端/服务端引擎、工具脚本、HD 配置、模组源码、本地化源码、文档（不含 SDK 二进制、模型、HD 包、运行数据） | 15,535,971 bytes | `839c8e1f1250c1e456ce380d266b92c6a1af9490e266bfa432ca9c2e45d8ca85` |

> 客户端包修订记录：2026-12-29 13:26 增补 `assets/opensb.pak`（与正式游戏 assets 内文件逐字节一致）与 `mods/ControllerKit.pak`/`ControllerKit_CN.pak`（解包后与权威源 compat/ 逐文件哈希一致，50+9 文件）；随后刷新包内中英文 README、使用说明与 SHA256SUMS（二进制未改），本表哈希为最终值。原始版本备份于工作工程 `runtime/round65-github/backup/`。

## 各包摘要

### 1. 客户端包

- 含 `winHD/starbound.exe`（R62，SHA-256 `01F8DA39…436324`）、`SDL3.dll`、`steam_api64.dll`、`discord_game_sdk.dll`、`msvcp140.dll`、`vcruntime140.dll`、`vcruntime140_1.dll`、`sbinit.config`、`HD-Standard.cmd`、中英文 `使用说明.txt`、`hd-packs/` 空占位目录。
- 另含 `assets/opensb.pak`（OpenStarbound 引擎自身资产包，放入游戏 `assets/`）与 `mods/ControllerKit.pak`（英文基础 v1.2）、`mods/ControllerKit_CN.pak`（中文补丁 v1.0，可选，放入游戏 `mods/`）。
- **不含** `hd-packs` 高清包内容、`hd-cache`；另附 `README.md`（中英文）与 `THIRD_PARTY_NOTICES.md`。
- 已验证：无高清包时仍可启动并完成 600 次世界更新、`[Error]` 0；有 27 个 HD 包时正常挂载并进入世界。详见包内 README 与工作工程 `reports/round64/`。

### 2. 材质高清化工具包

- 离线生产/打包/校验工具快照，**不是**游戏客户端，不含任何 HD 包、原版资产、生成纹理或测试存档。
- 含两份模型权重（`4x-Fatal-Pixels.pth`、`4x_PixelPerfectV4_137000_G.pth`，约 134 MB）、核心 Python 脚本、xBRZ 源代码与许可证、`upscale.dll`、HD 批处理配置与包装器、`requirements.txt`、详细 README。
- 已做：33 个 Python 脚本语法编译、模型哈希核对、`upscale.dll` 依赖/加载检查、`HD-ENV.cmd` 环境默认值检查；**未重新执行完整 GPU 离线生产流程**。
- 原工程的 `reports/`、`previews/`、`runtime/ai-pack/`、探针脚本和本机缓存不在此包；部分打包阶段需要这些状态，须先按流程生产/扫描生成。

### 3. 汉化工具包

- 图形程序 `StarboundLocalization.exe`（PyInstaller onefile，13,075,884 bytes，SHA-256 `11EB72B3…B7F3C2`），源码在 `manager/`，运行时词库说明/样例在 `runtime-localization/`。
- 另附 `ANALYSIS.md`、`THIRD_PARTY_NOTICES.md`、管理器 README。
- **不含**原机生成的 `reports/`（约 56.19 MB：扫描缓存、480 个补丁、4 个 PAK、Qwen 校对输出等，含第三方文本/本机路径）；首次需重新扫描生成。
- 源码/EXE 内仍有本机默认路径（Steam 路径、DSH、llama.cpp/GGUF）；公开分发前建议清理并重建 EXE。工具不执行模组 Lua；可选在线/本地模型仅在用户确认后使用，密钥不写入本工具。
- 已做：16 个 Python 文件语法编译、EXE 哈希/格式检查；未重跑 GUI 全流程和真实 API。

### 4. 源码包

- 含 `engine/`（客户端/服务端源码、CMake、vcpkg manifest、`.github` 工作流、`assets/opensb`、文档、MSVC 兼容头）、`tools/`、`hd-tools/`、`compat/`、`hud27/`、`docs/`、`build.cmd`、`.gitignore`、`README.md`、`LICENSING-NOTICE.md`、`SDK-PREREQUISITES.md`。
- **未含** Steamworks/Discord SDK 二进制和大部分 SDK 头文件（按 SDK 文档自备）；未含 build-hd、vcpkg_installed、dist、模型、HD 包、报告/缓存/存档、管理器 EXE/reports。
- 2283 个内容文件；脚本语法编译零错误。未在本包上重新执行 CMake/服务端构建；服务端 `starbound_server` 目标存在但原工程本地未构建/验证。当前工程没有 Git 历史，也没有明确 LICENSE（上游元数据 `license: null`）。

## 上传前提醒

1. **授权**：OpenStarbound/Starbound 派生代码、Steamworks/Discord SDK、模型权重、游戏/模组素材的再分发权尚未明确；上游仓库 [OpenStarbound/OpenStarbound](https://github.com/OpenStarbound/OpenStarbound) 未声明许可证。公开分发前请确认各方许可；本次上传按用户决定以公开仓库进行，仓库内已附授权提醒（LICENSING-NOTICE）。
2. **高清包另行上传**：四个包都不含 `hd-packs` 内容；当前正式目录 27 个 pak 与 `inventory.json` 的 29 条记录不一致（缺 `[Colony]Starlu's Colony Overhaul_HD.pak` 与 `[Race]Neki_HD.pak`），上传高清包时请核对。
3. **大文件**：工具包约 124.4 MB，超过 git 普通文件 100 MB 上限，四个 ZIP 均以 GitHub Release 资产发布；其余三个包均小于 25 MB。
4. 每个包内都有 `SHA256SUMS.txt`（包内文件）和 README；本目录的 `SHA256SUMS.txt` 校验四个 ZIP。

完整审计与验证记录见工作工程 `reports/round63/README.md`、`reports/round64/README.md`、`reports/round65/README.md`。

---

# OpenStarbound-HD upload packages (2026-12-29)

This directory holds only the upload ZIPs and checksums. HD texture packs (`hd-packs`) are NOT included and are published separately.
Upstream project: [OpenStarbound/OpenStarbound](https://github.com/OpenStarbound/OpenStarbound).

| File | Contents | Size (compressed) | SHA-256 |
|---|---|---:|---|
| `OpenStarbound-HD-Client-20261229.zip` | Client runtime (`winHD`) + engine asset pack `assets/opensb.pak` + controller mods `ControllerKit.pak`/`ControllerKit_CN.pak`; no HD packs/cache/7 non-essential DLLs | 21,531,469 bytes | `27edc1beb2499ceba3ec5a78f62782d27a12a1bd1e4d750f011f9bac70182a0e` |
| `OpenStarbound-HD-Tools-20261229.zip` | HD texture production tools: 33 core scripts, 17 batch entry points, 25 HD configs, xBRZ source/prebuilt DLL, 2 model weights, manuals | 124,381,379 bytes | `91f4489fb5ee589365fc01cfa26154dcf4f288ceaf57d1134b113b9b9ec17774` |
| `OpenStarbound-HD-Localization-20261229.zip` | Localization workbench: `StarboundLocalization.exe`, 16 Python sources, tests, manager/runtime READMEs, dictionary samples, analysis report | 12,887,363 bytes | `a24852aa4275d739ff6fd7d1a3d708804a8dfc2dd36b1d2f0770b4c134f61988` |
| `OpenStarbound-HD-Source-20261229.zip` | Source snapshot: client/server engine, tool scripts, HD configs, mod sources, localization sources, docs (no SDK binaries, models, HD packs, runtime data) | 15,535,971 bytes | `839c8e1f1250c1e456ce380d266b92c6a1af9490e266bfa432ca9c2e45d8ca85` |

> Client package revision: at 13:26 on 2026-12-29 the package gained `assets/opensb.pak` (byte-identical to the deployed game's copy) and `mods/ControllerKit.pak`/`ControllerKit_CN.pak` (unpacked contents match the authoritative `compat/` sources hash-for-hash, 50+9 files). The in-package bilingual README, quick-start notes and SHA256SUMS were then refreshed (binaries untouched); the hash above is final. The original version is backed up in the working project's `runtime/round65-github/backup/`.

## Package summaries

1. **Client** — R62 `starbound.exe` (`01F8DA39…436324`) + 6 runtime DLLs + `HD-Standard.cmd` + `sbinit.config` + bilingual quick-start + empty `hd-packs/` placeholder; plus `opensb.pak` (place into the game's `assets/`) and ControllerKit EN/CN paks (place into `mods/`; CN optional). Verified: launches and completes 600 world updates with `[Error]` 0 even without HD packs; mounts 27 HD packs normally when present. See the in-package README and `reports/round64/`.
2. **Tools** — offline HD production/packing/QA snapshot, NOT a game client; includes two model weights (~134 MB), core scripts, xBRZ source + license, `upscale.dll`, batch wrappers, `requirements.txt`. Syntax/model-hash/DLL-load checks passed; the full GPU production pipeline was NOT re-run. Prior-stage `reports/`/`runtime/ai-pack` state is not bundled and must be regenerated per the manuals.
3. **Localization** — `StarboundLocalization.exe` (PyInstaller onefile, `11EB72B3…B7F3C2`) + full Python sources in `manager/` + runtime dictionary samples. Machine-generated `reports/` (~56.19 MB, third-party text/local paths) excluded; rescan on first use. Local default paths remain in source/EXE — clean and rebuild before wider distribution. The tool never executes mod Lua; optional AI backends run only after explicit user choice.
4. **Source** — engine client/server sources, CMake/vcpkg manifests, CI workflows, tools, HD configs, mod sources (`compat/`, `hud27/`), docs, `build.cmd`, `LICENSING-NOTICE.md`, `SDK-PREREQUISITES.md`. Steamworks/Discord SDK binaries/most headers, build trees, models, HD packs and runtime data excluded. 2283 content files; Python syntax checks clean; CMake/server build NOT re-run on this snapshot; no Git history and no explicit LICENSE (upstream metadata `license: null`).

## Pre-upload notes

1. **Licensing** — redistribution rights for the Starbound-derived code, Steamworks/Discord SDKs, model weights and game/mod assets are unresolved; the upstream repository declares no license. Per the owner's decision this upload goes to a public repository with a licensing notice included; confirm all rights before wider distribution.
2. **HD packs separate** — none of the four packages contains `hd-packs` content. The live directory currently has 27 paks vs 29 records in `inventory.json` (missing `[Colony]Starlu's Colony Overhaul_HD.pak` and `[Race]Neki_HD.pak`); reconcile when publishing HD packs.
3. **Large file** — the Tools ZIP (~124.4 MB) exceeds git's 100 MB regular-file limit, so all four ZIPs are published as GitHub Release assets; the other three are each under 25 MB.
4. Every package contains its own `SHA256SUMS.txt` and README; this directory's `SHA256SUMS.txt` verifies the four ZIPs.

Full audit/verification records: working project `reports/round63/README.md`, `reports/round64/README.md`, `reports/round65/README.md`.