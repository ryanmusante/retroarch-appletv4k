# Changelog

This file records notable changes to the global RetroArch profile for Apple TV 4K, its guide and the README.

The format follows [Keep a Changelog 1.1.0](https://keepachangelog.com/en/1.1.0/). Editions identify versions of the guide. Numbered releases share their number with the companion project, [retroarch-configs](https://github.com/ryanmusante/retroarch-configs). They use a major.minor scheme and do not follow Semantic Versioning. No entry below changes a setting in `retroarch.cfg`. Releases before 5.4 are recorded in the Git history of this file.

## Edition 6 - 2026-12-22

### Added

- The value, the default and the meaning of all 74 settings. 35 of them differ from the RetroArch defaults for tvOS, and ten have no effect there.
- Instructions to save the configuration before the backup and again after the installation. RetroArch does not write settings to the file as they are changed.
- Warnings about what the profile does to existing data. Favorites and History are cut to ten entries for good, saves are stored in a compressed format, and RetroArch writes in-game saves every 300 seconds instead of every 10.
- A script that restores the earlier configuration, and the steps that bring back Favorites and History.
- Instructions to download the shaders, which the App Store version does not contain.
- Warnings that Cloud Sync uploads games stored below `/config/` and copies deletions, that tvOS updates RetroArch and its cores by itself, and that the recording and streaming shortcuts can close RetroArch.
- Numbered sections and tables, and printed addresses in the source list of the guide.

### Changed

- Rebuilt the guide in reading order under a new file name, `RetroArch_Apple_TV_4K_v5.8_Edition_6.pdf`. The examples that stood after the index are now part of the procedures.
- Shortened the README to backup, installation, restore and troubleshooting. The guide holds the details.
- Rewrote the comments in `retroarch.cfg`, so its checksum is new.
- The installation script now says whether the profile was uploaded and shows the last HTTP status when it stops.
- The backup check compares two complete copies instead of single files.

### Removed

- `RetroArch_Apple_TV_4K_v5.8_Edition_5.pdf`, replaced by Edition 6. Two different guides had carried that name.

### Fixed

- The comment in `retroarch.cfg` now includes the step that turns off **Save Configuration on Quit**. Without it, the open session can write its old settings over the new file.
- Removed references to a **Quit RetroArch** entry in the menu, which the tvOS version does not have.
- Turning **Auto Load State** off for a save test now includes saving the configuration. RetroArch reads the saved file again when an override loads.
- The run-ahead test leaves **Hotkey Enable** unassigned, because it blocks game input while it is held.
- Removed advice on HDR settings, which the Metal driver of RetroArch 1.22.2 ignores, and on **Match Content**, which RetroArch does not use.
- The setup for the companion’s profiles now covers the changed Sega CD save files and the missing Controller Pak in Nintendo 64 games.

## Edition 5 (revised) - 2026-12-16

Uploaded to GitHub on 2026-12-17 under the file name of Edition 5, with 25 pages.

### Added

- Worked examples for checking a backup, repairing a two-disc playlist, setting up two controllers and counting frames for run-ahead.
- Setup order for the companion’s profiles, with exceptions for FinalBurn Neo, Sega CD and Nintendo 64.
- The three loading switches to write down before the global file is replaced.
- Steps to find the active core options file.
- Links to three user reports about controllers on Apple TV.
- A SHA-256 checksum for the guide and its PDF/UA-1 identification.

### Changed

- The installation script stops before the upload if two downloads of the current file differ or if the file contains no quoted menu or video driver setting.
- The save test starts from **Load Content** and protects existing saves.

### Fixed

- The backup check rejects two empty downloads.
- The search order for the Neo Geo BIOS. A copy beside the game comes before the copy in the System/BIOS folder.
- The BIOS labels for mGBA and Beetle PCE Fast match the menus.

### Security

- A warning that a saved `retroarch.cfg` can contain account tokens, WebDAV passwords and streaming keys.

## Edition 5 - 2026-12-12

### Added

- A subject index in the README and in the guide, which has 21 pages.
- A backup checklist for Favorites, History, numbered states and Cloud Sync.
- Pairing steps for PlayStation, Xbox, 8BitDo Pro 2 and SteelSeries Nimbus+ controllers.
- BIOS options for mGBA and PC Engine CD, and a run-ahead test.

### Changed

- The installation script uploads a verified private copy, ignores personal curl settings and proxies, and checks every HTTP status.

### Removed

- `RetroArch_Apple_TV_4K_v5.8_Edition_4.pdf`, replaced by Edition 5.

### Fixed

- The save-state test records the slot after the state is written, because RetroArch moves to the next slot first.
- Repeat scans need **Validate Existing Entries** off as well as **Overwrite Existing Playlist**.

## Edition 4 (revised) - 2026-12-06

### Added

- Recovery steps for failed uploads and downloads that do not match.
- An archive check with `unzip -t`.

### Changed

- The save-state test applies only to cores that support states.

### Fixed

- The installation script and the file check contain the SHA-256 checksum. They had required a file named `SHA256SUMS` that this repository never contained.
- Run-ahead and preemptive frames share the setting for the number of frames.

## Edition 4 - 2026-12-06

### Added

- A PDF guide with 19 pages, bookmarks and structure tags for assistive technology.
- A fish script that backs up the current configuration, replaces it and compares the result.
- A recovery test for one game, with separate checks for the in-game save and the save state.
- The BIOS file for each Sega CD region, parent sets for arcade games and the limits of DAT filters.
- Checks for the active core, controller ports, hotkeys and display output.

### Removed

- `RetroArch_Apple_TV_4K_v5.8.pdf`, replaced by Edition 4.
- Performance tiers, the controller compatibility table, the lists of shaders to avoid and of systems that need JIT, and the VLAN recommendation.

### Fixed

- The installation steps turn off **Save Configuration on Quit** before the upload.
- The browser instructions explain how to avoid a numbered duplicate such as `retroarch (1).cfg`.

## Edition 3 - 2026-12-06

### Changed

- Installation uses the separate `retroarch.cfg`. Edition 2 had asked readers to extract the file from the README.

## Edition 2 - 2026-12-06

This is the first PDF edition in this repository.

### Added

- The guide `RetroArch_Apple_TV_4K_v5.8.pdf`, with 15 pages and all 74 settings.
- A SHA-256 check for `retroarch.cfg`.

### Fixed

- The App Store version requires tvOS 13. Release 5.7 had listed tvOS 11, a default in the RetroArch Xcode project.
- Performance tiers and the limit of three controllers are described as targets and a user report, not as measurements.

## 5.8 - 2026-10-29

This release was uploaded to GitHub on 2026-11-23.

### Changed

- Updated the version labels to match the companion.

## 5.7 - 2026-09-28

### Added

- The Neo Geo BIOS folder `config/BIOS/fbneo/` in the arcade troubleshooting entry.

### Changed

- The README listed tvOS 11 instead of tvOS 13 as the App Store minimum. This was an error, corrected in Edition 2.

### Fixed

- **Start Directory** replaces **File Browser** as the name of the directory setting.
- Hotkeys use the names **Next Save State Slot**, **Previous Save State Slot** and **Fast-Forward (Toggle)**.
- Sega CD scans use the filter `cue chd`, which keeps single `.bin` tracks out of playlists.

## 5.6 - 2026-09-26

### Added

- Apple’s limit of four Bluetooth controllers, or one while Bluetooth audio is in use.

### Fixed

- The Neo Geo BIOS path is `fbneo/neogeo.zip`.
- Corrected the description of `vrr_runloop_enable`. The setting does not turn off dynamic rate control.
- tvOS may delete the app’s files while RetroArch is not running.

### Security

- The file services run only while RetroArch is on the screen. The README recommended a separate VLAN for untrusted networks, because a router firewall does not filter traffic between devices on the same network.

## 5.5 - 2026-09-26

This release was uploaded together with 5.6.

### Added

- A troubleshooting entry for **Restore Default Config**, which resets RetroArch from the tvOS settings.
- D mode for pairing the 8BitDo Pro 2.

### Changed

- Raised the documented target from tvOS 26 to tvOS 27.

### Removed

- Guest-Dr-Venom from the list of shaders to avoid. The preset is no longer in the shader collection.

### Fixed

- The Online Updater entries use the names **Update Assets**, **Update Core Info Files**, **Update Databases** and **Update Slang Shaders**.

## 5.4 - 2026-09-05

This upload includes corrections that were first listed as 5.3.

### Added

- Manual Scan instructions with 13 system names, separate filters for PC Engine cartridges and discs, advice on CHD files and the FinalBurn Neo Arcade-only DAT with archive scanning off.
- A troubleshooting table with nine entries.
- WebDAV instructions for Dolphin, GNOME Files and curl on Linux.
- Where to find the Apple TV’s IP address, a check of the menu theme after the relaunch, and **Remove Core Preset**.

### Fixed

- The profile belongs at `/config/retroarch.cfg`. Earlier versions named the folder above, where RetroArch does not read it.
- `/saves/`, `/states/` and `/shaders/` are beside `/config/`, not inside it.
- **Close Content** writes one automatic state. The limit of ten applies to numbered states only.
