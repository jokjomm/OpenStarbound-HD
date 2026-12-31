# OpenStarbound-HD

**Starbound 高清材质客户端 · 高帧率与性能优化 · 完整手柄支持 · 中文本地化工具链**
**4× HD textures · High-refresh & performance work · Full controller support · Chinese localization toolchain for Starbound**

> ⚠️ **开发中的实验性项目 / Experimental work in progress**
> 本项目大部分代码、材质与文档由 **AI 生成或辅助完成**，**未经过大量系统性测试**：现有验证以隔离环境冒烟测试和合成输入探针为主，覆盖面有限。可能存在未知 bug、性能回退或存档兼容问题。**使用前请备份 `Starbound/storage` 存档**，风险自负。
> Most of the code, textures and documentation in this project were **generated or assisted by AI**, and it has **not been extensively tested**. Current verification is limited to isolated smoke tests and synthetic-input probes. Expect possible bugs, performance regressions or save-compatibility issues. **Back up your `Starbound/storage` saves before use**; proceed at your own risk.

> 上游项目 / Upstream project: **[OpenStarbound/OpenStarbound](https://github.com/OpenStarbound/OpenStarbound)**
> 本项目是 OpenStarbound 的 Windows 派生分支。This is a Windows fork of OpenStarbound.

---

## 中文说明

### 这是什么

OpenStarbound-HD 在 [OpenStarbound](https://github.com/OpenStarbound/OpenStarbound)（Starbound 1.4.4 源码的开源延续）基础上，尝试回答一个问题：**像素风 Starbound 能不能在保持原版逻辑与手感的前提下，拥有 4× 高清材质、高刷流畅度和完整的手柄体验？** 项目围绕四条主线展开：

#### 1. 4× 高清材质渲染

- AI 超分（PixelPerfectV4 / Fatal Pixels 模型）+ 程序化超分兜底，覆盖物体、人物、服装、怪物、地形、植物、图标界面、背景过场 **8 大类素材**；
- 专用 **OSBHD401** 高清包格式：按需读取、磁盘缓存、显存预算与上传节流，**保持原像素透明度与游戏逻辑尺寸不变**；
- 基础地形连续两次 Scale2x，动画帧专用修正规则（`frames20.tsv`），液体/矿层/背景分别处理；
- **F7** 打开 HD 面板：原版/4× 一键切换、模型与类别开关、纹理预算（默认 1024 MiB）、磁盘缓存（默认 512 MiB）、实时性能统计。

#### 2. 高帧率与性能优化

- **高帧上限**：图像设置 FPS 滑条扩展到 **30–480 FPS**（原版上限 60），默认高刷模式 144；垂直同步设置仍然有效；
- **模拟/渲染分离**：世界模拟固定 60 Hz，渲染按显示帧率插值（相机与实体），高刷屏不再被模拟拖累；服务器、物理步长与时间倍率不变；
- **性能优化**：VBO 复用、布局与 Lua 回调复用、有序后台保存、加载不累积模拟欠账（补步机制）、GPU 上传预算节流、异步纹理处理与磁盘缓存；
- **传送优化**：世界布局缓存（复用最近 3 份布局、仅更新生物群系）、本地流式加载、传送不重置时钟/不丢步、世界初始化期 Lua GC 调度，减少传送卡顿（经 180+ 次传送对照长测迭代）；
- **星球加载优化**：轨道层贴图预取（玩家脚本初始化期间由资产工作线程并行解码）、按需地形加载、天体加载与 GC 调度；长测中同步读图 >3 ms 的调用从 139 次降至 2 次（第 44 轮数据）。

#### 3. 完整手柄支持（ControllerKit）

- SDL3 + Windows XInput 双路径，热插拔，断连/失焦/切窗自动清理状态；
- 标题菜单、角色创建（文本焦点自动让位手柄）、任务弹窗、背包/箱子/商店/制作全网格导航；物品连移、长按、跨窗转移、每窗位置记忆；
- POV 动作轮盘、LB 科技轮盘、HUD 快捷栏；鼠标/键盘随时接管并关闭临时层；
- 上下文指南提示（`ctrlkitGuide` 的 ui/world/persistent 三开关）+ 可自定义按键的绑定界面；
- **英文基础版 v1.2 + 独立简体中文补丁 v1.0**：两包并存即中文，移出 CN 包即英文，C++ 原生提示同步本地化。

#### 4. 中文本地化工具链

- 图形化汉化管理器 `StarboundLocalization.exe`：静态扫描模组（**不执行 Lua**）、Lua/配置文本提取、草稿校对、按模组打包 `_CN.pak`、备份回滚；
- 可选 AI 批译（本地 llama.cpp / LM Studio / Ollama / 在线 API，均需用户主动选择，密钥不落盘）；
- 运行时词库支持动态文本。

### 下载

四个发布包在 **[Releases](https://github.com/jokjomm/OpenStarbound-HD/releases)** 页面下载（最新：[v2026.12.29-r62](https://github.com/jokjomm/OpenStarbound-HD/releases/tag/v2026.12.29-r62)）：

| 包 | 用途 | 大小 |
|---|---|---:|
| `OpenStarbound-HD-Client-20261229.zip` | **玩家下载这个**：HD 客户端 + 引擎资产包 + 手柄模组（英文/中文） | 20.5 MB |
| `OpenStarbound-HD-Tools-20261229.zip` | 材质高清化离线生产工具（AI 模型、脚本、xBRZ、打包校验） | 118.6 MB |
| `OpenStarbound-HD-Localization-20261229.zip` | 汉化管理器（EXE + 源码 + 词库样例） | 12.3 MB |
| `OpenStarbound-HD-Source-20261229.zip` | 源码快照（引擎/工具/模组源码，不含 SDK 二进制与模型） | 14.8 MB |

> ⚠️ **高清贴图包（`hd-packs`）我制作了游戏和部分模组高清包，文件较大因此将我制作的高清版包放置于百度网盘链接：https://pan.baidu.com/s/1J3PkLiYK6LTm6mi7Ej6nFA 提取码: OPSB**。
> packed_HD.7z里是游戏贴图高清包，其他模组与创意工坊同名，高清包放置于Starbound\winHD\hd-packs下。
> 客户端没有高清包也能启动（内置回退渲染），但要看到 4× 高清效果必须安装高清包。
> 校验：Release 中的 `SHA256SUMS.txt` 对应四个 ZIP；每个 ZIP 内另有包内文件清单。

### 快速开始（玩家）

1. **备份存档**（`Starbound/storage`）。需要自有且合法的 Starbound 安装（Steam 版即可），先退出游戏。
2. 解压客户端包：`winHD` 合并到 `Starbound\winHD`；`assets\opensb.pak` 放入 `Starbound\assets\`；`mods\ControllerKit.pak`（及可选的 `ControllerKit_CN.pak`）放入 `Starbound\mods\`。
3. 将高清包解压到 `Starbound\winHD\hd-packs`（含 `frames20.tsv`、`inventory.json`）。
4. 双击 `winHD\HD-Standard.cmd` 启动。F7 打开 HD 面板；图像设置可调 FPS 上限（30–480）。

详细步骤、手柄操作表、工具与构建说明见 **[docs/USAGE.zh-CN.md](docs/USAGE.zh-CN.md)**。

### 测试状态（有限）

**本项目未经过大量测试**，已有验证仅为：

- 客户端隔离冒烟：正式 EXE + 27 个 HD 包，`HD23 mounted=27 entries=318922`、GPU probe errors=0、600 次世界更新、`[Error]` 0、正常退出；无高清包/无环境变量场景同样通过；
- 手柄：中英候选与部署后探针通过（819 项本地化检查 0 失败），角色创建/任务弹窗/轮盘/指南以**合成输入**验证；
- 性能：历史长测（RTX 4070 Ti SUPER、OpenGL、4×、关垂直同步）120/144/165 档平均约 119.8/143.7/164.6 FPS、P99 约 10.8/9.8/8.9 ms——单机单场景数据，不代表普遍表现。

**未验证**：实体手柄完整流程、真实存档长期游玩、多人联机、完整模组环境回归、工具包 GPU 全流程重跑、源码包 CMake 重建与服务端构建。欢迎提 issue 反馈问题（附日志与复现步骤）。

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

### What is this

OpenStarbound-HD builds on [OpenStarbound](https://github.com/OpenStarbound/OpenStarbound) (the open-source continuation of the Starbound 1.4.4 source) to explore one question: **can pixel-art Starbound gain 4× HD textures, high-refresh smoothness and a complete controller experience while keeping vanilla logic and feel?** Four pillars:

#### 1. 4× HD texture rendering

- AI upscaling (PixelPerfectV4 / Fatal Pixels models) with procedural fallback, covering **8 asset categories**: objects, characters, outfits, monsters, terrain, plants, icons/UI, backgrounds/cutscenes;
- Dedicated **OSBHD401** HD pack format: on-demand reads, disk cache, VRAM budget and upload throttling; **original pixel alpha and game logic sizes preserved**;
- Two Scale2x passes for continuous base terrain, dedicated animation-frame correction rules (`frames20.tsv`), separate handling for liquids/ores/backgrounds;
- **F7** opens the HD panel: vanilla/4× toggle, model & category switches, texture budget (default 1024 MiB), disk cache (default 512 MiB), live performance stats.

#### 2. High refresh & performance

- **Raised FPS cap**: the graphics-menu FPS slider now spans **30–480 FPS** (vanilla cap: 60), default high-refresh mode 144; vsync settings still apply;
- **Simulation/render split**: world simulation fixed at 60 Hz, rendering interpolated (camera & entities) at the display rate; server, physics step and time scale unchanged;
- **Performance work**: VBO reuse, layout & Lua callback reuse, ordered background saves, no simulation debt accrued during loading (catch-up steps), GPU upload budget throttling, async texture processing and disk cache;
- **Teleport optimization**: world-layout cache (reuses the 3 most recent layouts, refreshing only biomes), local streaming, teleports no longer reset the clock or drop steps, Lua GC scheduling during world init — iterated over 180+ comparative teleport long-tests;
- **Planet loading optimization**: orbital-layer texture prefetch (decoded on asset workers while player scripts initialize), on-demand terrain, celestial loading & GC scheduling; synchronous image reads >3 ms dropped from 139 to 2 in round-44 long tests.

#### 3. Full controller support (ControllerKit)

- SDL3 + Windows XInput dual paths, hot-plug, clean state on disconnect/focus loss/window switch;
- Title menu, character creation (text focus auto-yields to gamepad), quest popups, full grid navigation for inventory/chests/shops/crafting; item multi-move, hold-to-repeat, cross-window transfers, per-window position memory;
- POV action wheel, LB tech wheel, HUD quickbar; mouse/keyboard take over at any time and dismiss temporary layers;
- Contextual guide hints (`ctrlkitGuide` ui/world/persistent switches) and a rebindable keys UI;
- **English base v1.2 + standalone Simplified Chinese patch v1.0**: install both for Chinese, remove the CN pak for English; native C++ prompts are localized too.

#### 4. Chinese localization toolchain

- GUI workbench `StarboundLocalization.exe`: static mod scanning (**never executes Lua**), Lua/config text extraction, draft review, per-mod `_CN.pak` packing, backup & rollback;
- Optional AI batch translation (local llama.cpp / LM Studio / Ollama / online APIs — always user-initiated, keys never stored);
- Runtime dictionaries for dynamic text.

### Downloads

Get the four packages from **[Releases](https://github.com/jokjomm/OpenStarbound-HD/releases)** (latest: [v2026.12.29-r62](https://github.com/jokjomm/OpenStarbound-HD/releases/tag/v2026.12.29-r62)):

| Package | Purpose | Size |
|---|---|---:|
| `OpenStarbound-HD-Client-20261229.zip` | **Players want this**: HD client + engine asset pack + controller mods (EN/CN) | 20.5 MB |
| `OpenStarbound-HD-Tools-20261229.zip` | Offline HD texture production tools (AI models, scripts, xBRZ, packing/QA) | 118.6 MB |
| `OpenStarbound-HD-Localization-20261229.zip` | Localization workbench (EXE + sources + dictionary samples) | 12.3 MB |
| `OpenStarbound-HD-Source-20261229.zip` | Source snapshot (engine/tools/mod sources; no SDK binaries or models) | 14.8 MB |

> ⚠️ **HD texture packs (`hd-packs`) are NOT included in any package** and will be published separately. The client launches without them (built-in fallback rendering), but actual 4× visuals require the HD packs.
> Verify downloads with `SHA256SUMS.txt` in the release; each ZIP also carries an internal file manifest.

### Quick start (players)

1. **Back up your saves** (`Starbound/storage`). Own a legal Starbound installation (Steam works); quit the game first.
2. Extract the client package: merge `winHD` into `Starbound\winHD`; copy `assets\opensb.pak` into `Starbound\assets\`; copy `mods\ControllerKit.pak` (and optionally `ControllerKit_CN.pak`) into `Starbound\mods\`.
3. Extract the HD packs into `Starbound\winHD\hd-packs` (must include `frames20.tsv`, `inventory.json`).
4. Double-click `winHD\HD-Standard.cmd`. Press F7 for the HD panel; the graphics menu exposes the 30–480 FPS cap.

Full instructions, controller mapping tables, tooling and build notes: **[docs/USAGE.en.md](docs/USAGE.en.md)**.

### Testing status (limited)

**This project has not been extensively tested.** Existing verification is limited to:

- Isolated client smokes: official EXE + 27 HD packs — `HD23 mounted=27 entries=318922`, GPU probe errors=0, 600 world updates, `[Error]` 0, graceful exit; no-HD-packs and no-env-var scenarios also pass;
- Controller: EN/CN candidate and post-deployment probes pass (819 localization checks, 0 failures); character creation, quest popups, wheels and guides verified with **synthetic input**;
- Performance: historical long tests (RTX 4070 Ti SUPER, OpenGL, 4×, vsync off) averaged ~119.8/143.7/164.6 FPS at 120/144/165 caps, P99 ~10.8/9.8/8.9 ms — single-machine, single-scene data, not representative of all hardware.

**Not verified**: physical-gamepad full playthroughs, long-term play on real saves, multiplayer, full-mod-environment regressions, a full GPU production re-run of the Tools package, CMake rebuild/server build of the Source package. Issues welcome — attach logs and reproduction steps.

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
