# Changelog

Documentation editions track the guide and its packaging. Numbered releases track the configuration. Entries follow [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) conventions. Dates use YYYY-MM-DD.

## Unreleased

<a id="edition-5"></a>

## Edition 5 - 2026-12-12

This documentation revision preserves v5.8 and the MIT license byte for byte. The [21-page guide](RetroArch_Apple_TV_4K_v5.8_Edition_5.pdf) and [README](README.md) share a table of contents, an alphabetical index, source numbers and configuration examples.

### Added

- Added a [pre-installation check](README.md#backup) for Favorites, History, rotating states and cloud sync.
- Added a [subject index](README.md#subject-index), model and pairing details, a firmware identification example and checks for shader and core overrides.

### Changed

- Separated the tvOS target, the App Store minimum and the dated version checks.
- Updated the [transfer procedure](README.md#transfer) to stage a verified copy, ignore personal curl defaults and proxies, check response codes and preserve the first backup.
- Clarified the settings fallback, archive naming, timing tests and the limits of a source-based review.

### Fixed

- Removed a dependency on repeated spaces when copying the SHA-256 check from the PDF.
- Corrected the save-state submenu, slot timing, reset button labels and advice for [repeat scans](README.md#scan).
- Aligned the package inventory and all page references with this edition.

## Historical record

Earlier entries describe their own archives, prior checks and then-current versions. Their counts, filenames and test results are historical. For installation, use the [current guide](README.md#start-here). The v5.5 entry reports the date used by the project. The [US App Store](https://apps.apple.com/us/app/retroarch/id6499539433?platform=tv) dates its 1.22.2 version to November 18, 2025.

<a id="edition-4-package"></a>

## Edition 4 (package update) - 2026-12-06

The five files in that distribution were `RetroArch_Apple_TV_4K_v5.8_Edition_4.pdf`, `README.md`, `CHANGELOG.md`, `LICENSE` and `retroarch.cfg`. The license and configuration matched the initial Edition 4 files byte for byte.

### Added

- Added a README starting point for first installation, profile replacement, configuration rollback and game-save recovery.
- Documented how to restore a personal configuration using the installer’s off-device `original.cfg` backup. The game recovery procedure covers in-game saves and save states separately.
- Added an archive integrity check with `unzip -t` alongside the configuration check.

### Changed

- Updated the README inventory to explain the purpose of each file and where to find the optional companion profiles.
- Updated the configuration check and WebDAV transfer to use the published SHA-256 digest directly. Missing or modified input stopped the transfer before the first network request. The supplied 74-setting file has digest `650dc805bdb75b8ce57cd0b81a544f17839e28228577ec3cec0ba0f2cbf28b0a`.
- Reorganized the release history by date and type of change while retaining the documentation revisions and the v5.4 through v5.8 configuration releases.
- Standardized ZIP member dates and permissions. Packaging the same five files then produced an identical archive without local ownership metadata.

### Fixed

- Corrected PDF pages 4, 15 and 19 to match the five-file package. They described the direct configuration check, identified the file covered by the printed digest and gave the inventory. The README linked each page to the corresponding instructions.
- Gave the README’s appendix heading for input bindings its own link target so the controller instructions and the list of settings can be addressed separately.
- The transfer printed the original configuration’s backup path before replacing the remote file. Added recovery steps for failed uploads and failed read-back checks.
- Clarified when to use the supplied-file installer and how to refresh the tvOS settings mirror after restoring a personal configuration.
- Made the first-game save-state check conditional on core support. The recovery drill checked in-game progress with Auto Load State off and restored emulator states separately.
- Corrected the shared frame-count setting for run-ahead and preemptive frames. Documented the two settings that control loading of optional companion configuration and core options.
- Corrected the reading order of 22 inline PDF page references for assistive technology. Revised the shader and Apple gamepad source descriptions to match what the cited passages cover.

### Removed

- Removed the standalone `SHA256SUMS` manifest from the ZIP.

## Edition 4 (initial publication) - 2026-12-06

The 19-page guide accompanied the global v5.8 configuration released on 2026-10-29. This initial ZIP contained six files. The sixth file was a manifest covering the other five. The fish transfer block passed eight local checks covering successful replacement, invalid input, an interrupted workflow and read-back failures.

### Added

- Documented how to close content, back up the active profile, disable Save Configuration on Quit in the running app, replace the exact file, compare a new download and relaunch before saving personal settings. Added WebDAV error handling and rollback.
- Mapped the tvOS cache directories and the global settings mirror. Added a one-game restore drill with separate checks for in-game saves and save states.
- Documented regional Sega CD firmware, arcade archive dependencies and the limits of DAT name filtering. Added direct-launch, active-core, controller-port, hotkey and display checks. Hardware validation and optional per-core tuning follow the first successful game launch.
- Included a configuration appendix with all 74 assignments in source order, its printed digest and the complete MIT license. Optional per-core profiles are available from the companion project. Readers supply their own authorized games and firmware.

### Changed

- Rebuilt the PDF with tagged headings and tables, bookmarks, linked contents, page references, precise source locations and embedded fonts.
- Aligned menu labels and save behavior with RetroArch 1.22.2. The global configuration retained its original bytes.

### Fixed

- Documented how to avoid the browser uploader’s numbered duplicate filenames and how to prevent the running app from overwriting a replacement profile on quit.
- Corrected the duplicate text header and missing shortcut character in the earlier PDF.

### Removed

- Removed macOS metadata from the distribution ZIP.

## PDF distribution revision 3 - 2026-12-06

This documentation revision retained configuration release v5.8.

### Added

- Restored the standalone `retroarch.cfg` with all 74 original assignments, byte for byte.

### Changed

- Replaced the README’s extraction instructions with direct deployment and checksum verification. Aligned the PDF procedure with this five-file package.

## PDF distribution revision 2 - 2026-12-06

This documentation revision used the existing v5.8 configuration release. The four files in its ZIP were the PDF, `README.md`, `CHANGELOG.md` and `LICENSE`. No Apple TV device test was performed for this revision.

### Added

- Included the complete configuration in the README with extraction and SHA-256 verification instructions. All 74 assignments and the five historical configuration release entries were preserved.

### Changed

- Improved PDF navigation, metadata, configuration readability, transfer verification and recovery guidance.

### Fixed

- Distinguished the App Store minimum of tvOS 13 from the historical build target cited in the v5.7 entry. Clarified which target and controller claims reflected testing.

## 5.8 - 2026-10-29

The global profile and the companion `retroarch-configs` project released v5.8 together.

### Changed

- Updated the README badge, the `retroarch.cfg` header and its companion version references from v5.7 to v5.8. The configuration body remained byte-identical across all 74 assignments.

### Fixed

- Standardized the US spelling of “behavior” in the Controllers and Troubleshooting sections.
- Rewrapped a v5.7 changelog line beginning with `+` that Markdown rendered as a separate list item.

### Removed

- Dropped the v5.3 changelog entry under the five-release retention policy. This release retained v5.4–v5.8.

## 5.7 - 2026-09-28

Released alongside `retroarch-configs` v5.7 after checking the RetroArch v1.22.2 tag and upstream core, database and shader sources. The README contained 15,811 bytes and 295 lines.

**Checks recorded for v5.7**

- Compared all 74 keys with `configuration.c` at v1.22.2. The `libretro-common` parser in `config_file.c` loaded exactly those 74 keys.
- Confirmed the mappings for theme 20 (Gray Dark), aspect ratio 22 (Core provided), menu combo 2 (L3 + R3) and integer scaling 1 (Overscale). The tvOS default combo was Down + Y + L1 + R1.
- Checked the `coreaudio` driver in `BaseConfig.xcconfig` and the README’s menu labels against `msg_hash_us.h`.
- Checked 13 System Names in `libretro-database/rdb`, the Arcade-only DAT and the single-pass `zfast-crt` and `lcd-grid-v2` shaders.
- At the time of the audit, issues #16685, #18447 and #18286 were open. Issue #14201 was closed.

### Added

- Added `config/BIOS/fbneo/` and a Systems link to the arcade troubleshooting row. Linked the audio crackle row to Configuration.

### Changed

- Reworded the server security note, wrapped the Quick Start steps to the surrounding prose width and updated the README badge from v5.6 to v5.7.
- Changed the prerequisites entry from tvOS 13 to 11 using the `RetroArchTV` build target in `project.pbxproj` at v1.22.2. PDF distribution revision 2 later distinguished this build target from the App Store requirement.
- Updated the `retroarch.cfg` header and companion version references from v5.6 to v5.7. The header named tvOS 27 and RetroArch v1.22.x as targets. The 74-assignment body remained byte-identical.
- Updated the headers and companion version references in all seven companion `.cfg` files. Reordered the video keys in `Mupen64Plus-Next.cfg` to match the global profile, labeled the FinalBurn Neo headers “Neo Geo/Arcade,” and updated the companion README badge and Quick Start wrapping.

### Fixed

- Corrected the Storage Persistence instructions and directory tree to use the v1.22.2 Directory label **Start Directory**. **File Browser** was the name of the User Interface submenu.
- Applied the `cue chd` File Extensions filter to `segacd/` to keep `.bin` tracks out of playlists. With a core selected, Manual Scan otherwise accepted every extension supported by that core and pruned only files listed in an M3U.
- Corrected the hotkey names to **Next Save State Slot**, **Previous Save State Slot** and **Fast-Forward (Toggle)**.

### Removed

- Removed `config/.gitkeep` from the companion project.
- Dropped the v5.2 changelog entry under the five-release policy, retaining v5.3–v5.7.

## 5.6 - 2026-09-26

Released alongside `retroarch-configs` v5.6 after reviewing upstream source and Apple documentation. The README contained 15,570 bytes and 285 lines.

**Checks recorded for v5.6**

- Checked model A2737 against Apple article 101605, which identified it as the 64 GB Wi-Fi model without Ethernet. Checked the 500 KB `NSUserDefaults` limit in the *App Programming Guide for tvOS*.
- Checked **Settings → Remotes and Devices → Bluetooth** in the *tvOS User Guide*. The MFi autoconfiguration mapped Menu Toggle to Home (button 16).
- Checked supported extensions and BIOS names against `libretro-core-info` and verified that `zfast-crt` and `lcd-grid-v2` were single-pass shaders. All README links resolved, and the section counts totaled 74 configuration keys.

### Changed

- Updated the README badge, the `retroarch.cfg` header and the companion version references from v5.5 to v5.6. The global configuration body and its 74 assignments remained byte-identical.
- Updated the headers and version references in all seven companion `.cfg` files. All seven `.opt` files remained byte-identical. The badge was the only change to the companion README.

### Fixed

- Documented that the file servers ran while RetroArch was in the foreground. GCDWebServer suspended them in the background by default.
- Replaced the router-firewall suggestion with VLAN isolation. The earlier advice did not address direct traffic between hosts on the same LAN.
- Corrected the VRR explanation using `runloop.c` at v1.22.2. With `vrr_runloop_enable` set to true, the runloop skipped audio timing-skew synchronization and paced on video. In `audio_driver.c`, `audio_rate_control` alone gated Dynamic Rate Control.
- Clarified when tvOS could purge the cache (while RetroArch was closed) and the documented controller limits (four controllers, or one with a Bluetooth audio accessory connected). Updated the controller troubleshooting row accordingly.
- Corrected the Neo Geo BIOS location in Systems to the core-info firmware path `fbneo/neogeo.zip`.

### Removed

- Dropped the v5.1 changelog entry under the five-release policy, retaining v5.2–v5.6.

## 5.5 - 2026-09-26

Released alongside `retroarch-configs` v5.5 following a review of upstream changes and tvOS 27. The release notes recorded tvOS 27 general availability on 2026-09-14, support for second- and third-generation Apple TV 4K and a successful on-device RetroArch launch. They identified RetroArch v1.22.2, dated 2025-11-20, as the cited version at that time. The README contained 15,262 bytes and 282 lines.

**Checks recorded for v5.5**

- Checked 74 keys against `configuration.c` at v1.22.2. Of those keys, the upstream `master` branch then replaced only `video_hdr_enable` with `video_hdr_mode`.
- Verified Restore Default Config in `Settings.bundle/Root.plist` and `ui_cocoatouch.m`. Checked `BaseConfig.xcconfig` for inclusion of **Update Core Info Files** in App Store builds.
- Checked 13 System Names in `libretro-database/rdb`, the FBNeo Arcade-only DAT and the `zfast-crt` and `lcd-grid-v2` presets. At that point FBNeo’s `libretro.cpp` found `neogeo.zip` in the system root.
- Issues #16685, #18447 and #18286 were open at the time. The release cited Apple forum thread 715012 for tvOS reserving the controller’s Home button.

### Added

- Added a troubleshooting entry for **tvOS Settings → Apps → RetroArch → Restore Default Config**. It explained that, on the next launch, RetroArch renamed `config/retroarch.cfg` to `RetroArch-HHmm-yyMMdd.cfg`, cleared the `NSUserDefaults` mirror and loaded defaults with the Down + Y + L1 + R1 menu combo.
- Added the 8BitDo Pro 2’s D pairing mode to Controllers.

### Changed

- Raised the documented target from tvOS 26 to tvOS 27 in the README introduction, Prerequisites and `retroarch.cfg` header. Updated the badge, header and companion version references from v5.4 to v5.5. The configuration body remained byte-identical across all 74 assignments.
- Updated the headers and companion version references in all seven companion `.cfg` files. Updated the companion README’s tvOS target, Angrylion label and Mupen driver note.

### Fixed

- Corrected the Online Updater labels in Quick Start step 2 to **Update Assets**, **Update Core Info Files**, **Update Databases** and **Update Slang Shaders**.
- Corrected the header note in the companion `Mupen64Plus-Next.opt`. The other six `.opt` files remained byte-identical.

### Removed

- Dropped Guest-Dr-Venom from the shader recommendations after the preset left `libretro/slang-shaders`.
- Removed `config/.gitkeep` from the companion project.
- Dropped the v5.0 changelog entry under the five-release policy, retaining v5.1–v5.5.

## 5.4 - 2026-09-05

Released alongside `retroarch-configs` v5.4. This release expanded the guide while retaining its existing features and all 74 global configuration assignments. The README contained 14,927 bytes and 282 lines.

**Checks recorded for v5.4**

- Verified every System Name against `libretro-database/rdb` and the DAT filename against `FBNeo/dats`.
- Checked **Manual Scan**, **System Name**, **Default Core**, **File Extensions**, **Arcade DAT File**, **Arcade DAT Filter**, **Scan Inside Archives**, **Start Scan** and **Remove Core Preset** against `intl/msg_hash_us.h` at v1.22.2.

### Added

- Added a System Name (Manual Scan) column to the Systems table with libretro-database names for all eight systems then listed.
- Documented Manual Scan’s **Content Directory**, **System Name**, **Default Core** and **Start Scan** steps. Included separate File Extensions for `pce/`, disabled archive scanning for arcade, specified the FBNeo Arcade-only DAT and Arcade DAT Filter, and recommended `.chd`.
- Added nine troubleshooting rows, each linking the symptom and fix to the relevant section.
- Added the IP address location (**tvOS Settings → Network**) to Quick Start step 1, the XMB Gray Dark relaunch cue to step 3 and the Manual Scan link to step 5.
- Documented Linux transfers using Dolphin (`webdav://`), GNOME Files (`dav://`) and `curl -T`. Added `playlists/` and `screenshots/` to the directory tree, playlists to the cache purge list and **Remove Core Preset** to Shaders.
- Added a core-options check, a Systems cross-reference, a `global_core_options` note and per-game `.opt` and removal paths to the companion README.

### Changed

- Updated the README badge, `retroarch.cfg` header and companion version references from v5.3 to v5.4. The global configuration body remained byte-identical.
- Updated the headers and companion version references in all seven companion `.cfg` files. All seven `.opt` files remained byte-identical.

### Removed

- Dropped the v4.6 changelog entry under the five-release policy, retaining v5.0–v5.4.
