# OpenStarbound-HD

**Starbound 高清材质客户端 · 完整手柄支持 · 中文本地化工具链**
**4× HD texture client · Full controller support · Chinese localization toolchain for Starbound**

> 上游项目 / Upstream project: **[OpenStarbound/OpenStarbound](https://github.com/OpenStarbound/OpenStarbound)**
> 本项目是 OpenStarbound 的 Windows 派生分支，专注于 4× 高清材质渲染、手柄操作与中文本地化。
> This project is a Windows fork of OpenStarbound focused on 4× HD texture rendering, controller gameplay and Chinese localization.

---

## 中文说明

### 项目简介

OpenStarbound-HD 在 OpenStarbound（Starbound 1.4.4 源码的开源延续）基础上，提供了三条主线能力：

1. **4× 高清材质渲染**
   - AI 超分（PixelPerfectV4 / Fatal Pixels 模型）+ 程序化超分兜底，覆盖物体、人物、服装、怪物、地形、植物、图标界面、背景过场 8 大类素材；
   - 专用 **OSBHD401** 高清包格式，按需读取、磁盘缓存、显存预算与上传节流，保持原像素透明度与游戏逻辑尺寸不变；
   - 基础地形连续两次 Scale2x，动画帧专用修正规则（`frames20.tsv`），液体/矿层/背景分别处理；
   - 世界更新与渲染分离：固定 60 Hz 模拟 + 相机/实体插值，高刷屏不被模拟拖累；
   - **F7** 打开 HD 面板：原版/4× 一键切换、模型与类别开关、纹理预算（默认 1024 MiB）、磁盘缓存（默认 512 MiB）、性能统计。

2. **完整手柄支持（ControllerKit）**
   - SDL3 + Windows XInput 双路径，热插拔、断连/失焦/切窗状态清理；
   - 标题菜单、角色创建（文本焦点自动让位手柄）、任务弹窗、背包/箱子/商店/制作全网格导航，物品连移、长按、跨窗转移、每窗位置记忆；
   - POV 动作轮盘、LB 科技轮盘、HUD 快捷栏，鼠标/键盘随时接管并清理临时层；
   - 上下文指南提示（`ctrlkitGuide` 的 ui/world/persistent 三开关），绑定界面可自定义按键；
   - **英文基础版 v1.2 + 独立简体中文补丁 v1.0**：两包并存即中文，移出 CN 包即英文，C++ 原生提示同步本地化。

3. **中文本地化工具链**
   - 图形化汉化管理器 `StarboundLocalization.exe`：静态扫描模组（不执行 Lua）、Lua/配置文本提取、草稿校对、按模组打包 `_CN.pak`、备份回滚；
   - 可选 AI 批译（本地 llama.cpp / LM Studio / Ollama / 在线 API，均需用户主动选择，密钥不落盘）；
   - 运行时词库支持动态文本。

### 下载

四个发布包在 **[Releases](https://github.com/981011775/OpenStarbound-HD/releases)** 页面下载（最新：[v2026.12.29-r62](https://github.com/981011775/OpenStarbound-HD/releases/tag/v2026.12.29-r62)）：

| 包 | 用途 | 大小 |
|---|---|---:|
| `OpenStarbound-HD-Client-20261229.zip` | **玩家下载这个**：HD 客户端 + 引擎资产包 + 手柄模组（英文/中文） | 20.5 MB |
| `OpenStarbound-HD-Tools-20261229.zip` | 材质高清化离线生产工具（AI 模型、脚本、xBRZ、打包校验） | 118.6 MB |
| `OpenStarbound-HD-Localization-20261229.zip` | 汉化管理器（EXE + 源码 + 词库样例） | 12.3 MB |
| `OpenStarbound-HD-Source-20261229.zip` | 源码快照（引擎/工具/模组源码，不含 SDK 二进制与模型） | 14.8 MB |

> ⚠️ **高清贴图包（`hd-packs`）不包含在以上任何包中**，将另行发布。客户端没有高清包也能启动（内置回退渲染），但要看到 4× 高清效果必须安装高清包。
> 校验：Release 中的 `SHA256SUMS.txt` 对应四个 ZIP；每个 ZIP 内另有包内文件清单。

### 快速开始（玩家）

1. 需要自有且合法的 Starbound 安装（Steam 版即可），先退出游戏。
2. 解压客户端包：`winHD` 合并到 `Starbound\winHD`；`assets\opensb.pak` 放入 `Starbound\assets\`；`mods\ControllerKit.pak`（及可选的 `ControllerKit_CN.pak`）放入 `Starbound\mods\`。
3. 将高清包解压到 `Starbound\winHD\hd-packs`（含 `frames20.tsv`、`inventory.json`）。
4. 双击 `winHD\HD-Standard.cmd` 启动。F7 打开 HD 面板。

详细步骤、手柄操作表、工具与构建说明见 **[docs/USAGE.zh-CN.md](docs/USAGE.zh-CN.md)**。

### 验证状态（截至 2026-12-29，R62–R64）

- 客户端：正式 EXE + 27 个 HD 包隔离冒烟 `HD23 mounted=27 entries=318922`、GPU probe errors=0、600 次世界更新、`[Error]` 0、正常退出；无高清包/无环境变量场景同样通过。
- 手柄：中文/英文候选与部署后探针全部通过（819 项本地化检查 0 失败）；角色创建、任务弹窗、轮盘、指南等以合成输入验证。
- **未验证项**：实体手柄完整流程验收、部分历史回归（需完整模组环境）、工具包完整 GPU 生产流程重跑、源码包 CMake 重建与服务端构建。详见各包内 README。

### 授权与分发提醒

- 本项目**暂无明确 LICENSE**；上游 [OpenStarbound/OpenStarbound](https://github.com/OpenStarbound/OpenStarbound) 仓库元数据亦未声明许可证（`license: null`），其代码派生自 Starbound 1.4.4 源码归档。
- 客户端包含 Steamworks/Discord SDK 运行库；工具包包含第三方 AI 模型权重（xBRZ 源码附其许可证）。**再分发前请自行确认上游、SDK、模型与游戏/模组素材的权利**。
- 本仓库不包含任何原版游戏资产、第三方模组本体或玩家存档。
- 详见 **[LICENSING-NOTICE.md](LICENSING-NOTICE.md)** 与各包内 `THIRD_PARTY_NOTICES.md`。

### 文档导航

- [详细使用说明（中文）](docs/USAGE.zh-CN.md)
- [Detailed usage guide (English)](docs/USAGE.en.md)
- [更新历史 / Changelog](CHANGELOG.md)
- [授权提醒 / Licensing notice](LICENSING-NOTICE.md)
- [上传包清单 / Package manifest](README-UPLOAD.md)

---

## English

### Overview

OpenStarbound-HD builds on [OpenStarbound](https://github.com/OpenStarbound/OpenStarbound) (the open-source continuation of the Starbound 1.4.4 source) with three pillars:

1. **4× HD texture rendering**
   - AI upscaling (PixelPerfectV4 / Fatal Pixels models) with procedural fallback, covering 8 asset categories: objects, characters, outfits, monsters, terrain, plants, icons/UI, backgrounds/cutscenes;
   - Dedicated **OSBHD401** HD pack format with on-demand reads, disk cache, VRAM budget and upload throttling; original pixel alpha and game logic sizes are preserved;
   - Two Scale2x passes for continuous base terrain, dedicated animation-frame correction rules (`frames20.tsv`), separate handling for liquids/ores/backgrounds;
   - Simulation decoupled from rendering: fixed 60 Hz world updates with camera/entity interpolation, so high-refresh displays are not limited by simulation;
   - **F7** opens the HD panel: vanilla/4× toggle, model & category switches, texture budget (default 1024 MiB), disk cache (default 512 MiB), performance stats.

2. **Full controller support (ControllerKit)**
   - SDL3 + Windows XInput dual paths, hot-plug, clean state on disconnect/focus loss/window switch;
   - Title menu, character creation (text focus auto-yields to gamepad), quest popups, full grid navigation for inventory/chests/shops/crafting, item multi-move, hold-to-repeat, cross-window transfers, per-window position memory;
   - POV action wheel, LB tech wheel, HUD quickbar; mouse/keyboard take over at any time and dismiss temporary layers;
   - Contextual guide hints (`ctrlkitGuide` ui/world/persistent switches) and a rebindable keys UI;
   - **English base v1.2 + standalone Simplified Chinese patch v1.0**: install both for Chinese, remove the CN pak for English; native C++ prompts are localized too.

3. **Chinese localization toolchain**
   - GUI workbench `StarboundLocalization.exe`: static mod scanning (never executes Lua), Lua/config text extraction, draft review, per-mod `_CN.pak` packing, backup & rollback;
   - Optional AI batch translation (local llama.cpp / LM Studio / Ollama / online APIs — always user-initiated, keys never stored);
   - Runtime dictionaries for dynamic text.

### Downloads

Get the four packages from **[Releases](https://github.com/981011775/OpenStarbound-HD/releases)** (latest: [v2026.12.29-r62](https://github.com/981011775/OpenStarbound-HD/releases/tag/v2026.12.29-r62)):

| Package | Purpose | Size |
|---|---|---:|
| `OpenStarbound-HD-Client-20261229.zip` | **Players want this**: HD client + engine asset pack + controller mods (EN/CN) | 20.5 MB |
| `OpenStarbound-HD-Tools-20261229.zip` | Offline HD texture production tools (AI models, scripts, xBRZ, packing/QA) | 118.6 MB |
| `OpenStarbound-HD-Localization-20261229.zip` | Localization workbench (EXE + sources + dictionary samples) | 12.3 MB |
| `OpenStarbound-HD-Source-20261229.zip` | Source snapshot (engine/tools/mod sources; no SDK binaries or models) | 14.8 MB |

> ⚠️ **HD texture packs (`hd-packs`) are NOT included in any package** and will be published separately. The client launches without them (built-in fallback rendering), but actual 4× visuals require the HD packs.
> Verify downloads with `SHA256SUMS.txt` in the release; each ZIP also carries an internal file manifest.

### Quick start (players)

1. Own a legal Starbound installation (Steam works); quit the game first.
2. Extract the client package: merge `winHD` into `Starbound\winHD`; copy `assets\opensb.pak` into `Starbound\assets\`; copy `mods\ControllerKit.pak` (and optionally `ControllerKit_CN.pak`) into `Starbound\mods\`.
3. Extract the HD packs into `Starbound\winHD\hd-packs` (must include `frames20.tsv`, `inventory.json`).
4. Double-click `winHD\HD-Standard.cmd`. Press F7 for the HD panel.

Full instructions, controller mapping tables, tooling and build notes: **[docs/USAGE.en.md](docs/USAGE.en.md)**.

### Verification status (as of 2026-12-29, R62–R64)

- Client: isolated smoke with the official EXE + 27 HD packs — `HD23 mounted=27 entries=318922`, GPU probe errors=0, 600 world updates, `[Error]` 0, graceful exit; no-HD-packs and no-env-var scenarios also pass.
- Controller: EN/CN candidate and post-deployment probes all pass (819 localization checks, 0 failures); character creation, quest popups, wheels and guides verified with synthetic input.
- **Not yet verified**: physical-gamepad full playthrough acceptance, some historical regressions (need the full mod environment), a full GPU production re-run of the Tools package, CMake rebuild/server build of the Source package. See each package's README.

### Licensing & distribution notice

- This project **has no explicit LICENSE yet**; the upstream [OpenStarbound/OpenStarbound](https://github.com/OpenStarbound/OpenStarbound) repository also declares no license (`license: null` in API metadata); its code derives from the Starbound 1.4.4 source archive.
- The client ships Steamworks/Discord SDK runtimes; the Tools package ships third-party AI model weights (xBRZ source retains its license). **Confirm upstream, SDK, model and game/mod asset rights before redistributing.**
- This repository contains no vanilla game assets, third-party mod bodies or player saves.
- See **[LICENSING-NOTICE.md](LICENSING-NOTICE.md)** and each package's `THIRD_PARTY_NOTICES.md`.

### Documentation

- [Detailed usage guide (English)](docs/USAGE.en.md)
- [详细使用说明（中文）](docs/USAGE.zh-CN.md)
- [Changelog / 更新历史](CHANGELOG.md)
- [Licensing notice / 授权提醒](LICENSING-NOTICE.md)
- [Package manifest / 上传包清单](README-UPLOAD.md)