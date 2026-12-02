# FH6 Livery Viewer (FH6 涂装查看器)

**English | [中文](README.md)**

Browse the liveries in your local *Forza Horizon 6* save outside the game: a tiled thumbnail wall that shows the **exact car** and the **creator** of every livery, plus a zoomable full-size preview. It fixes the two big weaknesses of the in-game livery manager — no car model shown, no vinyl preview.

**Read-only tool — it never modifies any save file.**

## Features

- 🖼️ **Tiled thumbnails**: reads the `bigThumb` previews stored in the save itself and lays all liveries out as a card wall
- 🏎️ **Real car names**: ships with a 704-car ID table (aligned entry-by-entry with in-game data; re-checked against game 6.420.696.0 for v1.3.0 — no new cars, 9 model-year fixes per the in-game ModelShort year suffixes; manually re-verified entry-by-entry in 2026-09 — 11 new cars added, 48 existing entries fixed; 9 more cars added from the game string tables in 2026-11; 14 more cars added from the local GameDB and string tables in 2026-12) — no more guessing from a bare number
- ⬇️ **Online car-table updates** (v1.8.0): the car-name table can now be updated online, **decoupling data updates from program releases** — when the game adds new cars there is no need to wait for a new build; once the maintainer publishes updated data, clients pick it up via an automatic daily check (on by default, can be turned off in Settings). Sources are ordered by your UI language — Gitee first for Simplified Chinese, GitHub first otherwise — with a CDN mirror as the final fallback. Downloads are strictly validated (size / structure / entry count); if every source fails the tool silently keeps using the local data — the built-in table always remains the fallback. No telemetry whatsoever
- 📍 **In-game position**: every livery is labeled with its row/column in the game's "My Liveries" grid (thumbnail badge + details), and the wall can follow the in-game order
- 🎯 **Auto-locate**: the details panel shows the shortest arrow-key path from row 1 / column 1 (using edge wrap-around), and the "auto-locate" button brings the game to the foreground and sends those keystrokes, landing exactly on the chosen livery
- 🖲️ **Card quick actions**: every card carries three always-on icon buttons at its bottom-right corner (next to the creator name) — eye = 3D preview, location pin = locate in game, folder = open containing folder — no need to select the card first and go to the right-hand panel; `Locate` is grayed out for auction liveries (no in-game position) and `3D` for entries without a `C_livery` file; the hit area never drops below 16×16 px at any zoom level (including the tiny 20% tier), so the buttons stay reliably clickable; clicking a button performs its action without changing the current selection
- 📌 **Always on top**: pin the window above the game so you can look up and locate liveries without leaving it
- 🔃 **Auto refresh**: a top-bar toggle (on by default) polls the current save folder (3s poll + 2s debounce); after liveries are downloaded or deleted in-game there is no need to press 「刷新」 — new liveries are inserted into the card wall in place while the selection and scroll position are preserved (status bar: 「检测到存档更新: +N 新增 / -M 删除, 已刷新」); it can be switched off anytime, and the manual refresh button keeps its original behavior (hardened: a temporarily inaccessible save folder pauses and notifies once, then auto-resumes polling once it returns; a failed refresh rolls back and waits to retry; entries whose header failed to parse are re-tried in the background and self-heal once fully written)
- 🔄 **Duplicate detection**: pairwise matching via perceptual hashing with no preset rules — the judgment is a single condition you compose yourself in the「⚙ 重复检测参数」(duplicate-detection parameters) button at the right end of the filter bar. Seven dimensions stack arbitrarily: car model same/different (default same), creator any/same/different (default any), image comparison off / perceptual-hash distance ≤ N / either side lacks its preview file, name similarity off / ≥ X / < X, creation and download time each ignored/same/different, and layer count same/different (new in v1.8.0 — equal layer counts are a strong duplicate signal, but unrelated designs collide on counts often, so pair it with same-car/same-creator); a pair counts as duplicated when every enabled condition matches, and groups merge transitively (A~B, B~C ⇒ all three share a group). Factory default = same car model AND image distance ≤ 6. A template dropdown fills the form with four classic patterns in one click (同车微调 same-car v1/v2 tweaks / 跨车型移植 cross-car port / 同名异版 same-name revisions / 多次下载 repeat downloads) — form fillers only, the engine still evaluates just your combined rule; the dialog reopens with the last applied values pre-filled, auto-selects the template name when the current rule matches one exactly, and offers a restore-default button. Confirming recomputes instantly on cached features (milliseconds) and auto-checks "show duplicates only" so the result is immediately visible (the condition itself lasts for the current session only); analysis runs on demand only (zero cost when unused). v1.8.0 also fixes the "creation time" condition to compare the creator's true creation time embedded in the livery file (it previously compared download times), making the same-name-revisions and repeat-downloads templates more accurate
- 🗂️ **Duplicate-group display**: with 仅显示重复涂装 (show duplicates only) on, the wall pulls each duplicate group together under a full-width group header row (group number and member count); the sort mode applies both within groups and across groups
- 🟢 **Applied-livery detection** (reworked in v1.8.0): reads the "on-register" list inside the game's thumbnail-cache manifest (`CacheThumbnails/.manifest`) to tell which liveries are currently applied to your cars — no game running, no memory scan, zero risk. Applied liveries are marked automatically right at startup and on every save switch (zero clicks, zero confirmations, zero popups) with a spray-can badge (amber `#E69F00`, top-left corner of the card, colorblind-friendly; visible for the rest of the session — no toggle needed — and gone when you switch saves), and applying/removing a livery in-game is followed automatically within ~3 seconds. If the manifest appears only later (cache was missing at startup), the poller picks it up automatically; the old memory-scan fallback only ever triggers when you enable an applied filter while the manifest is unavailable (mechanism/risk confirmation box, then a read-only scan of the running game's process memory — no writes, no hooks, no debugger). The top-bar button was removed in v1.8.0: detection is fully automatic. Two independent filter toggles remain:「仅显示已喷涂(在车上)」(show applied only) and「仅显示未喷涂(不在车上)」(show unapplied only; the two are mutually exclusive), plus an applied-status line in the details panel and a status-bar count; when the manifest is unavailable the status shows "pending" — it is never mistaken for "not applied"
- 🏷️ **Auction liveries (SoulBoundLivery)**: displays liveries bought from the auction house. They live in `SoulBoundLivery` containers that hold **no** thumbnail file, so the tool locates the matching `GUID.webp` in the game's `CacheThumbnails` cache (shows「(无预览图)」/ no preview when the cache is missing; fixed in v1.8.0 — when several candidate images exist for the same livery the tool no longer leaves the card blank but picks the best one: the one currently applied to a car if any, else the most recently written). Auction cards carry an auction-gavel badge at the top-left (gray by default = not applied / not detected; turns amber `#E69F00` once it is confirmed on a car). The「涂装筛选」(filters) menu adds two mutually exclusive source toggles —「仅显示拍卖涂装」/ "show only auction liveries" and「只显示非拍卖涂装」/ "show only non-auction liveries" — plus「显示无预览图的拍卖涂装」/ "show auction liveries without a preview" (off by default; auction liveries with no matched preview are hidden unless this is on), plus two mutually exclusive toggles —「仅显示已应用拍卖涂装(在车上)」/ show applied auction liveries (on car) and「仅显示未应用拍卖涂装(不在车上)」/ show unapplied auction liveries (not on car) — which are mutually exclusive with the applied/unapplied toggles and prefer the automatic cache-manifest check when undetected, falling back to the same confirmation gate only if the manifest is unavailable. The right-click menu adds a source quick filter:「只显示拍卖涂装」(show only auction liveries) on auction cards and「只显示我的设计」(show only My Designs liveries) on normal cards. Because FH6 doesn't store the original title/creator for auction liveries, their name row reads「拍卖涂装」and the creator shows "?", and they have no in-game position (cannot be auto-located)
- ⚡ **Performance**: the card wall is drawn virtually on a single canvas (v1.4.0 rework) — smooth, flicker-free scrolling; pooled background thumbnail decoding (180 cards in ~0.36s without freezing the UI), parallelized duplicate detection (3.74× measured), and a faster parallel full memory scan (steady ~3.9s)
- 🔍 **Memory-verified car list** (v1.3.1): added `gamemem.read_car_strings()` to read the in-memory `Data_Car` DisplayName / ModelShort string table while the game is running; `cars.json` was regenerated/rechecked from it, fixing several car-name issues. Also improved thumbnail decoding failure handling by keeping the old image and using exponential retry. `gamemem.read_car_years()` additionally reads the game's runtime full car-name strings (e.g. "拍摄 1962 年份的 Ferrari 250 GTO") and applied 52 authoritative year fixes to the table in 2026-08.
- 🌐 **Multilingual UI** (v1.6.0): Simplified Chinese (default), English, 日本語, 한국어, and 繁體中文 — the exe picks its UI language from its own file name, so just download the zip for your language (e.g. `FH6LiveryViewer_en.exe` runs in English); no settings to change
- 🔤 **Consolas for user data** (v1.6.0): livery names, car names, and creators on the cards and in the details panel are rendered in Consolas, where `I` and `l` are clearly distinguishable (in Microsoft YaHei both are bare vertical strokes); CJK / kana / Hangul text falls back through Windows font linking with no missing glyphs; the three card text rows were bumped up one point (name 10pt bold, car/creator 9pt) and the cards themselves enlarged for readability

- 🏭 **Manufacturer filter**: narrow the wall down by make (Porsche, Ferrari, …)
- 🔍 **Zoomable preview**: open the full-size viewer from the card's right-click menu ("查看缩略图") or the details panel — wheel zoom (5%–1200%), drag panning, fit-to-window / actual-size
- 🧊 **3D livery preview (built-in viewer)**: hands the selected livery's `C_livery` file to the **built-in 3D viewer `FH6Livery3DViewer`** (shipped in the release zip's `3DViewer\` subfolder — works out of the box, zero configuration) for a read-only real-time 3D preview — the car model is loaded automatically from the game directory's `media/Cars`; game-folder detection covers the Steam registry / multiple libraries (non-default installs) and Store `XboxGames` locations, and if everything fails the first preview click asks for the folder once and remembers it (it can also be set as "Game install folder" in Settings). Only a Forza Horizon 6 install is accepted — Forza Horizon 5 has `media/Cars` too, so a folder from an older instalment is ignored when detected or rejected and re-asked when picked manually. The viewer's top bar toggles texture quality (1x/2x/4x), cycles LOD, opens the「Parts」page in one click (body kit and exterior part selection), and saves PNG screenshots, with mouse-drag orbit and wheel zoom; raster-logo textures are **pre-built and shipped** (~67 MB, loaded directly with no first-run build wait; only a source checkout without the binary asset falls back to building the cache from the game's `Decals.zip` under `%LOCALAPPDATA%\FH6LiveryViewer\raster\`, next to its config file). v1.9.3 fixes window vinyls: when a window carries both a livery texture and a glass tint, the texture is no longer washed out into a colored haze, and side windows, small quarter windows, and rear side windows no longer lose their textures entirely (previously only the glass tint remained). The viewer is built from vendored Forza Livery Studio code (AGPL-3.0; source and local modifications documented in `viewer3d/PROVENANCE.md`) and compiled in the cloud on GitHub Actions — no local C++ toolchain needed. If the viewer is missing (incomplete zip extraction / running from source without a local build) an info box explains the fix. Entry points: the「3D 预览」(3D preview) button in the details panel, the card's context menu, or **double-clicking the large preview image** on the right (grayed out for entries without a `C_livery` file). Read-only throughout — only the path of the `C_livery` inside the save is passed to the viewer; nothing in the game directory or the save is written
- 📅 **Sort by download date**: order by the moment a livery was written into your save (newest/oldest first), or by name / car / creator / brand / in-game order; a secondary sort dropdown ("无" / none by default) acts as the second key, and it also applies within and between duplicate groups
- 🗂️ **Group-by display**: group the card wall by brand, creator, or car model (a full-width header row shows each group's name and count; group order follows the current sort; items without a value fall into an "其他"/others group that is always kept last; when grouping by car the header uses the car's display name and unrecognized cars form their own "ID xxx" group); selecting any dimension switches the primary sort to match automatically
- 🔎 **Search**: filter by livery name, creator, or car (the name is the title shown on the card, so an empty title's "(unparsed)" placeholder and the auction livery label are searchable too); the two search boxes (joined by a "+" label) form an AND — when both keywords are filled in, both must match. Leaving the second box empty behaves like the old single-keyword search. Matching is case-insensitive substring search with automatic **accent and full-width folding** (typing `coupe` finds `Coupé`, `citroen` finds `Citroën`), and car IDs may be typed with or without **leading zeros** (`0249`, `00249` and `249` are equivalent)
- ⚡ **Right-click quick filter**: a card's context menu offers「只显示该车型」(show this car only) and「只显示该作者」(show this creator only) to narrow the wall in one click; while active the filter button text gains a「快筛」segment and the same menu shows 清除快筛 (clear quick filter) at the top to restore (cleared automatically on save switch)
- 📋 **Native copy**: selectable details text (Ctrl+C / context menu); card context menu copies position / name / car / creator
- 💾 **One-click backup**: zip the whole save directory (a read-only operation)
- 🖥️ **Both PC editions**: auto-detects Steam saves (`userdata`) and Microsoft Store / Xbox app saves (`XboxGames\GameSave\pgs`); saves of some Steam users that the game migrated to `%LOCALAPPDATA%\Microsoft\GameSaves\pgs` are also recognized (labeled `Steam/GameSave` in the UI)

## Requirements

- Windows 10/11
- Python 3.10+
- [Pillow](https://pypi.org/project/Pillow/) (`pip install pillow`) — needed to decode the WebP thumbnails used by FH6 saves; the app runs without it but livery previews won't render

## Download

Each [release](https://github.com/Hx-zh/fh6-livery-viewer/releases) provides five zips; the only difference is the UI language (the exe picks it from its own file name):

| zip (`vX.Y.Z` = version; language tag is BCP 47) | UI language |
|---|---|
| `FH6LiveryViewer_vX.Y.Z_win64_zh-CN.zip` | 简体中文 (Simplified Chinese) |
| `FH6LiveryViewer_vX.Y.Z_win64_zh-TW.zip` | 繁體中文 (Traditional Chinese) |
| `FH6LiveryViewer_vX.Y.Z_win64_en.zip` | English |
| `FH6LiveryViewer_vX.Y.Z_win64_ja.zip` | 日本語 (Japanese) |
| `FH6LiveryViewer_vX.Y.Z_win64_ko.zip` | 한국어 (Korean) |

## Quick Start

```bash
pip install pillow
python app.py
```

On launch the tool locates your FH6 save automatically (via the Steam registry key, or by scanning `XboxGames\GameSave\pgs` for the Store/Xbox edition, and it also picks up saves that the game migrated to `%LOCALAPPDATA%\Microsoft\GameSaves\pgs` for some Steam users). You can also point it at a `remote` or `ContainersRoot` folder manually via “手动选择目录…”. When several saves coexist, the one most recently written to is selected by default (judged by the newest modification time across each save's part files; unreadable or empty saves count as oldest, and ties keep the Steam > Store/pgs > Steam/GameSaves scan order) — the same rule applies when the 「刷新」 (refresh) button rescans saves. A manually picked folder is remembered (stored in `%LOCALAPPDATA%\FH6LiveryViewer\config.json`): on the next launch it is restored as the first entry of the save dropdown and auto-selected (labeled `[手动] <folder>`, outranking every auto-detected save); it is cleared as soon as you pick another save from the dropdown, and also when the folder no longer exists or duplicates an auto-detected save.

## Packaging

```bash
python -m venv .venv-build
.venv-build\Scripts\pip install pyinstaller pillow
.venv-build\Scripts\python -m PyInstaller FH6LiveryViewer.spec
```

Produces a single-file `dist\FH6LiveryViewer.exe` with `cars.json` embedded (read-only at runtime, never extracted next to the exe; since v1.8.0 the online-updated car table is cached under `%LOCALAPPDATA%\FH6LiveryViewer\`). To produce a language build, build once and then copy/rename the exe with the matching BCP 47 tag — `FH6LiveryViewer_zh-CN.exe` / `_zh-TW.exe` / `_en.exe` / `_ja.exe` / `_ko.exe`: the exe picks its UI language from its own file name (during development you can also override it with the `FH6_LANG` environment variable, e.g. `FH6_LANG=en`).

`FH6LiveryViewer.spec` strips `api-ms-win-*.dll` and `ucrtbase.dll` — the **UCRT forwarder DLLs** — from `Analysis.binaries` at build time. CPython 3.13.6+ ships this set inside its install directory (~986 KB) and PyInstaller would otherwise bundle it, even though Windows 10+ already provides these libraries; worse, the bundled copies take precedence over the system ones, the same class of hazard that once made the viewer fail to start through `d3dcompiler_47.dll`. The release pipeline (`.github/workflows/release.yml`) also pins Python to `3.13.5` and the dependencies to `pyinstaller==6.22.0` / `pillow==12.3.0` so that the GitHub and Gitee artifacts stay identical (the GitHub package used to be 1.56 MB larger than the Gitee one; unpacking and comparing showed the whole difference came from the build environment — the UCRT forwarder DLLs plus patch-level differences in libcrypto/libssl and the various `.pyd` files).

> Note: use `python -m PyInstaller` rather than `.venv-build\Scripts\pyinstaller.exe` — the launcher shim may be broken (it exits silently with no output), while the module entry point works fine.

> The UI is multilingual since v1.6.0: Simplified Chinese (default), English, 日本語, 한국어, and 繁體中文 — the exe picks its UI language from its own file name (see the Download table above). Chinese button labels are quoted where relevant below.

## Maintainer-only local vehicle data updates

`tools/update_local_data.py` connects the local GameDB, `EN.zip`, vehicle `carbin` files, and `Manifest.xml` files into one validated update pipeline covering `cars.json` and the viewer's `car_ids.json`, `wheel_sizes.json`, and `part_names*.json`. This is a **maintainer workflow, not player-side local decryption or updating**; clients continue to receive published data through the existing online update channel.

```bash
python tools/update_local_data.py                 # Report only; do not write data files
python tools/update_local_data.py --write         # Write JSON; no commit or push
python tools/update_local_data.py --push          # Data commit + manifest commit + dual-host data-only release
python tools/update_local_data.py --game "C:\path\to\Forza Horizon 6"
python tools/update_local_data.py --gamedb "build\path\to\gamedb.sqlite"
```

By default the tool locates FH6 automatically and invokes the Git-ignored `build/private-fh6-gamedb/decrypt_fh6_gamedb.py`. That private directory contains the maintainer's local decryption dependencies and requires local `pwsh` / .NET 8 for AES/HKDF. Keys and decrypted SQLite databases must never be committed or uploaded. `--gamedb` instead accepts an already verified plaintext SQLite database and bypasses the private decryptor.

New cars are additive only: existing names and years are preserved, and entries are never removed automatically. A failed full validation prevents publishing. `--push` publishes data only—it **does not create a tag or build/release an exe**, and network publishing happens only when a maintainer explicitly runs it.

## Usage

| Action | Result |
|---|---|
| Click a card | Select it; the right panel shows the large preview and metadata (name / car / creator / in-game position / key path / created & downloaded time / layers / size / duplicate group) — since v1.8.0 the single "date" row is split into two: creation time (the creator's true creation time embedded in the livery file) and download time (when you downloaded/saved it), each shown as `YYYY-MM-DD HH:MM:SS (UTC±hh:mm)` with its timezone suffix |
| Double-click a card | Auto-locate that livery in the game (same as the "auto-locate" button in the details panel) |
| Right-click a card | Context menu: view thumbnail / 3D preview (grayed out for entries without a `C_livery` file) / locate livery in game / show this car only, show this creator only (right-click quick filter; while active, 清除快筛 at the top of the same menu restores) / copy in-game position, name, car, creator |
| Ctrl+C | Copies the selected text when the details box is focused; otherwise copies the selected livery's in-game position |
| Card size (`[−] 100% [+]` / Ctrl+wheel) | Resize the card wall: the `[−] 100% [+]` control at the top-right of the toolbar (±10% per click) — the percentage in the middle is a dropdown: pick a preset or type any value (applies on Enter/focus-out, clamped to 20%–500%); Ctrl+wheel over the wall, or the shortcuts Ctrl+= / Ctrl+- (numpad +/− also work) to zoom in/out and Ctrl+0 to reset to 100%; thumbnails and text scale proportionally. The zoom level is saved to `%LOCALAPPDATA%\FH6LiveryViewer\config.json` and restored on the next launch |
| 「涂装筛选」 (Filters) | All filters are independent toggles that stack; duplicate analysis starts in the background the first time any toggle depending on it is switched on — zero cost otherwise. The duplicate judgment condition itself can be freely tuned in the「⚙ 重复检测参数」(duplicate-detection parameters) dialog. Includes the auction source toggles —「仅显示拍卖涂装」(show only auction liveries) and「只显示非拍卖涂装」(show only non-auction liveries, mutually exclusive with the former) — plus「显示无预览图的拍卖涂装」(show auction liveries without a preview; off by default, and auction liveries with no matched preview are hidden unless it is on), and the two auction-livery applied-status toggles —「仅显示已应用拍卖涂装(在车上)」/ show applied auction liveries (on car) and「仅显示未应用拍卖涂装(不在车上)」/ show unapplied auction liveries (not on car) — mutually exclusive with each other and with the applied/unapplied toggles; when undetected they prefer the automatic cache-manifest check and only fall back to the confirmation gate (memory scan on confirm, revert on cancel) if the manifest is unavailable |
| 「置顶」 (Always on top) | Keep the window above the game for quick access |
| "Auto refresh" | The toggle inside Settings (on by default, persisted locally): when the save folder changes (liveries downloaded or deleted in-game) the wall refreshes incrementally — new cards are inserted in place while the selection and scroll position stay put; switching it off returns to manual-only, and the 「刷新」 button keeps its original behavior |
| 「3D 预览」 (3D preview) | Hands the selected livery's `C_livery` file to the built-in 3D viewer `FH6Livery3DViewer` (shipped in the release zip's `3DViewer\` subfolder, works out of the box) for a read-only real-time 3D preview: the car model loads automatically from the game directory (detection covers the Steam registry / multiple libraries and Store `XboxGames`; if all fail, the first click asks for the folder once and remembers it, and Settings has a "Game install folder" row too), the top bar toggles texture quality (1x/2x/4x) / LOD / PNG screenshots, and the mouse orbits (drag) and zooms (wheel); raster-logo textures are cached locally on first run from the game's own files. If the viewer is missing, an info box explains the fix (re-extract the complete zip / build locally with `pwsh viewer3d/build-local.ps1`). No second window is launched while one for the same livery is still open |
| 「自动定位到游戏」 (Auto-locate) | Instantly brings the game window to the foreground and sends arrow keys to jump to the selected livery (shows a notice if the game is not running); click again or press Esc to cancel mid-send. Requires a freshly opened "My Designs" screen (focus at row 1 / column 1) with no in-game filter applied |
| 「设置」 (Settings) | Tunes the auto-locate key timing (key hold + inter-key gap, in ms); saved on confirm to `%LOCALAPPDATA%\FH6LiveryViewer\config.json` and kept across restarts, nothing in the registry); the "Auto refresh" toggle (on by default, takes effect immediately and persists locally). The measured per-key cycle threshold is ~30ms — anything below drops keys; default is 15+50=65ms (relaxed from 40ms after reports of dropped keys on low-FPS machines), raise it further if needed. Also contains a "Car name table (online update)" section: two info lines for the built-in and online tables (entry count, update date and source; whichever is active is tagged "(in use)"), a single row with the "Auto-check car-table updates (Gitee/GitHub/jsDelivr)" checkbox (a check runs automatically on every launch; stored in config.json together with key timing, the save-update toggle, the remembered manual save folder, and the card zoom level), and two buttons — "Check for car-table updates" (manual check now, result shown in a popup, not limited to once a day) "Restore built-in data" (reload the embedded table and clear the online cache); the car-table status line and "Check for car-table updates" button live in the main-window footer, where the update-links row also ends with "Check for app updates" (queries the latest release on both hosts and offers to open the download page when newer); a "Game install folder" row (entry + "Browse…", empty = auto-detect via the Steam registry / multiple libraries + Store `XboxGames`; used by the 3D preview to locate car models — normally left empty); an "Open config folder" button at the bottom opens `%LOCALAPPDATA%\FH6LiveryViewer\` in Explorer (the data files live there) A "Clear old-version cache / registry" button lists what older versions left behind (under `%APPDATA%\ForzaTools\FH6Livery3DViewer` and the `HKCU\Software\ForzaTools\FH6Livery3DViewer` registry key, including sizes and values) and removes it after confirmation, never touching a sibling tool's data; nothing is migrated automatically, so cleaning up stays your call. |
| 「车厂」 (Manufacturer) | Filter by make |
| 「备份整个存档」 (Backup) | Zip the save directory into `backups\` |
| 「所在文件夹」 (Open folder) | Open the parent folder in Explorer with the livery entry itself selected (the container folder for directory-type entries, the header shard for flat-file ones) |

Card rows: livery name / car name (wraps to show in full) / creator. If the car is not in the table, the third row shows `ID xxxx + date` instead. The badge at the top-right of the card's thumbnail area is the in-game position (`N行M列` — row N of column M; "My Liveries" groups by car, two rows per column); applied liveries also get a spray-can badge at the top-left of the card (marked automatically at startup / on save switch from the cache manifest since v1.8.0; stays for the rest of the session, no toggle needed) — the two badges coexist side by side. **Auction-livery cards** have no in-game-position badge (they are not in the "My Liveries" grid); instead their top-left badge is an auction gavel (gray by default = not applied / not detected, turning amber once it is confirmed on a car, replacing the spray-can badge). Their name row reads「拍卖涂装」and the creator shows "?" (FH6 doesn't store the original title/creator).

## Save Format Notes

The tool is **read-only**. These findings come from real on-disk saves plus community reverse engineering:

- **Steam**: `<Steam>\userdata\<user id>\<appid>\remote\` (FH6 appid `2483190`). Each livery is a set of same-name part files: `Livery_<car id>_<timestamp>.header / .C_livery / .bigThumb.png …`
- **Microsoft Store / Xbox app (pgs)**: `<drive>:\XboxGames\GameSave\pgs\u_<id>\<snapshot>\ContainersRoot\`. Each livery is a same-named **folder** containing `header` / `C_livery` / `bigThumb.webp`. The `current` junction points at the active snapshot and the snapshot number rotates (100 → 101 …); the tool follows it automatically. For some Steam users the game migrates the save to `%LOCALAPPDATA%\Microsoft\GameSaves\pgs` (the directory name is `GameSaves` in practice; the code glob-matches `GameSave*` for headroom); the layout is identical to the Store edition and it is labeled `Steam/GameSave` in the UI
- **Auction liveries (SoulBoundLivery)**: liveries bought from the auction house live in `SoulBoundLivery_<car id>_<14-digit timestamp>` containers under `ContainersRoot`, and those containers hold **no** thumbnail file; their previews come from the game's `CacheThumbnails` cache (the `CacheThumbnails/.manifest` has two tables — a first GUID/materialization table and a second logical-name registry; the logical-name format is `<car id>_<16-hex instanceKey>(bm<N>|u<26-char token>)_bigThumb.webp`). The tool derives a 26-char token from the last 16 bytes of a SoulBoundLivery header via Crockford Base32, then looks it up in the first table to get `CacheThumbnails/<GUID>.webp` as the preview (the cache lives in `%LOCALAPPDATA%\ForzaHorizon6\LocalStorage_Cache\CacheThumbnails`, where Store-edition machines also land). When the cache is missing/corrupt the auction items degrade to "no preview" without affecting anything else
- `header` is binary metadata (version / name / creator / creation time / layer count / car ID); byte layout documented in `fh6save.py` comments
- The filename timestamp (UTC, shown converted to local time) is the player's download/save time; the creator's true creation time is embedded in the header (UTC, converted to local) — the two are independent (since v1.8.0 the UI shows them separately as download time / creation time)

## Project Structure

```
├── app.py      # GUI application (read-only viewer)
├── fh6save.py  # save scanning / header parsing library; standalone self-check: python fh6save.py
├── gamemem.py  # read-only game process memory scanner (applied-livery detection / car string-table reader)
├── carupdate.py # online car-table update (three-source fallback + local cache, stdlib only)
├── flsbridge.py # 3D preview bridge (locate the bundled 3DViewer\ + detect game dir for --game)
├── viewer3d/   # built-in 3D viewer sources (vendored Forza Livery Studio snapshot + our viewer shell, built in the cloud; source/license in viewer3d/PROVENANCE.md)
├── tools/fastdl.py # multi-threaded chunked downloader (stdlib only, maintainer tool)
├── tools/update_local_data.py # maintainer-only local vehicle data pipeline (private GameDB dependencies are Git-ignored)
├── i18n/__init__.py  # UI localization (Chinese source string = key; FH6_LANG env var → exe file-name suffix → default zh)
├── i18n/lang_en.py / lang_ja.py / lang_ko.py / lang_zhtw.py  # translation tables (241 entries each)
├── check_i18n.py  # i18n coverage checker (run after any UI string change; releases require COVERAGE OK)
├── cars.json   # car ID → name table (embedded into the exe at build time as the fallback; supports online updates since v1.8.0)
├── .github/workflows/build-viewer.yml # cloud build of the built-in 3D viewer (GitHub Actions; no local C++ toolchain needed)
└── LICENSE     # AGPL-3.0
```

## Upstream, Credits & Third-party Components

### Upstream & credits

The save-header parsing logic is based on the reverse-engineering work of the upstream project
**[Arstz/FH6_livery_unlocker](https://github.com/Arstz/FH6_livery_unlocker)**, corrected and extended against
real local FH4/FH5/FH6 saves (the FH6 header v7 layer-count / car-ID offsets were contributed by this project).
Following the upstream, this project is licensed under **AGPL-3.0** as well.

The car ID table originally came from [HDR's FH6 Car Ordinals](https://gist.github.com/HDR/0659d1717bc61504bf83750628963f4f) and has since been aligned entry-by-entry with the game's `Data_Car.str` string table (671 cars); it was manually re-verified entry-by-entry in 2026-09 by McEvofusion (11 new cars, 48 fixes).

### Third-party components & licenses (release package)

Besides this project's own code, the 3D viewer in the release zip's `3DViewer\` subfolder contains the following third-party components (full notices ship inside the zip as `3DViewer\SOURCE.md` and `3DViewer\licenses\`):

| Component | License | Source |
|---|---|---|
| [Forza Livery Studio](https://github.com/Arstz/ForzaLiveryStudio) (vendored snapshot, AGPL-3.0) | AGPL-3.0 | upstream repo + `viewer3d/` in this repo (snapshot commit and local-modification list in `viewer3d/PROVENANCE.md`) |
| Qt 6.8.3 (dynamically linked, unmodified) | LGPL-3.0 | [download.qt.io](https://download.qt.io) / [github.com/qt/qt5](https://github.com/qt/qt5) (tag v6.8.3) |
| zlib | zlib License | [github.com/madler/zlib](https://github.com/madler/zlib) |
| Clipper2 | Boost Software License 1.0 | [github.com/AngusJohnson/Clipper2](https://github.com/AngusJohnson/Clipper2) |
| D3Dcompiler_47.dll | Microsoft Windows SDK redistributable terms | ships with the Windows SDK |

The viewer's `assets\` (vinyl shape geometry catalog, car-id mapping) are derived data decoded from the local game files, distributed under AGPL following the upstream FLS precedent; raster logo textures are NOT distributed (built on first run from the user's own game files).

## Disclaimer

This tool is not affiliated with Microsoft, Xbox, Playground Games, or Turn 10. Forza and related trademarks belong to their respective owners. It only reads local content (local save files and the game's thumbnail-cache manifest; only when the manifest is unavailable and you explicitly confirm does it fall back to a read-only scan of the game process memory while the game is running, for applied-livery detection; no writes, no hooks); apart from the online car-table update (downloading car-name data from Gitee/GitHub, no telemetry, with the automatic daily check switchable off in Settings) it accesses no network and provides no modification, unlocking, or online game functionality. Use at your own risk.

## License

[GNU Affero General Public License v3.0](LICENSE) — kept consistent with the upstream project.
