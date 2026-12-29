# 授权与来源声明 / License & Provenance Notice

**公开分发前必读 / Read before public distribution.**

## 中文

- 本项目（OpenStarbound-HD）**没有 `LICENSE`/`COPYING` 文件**。上游 [OpenStarbound/OpenStarbound](https://github.com/OpenStarbound/OpenStarbound) 的 GitHub API 元数据为 `license: null`（2026-12-29 核查）；其 `engine/README.md` 说明 OpenStarbound 派生自 Internet Archive 上的 Starbound 1.4.4 源码归档。**本仓库不构成对 Starbound 派生代码或游戏资产的任何授权声明。**
- 在取得相关权利方许可并添加合适的 `LICENSE`（及必要声明）之前，请谨慎公开分发二进制与派生资产。本仓库按仓库所有者的决定公开，仅作为开发成果展示与受控分发渠道；如需商业或大规模再分发，请先完成授权确认。
- `engine/doc/OPENSOURCE.md`（及各包内 `THIRD_PARTY_NOTICES.md`）是第三方开源组件声明，**不是**项目自身许可证，也未覆盖全部新依赖。需补充确认的组件包括：SDL3、zlib-ng、opus、zstd、mimalloc、jemalloc、re2、abseil、cpr/OpenSSL、ImGui、xBRZ、AI 模型权重、Steamworks SDK、Discord Game SDK，以及第三方模组代码/素材。
- **客户端包**含 `steam_api64.dll`、`discord_game_sdk.dll` 与 Microsoft VC 运行库。Steamworks/Discord SDK 的再分发条款需自行确认；源码包因此**刻意不含** SDK 二进制与大部分头文件（见 `SDK-PREREQUISITES.md`）。
- **工具包**含两份第三方 AI 模型权重（`4x-Fatal-Pixels.pth`、`4x_PixelPerfectV4_137000_G.pth`）；模型许可与用其生成的 4× 贴图的权利需单独确认。xBRZ 源码随附其许可证（`tools/xbrzscale-master/License.txt`），再分发时须保留。
- 本仓库**不含**原版游戏资产、第三方模组本体、高清贴图包（hd-packs）、生成纹理、玩家存档或运行报告。`assets/opensb.pak` 为 OpenStarbound 引擎自身资产；`compat/`、`hud27/` 为本项目模组源码，公开前请确认素材来源与授权。
- 源码快照内含开发机路径与内部轮次脚本；二次公开前请脱敏。
- 本声明是打包提醒，不构成法律意见。

## English

- This project (OpenStarbound-HD) **has no `LICENSE`/`COPYING` file**. The upstream [OpenStarbound/OpenStarbound](https://github.com/OpenStarbound/OpenStarbound) repository reports `license: null` in GitHub API metadata (checked 2026-12-29); its `engine/README.md` states OpenStarbound derives from the Starbound 1.4.4 source archive obtained via Internet Archive. **This repository grants no license to the Starbound-derived code or game assets.**
- Until permissions are obtained from the relevant rights holders and an appropriate `LICENSE` (plus required notices) is added, be cautious about publicly distributing binaries and derived assets. This repository is public at the owner's decision, as a showcase and controlled distribution channel; complete rights clearance before commercial or large-scale redistribution.
- `engine/doc/OPENSOURCE.md` (and each package's `THIRD_PARTY_NOTICES.md`) lists third-party open-source components but is **not** a license for the project itself and does not cover all newer dependencies. Components needing confirmation: SDL3, zlib-ng, opus, zstd, mimalloc, jemalloc, re2, abseil, cpr/OpenSSL, ImGui, xBRZ, AI model weights, Steamworks SDK, Discord Game SDK, and third-party mod code/assets.
- The **client package** ships `steam_api64.dll`, `discord_game_sdk.dll` and Microsoft VC runtimes. Confirm Steamworks/Discord SDK redistribution terms yourself; the source package therefore **intentionally excludes** SDK binaries and most headers (see `SDK-PREREQUISITES.md`).
- The **tools package** ships two third-party AI model weights (`4x-Fatal-Pixels.pth`, `4x_PixelPerfectV4_137000_G.pth`); verify model licenses and rights to textures generated with them separately. xBRZ source retains its license (`tools/xbrzscale-master/License.txt`) — keep it with any redistribution.
- This repository contains **no** vanilla game assets, third-party mod bodies, HD texture packs (hd-packs), generated textures, player saves or runtime reports. `assets/opensb.pak` is OpenStarbound's own engine asset; `compat/` and `hud27/` are this project's mod sources — confirm asset provenance before publishing.
- The source snapshot contains development-machine paths and internal round scripts; sanitize before wider publication.
- This notice is a packaging warning, not legal advice.