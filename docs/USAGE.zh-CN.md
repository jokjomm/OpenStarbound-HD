# OpenStarbound-HD 详细使用说明（中文）

适用版本：R62 客户端（2026-12-29 发布包）
上游项目：[OpenStarbound/OpenStarbound](https://github.com/OpenStarbound/OpenStarbound)

> ⚠️ **开发中的实验性项目**：大部分代码/材质/文档由 AI 生成或辅助完成，未经过大量系统性测试。使用前请备份 `Starbound/storage` 存档，风险自负。

## 目录

1. [客户端安装](#1-客户端安装)
2. [启动方式与环境变量](#2-启动方式与环境变量)
3. [HD 面板（F7）](#3-hd-面板f7)
4. [高清包管理](#4-高清包管理)
5. [手柄操作（ControllerKit）](#5-手柄操作controllerkit)
6. [中英文切换](#6-中英文切换)
7. [材质高清化工具包](#7-材质高清化工具包)
8. [汉化管理器](#8-汉化管理器)
9. [从源码构建](#9-从源码构建)
10. [存档兼容与故障排查](#10-存档兼容与故障排查)

---

## 1. 客户端安装

**前提**：自有且合法的 Starbound 安装（Steam 版即可）。本仓库不含原版游戏资产。

客户端包目录结构与落位：

```text
OpenStarbound-HD-Client-20261229/
  winHD/            → 合并到 Starbound\winHD（与原版 win、win64 并列）
  assets/opensb.pak → 放入 Starbound\assets\（引擎自身资产包；已有相同文件可跳过）
  mods/ControllerKit.pak     → 放入 Starbound\mods\（手柄支持，英文基础 v1.2）
  mods/ControllerKit_CN.pak  → 放入 Starbound\mods\（中文补丁 v1.0，可选）
```

安装后的游戏根目录：

```text
Starbound/
  assets/   packed.pak（原版，自备） + opensb.pak（本包提供）
  mods/     ControllerKit.pak [+ ControllerKit_CN.pak] + 你自己的模组
  storage/  存档（原版与 HD 共用）
  logs/     日志（共用）
  win/ win64/   原版客户端
  winHD/        HD 客户端
    starbound.exe  SDL3.dll  steam_api64.dll  discord_game_sdk.dll
    msvcp140.dll  vcruntime140.dll  vcruntime140_1.dll
    HD-Standard.cmd  sbinit.config  使用说明.txt
    hd-packs/   ← 高清包解压到这里（另行下载）
    hd-cache/   ← 首次运行自动生成
```

注意：

- `sbinit.config` 使用相对路径 `../assets`、`../mods`、`../storage`、`../logs`，因此 `winHD` 必须位于游戏根目录下，不要单独挪到别处。
- 若 mods 中已有**目录版** `ControllerKit`/`ControllerKit_CN`，与 pak 版二选一，避免重复加载。
- 安装/更换文件前先退出游戏。

## 2. 启动方式与环境变量

**推荐**：双击 `winHD\HD-Standard.cmd`。它会把工作目录切到 `winHD` 并设置：

| 变量 | 默认值 | 作用 |
|---|---|---|
| `OSB_HD` | `4` | 显示倍率（`0`=原版，其余=4×） |
| `OSB_HD_PACK` | `hd-packs` | 高清包目录（相对工作目录） |
| `OSB_HD_CACHE` | `hd-cache` | 磁盘缓存目录 |

也可以直接运行 `starbound.exe`，但**工作目录必须是 `winHD`**（快捷方式的"起始位置"也要指向这里）。未设置环境变量时，只要工作目录下存在 `hd-packs` 目录，客户端也会自动进入 4×。

没有高清包时客户端照常启动（内置回退渲染，日志无 `HD23 mounted`）；要获得 4× 高清贴图必须安装高清包。

## 3. HD 面板（F7）

游戏中按 **F7** 打开/关闭 "OpenStarbound HD" 面板：

| 控件 | 默认 | 说明 |
|---|---|---|
| 显示倍率 | 4× | 原版 / 4× 单选，即时切换 |
| 保留原像素透明度 | 开 | 锁定原图 alpha，避免放大产生半透明边缘 |
| 4x 精选素材 | PixelPerfectV4 | 程序化 / Fatal Pixels / PixelPerfectV4 |
| 8 类素材开关 | 全开 | 物体与家具、人物、服装、怪物、地形、植物、图标与界面、背景与过场 |
| 纹理预算 | 1024 MiB | 64–2048 MiB；超预算时可能显示原图 |
| 磁盘缓存 | 512 MiB | 32–4096 MiB |
| 重新加载显示纹理 | — | 按当前设置重建 |
| 写入性能日志 | — | 输出 HD 阶段耗时/FPS/P95/P99 等到日志 |

设置按启动入口自动保存。面板还实时显示 AI 命中、缓存占用、待处理队列、本帧上传耗时等。

渲染规则要点：基础地形连续两次 Scale2x；没有匹配高清贴图时按类别程序化超分；动画帧按 `frames20.tsv` 修正；世界模拟固定 60 Hz，渲染插值，高刷屏不受模拟限制。

### 高帧率与性能优化

- **FPS 上限**：图像设置（选项 → 图像）的 FPS 滑条范围 **30–480**（原版上限 60），默认高刷模式 144；开启垂直同步时仍受显示器刷新率制约。菜单界面目标 60 FPS，最小化时 30。
- **模拟/渲染分离**：世界模拟固定 60 Hz，渲染按显示帧率插值（相机与实体）；服务器、物理步长与时间倍率不变。加载不累积模拟欠账（补步机制），传送不重置时钟、不丢步计数。
- **传送优化**：世界布局缓存复用最近 3 份布局（仅更新生物群系）、本地流式加载、世界初始化期 Lua GC 调度，减少传送卡顿；经 180+ 次传送对照长测迭代。
- **星球加载优化**：轨道层贴图预取（玩家脚本初始化期间由资产工作线程并行解码，最多 24 层）、按需地形加载、天体加载与 GC 调度。
- **其他性能项**：VBO 复用、布局与 Lua 回调复用、有序后台保存、GPU 上传预算节流、异步纹理处理与磁盘缓存。
- 历史长测数据（单机单场景）见 README"测试状态"节，不代表普遍表现。

## 4. 高清包管理

- `hd-packs` 内的 `*_HD.pak` 是 HD 专用压缩格式 **OSBHD401**：**不要**放入 `mods`，**不要**用原版 `asset_unpacker` 解包（普通 SBAsset6 资产包才用原版工具）。
- `packed_HD.pak` 对应游戏本体，`FrackinUniverse_HD.pak` 对应 FU，其余包对应各自来源模组；相同贴图可存在于多个包，客户端按实际加载图像的摘要取用。
- 每次启动扫描目录，运行中不热更新。
- **停用单个包**：关闭游戏后给文件名追加 `.disabled` 后缀；去掉后缀即恢复。
- `frames20.tsv` 是共用帧修正表，请保留；`inventory.json` 记录出厂包名、条目数、字节数与 SHA-256，可用于核对完整性。
- 更换/更新高清包前先关闭客户端。`hd-cache` 可整目录删除重建（首次运行自动生成）。

## 5. 手柄操作（ControllerKit）

支持 SDL3 识别的手柄与 Windows XInput 备用路径；热插拔可用。鼠标/键盘/滚轮随时接管，临时层（POV/科技轮盘/HUD 快捷栏）自动关闭并清理状态。

| 场景 | 操作与边界 |
|---|---|
| 标题/角色创建 | 姓名框默认保留键盘自动聚焦；一旦有手柄输入（DPad/摇杆/A/X/Start 等）自动让出焦点。A/X/Start 不会误触按钮或取消创建；DPad 上下跨行导航；左摇杆首次推动即可导航。不用手柄时键盘行为不变 |
| 任务/结算弹窗 | 奖励格为展示型，不抢手柄焦点；DPad 左右/摇杆在 Accept/Decline 间移动，A 确认；鼠标仍可点奖励格看 tooltip |
| 背包/箱子/购买/出售/制作 | 网格/列表/按钮导航；长按连移、肩键切页、边缘跨窗转移、B 键每窗位置记忆；货币/物品数量守恒 |
| POV 动作轮盘 | DPad/摇杆选格，RT/LT 深入，A 确认，X 关闭 |
| LB 科技轮盘 | LB 按住展开，松开施放；提示文字随语言包 |
| HUD 快捷栏 | 手柄唤出，鼠标/键盘接管即关闭 |
| 指南提示 | 绑定界面三个开关 `ctrlkitGuide`：`ui`（默认开，窗口/文本/传送器）、`world`（默认开，无 UI 世界）、`persistent`（默认关，持续显示）；POV/科技/HUD 提示独立于语境开关 |
| 按键绑定 | 模组按键绑定界面（ControllerKit 分类）可改绑、删除、重置；三个指南复选框持久保存 |

文本输入细节：聊天/搜索/商店调量等非标题文本框仍用 X=返回；标题角色创建中 X/A 只退出文本输入，不取消创建。

> 验证范围说明：以上行为以隔离环境合成输入探针验证（R61/R62），实体手柄完整流程验收仍在进行中；断连/拔插/切窗的状态清理已实现，手感细节欢迎反馈。

## 6. 中英文切换

- **中文**：同时安装 `ControllerKit.pak`（或目录版）+ `ControllerKit_CN.pak`。CN 补丁 priority 6000000 高于基础版 5000000，覆盖绑定、指南、轮盘、诊断 HUD 与 C++ 原生提示（边缘跨窗/POV/科技）。
- **英文**：移出或禁用 `ControllerKit_CN`（pak 追加 `.disabled` 或删除目录）即回到英文基础版。
- CN 补丁是纯语言覆盖（9 文件，不含任何 `.patch`、不改逻辑），必须搭配基础版使用。
- 游戏整体中文由你安装的 `[CN]` 汉化包提供，与 ControllerKit 的语言开关互不影响。

## 7. 材质高清化工具包

`OpenStarbound-HD-Tools-20261229.zip` 是**离线生产工具**，不是游戏客户端；正常游玩不需要它。

**环境要求**：Windows x64、CUDA 显卡、Python 3.13，依赖见包内 `requirements.txt`（PyTorch CUDA 版、NumPy、Pillow、OpenCV、Spandrel）。包内含两份模型权重（`4x-Fatal-Pixels.pth`、`4x_PixelPerfectV4_137000_G.pth`，脚本内置哈希校验，不匹配拒绝加载）与预编译 `upscale.dll`（xBRZ）。

**首次配置**：

1. 解压到可写目录（不要放在游戏 mods 下）。
2. 编辑 `HD-ENV.cmd` 或设置环境变量：`HD_PY`（python.exe 完整路径）、`STARBOUND_ROOT`（游戏根）、`HD_PACK_DEST`（打包输出目录，默认 `%STARBOUND_ROOT%\winHD\hd-packs`；建议先输出到候选目录，校验后再替换正式包）。
3. 所有 `Build-*.cmd`/`HD-*.cmd` 先调用 `HD-ENV.cmd` 再用 `%HD_PY%` 启动脚本。

**主要流程**（详见包内 `docs/` 两份手册）：

- 扫描/覆盖：`Refresh-Gallery.cmd`（`tools/scan.py`）、`HD-Queue.cmd`、`HD-Coverage.cmd`；
- AI 4× 生产：`Build-PixelPerfect.cmd`（基础批）、`Build-Mod-HD.cmd "模组名"`、`Build-Biomes-HD.cmd` 等；
- 程序化补全/地形/液体/背景：`Build-Terrain-HD.cmd`、`Build-Fluids-HD.cmd`、`Build-Landscape-HD.cmd` 等；
- 打包校验：`tools/pack23.py` → OSBHD401 包，`tools/check23.py`/`review23.py` 校验，`pack_scoped.py` 按模组增量；
- 缓存/用量：`HD-Cache.cmd`、`HD-Usage.cmd`。

**注意**：包内不含 `reports/`、`previews/`、`runtime/ai-pack/` 等前期状态；部分增量/打包步骤需要这些输入，首次使用请按手册从扫描/生产步骤重建，或先跑小批次验证。原版资产与源模组是只读输入，不要就地修改。发布包未重跑完整 GPU 生产流程。

## 8. 汉化管理器

`OpenStarbound-HD-Localization-20261229.zip`：图形程序 `StarboundLocalization.exe`（无需安装 Python）+ `manager/` 完整源码。

**快速使用**：

1. 退出游戏，解压到可写目录，双击 EXE。
2. 首次选择游戏 `mods` 目录重新扫描（原机扫描报告不随包发布）。
3. 按"Lua 直连 / 配置字段 / 需复核 / 待确认"筛选，编辑草稿，`Ctrl+S` 保存。
4. 校对后"按模组打包"，导出在程序旁 `reports/export-*`；确认后才安装进游戏 `mods`（安装前关闭游戏）。已有 `_CN.pak` 的模组会保留旧补丁追加新译文；备份/回滚见 `manager/README.zh-CN.md`。
5. 运行时词库（Lua 动态文本）按 `runtime-localization/README.zh-CN.md` 部署 `storage/localization/zh_CN.json`。

**AI 批译**：不选模型时完全离线；本地 llama.cpp / LM Studio / Ollama / 在线 OpenAI 风格 API 均在你主动选择后才启动/联网，密钥不写入工具。AI 译文只是候选，需人工核对。

**源码运行**：Python 3.13 + Tk 标准库即可：`python manager.py "…\Starbound\mods" --out reports`；测试 `python -m unittest -v`（部分用例需先生成本地扫描报告）。

**边界**：工具只做静态扫描/提取/打包，不执行模组 Lua；动态拼接文本、图片文字需人工复核。源码/EXE 中仍有开发机默认路径，二次分发前建议清理并重编译（`python -m PyInstaller --onefile --windowed --name StarboundLocalization manager.py`）。

## 9. 从源码构建

`OpenStarbound-HD-Source-20261229.zip` 为源码快照（无 Git 历史）。

**客户端（Windows x64）**：

1. 安装 Visual Studio（原工程 VS 2026 Community / MSVC 19.52）、CMake、Ninja、vcpkg；manifest 在 `engine/source/vcpkg.json`。
2. 按包内 `SDK-PREREQUISITES.md` 自备 Steamworks SDK 与 Discord Game SDK 的头文件/库，放入 `engine/lib/windows/`（快照因授权原因不含 SDK 二进制）。
3. 参考 `engine/.github/workflows/build.yml` 与 `engine/source/CMakePresets.json` 构建；或修改根 `build.cmd` 中的本机 VS/vcpkg 路径后运行（原脚本只构建 `starbound` 客户端目标，使用自定义 triplet `x64-windows-mixed-md`、动态 MSVC 运行库）。
4. 运行需要原版 Starbound 资产（`assets/packed.pak` 等）+ `opensb.pak`。

**服务端**：`starbound_server` 目标存在于 `engine/source/server/`，上游 CI 有构建步骤，但本分支**未本地构建/验证**；公开使用前请在干净 CMakePresets/vcpkg 环境构建并冒烟。

**注意**：源码包含内部轮次工具脚本与本机路径，二次开发/公开前请按包内 `LICENSING-NOTICE.md` 清理；构建产物不保证逐字节可复现。

## 10. 存档兼容与故障排查

- **实验性项目，先备份存档**（复制整个 `Starbound/storage` 目录）。**原版与 HD 共用 `storage`**：角色、飞船、宇宙、设置互通。**不要同时运行两个客户端**；不要用缺少所需模组的客户端打开存档（缺模组进存档可能丢物品）。
- 启动即崩/黑屏：确认工作目录是 `winHD`、6 个 DLL 齐全、`sbinit.config` 相对路径未被改动；看 `Starbound/logs/starbound.log` 的 `[Error]`。
- 没有高清效果：确认 `hd-packs` 内有 pak 且含 `frames20.tsv`/`inventory.json`；日志应有 `HD23 mounted=N`；F7 面板确认倍率为 4×、类别开关开启、预算未耗尽。
- 手柄无反应：确认 ControllerKit 已加载（日志 `ControllerKit v1.2`）；检查 Steam Input 是否改写了映射；断连重连后临时层应自动清理。
- 中文提示缺失：确认 `ControllerKit_CN` 与基础版同时加载（日志两行 mod 加载）；CN 包不能单独使用。
- 重复资源告警（duplicate asset source）：检查是否同时装了目录版与 pak 版同名模组。
- 性能参考（历史数据，RTX 4070 Ti SUPER / OpenGL / 4× / 关垂直同步）：120/144/165 帧档平均约 119.8/143.7/164.6 FPS，P99 约 10.8/9.8/8.9 ms；不同硬件差异大，仅作参照。

反馈问题请附：客户端包版本、`starbound.log` 相关片段、模组列表、手柄型号与连接方式。