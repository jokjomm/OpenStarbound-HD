# 更新历史 / Changelog

> ⚠️ 开发中的实验性项目：大部分工作由 AI 完成，未经过大量系统性测试。/ Experimental work in progress: mostly AI-generated, not extensively tested.

OpenStarbound-HD 以"轮次（Round）"推进开发。以下为面向用户的里程碑摘要；完整工程记录见工作工程 HANDOFF 与各轮报告。
OpenStarbound-HD is developed in numbered rounds. Below is a user-facing milestone summary; full engineering records live in the working project's HANDOFF and per-round reports.

## 2026-12-29 · R62–R65（本次发布 / this release）

### 中文

- **R62 语言拆分**：ControllerKit 拆为英文基础版 v1.2（50 文件）与独立简体中文补丁 ControllerKit_CN v1.0（9 个纯语言文件，无 `.patch`）；C++ 原生提示（指南/边缘跨窗/POV/科技轮盘）改读 `guide.config` 本地化字段并回退英文。819 项本地化检查 0 失败，中英探针与部署后冒烟全部通过。
- **R63 运行目录清理与开源审计**：winHD 移出测试残留与 7 个非必需 MSVC 运行库 DLL；完成授权、私有 SDK、路径、构建与仓库拆分审计；清理后标准冒烟与无环境变量冒烟通过。
- **R64 上传包整理**：生成客户端/材质高清化工具/汉化工具/源码四个 ZIP（均不含高清包），CRC 与逐文件哈希校验通过；客户端无高清包场景冒烟通过（600 次世界更新、`[Error]` 0）。
- **R65 GitHub 发布**：客户端包增补引擎资产包 `opensb.pak` 与手柄模组 pak（与权威源逐文件哈希一致）；刷新包内中英文 README/使用说明/清单；建立公开仓库与 Release，完善中英文项目介绍与使用说明。

### English

- **R62 language split**: ControllerKit split into an English base v1.2 (50 files) and a standalone Simplified Chinese patch ControllerKit_CN v1.0 (9 pure language files, no `.patch`); native C++ prompts (guide/edge-crossing/POV/tech wheel) now read localized `guide.config` fields with English fallback. 819 localization checks with 0 failures; EN/CN probes and post-deploy smokes all pass.
- **R63 runtime cleanup & open-source audit**: removed test leftovers and 7 non-essential MSVC runtime DLLs from winHD; completed licensing/SDK/path/build/repository-split audit; post-cleanup standard and no-env-var smokes pass.
- **R64 upload packaging**: produced four ZIPs (client / HD tools / localization / source, none containing HD packs); CRC and per-file hash verification pass; client smoke without HD packs passes (600 world updates, `[Error]` 0).
- **R65 GitHub publication**: client package gained the engine asset pack `opensb.pak` and controller mod paks (hash-verified against authoritative sources); refreshed in-package bilingual README/quick-start/manifests; public repository and release created with complete bilingual documentation.

## 历史里程碑 / Historical milestones

### 中文

| 轮次 | 交付 |
|---|---|
| 1–7 | 独立 HD 客户端、资源扫描与 48 组风格对比，选定 PixelPerfectV4；异步纹理处理、缓存与上传预算，保持透明度与游戏逻辑尺寸 |
| 8–14 | 种族/头发/服装遮罩/染色/建筑/生物/液体/背景全覆盖；连续地形两次 Scale2x，矿层与液体分别处理 |
| 15–22 | 覆盖率统计、增量队列、断点续跑；环境/战斗素材、FU 设备、武器、UI、中文兼容；专用动画帧规则 |
| 23–26 | winHD 独立启动、OSBHD401 归档与按需读取；修复怪物血条、RT、X、Quickbar、说明与 UI 阴影 |
| 27–32 | 整合 HUD 1.3、血条/能量/饥饿布局；锁定过滤、主手与制作、设备重扫、飞船临时文件失败保护 |
| 33–38 | 世界更新与渲染分离：固定 60 Hz 模拟、相机与实体插值；**高帧上限 30–480（默认 144，原版 60）**；收包/缓存锁/OpenGL/Lua/GPU 计时与战斗长帧诊断 |
| 39–44 | 复用布局与 Lua 回调、有序后台保存、补步、VBO 复用、按需地形、天体加载与 GC 调度；**传送布局缓存（最近 3 份）与轨道贴图预取**；修复航线/延迟爆炸/部分种族引用；补包与正式目录迁移、普通权限手柄备用路径、MetaGUI 兼容 |
| 45–46 | 中文手柄提示、窗口焦点与避让、红色锁定四角与深描边 |
| 47–51 | 购买/出售/制作/调量/列表滚动/背包外放置/肩键切页/LB 扇区与横向双拨 |
| 52–53 | 物品网格连移、传送器目的地、边缘跨窗与每窗位置记忆 |
| 54–56 | POV 映射、空格确认、双手物品名称与数量、统一选中高亮 |
| 57 | Draconis NPC 装备引用兼容 v1.1（32 个引用探针全部有效） |
| 58 | 手柄临时层接管：鼠标/键盘/滚轮关闭 POV、HUD 快捷栏、LB 科技轮盘并清理状态 |
| 59 | 模组按键绑定界面排版与三个指南复选框（ctrlkitGuide ui/world/persistent） |
| 60 | 图像设置页两列对齐；绑定界面复选框右置、文本左对齐 |
| 61 | 角色创建文本焦点自动让位手柄、X/A 不误触/不取消、标题 DPad 导航；任务弹窗奖励格不抢焦点、Accept/Decline 可达；绑定界面并入 ControllerKit |

### English

| Rounds | Deliveries |
|---|---|
| 1–7 | Standalone HD client, asset scanning and 48-style comparison; PixelPerfectV4 chosen; async texture processing, cache and upload budget; alpha and logic sizes preserved |
| 8–14 | Races/hair/outfit masks/dye/buildings/creatures/liquids/backgrounds; two Scale2x passes for continuous terrain; separate ore/liquid handling |
| 15–22 | Coverage stats, incremental queue, resumable runs; environment/combat assets, FU devices, weapons, UI, Chinese compatibility; dedicated frame rules |
| 23–26 | Standalone winHD launch, OSBHD401 archives with on-demand reads; monster health bars, RT, X, Quickbar, tooltips and UI shadow fixes |
| 27–32 | HUD 1.3 integration, health/energy/hunger layout; lock filtering, main-hand & crafting, device rescan, ship temp-file failure protection |
| 33–38 | Simulation/render split: fixed 60 Hz updates, camera & entity interpolation; **raised FPS cap 30–480 (default 144, vanilla 60)**; packet/cache-lock/OpenGL/Lua/GPU timing and combat long-frame diagnostics |
| 39–44 | Layout & Lua callback reuse, ordered background saves, catch-up steps, VBO reuse, on-demand terrain, celestial loading & GC scheduling; **teleport layout cache (3 most recent) & orbital texture prefetch**; route/delayed-explosion/race-reference fixes; pack completion, official directory migration, non-admin gamepad fallback, MetaGUI compatibility |
| 45–46 | Chinese controller prompts, window focus & avoidance, red lock corners with deep outline |
| 47–51 | Buy/sell/craft/quantity/list scrolling/out-of-bag placement/shoulder page switching/LB sectors & horizontal dual-dial |
| 52–53 | Item-grid multi-move, teleporter destinations, cross-window edges, per-window position memory |
| 54–56 | POV mapping, space confirm, two-handed item names & counts, unified selection highlight |
| 57 | Draconis NPC equipment reference compatibility v1.1 (32 references probe-verified) |
| 58 | Temporary-layer takeover: mouse/keyboard/wheel close POV, HUD quickbar, LB tech wheel with state cleanup |
| 59 | Mod key-bindings UI layout and three guide checkboxes (ctrlkitGuide ui/world/persistent) |
| 60 | Graphics menu two-column alignment; bindings UI checkbox right-aligned, text left-aligned |
| 61 | Character-creation text focus auto-yields to gamepad, X/A no misfire/cancel, title DPad navigation; quest popup reward grids no longer steal focus, Accept/Decline reachable; bindings UI merged into ControllerKit |