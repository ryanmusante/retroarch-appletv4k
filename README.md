# retroarch-appletv4k

[![version](https://img.shields.io/badge/version-5.8-blue.svg)](CHANGELOG.md)
[![companion](https://img.shields.io/badge/companion-retroarch--configs-blue.svg)](https://github.com/ryanmusante/retroarch-configs)

> RetroArch setup for Apple TV 4K 3rd Gen (tvOS 27, RetroArch v1.22.x)
> with a 74-key `retroarch.cfg`. Companion to
> [retroarch-configs](https://github.com/ryanmusante/retroarch-configs),
> which ships the per-core `.cfg` / `.opt` files.

## Publication edition

[Download the PDF guide](RetroArch_Apple_TV_4K_v5.8.pdf) · [Release history](CHANGELOG.md) · [License](LICENSE)

This four-file distribution retains the v5.8 baseline. The original
`retroarch.cfg` is embedded verbatim in [Configuration payload](#configuration-payload)
below; extract it before following Quick Start. The companion repository is
separate. No ROMs, BIOS, or companion overrides are included.

## Quick Start

1. App Store → RetroArch (developer: Libretro). On first launch note the
   two URLs in the Welcome popup; the IP is also under tvOS Settings →
   Network.
2. Main Menu → Online Updater → Update Assets, Update Core Info Files,
   Update Databases, Update Slang Shaders.
3. Extract `retroarch.cfg` from [Configuration payload](#configuration-payload),
   then upload it to `/config/`
   ([File Transfers](#file-transfers)), then quit and relaunch RetroArch
   — the menu should come back in XMB's Gray Dark theme.
4. Pair a controller ([Controllers](#controllers)), bind the hotkeys, set
   the two directories ([Storage Persistence](#storage-persistence)) and
   save the configuration once ([Configuration](#configuration)).
5. Upload ROMs and BIOS ([Systems](#systems)); Main Menu → Import Content
   → Manual Scan per system folder ([Manual Scan](#manual-scan)).
   Playlists appear as XMB tabs.

> [!IMPORTANT]
> Do not use "Save Current Configuration" between uploading
> `retroarch.cfg` and relaunching — it overwrites the uploaded file with
> the in-memory config.

<details open>
<summary><b>Prerequisites</b></summary>

| Component | Requirement |
|-----------|-------------|
| Apple TV | 4K 3rd Gen (A2737, A15 Bionic), 64 GB Wi-Fi; tvOS 27 target (App Store minimum tvOS 13 ([listing](https://apps.apple.com/us/app/retroarch/id6499539433))) |
| RetroArch | ≥ v1.20.0 (WebDAV); v1.22.x recommended |
| Controller | PS5 DualSense or Xbox Series X/S; the Siri Remote is menu-only |
| Network | Apple TV and computer on the same LAN (the 64 GB model has no Ethernet) |
| BIOS | Sega CD, TurboGrafx-CD, Neo Geo ([Systems](#systems)) |

</details>

## Storage Persistence

> [!IMPORTANT]
> tvOS guarantees only 500 KB of persistent storage per app. Everything
> under the web root — ROMs, BIOS, saves, states, playlists, shaders and
> per-core overrides — lives in purgeable cache that tvOS may delete
> silently under storage pressure while RetroArch is not running. Back it
> up via WebDAV.

`retroarch.cfg` is mirrored to NSUserDefaults (RetroArch ≥ 1.16.0) and
restored from there after a purge, with assets re-extracted (≥ 1.18.0).
The mirror is refreshed only by Save Current Configuration, so an
uploaded file is unprotected until saved once. After the uploaded file
has loaded, set Settings → Directory → Start Directory to `config/ROMs/`
and System/BIOS to `config/BIOS/`, then save — both paths ride along in
the mirror.

## File Transfers

tvOS has no Files app; RetroArch's built-in servers handle all transfers
and run only while RetroArch is in the foreground.

<details open>
<summary><b>Servers</b></summary>

| Server | Port | Endpoint |
|--------|------|----------|
| Web interface | 80 | `http://<atv-ip>` or `http://<device-name>.local` (e.g. `appletv.local`) |
| WebDAV (v1.20.0+) | 8080 | `http://<atv-ip>:8080` (Finder ⌘K / Map Network Drive) |

</details>

From Linux: Dolphin `webdav://<atv-ip>:8080`, GNOME Files
`dav://<atv-ip>:8080`, or
`curl -T retroarch.cfg http://<atv-ip>:8080/config/retroarch.cfg`.

> [!IMPORTANT]
> Neither server offers authentication or TLS — anyone on
> the LAN can read or overwrite saves, states and configuration while
> RetroArch is in the foreground. A router firewall does not filter
> traffic between hosts on one LAN; isolate the Apple TV on its own VLAN
> if other clients are untrusted.

```
/                              ← web interface / WebDAV root (tvOS cache)
├── config/
│   ├── retroarch.cfg          ← this repo
│   ├── ROMs/<system>/         ← see Systems (Start Directory)
│   ├── BIOS/                  ← case-sensitive filenames (System/BIOS directory)
│   └── <Core Name>/           ← per-core .cfg + .opt (retroarch-configs)
├── saves/  states/            ← per-core subfolders (sort_savefiles_enable / sort_savestates_enable)
├── playlists/                 ← Manual Scan output (.lpl)
├── screenshots/               ← GPU screenshots
└── shaders/shaders_slang/     ← Online Updater → Update Slang Shaders
```

## Systems

Tier 1 = full speed with shaders; Tier 2 = most titles at full speed.
JIT-required systems (Dreamcast, GameCube, Wii, PS2) are not supported
on the App Store build. These tiers are project targets, not measured results in this edition.
Folder names are a convention — Manual Scan
matches against the system database you select.

<details open>
<summary><b>System table</b></summary>

| System | Tier | Folder | Extensions | Core | System Name (Manual Scan) | BIOS (`config/BIOS/`) |
|--------|------|--------|------------|------|---------------------------|-----------------------|
| NES | 1 | `nes/` | `.nes` `.unf` `.unif` | Mesen | `Nintendo - Nintendo Entertainment System` | — |
| SNES | 1 | `snes/` | `.sfc` `.smc` | Snes9x | `Nintendo - Super Nintendo Entertainment System` | — |
| GB / GBC / GBA | 1 | `gb/` `gbc/` `gba/` | `.gb` `.gbc` `.gba` | mGBA | `Nintendo - Game Boy`; `Nintendo - Game Boy Color`; `Nintendo - Game Boy Advance` | `gba_bios.bin` (optional) |
| Genesis / MD, Master System | 1 | `megadrive/` `mastersystem/` | `.md` `.gen` `.bin`; `.sms` | Genesis Plus GX | `Sega - Mega Drive - Genesis`; `Sega - Master System - Mark III` | — |
| Sega CD / Mega CD | 1 | `segacd/` | `.cue` `.chd` | Genesis Plus GX | `Sega - Mega-CD - Sega CD` | `bios_CD_U.bin`, `bios_CD_E.bin`, `bios_CD_J.bin` |
| PC Engine / TG-16, TurboGrafx-CD | 1 | `pce/` | `.pce`; `.cue` `.chd` | Beetle PCE Fast | `NEC - PC Engine - TurboGrafx 16`; `NEC - PC Engine CD - TurboGrafx-CD` | `syscard3.pce` (CD) |
| Neo Geo, Arcade (CPS1/2/3) | 1 | `neogeo/` `fbneo/` | `.zip` | FinalBurn Neo | `SNK - Neo Geo`; `FBNeo - Arcade Games` | `fbneo/neogeo.zip` (also beside the games in `config/ROMs/neogeo/`) |
| Nintendo 64 | 2 | `n64/` | `.n64` `.z64` `.v64` | Mupen64Plus-Next | `Nintendo - Nintendo 64` | — |

</details>

### Manual Scan

One scan per System Name: Content Directory → the folder, System Name →
the database above, Default Core → the core, Start Scan. With a core set
the scan takes every extension the core supports; File Extensions
narrows it — `pce` vs `cue chd` splits the two systems in `pce/`, and
`cue chd` keeps `.bin` tracks out of the `segacd/` playlist. Arcade:
Scan Inside Archives off (the `.zip` is the ROM); Arcade DAT File →
`FinalBurn Neo (ClrMame Pro XML, Arcade only).dat` from
[FBNeo/dats](https://github.com/libretro/FBNeo/tree/master/dats),
uploaded to the device, gives proper titles, and Arcade DAT Filter drops
sets the core cannot load — FBNeo wants sets built against its own DAT,
not MAME's. Prefer `.chd` over `.cue` + `.bin` for CD images.

Per-core overrides and core options for these cores ship in
[retroarch-configs](https://github.com/ryanmusante/retroarch-configs).

## Controllers

Pair via tvOS Settings → Remotes and Devices → Bluetooth. tvOS allows
four controllers, or one while a Bluetooth audio accessory is connected;
a RetroArch issue reports recognition of only three
([#16685](https://github.com/libretro/RetroArch/issues/16685)); ghost
inputs from controllers 2+ can bleed into controller 1
([#18447](https://github.com/libretro/RetroArch/issues/18447)). Backing
out of the menu root may background the app; see the reported behavior ([#18286](https://github.com/libretro/RetroArch/issues/18286)).

<details open>
<summary><b>Compatibility</b></summary>

| Controller | Status |
|------------|--------|
| PS5 DualSense / Edge, Xbox Series X/S | Recommended |
| PS4 DualShock 4, 8BitDo Pro 2 (mode switch D), SteelSeries Nimbus+ | Works |
| Nintendo Switch Pro | Caution — source of the [#18286](https://github.com/libretro/RetroArch/issues/18286) exit report (root-menu Back, see above); A / B labels sit swapped against the PS / Xbox layout |

</details>

## Configuration

tvOS reserves the controller Home button (PS / Xbox) for the system —
RetroArch never sees it, so the mFi autoconfig's Home-button Menu Toggle
never fires. `retroarch.cfg` pins the Menu Toggle combo to L3 + R3
(`input_menu_toggle_gamepad_combo = "2"`; the tvOS default is Down + Y +
L1 + R1) — the only way back to the menu short of force-quitting, so
keep it. No other gamepad hotkey is bound: under Settings → Input →
Hotkeys bind Hotkey Enable → Select first, then the table below, and
persist them with Main Menu → Configuration File → Save Current
Configuration (safe once the uploaded file has loaded; the save also
refreshes the NSUserDefaults mirror, and `config_save_on_exit = "false"`
would otherwise drop the binds on quit). Game Focus must stay off
(`input_auto_game_focus = "0"`, shipped) — it blocks every hotkey while
content runs. Re-uploading the 74-key `retroarch.cfg` later replaces the
saved file, so re-apply the binds and directories and save again.

<details open>
<summary><b>Hotkeys</b></summary>

| Action | Combo |
|--------|-------|
| Quick Menu | L3 + R3 |
| Save / Load State | Select + R1 / Select + L1 |
| Next / Previous Save State Slot | Select + D-Pad Right / Left |
| Fast-Forward (Toggle) / Rewind | Select + R2 / Select + L2 (rewind off globally; enable per-game) |
| Close Content | Select + Start (auto-saves to slot Auto; to resume, step State Slot down to Auto, then Select + L1) |

</details>

SRAM flushes every 5 min (`autosave_interval = "300"`; Mupen pins `0`)
and is protected from state-load overwrite. Close Content writes one
auto-save state to slot Auto (`.state.auto`); nothing auto-loads, so step
the State Slot down to Auto and Load State. Manual saves auto-increment
the slot, keeping at most 10.

<details open>
<summary><b>What <code>retroarch.cfg</code> sets</b></summary>

| Section | Keys | Sets |
|---------|------|------|
| Menu / UI | 18 | XMB (theme 20 Gray Dark, no shadows) with widgets; sublabels, horizontal and load-content animations off, XMB animation styles pinned, background pipeline off; favorites and history capped at 10; playlist compression and core-info cache on; no config save on exit; no pause when tvOS marks the app inactive; emulation pauses in the menu |
| Video | 14 | `metal` driver; integer scaling with core-provided aspect; no bilinear smoothing; shaders on; vsync; auto frame delay; threaded video off; 60 Hz; FPS counter; GPU screenshots; HDR off (1000-nit ceiling); screensaver suppressed |
| Audio | 5 | `coreaudio` at 48 kHz; audio sync; resampler quality 3; 64 ms latency |
| Latency / Run Ahead | 7 | VRR runloop off; run-ahead off globally (2 frames, single instance, warnings hidden — Tier 1 cores enable it per-core); preemptive frames off (mutually exclusive with run-ahead); fast-forward 4× |
| Input | 5 | L3 + R3 menu combo; `mfi` joypad driver; Game Focus off; overlays off; 4 users |
| Saves / Savestates | 11 | compressed saves and states sorted per core; 5-min SRAM flush protected from state-load overwrite; auto-save state to slot Auto on Close Content; auto-indexed manual slots, at most 10 kept, no thumbnails; rewind off |
| Security | 4 | network commands (interface exposed on tvOS since 1.22.1), network remote, on-demand thumbnails and cloud sync off |
| Null drivers | 6 | bluetooth, wifi, midi, record, camera, location |
| Netplay | 3 | public announce, NAT traversal and MITM relay off |
| Logging | 1 | verbosity off |

</details>

<details open>
<summary><b>Tuning</b></summary>

| Key | Shipped | Change when |
|-----|---------|-------------|
| `video_hdr_enable` | `false` | Never on v1.22.x — the Metal driver has no HDR output until master, where the key becomes `video_hdr_mode` |
| `audio_latency` | `64` | `48` for lower latency if audio stays clean |
| `fastforward_ratio` | `4.0` | Raise only with thermal headroom (passive A15) |
| `fps_show` | `true` | `false` to hide the on-screen frame-rate counter |
| `video_refresh_rate` | `60.000000` | Seed for 60 Hz SDR; calibrate via Settings → Video → Output |
| `vrr_runloop_enable` | `false` | Never — Apple TV has no game VRR; `true` drops the audio timing-skew sync to the display and paces on video only |
| `run_ahead_enabled` | `false` | Per-core `true` on Tier 1 via retroarch-configs; per-game on Mupen |

</details>

<details open>
<summary><b>TV output</b></summary>

| Setting | Location | Value |
|---------|----------|-------|
| Resolution | tvOS Settings → Video and Audio | 4K SDR 60 Hz |
| Match Frame Rate / Dynamic Range | tvOS Settings → Video and Audio → Match Content | Off / Off |
| Audio Format | tvOS Settings → Video and Audio | Stereo |
| Reduce Loud Sounds | tvOS Settings → Video and Audio | Off |
| Game Mode | TV (HDMI input) | On |
| Chroma subsampling | TV (HDMI input) | 4:4:4 or RGB Full |

</details>

## Shaders

The pipeline is on (`video_shader_enable = "true"`) with no global
preset. Per core: Quick Menu → Shaders → Load Preset → pick a preset →
Manage Presets → Save Core Preset; adjust preset parameters under Quick
Menu → Shaders → Shader Parameters; Manage Presets → Remove Core Preset
undoes it. Avoid CRT-Royale, CRT-Geom-Deluxe, Guest-Advanced and Mega
Bezel — they exceed the A15 GPU budget.

<details open>
<summary><b>Presets</b></summary>

| Shader | Use for |
|--------|---------|
| `crt/zfast-crt.slangp` | All systems; single-pass, integer-scale safe |
| `handheld/lcd-grid-v2.slangp` | mGBA (GB / GBC / GBA) for an LCD look |

</details>

## Troubleshooting

<details open>
<summary><b>Symptoms</b></summary>

| Symptom | Fix |
|---------|-----|
| Uploaded `retroarch.cfg` changed nothing | It must sit at `/config/retroarch.cfg`; relaunch without saving first ([File Transfers](#file-transfers)) |
| Pad cannot reach the menu | L3 + R3 only — tvOS keeps the Home button ([Configuration](#configuration)) |
| Bad `retroarch.cfg` locks you out | tvOS Settings → Apps → RetroArch → Restore Default Config, then quit and relaunch: the file is renamed to `config/RetroArch-HHmm-yyMMdd.cfg`, the mirror is cleared and defaults load (menu combo Down + Y + L1 + R1); re-upload ([File Transfers](#file-transfers)) |
| Hotkeys dead while content runs | Game Focus is on: keep `input_auto_game_focus = "0"` and leave its toggle unbound ([Configuration](#configuration)) |
| App drops to the tvOS Home Screen | Back at the menu root — tvOS behavior on any pad ([Controllers](#controllers)) |
| Extra pads ignored, phantom inputs on pad 1 | Reported three-pad limit, possible Bluetooth audio limit, #18447 ghosting ([Controllers](#controllers)) |
| ROMs, saves or overrides vanished | tvOS purged the cache: config returns from the mirror if saved once, assets re-extract, re-upload the rest ([Storage Persistence](#storage-persistence)) |
| Arcade set will not load | Set must match FBNeo's DAT ([Manual Scan](#manual-scan)); Neo Geo also needs `neogeo.zip` in `config/BIOS/fbneo/` or beside the games ([Systems](#systems)) |
| Audio crackle | Raise `audio_latency` (`64` → `96`) before touching anything else ([Configuration](#configuration)) |
| Judder or drift | Match Frame Rate off, 4K SDR 60 Hz, `vrr_runloop_enable` stays `false` ([Configuration](#configuration)) |

</details>

## Configuration payload

In a fresh working directory containing this README, run the following
commands in fish. The first writes `retroarch.cfg`; do not run it over an
existing personalized configuration. The second verifies the exact original
file, including its comments and final newline.

```fish
awk '/^<!-- CFG-BEGIN -->$/{p=1;next} /^<!-- CFG-END -->$/{p=0} p && !/^```/' README.md > retroarch.cfg
printf '%s  retroarch.cfg\n' 650dc805bdb75b8ce57cd0b81a544f17839e28228577ec3cec0ba0f2cbf28b0a | sha256sum --check
```

Expected verification output: `retroarch.cfg: OK`. Alternatively, copy
only the contents of the block below into a plain UTF-8 text file named
`retroarch.cfg`, using LF line endings and a final newline.

<!-- CFG-BEGIN -->
```ini
# retroarch.cfg v5.8 · Apple TV 4K 3rd Gen (tvOS 27, RetroArch v1.22.x) · 74 keys · paired with retroarch-configs v5.8 · upload to /config/ under the web / WebDAV root, then quit and relaunch; never "Save Current Configuration" before the relaunch

# === Menu / UI ===
menu_driver = "xmb"
menu_enable_widgets = "true"
menu_pause_libretro = "true"
menu_show_sublabels = "false"
menu_horizontal_animation = "false"
menu_show_load_content_animation = "false"
menu_xmb_animation_horizontal_highlight = "0"
menu_xmb_animation_move_up_down = "2"
menu_xmb_animation_opening_main_menu = "0"
menu_shader_pipeline = "0"
xmb_menu_color_theme = "20"
xmb_shadows_enable = "false"
config_save_on_exit = "false"
pause_nonactive = "false"
playlist_compression = "true"
content_favorites_size = "10"
content_history_size = "10"
core_info_cache_enable = "true"

# === Video ===
video_driver = "metal"
video_scale_integer = "true"
aspect_ratio_index = "22"
video_smooth = "false"
video_shader_enable = "true"
video_vsync = "true"
video_gpu_screenshot = "true"
video_frame_delay_auto = "true"
video_threaded = "false"
video_refresh_rate = "60.000000"
fps_show = "true"
video_hdr_enable = "false"
video_hdr_max_nits = "1000"
suspend_screensaver_enable = "true"

# === Audio ===
audio_driver = "coreaudio"
audio_sync = "true"
audio_out_rate = "48000"
audio_resampler_quality = "3"
audio_latency = "64"

# === Latency / Run Ahead ===
vrr_runloop_enable = "false"
preemptive_frames_enable = "false"
run_ahead_enabled = "false"
run_ahead_frames = "2"
run_ahead_secondary_instance = "false"
run_ahead_hide_warnings = "true"
fastforward_ratio = "4.0"

# === Input ===
input_menu_toggle_gamepad_combo = "2"
input_joypad_driver = "mfi"
input_auto_game_focus = "0"
input_overlay_enable = "false"
input_max_users = "4"

# === Saves / Savestates ===
savestate_file_compression = "true"
save_file_compression = "true"
sort_savefiles_enable = "true"
sort_savestates_enable = "true"
autosave_interval = "300"
block_sram_overwrite = "true"
savestate_auto_index = "true"
savestate_auto_save = "true"
savestate_thumbnail_enable = "false"
savestate_max_keep = "10"
rewind_enable = "false"

# === Security ===
network_cmd_enable = "false"
network_remote_enable = "false"
network_on_demand_thumbnails = "false"
cloud_sync_enable = "false"

# === Null drivers ===
bluetooth_driver = "null"
wifi_driver = "null"
midi_driver = "null"
record_driver = "null"
camera_driver = "null"
location_driver = "null"

# === Netplay ===
netplay_public_announce = "false"
netplay_nat_traversal = "false"
netplay_use_mitm_server = "false"

# === Logging ===
log_verbosity = "false"
```
<!-- CFG-END -->

## Versioning

`vMAJOR.MINOR`, in lockstep with `retroarch-configs` — one tag per
release across both repos. `MAJOR` on incompatible structural changes,
`MINOR` otherwise. `CHANGELOG.md` retains the last 5 releases.

## License

MIT © 2026 Ryan Musante. RetroArch is a separate project under GPL v3;
this guide and configuration are independent community resources.
