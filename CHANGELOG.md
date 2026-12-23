# Changelog

This file records notable changes to the global RetroArch profile for Apple TV 4K and its setup guide.

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).
This project and [retroarch-configs](https://github.com/ryanmusante/retroarch-configs) share a `major.minor` release number. Neither project follows Semantic Versioning.

Edition numbers identify revisions of the setup guide. All 74 settings in `retroarch.cfg` remain unchanged across the versions listed here. See the [changelog history](https://github.com/ryanmusante/retroarch-appletv4k/commits/main/CHANGELOG.md) for releases before 5.4.

## [Unreleased]

## [Edition 6 (revised)] - 2026-12-22

The revised Edition 6 guide has 23 pages, down from 33. The global profile and all 74 settings are unchanged.

### Changed

- Restored the original navy and mint design and pixel gamepad artwork in both guides.
- Kept tables, warnings and procedures together and reduced unused page space.
- Updated the linked contents, subject index and source references.
- Aligned the README navigation with the companion project and labeled the fish examples.
- Updated the SHA-256 checksum for `RetroArch_Apple_TV_4K_v5.8_Edition_6.pdf` in the README.

### Fixed

- Clarified the first in-game save test and when to save the global configuration.
- Expanded the checks for local preparation failures before the first HTTP request.
- Restored checks for writing a new save state, verifying firmware and using two controllers.
- Restored the Sega CD recovery instructions.
- Separated restore instructions from installation and explained when to restore Favorites and History.

## [Edition 6] - 2026-12-22

### Added

- A reference for all 74 settings, including each value, default and effect. Of these, 35 differ from the RetroArch defaults for tvOS and 10 have no effect on tvOS.
- Instructions to save the configuration before the backup and again after the installation. RetroArch does not write settings to the file as they are changed.
- A warning that the profile permanently trims Favorites and History to ten entries each.
- Details on save compression and the change in the in-game save interval from 10 to 300 seconds.
- A script that restores the earlier configuration, and the steps that bring back Favorites and History.
- Instructions to download the shaders, which the App Store version does not contain.
- A warning that Cloud Sync can upload games under `/config/` and propagate deletions.
- Guidance on automatic tvOS updates to RetroArch and its cores.
- A warning that the recording and streaming shortcuts can close RetroArch.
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

## [Edition 5 (revised)] - 2026-12-16

The 25-page revision was published on GitHub on 2026-12-17 under the original Edition 5 filename.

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
- Corrected the Neo Geo BIOS search order. A copy beside the game takes priority over the copy in the System/BIOS folder.
- The BIOS labels for mGBA and Beetle PCE Fast match the menus.

### Security

- A warning that a saved `retroarch.cfg` can contain account tokens, WebDAV passwords and streaming keys.

## [Edition 5] - 2026-12-12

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

## [Edition 4 (revised)] - 2026-12-06

### Added

- Recovery steps for failed uploads and downloads that do not match.
- An archive check with `unzip -t`.

### Changed

- The save-state test applies only to cores that support states.

### Fixed

- The installation script and the file check contain the SHA-256 checksum. They had required a file named `SHA256SUMS` that this repository never contained.
- Run-ahead and preemptive frames share the setting for the number of frames.

## [Edition 4] - 2026-12-06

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

## [Edition 3] - 2026-12-06

### Changed

- Installation uses the separate `retroarch.cfg`. Edition 2 had asked readers to extract the file from the README.

## [Edition 2] - 2026-12-06

This is the first PDF edition in this repository.

### Added

- The guide `RetroArch_Apple_TV_4K_v5.8.pdf`, with 15 pages and all 74 settings.
- A SHA-256 check for `retroarch.cfg`.

### Fixed

- The App Store version requires tvOS 13. Release 5.7 had listed tvOS 11, a default in the RetroArch Xcode project.
- Identified the performance tiers as targets and attributed the three-controller limit to a user report.

## [5.8] - 2026-10-29

This release was uploaded to GitHub on 2026-11-23.

### Changed

- Updated the version labels to match the companion.

## [5.7] - 2026-09-28

### Added

- The Neo Geo BIOS folder `config/BIOS/fbneo/` in the arcade troubleshooting entry.

### Changed

- The README incorrectly listed tvOS 11 as the App Store minimum. Edition 2 restored the correct minimum of tvOS 13.

### Fixed

- **Start Directory** replaces **File Browser** as the name of the directory setting.
- Hotkeys use the names **Next Save State Slot**, **Previous Save State Slot** and **Fast-Forward (Toggle)**.
- Sega CD scans use the filter `cue chd`, which keeps single `.bin` tracks out of playlists.

## [5.6] - 2026-09-26

### Added

- Apple’s limit of four Bluetooth controllers, or one while Bluetooth audio is in use.

### Fixed

- The Neo Geo BIOS path is `fbneo/neogeo.zip`.
- Corrected the description of `vrr_runloop_enable`. The setting does not turn off dynamic rate control.
- tvOS may delete the app’s files while RetroArch is not running.

### Security

- The file services run only while RetroArch is on the screen. The README recommended a separate VLAN for untrusted networks, because a router firewall does not filter traffic between devices on the same network.

## [5.5] - 2026-09-26

Versions 5.5 and 5.6 were published together.

### Added

- A troubleshooting entry for **Restore Default Config**, which resets RetroArch from the tvOS settings.
- D mode for pairing the 8BitDo Pro 2.

### Changed

- Raised the documented target from tvOS 26 to tvOS 27.

### Removed

- Guest-Dr-Venom from the list of shaders to avoid. The preset is no longer in the shader collection.

### Fixed

- The Online Updater entries use the names **Update Assets**, **Update Core Info Files**, **Update Databases** and **Update Slang Shaders**.

## [5.4] - 2026-09-05

This upload includes corrections that were first listed as 5.3.

### Added

- Manual Scan instructions with 13 system names, separate filters for PC Engine cartridges and discs, advice on CHD files and the FinalBurn Neo Arcade-only DAT with archive scanning off.
- A troubleshooting table with nine entries.
- WebDAV instructions for Dolphin, GNOME Files and curl on Linux.
- Where to find the Apple TV’s IP address, a check of the menu theme after the relaunch, and **Remove Core Preset**.

### Fixed

- The profile belongs at `/config/retroarch.cfg`. Earlier versions named the folder above, where RetroArch does not read it.
- `/saves/`, `/states/` and `/shaders/` sit alongside `/config/` at the same level.
- **Close Content** writes one automatic state. The limit of ten applies to numbered states only.

[Unreleased]: https://github.com/ryanmusante/retroarch-appletv4k/compare/f0e4ec7917164a473ac8d7c4981a0e47185184e1...HEAD
[Edition 6 (revised)]: RetroArch_Apple_TV_4K_v5.8_Edition_6.pdf
[Edition 6]: https://github.com/ryanmusante/retroarch-appletv4k/compare/6e999941a5db9af72b193027d940cefeda17f1fc...f0e4ec7917164a473ac8d7c4981a0e47185184e1
[Edition 5 (revised)]: https://github.com/ryanmusante/retroarch-appletv4k/compare/73b0b231ef6ec2d3ee5059d01d77e2ccd9c7beb2...6e999941a5db9af72b193027d940cefeda17f1fc
[Edition 5]: https://github.com/ryanmusante/retroarch-appletv4k/compare/71f6c29441b18ba507bed93b93df5c171dd17c4e...73b0b231ef6ec2d3ee5059d01d77e2ccd9c7beb2
[Edition 4 (revised)]: https://github.com/ryanmusante/retroarch-appletv4k/compare/f783b2f8b83261f2ed71ae5bb868d37e90694d4e...71f6c29441b18ba507bed93b93df5c171dd17c4e
[Edition 4]: https://github.com/ryanmusante/retroarch-appletv4k/compare/32b97c4afd2acd4e4f1ae9e8414ce6c23d2b3255...f783b2f8b83261f2ed71ae5bb868d37e90694d4e
[Edition 3]: https://github.com/ryanmusante/retroarch-appletv4k/compare/5f352c27297f363f65b6df0e2acda11b93d2b826...32b97c4afd2acd4e4f1ae9e8414ce6c23d2b3255
[Edition 2]: https://github.com/ryanmusante/retroarch-appletv4k/compare/c17f17653541f70369f544380c45e757cea0e502...5f352c27297f363f65b6df0e2acda11b93d2b826
[5.8]: https://github.com/ryanmusante/retroarch-appletv4k/compare/62a03f45d1237ce953f3f5f7f62fec3bc2ee8225...c17f17653541f70369f544380c45e757cea0e502
[5.7]: https://github.com/ryanmusante/retroarch-appletv4k/compare/f49e81b16f2c2a984e9b383e228befe995233cd9...62a03f45d1237ce953f3f5f7f62fec3bc2ee8225
[5.6]: https://github.com/ryanmusante/retroarch-appletv4k/compare/69ff928fc8485e2cfa390ef7ecf620adf5ec6f71...f49e81b16f2c2a984e9b383e228befe995233cd9
[5.5]: https://github.com/ryanmusante/retroarch-appletv4k/blob/f49e81b16f2c2a984e9b383e228befe995233cd9/CHANGELOG.md?plain=1#L34-L69
[5.4]: https://github.com/ryanmusante/retroarch-appletv4k/tree/69ff928fc8485e2cfa390ef7ecf620adf5ec6f71
