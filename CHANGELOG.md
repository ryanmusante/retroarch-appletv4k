# Changelog

This changelog follows [Keep a Changelog 1.1.0](https://keepachangelog.com/en/1.1.0/).
Editions track the RetroArch Apple TV guide and its packaging. Numbered releases track the global configuration.

## Unreleased

The 2026-12-15 corrections and 2026-12-16 expansion left all 74 v5.8 settings and the MIT license unchanged.

### Added

- Expanded the [Edition 5 guide](RetroArch_Apple_TV_4K_v5.8_Edition_5.pdf) from 21 to 25 pages on 2026-12-16 without renumbering earlier pages.
- Added a [two-file backup check](README.md#private-copy) on page 22 and a [multidisc playlist repair](README.md#disc-swap) on page 23.
- Added [two-player setup](README.md#two-players) on page 24 and [frame counts](README.md#frame-test) for [run-ahead tuning](README.md#tuning) on page 25.
- Identified the [private backup folder](README.md#backup) and explained how [two copies of one game](README.md#keep-two-versions-of-a-game-separate) can share saves and automatic states.
- Added the [companion setup order](README.md#pairing-with-retroarch-configs) and [exceptions for FinalBurn Neo, Sega CD and Nintendo 64](README.md#shaders). [Source 46](README.md#source-46) points to v5.8 at `fe74359`.

### Changed

- Clarified the [paired setup](README.md#pairing-with-retroarch-configs) on 2026-12-17. Both trials use the same NES game and Mesen, with separate checks for shared and per-core options.
- Clarified the [audio latency request](README.md#diagnose-crackle-before-lowering-latency) and when the warning switch is visible. Updated navigation labels and the [guide checksum](README.md#verify-the-guide).
- Updated the tvOS reference to 27.3 and distinguished the 1.22.2 HDR setting from the development version.
- Identified [three loading switches](README.md#existing-core-settings) to record before replacing the global file. Clarified when to keep shared options and skip `Mesen.opt`.
- Documented when Sega CD writes backup memory. Revised [page 7](RetroArch_Apple_TV_4K_v5.8_Edition_5.pdf#page=7) to [check for a fresh start](README.md#fresh-start) when a playlist can resume a state.

### Fixed

- Placed the contents entries for pages 22–25 before the byline and date in the cover’s reading order. The printed layout is unchanged.
- Updated the [backup examples](README.md#private-copy) on pages 7 and 22 to reject two empty downloads before comparing their contents.
- Revised the [first-game test](README.md#first-game) to protect existing saves, copy the automatic state before closing and test the in-game save with Auto Load State off.
- Tightened the [WebDAV installer](README.md#transfer) on 2026-12-15. It requires a complete quoted menu or video driver setting and stops before upload if two downloads differ or the backup fails validation. The revision passed 50 local checks.
- Restored the [pre-import checks](README.md#acceptance-checklist) with expected results, historical controller references and links to manual scanning and PDF corrections.
- Matched mGBA and Beetle PCE Fast BIOS labels to the menus. Repaired the recovery link and added PDF/UA-1 metadata. Automated checks passed. Screen-reader use remained untested.

<a id="edition-5"></a>

## Edition 5 - 2026-12-12

### Added

- Added a [subject index](README.md#subject-index), numbered sources, controller pairing, firmware identification and shader checks to the 21-page guide and [README](README.md).
- Added a [backup checklist](README.md#backup) for Favorites, History, rotating states and cloud sync.

### Changed

- Separated the tvOS target from the App Store minimum and dated version checks.
- Revised the [installer](README.md#transfer) to stage a verified copy, bypass personal curl settings and proxies, check responses and preserve the first backup. This version passed 29 local checks.

### Fixed

- Made the PDF checksum command tolerate changes in spacing when copied.
- Corrected state-slot timing, menu and reset labels, package references and [repeat scans](README.md#scan).

<a id="edition-4-package"></a>

## Edition 4 (package update) - 2026-12-06

### Added

- Added installation and recovery paths for first-time users, existing setups and personal `original.cfg` backups. See the [current guide](README.md#start-here) for installation.
- Added `unzip -t` to check the five-file archive containing `RetroArch_Apple_TV_4K_v5.8_Edition_4.pdf`, `README.md`, `CHANGELOG.md`, `LICENSE` and `retroarch.cfg`.

### Changed

- Made ZIP timestamps and permissions reproducible and omitted local ownership metadata.
- Checked the supplied profile before any network request. Its SHA-256 was `650dc805bdb75b8ce57cd0b81a544f17839e28228577ec3cec0ba0f2cbf28b0a`.

### Removed

- Removed the standalone `SHA256SUMS` file from the ZIP.

### Fixed

- Printed the backup path before replacement and documented recovery from failed uploads or mismatched downloads. Clarified how to refresh the tvOS settings copy.
- Separated native saves from optional state tests. Corrected the shared frame count for run-ahead and preemptive frames and explained companion file loading.
- Corrected the package details on pages 4, 15 and 19, the input appendix link and the reading order of 22 page references.

## Edition 4 (initial publication) - 2026-12-06

### Added

- Published a tagged 19-page guide with bookmarks, linked sources, all 74 v5.8 settings, the configuration digest and the MIT license. The six-file ZIP included a checksum manifest.
- Mapped tvOS cache paths and the settings mirror. Added a one-game restore test, regional Sega CD firmware, arcade dependencies and DAT filtering limits.
- Added checks for direct launch, active cores, controller ports, hotkeys and display settings.

### Changed

- Aligned menu and save instructions with RetroArch 1.22.2. The fish transfer procedure passed eight local checks.

### Removed

- Removed macOS metadata from the archive.

### Fixed

- Explained how to avoid numbered duplicate uploads and prevent overwrites. Clarified when to turn off **Save Configuration on Quit** and why to relaunch before saving.
- Repaired a duplicate PDF header and a missing shortcut character.

## PDF distribution revision 3 - 2026-12-06

### Added

- Restored the original standalone v5.8 `retroarch.cfg` with all 74 assignments.

### Changed

- Replaced extraction steps with direct deployment and checksum verification for the five-file package.

## PDF distribution revision 2 - 2026-12-06

### Added

- Included all 74 settings, extraction steps and SHA-256 verification in the README of the four-file documentation ZIP.

### Changed

- Improved navigation, configuration listings, transfer checks and recovery. No Apple TV test was recorded.

### Fixed

- Distinguished the historical tvOS 11 build target from the tvOS 13 App Store minimum and qualified the controller claims.

## 5.8 - 2026-10-29

### Changed

- Paired the global profile with `retroarch-configs` v5.8. Updated the header and README while preserving all 74 assignments byte for byte.

### Removed

- Dropped the v5.3 entry under the five-release history policy.

### Fixed

- Corrected a stray list item in the v5.7 notes and standardized US spelling.

## 5.7 - 2026-09-28

The archived README contained 15,811 bytes and 295 lines.

### Added

- Added `config/BIOS/fbneo/` to the directory tree and linked troubleshooting to the arcade and audio settings.

### Changed

- Updated the profile header for tvOS 27, RetroArch 1.22.x and companion v5.7. All 74 assignments passed the v1.22.2 parser unchanged.
- Confirmed Gray Dark (20), Core provided (22), L3 + R3 (2), Overscale (1), CoreAudio and 13 system names.
- Verified the single-pass `zfast-crt` and `lcd-grid-v2` shaders. Recorded the status of [controller reports](README.md#two-players) #16685, #18447 and #18286 (open) and frame-delay report #14201 (closed).
- Cited the tvOS 11 build target in prerequisites. PDF distribution revision 2 later clarified the store requirement.

### Removed

- Dropped the v5.2 entry.

### Fixed

- Corrected **Start Directory**, **Next Save State Slot**, **Previous Save State Slot** and **Fast-Forward (Toggle)**.
- Restricted the Sega CD scan to `cue chd` to keep individual `.bin` tracks out of playlists.

## 5.6 - 2026-09-26

The archived README contained 15,570 bytes and 285 lines.

### Changed

- Updated the header for companion v5.6 without changing the 74 settings. Identified A2737 as the 64 GB Wi-Fi model without Ethernet.

### Removed

- Dropped the v5.1 entry.

### Fixed

- Corrected the Neo Geo BIOS location to `fbneo/neogeo.zip`.
- Distinguished video pacing under VRR from dynamic audio rate control. Clarified cache eviction while the app is closed and the documented 500 KB `NSUserDefaults` limit.
- Recorded the earlier limit of four controllers, or one with Bluetooth audio. Identified the MFi Home binding on button 16.

### Security

- Clarified that the file servers normally suspend in the background. Recommended VLAN isolation because a router firewall may leave same-LAN traffic unrestricted.

## 5.5 - 2026-09-26

The archived README contained 15,262 bytes and 282 lines.

### Added

- Added **Restore Default Config** for lockouts. On relaunch, RetroArch renamed the file to `RetroArch-HHmm-yyMMdd.cfg`, cleared the settings mirror and restored **Down + Y + L1 + R1**.
- Added 8BitDo Pro 2 pairing in D mode.

### Changed

- Raised the target from tvOS 26 to 27 after its 2026-09-14 release. Recorded an on-device RetroArch launch and retained all 74 settings for companion v5.5.
- Cited 2025-11-20 for RetroArch 1.22.2. The [US App Store](https://apps.apple.com/us/app/retroarch/id6499539433?platform=tv) dates the release to 2025-11-18.
- Distinguished `video_hdr_enable` in 1.22.2 from `video_hdr_mode` in the development branch.

### Removed

- Dropped the Guest-Dr-Venom recommendation after the preset left the shader collection. Removed the v5.0 history entry.

### Fixed

- Matched Online Updater labels to **Update Assets**, **Update Core Info Files**, **Update Databases** and **Update Slang Shaders**.

## 5.4 - 2026-09-05

The archived README contained 14,927 bytes and 282 lines.

### Added

- Added Manual Scan names for eight systems, the PC Engine extension filter, CHD guidance and the FinalBurn Neo Arcade-only DAT filter with archive scanning off.
- Added nine troubleshooting entries, the TV’s IP address location and the XMB Gray Dark relaunch check.
- Added Linux WebDAV instructions for Dolphin, GNOME Files and curl. Documented playlist and screenshot paths, playlist eviction and **Remove Core Preset**.

### Changed

- Paired the header with companion v5.4 and preserved all 74 global settings.

### Removed

- Dropped the v4.6 entry.
