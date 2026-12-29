# OpenStarbound-HD Detailed Usage Guide (English)

Applicable build: R62 client (2026-12-29 release packages)
Upstream project: [OpenStarbound/OpenStarbound](https://github.com/OpenStarbound/OpenStarbound)

> ⚠️ **Experimental work in progress**: most code/textures/docs were generated or assisted by AI and have not been extensively tested. Back up your `Starbound/storage` saves before use; proceed at your own risk.

## Contents

1. [Client installation](#1-client-installation)
2. [Launch methods & environment variables](#2-launch-methods--environment-variables)
3. [HD panel (F7)](#3-hd-panel-f7)
4. [HD pack management](#4-hd-pack-management)
5. [Controller gameplay (ControllerKit)](#5-controller-gameplay-controllerkit)
6. [Language switching](#6-language-switching)
7. [HD texture production tools](#7-hd-texture-production-tools)
8. [Localization workbench](#8-localization-workbench)
9. [Building from source](#9-building-from-source)
10. [Save compatibility & troubleshooting](#10-save-compatibility--troubleshooting)

---

## 1. Client installation

**Prerequisite**: your own legal Starbound installation (Steam works). This repository ships no vanilla game assets.

Client package layout and where each part goes:

```text
OpenStarbound-HD-Client-20261229/
  winHD/            → merge into Starbound\winHD (sibling of vanilla win, win64)
  assets/opensb.pak → copy into Starbound\assets\ (engine asset pack; skip if identical file exists)
  mods/ControllerKit.pak     → copy into Starbound\mods\ (controller support, English base v1.2)
  mods/ControllerKit_CN.pak  → copy into Starbound\mods\ (Chinese patch v1.0, optional)
```

Resulting game root:

```text
Starbound/
  assets/   packed.pak (vanilla, yours) + opensb.pak (from this package)
  mods/     ControllerKit.pak [+ ControllerKit_CN.pak] + your own mods
  storage/  saves (shared by vanilla and HD)
  logs/     logs (shared)
  win/ win64/   vanilla clients
  winHD/        HD client
    starbound.exe  SDL3.dll  steam_api64.dll  discord_game_sdk.dll
    msvcp140.dll  vcruntime140.dll  vcruntime140_1.dll
    HD-Standard.cmd  sbinit.config  使用说明.txt
    hd-packs/   ← extract HD packs here (downloaded separately)
    hd-cache/   ← generated automatically on first run
```

Notes:

- `sbinit.config` uses relative paths `../assets`, `../mods`, `../storage`, `../logs`, so `winHD` must stay directly under the game root.
- If **folder versions** of `ControllerKit`/`ControllerKit_CN` already exist in `mods`, keep either the folder or the pak — not both.
- Quit the game before installing or swapping files.

## 2. Launch methods & environment variables

**Recommended**: double-click `winHD\HD-Standard.cmd`. It sets the working directory to `winHD` and:

| Variable | Default | Purpose |
|---|---|---|
| `OSB_HD` | `4` | Display scale (`0` = vanilla, otherwise 4×) |
| `OSB_HD_PACK` | `hd-packs` | HD pack directory (relative to working dir) |
| `OSB_HD_CACHE` | `hd-cache` | Disk cache directory |

Running `starbound.exe` directly also works, but the **working directory must be `winHD`** (set the shortcut's "Start in" accordingly). Without environment variables, the client auto-enables 4× whenever an `hd-packs` directory exists in the working directory.

Without HD packs the client still launches (built-in fallback rendering; no `HD23 mounted` in the log). Actual 4× visuals require the HD packs.

## 3. HD panel (F7)

Press **F7** in game to open/close the "OpenStarbound HD" panel:

| Control | Default | Description |
|---|---|---|
| Display scale | 4× | Vanilla / 4× radio, switches immediately |
| Preserve original pixel alpha | on | Locks source alpha to avoid semi-transparent edges |
| 4x curated model | PixelPerfectV4 | Procedural / Fatal Pixels / PixelPerfectV4 |
| 8 category switches | all on | Objects & furniture, characters, outfits, monsters, terrain, plants, icons & UI, backgrounds & cutscenes |
| Texture budget | 1024 MiB | 64–2048 MiB; over-budget textures may show the original image |
| Disk cache | 512 MiB | 32–4096 MiB |
| Reload display textures | — | Rebuild with current settings |
| Write performance log | — | Logs HD phase timings / FPS / P95 / P99 |

Settings are saved per launch entry. The panel also shows live AI hits, cache usage, pending queue and per-frame upload cost.

Rendering rules: continuous base terrain gets two Scale2x passes; unmatched textures fall back to per-category procedural upscaling; animation frames follow `frames20.tsv`; world simulation runs at a fixed 60 Hz with render interpolation, so high-refresh displays are not limited by simulation.

### High refresh & performance

- **FPS cap**: the graphics-menu FPS slider (Options → Graphics) spans **30–480** (vanilla cap: 60), default high-refresh mode 144; with vsync on, the display refresh rate still applies. Menus target 60 FPS, minimized windows 30.
- **Simulation/render split**: world simulation fixed at 60 Hz, rendering interpolated (camera & entities) at the display rate; server, physics step and time scale unchanged. Loading accrues no simulation debt (catch-up steps); teleports no longer reset the clock or drop step counts.
- **Teleport optimization**: world-layout cache reuses the 3 most recent layouts (refreshing only biomes), local streaming, Lua GC scheduling during world init — iterated over 180+ comparative teleport long-tests.
- **Planet loading optimization**: orbital-layer texture prefetch (decoded on asset workers while player scripts initialize, up to 24 layers), on-demand terrain, celestial loading & GC scheduling.
- **Other performance work**: VBO reuse, layout & Lua callback reuse, ordered background saves, GPU upload budget throttling, async texture processing and disk cache.
- Historical long-test numbers (single machine/scene) are in the README's "Testing status" section — not representative of all hardware.

## 4. HD pack management

- `*_HD.pak` files in `hd-packs` use the HD-only **OSBHD401** format: do **not** put them in `mods`, do **not** open them with the vanilla `asset_unpacker` (that tool is for regular SBAsset6 packs).
- `packed_HD.pak` covers the base game, `FrackinUniverse_HD.pak` covers FU, other packs cover their respective source mods. Identical textures may appear in several packs; the client matches by the digest of actually loaded images.
- The directory is scanned at each launch; no hot updates while running.
- **Disable one pack**: with the game closed, append `.disabled` to its filename; remove the suffix to re-enable.
- Keep `frames20.tsv` (shared frame-correction table). `inventory.json` records factory pack names, entry counts, byte sizes and SHA-256 for integrity checks.
- Close the client before swapping/updating HD packs. `hd-cache` can be deleted entirely and will be rebuilt on next run.

## 5. Controller gameplay (ControllerKit)

Supports SDL3-recognized gamepads plus a Windows XInput fallback path; hot-plug works. Mouse/keyboard/wheel take over at any time; temporary layers (POV / tech wheel / HUD quickbar) close automatically with state cleanup.

| Scenario | Behavior & boundaries |
|---|---|
| Title / character creation | The name field keeps keyboard auto-focus; any gamepad input (DPad/stick/A/X/Start…) auto-yields focus. A/X/Start never misfire buttons or cancel creation; DPad up/down crosses rows; the first left-stick push navigates. Keyboard-only behavior is unchanged |
| Quest / result popups | Reward grids are display-only and never steal gamepad focus; DPad left/right or stick moves between Accept/Decline, A confirms; mouse can still click reward slots for tooltips |
| Inventory / chests / buy / sell / craft | Grid/list/button navigation; hold-to-repeat multi-move, shoulder-key page switching, cross-window edge transfers, B per-window position memory; currency/item totals are conserved |
| POV action wheel | DPad/stick selects, RT/LT drills down, A confirms, X closes |
| LB tech wheel | Hold LB to open, release to cast; labels follow the language pack |
| HUD quickbar | Summoned by gamepad; dismissed on mouse/keyboard takeover |
| Guide hints | Three `ctrlkitGuide` switches in the bindings UI: `ui` (default on: windows/text/teleporter), `world` (default on: no-UI world), `persistent` (default off: always show); POV/tech/HUD hints are independent of context switches |
| Key bindings | The mod bindings UI (ControllerKit category) supports rebind/delete/reset; the three guide checkboxes persist |

Text-input detail: non-title text fields (chat, search, shop quantity) keep X = back; in title character creation X/A only exit text input and never cancel creation.

> Verification scope: the behaviors above were validated with synthetic-input probes in isolated environments (R61/R62). Physical-gamepad full playthrough acceptance is still in progress; disconnect/replug/window-switch cleanup is implemented — feedback on feel is welcome.

## 6. Language switching

- **Chinese**: install `ControllerKit.pak` (or folder version) **plus** `ControllerKit_CN.pak`. The CN patch (priority 6000000) overrides the base (5000000): bindings, guides, wheels, diagnostic HUD and native C++ prompts (edge-crossing/POV/tech).
- **English**: remove or disable `ControllerKit_CN` (append `.disabled` to the pak or delete the folder) to fall back to the English base.
- The CN patch is a pure language overlay (9 files, no `.patch`, no logic changes) and requires the base mod.
- Overall game Chinese comes from your own `[CN]` language packs, independent of ControllerKit's language switch.

## 7. HD texture production tools

`OpenStarbound-HD-Tools-20261229.zip` is an **offline production toolkit**, not a game client; playing the game does not require it.

**Requirements**: Windows x64, CUDA GPU, Python 3.13; dependencies in `requirements.txt` (CUDA PyTorch, NumPy, Pillow, OpenCV, Spandrel). Includes two model weights (`4x-Fatal-Pixels.pth`, `4x_PixelPerfectV4_137000_G.pth`; scripts verify built-in hashes and refuse mismatches) and a prebuilt `upscale.dll` (xBRZ).

**First-time setup**:

1. Extract to a writable directory (not under the game's `mods`).
2. Edit `HD-ENV.cmd` or set environment variables: `HD_PY` (full path to python.exe), `STARBOUND_ROOT` (game root), `HD_PACK_DEST` (pack output dir, default `%STARBOUND_ROOT%\winHD\hd-packs`; prefer a candidate directory first, verify, then replace official packs).
3. Every `Build-*.cmd`/`HD-*.cmd` calls `HD-ENV.cmd` first, then launches scripts with `%HD_PY%`.

**Main workflow** (see the two manuals in the package's `docs/`):

- Scan/coverage: `Refresh-Gallery.cmd` (`tools/scan.py`), `HD-Queue.cmd`, `HD-Coverage.cmd`;
- AI 4× production: `Build-PixelPerfect.cmd` (base batch), `Build-Mod-HD.cmd "ModName"`, `Build-Biomes-HD.cmd`, etc.;
- Procedural fill/terrain/liquids/backgrounds: `Build-Terrain-HD.cmd`, `Build-Fluids-HD.cmd`, `Build-Landscape-HD.cmd`, etc.;
- Pack & verify: `tools/pack23.py` → OSBHD401 packs, `tools/check23.py`/`review23.py` for QA, `pack_scoped.py` for per-mod incremental packing;
- Cache/usage: `HD-Cache.cmd`, `HD-Usage.cmd`.

**Caveats**: prior-stage state (`reports/`, `previews/`, `runtime/ai-pack/`) is not bundled; some incremental/packing steps need those inputs — rebuild from scan/production per the manuals, or run a small batch first. Vanilla assets and source mods are read-only inputs; never edit them in place. The full GPU production pipeline was not re-run for this release.

## 8. Localization workbench

`OpenStarbound-HD-Localization-20261229.zip`: GUI program `StarboundLocalization.exe` (no Python install needed) + full sources in `manager/`.

**Quick use**:

1. Quit the game, extract to a writable directory, run the EXE.
2. On first run, select the game's `mods` directory and rescan (machine-generated reports are not shipped).
3. Filter by "Lua direct / config fields / needs review / to confirm", edit drafts, `Ctrl+S` to save.
4. After review, "pack per mod"; exports land in `reports/export-*` next to the program; installation into the game's `mods` happens only after explicit confirmation (close the game first). Mods with an existing `_CN.pak` keep old patches and append new translations; backup/rollback: `manager/README.zh-CN.md`.
5. Runtime dictionaries (dynamic Lua text): deploy `storage/localization/zh_CN.json` per `runtime-localization/README.zh-CN.md`.

**AI batch translation**: fully offline without a model; local llama.cpp / LM Studio / Ollama / online OpenAI-style APIs start/connect only after your explicit choice; keys are never stored by the tool. AI output is candidate text requiring human review.

**Running from source**: Python 3.13 + Tk standard library: `python manager.py "…\Starbound\mods" --out reports`; tests: `python -m unittest -v` (some cases need locally generated scan reports first).

**Boundaries**: static scanning/extraction/packing only — mod Lua is never executed; dynamically concatenated text and image text need manual review. Source/EXE still contain development-machine default paths; clean and rebuild before wider distribution (`python -m PyInstaller --onefile --windowed --name StarboundLocalization manager.py`).

## 9. Building from source

`OpenStarbound-HD-Source-20261229.zip` is a source snapshot (no Git history).

**Client (Windows x64)**:

1. Install Visual Studio (original project: VS 2026 Community / MSVC 19.52), CMake, Ninja, vcpkg; manifest at `engine/source/vcpkg.json`.
2. Obtain Steamworks SDK and Discord Game SDK headers/libs per the package's `SDK-PREREQUISITES.md` and place them under `engine/lib/windows/` (SDK binaries are excluded from the snapshot for licensing reasons).
3. Build via `engine/.github/workflows/build.yml` and `engine/source/CMakePresets.json` as references; or adapt the root `build.cmd`'s local VS/vcpkg paths and run it (builds only the `starbound` client target; custom triplet `x64-windows-mixed-md`, dynamic MSVC runtime).
4. Running requires vanilla Starbound assets (`assets/packed.pak` etc.) + `opensb.pak`.

**Server**: the `starbound_server` target exists in `engine/source/server/` and upstream CI builds it, but this fork has **not built/verified it locally**; build and smoke-test it in a clean CMakePresets/vcpkg environment before public use.

**Notes**: the source includes internal round scripts and local paths — clean per the package's `LICENSING-NOTICE.md` before further development/publishing; build outputs are not guaranteed byte-reproducible.

## 10. Save compatibility & troubleshooting

- **Experimental project — back up your saves first** (copy the whole `Starbound/storage` directory). **Vanilla and HD share `storage`**: players, ships, universe and settings are interchangeable. **Never run both clients at once**; do not open a save with a client missing required mods (items can be lost).
- Crash/black screen at launch: verify the working directory is `winHD`, all 6 DLLs are present, `sbinit.config` relative paths are untouched; check `[Error]` lines in `Starbound/logs/starbound.log`.
- No HD visuals: confirm `hd-packs` contains paks plus `frames20.tsv`/`inventory.json`; the log should show `HD23 mounted=N`; in the F7 panel check scale is 4×, categories enabled, budget not exhausted.
- Gamepad unresponsive: confirm ControllerKit loaded (`ControllerKit v1.2` in the log); check whether Steam Input remaps the device; temporary layers should clean up after disconnect/reconnect.
- Missing Chinese prompts: confirm `ControllerKit_CN` loads alongside the base (two mod-load lines); the CN patch cannot run alone.
- Duplicate asset source warnings: check for folder + pak copies of the same mod installed together.
- Performance reference (historical: RTX 4070 Ti SUPER / OpenGL / 4× / vsync off): ~119.8/143.7/164.6 FPS average at 120/144/165 caps, P99 ~10.8/9.8/8.9 ms; hardware varies widely — reference only.

When reporting issues, include: client package version, relevant `starbound.log` excerpts, mod list, gamepad model and connection method.