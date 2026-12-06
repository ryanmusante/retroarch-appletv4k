# PDF distribution edition 4 — 2026-12-06

Documentation and packaging revision of the supplied v5.8 Apple TV 4K guide. The original 29 October 2026 configuration release is the baseline. The older entries below describe their respective releases.

| Finding | Change in edition 4 |
| --- | --- |
| The previous install sequence could lose the uploaded file when the running session saved on quit. | Close content, back up the current file, disable Save Configuration on Quit in the running app, transfer and compare, then relaunch before saving personal settings. |
| The browser uploader can create a numbered duplicate. | Document the browser rename procedure and provide a WebDAV path with read-back, failure handling and rollback. |
| Settings recovery and recovery of games or saves were easy to confuse. | Explain the tvOS configuration mirror, map the cache directories and include a single-game restore drill with separate in-game save and save-state checks. |
| Firmware, playlist filtering and controller claims depended on the core or device. | Specify regional Sega CD firmware and archive dependencies, separate DAT name filtering from content verification, and add checks for the active core, hotkeys, display and controller ports. |
| Software targets and companion settings were easy to mistake for measured behavior. | Anchor menu and save behavior to RetroArch v1.22.2. Put hardware validation and per-core tuning after a known-good first game. |
| The old PDF contained a duplicate text header, a missing shortcut character, limited accessibility structure and imprecise source links. | Rebuild the PDF with tagged headings and tables, bookmarks, linked contents and page references, readable source locations, an embedded-font configuration appendix, a printed checksum and the complete license. |
| The original ZIP included macOS metadata and lacked a bundle manifest. | Ship six purposeful files in one folder and verify the five other release files using SHA256SUMS. |

The global configuration matches the supplied file byte for byte. The appendix reproduces its 74 unique assignments in source order. The fish transfer block was tested with eight local cases covering successful replacement, invalid input, interrupted workflow and read-back errors. LICENSE and the following history are preserved verbatim. Per-core companion files, ROMs and firmware are separate.

# PDF distribution revision 3 — 2026-12-06

- Restore the standalone original `retroarch.cfg` (74 assignments, byte-identical).
- Replace README extraction instructions with direct deployment and checksum verification.
- Reconcile PDF deployment guidance with the five-file distribution.
- No configuration changes or new paired software tag.

# PDF distribution revision 2 — 2026-12-06

- Documentation-only packaging revision of v5.8; no new paired software tag.
- Keep README.md, CHANGELOG.md, LICENSE, and the PDF only.
- Preserve the original configuration verbatim inside README.md, with extraction
  and SHA-256 verification instructions; all 74 assignments remain unchanged.
- Reconcile the App Store requirement (tvOS 13) with the historic build-target
  value in the v5.7 entry; distinguish reported controller behavior and targets
  from tested results.
- Improve PDF navigation, metadata, configuration readability, transfer verification,
  and recovery guidance. No on-device validation was performed.
- Retain all five historical releases unchanged below.

# 5.8 - 2026-10-29

  - v5.8: lockstep release with retroarch-configs v5.8; retroarch.cfg 74
    keys unchanged.
  - README.md: spell behavior the US way (Controllers, Troubleshooting);
    badge 5.7 -> 5.8.
  - retroarch.cfg: header and paired stamps v5.7 -> v5.8; body
    byte-identical.
  - CHANGELOG.md: trim v5.3 per 5-release retention; keep v5.4-v5.8; rewrap
    a v5.7 line that began with + and rendered as a list item.


# 5.7 - 2026-09-28

  - v5.7: audit release against the RetroArch v1.22.2 tag and upstream
    core, database and shader sources. retroarch.cfg 74 keys unchanged.
    Lockstep with companion retroarch-configs v5.7.
  - README.md: Storage Persistence and the directory tree name the
    Directory entry Start Directory, its v1.22.2 label (File Browser is
    the User Interface submenu). Manual Scan: with a core set the scan
    takes every core extension and prunes only M3U-listed files, so File
    Extensions cue chd now also covers segacd/, keeping .bin tracks out
    of the playlist.
  - README.md: Hotkeys rows use the bind labels Next / Previous Save
    State Slot and Fast-Forward (Toggle); Troubleshooting arcade row adds
    config/BIOS/fbneo/ with a Systems link, Audio crackle row links
    Configuration; server security note reworded; Prerequisites App Store
    floor tvOS 13 -> 11 (RetroArchTV target, project.pbxproj @v1.22.2);
    Quick Start steps wrapped to the prose width. Badge 5.6 -> 5.7.
  - Verified: 74 keys in configuration.c @v1.22.2; theme 20 = Gray Dark,
    aspect 22 = Core provided, combo 2 = L3 + R3 (tvOS default Down +
    Y + L1 + R1), integer scaling 1 = Overscale; coreaudio is the tvOS
    audio driver (BaseConfig.xcconfig); README menu labels against
    msg_hash_us.h; 13 System Names in libretro-database/rdb; Arcade-only
    DAT present; #16685, #18447, #18286 open, #14201 closed; zfast-crt
    and lcd-grid-v2 single-pass; retroarch.cfg loads through
    libretro-common config_file.c as exactly the 74 listed keys.
  - README.md: byte size 15811; line count 295; cfg key count 74 unchanged.
  - retroarch.cfg: header + paired stamps v5.6 -> v5.7; header target
    now reads (tvOS 27, RetroArch v1.22.x); body byte-identical.
  - Companion v5.7: 7 `.cfg` header + paired stamps v5.6 -> v5.7;
    Mupen64Plus-Next.cfg video keys in the global order; FinalBurn Neo
    headers read Neo Geo/Arcade; config/.gitkeep deleted; README badge
    and Quick Start wrap.
  - CHANGELOG.md: trim v5.2 per 5-release retention; retained entries are
    now v5.3-v5.7.


# 5.6 - 2026-09-26

  - v5.6: deep-scan release against upstream source and Apple
    documentation. retroarch.cfg 74 keys unchanged. Lockstep with
    companion retroarch-configs v5.6.
  - README.md: File Transfers - the servers run only while RetroArch is in
    the foreground (GCDWebServer suspends them in the background by
    default); the security note trades the router-firewall advice, which
    cannot filter traffic between hosts on one LAN, for VLAN isolation.
  - README.md: Tuning - vrr_runloop_enable true skips the audio
    timing-skew sync and paces on video only (runloop.c @v1.22.2); the
    "disables Dynamic Rate Control" wording is withdrawn, DRC is gated by
    audio_rate_control alone (audio_driver.c).
  - README.md: Storage Persistence - tvOS may purge the cache only while
    RetroArch is not running; Controllers - tvOS allows four controllers,
    or one while a Bluetooth audio accessory is connected, with the
    Troubleshooting pad row to match; Systems - Neo Geo BIOS at
    fbneo/neogeo.zip, the core-info firmware path. Badge 5.5 -> 5.6.
  - Verified: A2737 = 64 GB Wi-Fi model without Ethernet (Apple 101605);
    500 KB NSUserDefaults limit (App Programming Guide for tvOS); pairing
    path Settings -> Remotes and Devices -> Bluetooth (tvOS User Guide);
    extensions and BIOS names against libretro-core-info; mFi autoconfig
    binds Menu Toggle to Home (button 16); zfast-crt and lcd-grid-v2 are
    single-pass; all README links resolve; section key counts sum to 74.
  - README.md: byte size 15570; line count 285; cfg key count 74 unchanged.
  - retroarch.cfg: header + paired stamps v5.5 -> v5.6; body
    byte-identical.
  - Companion v5.6: 7 `.cfg` header + paired stamps v5.5 -> v5.6; 7 `.opt`
    byte-identical; README badge only.
  - CHANGELOG.md: trim v5.1 per 5-release retention; retained entries are
    now v5.2-v5.6.


# 5.5 - 2026-09-26

  - v5.5: currency release against upstream and tvOS 27. retroarch.cfg 74
    keys unchanged. Lockstep with companion retroarch-configs v5.5.
  - Target tvOS 26 -> 27 (GA 2026-09-14, supports Apple TV 4K 2nd and 3rd
    Gen; RetroArch confirmed running on-device). RetroArch v1.22.2
    (2025-11-20) remains the latest release. README intro, Prerequisites
    and the retroarch.cfg header updated.
  - README.md: Troubleshooting gains a lockout row - tvOS Settings -> Apps
    -> RetroArch -> Restore Default Config renames config/retroarch.cfg to
    RetroArch-HHmm-yyMMdd.cfg and clears the NSUserDefaults mirror on the
    next launch; defaults load with the Down + Y + L1 + R1 menu combo.
  - README.md: Quick Start step 2 uses the exact Online Updater labels
    (Update Assets, Update Core Info Files, Update Databases, Update Slang
    Shaders); Controllers notes the 8BitDo Pro 2 pairs in mode D; Shaders
    drops Guest-Dr-Venom, no longer a preset in libretro/slang-shaders.
    Badge 5.4 -> 5.5.
  - Verified: 74 keys in configuration.c @v1.22.2, master replaces only
    video_hdr_enable (video_hdr_mode); Restore Default Config in
    Settings.bundle/Root.plist and ui_cocoatouch.m; Update Core Info Files
    built into App Store builds (BaseConfig.xcconfig); 13 System Names in
    libretro-database/rdb; FBNeo Arcade-only DAT; zfast-crt and
    lcd-grid-v2 presets; neogeo.zip found in the system root (FBNeo
    libretro.cpp); #16685, #18447, #18286 open; tvOS withholds the pad
    Home button (Apple forum thread 715012).
  - README.md: byte size 15262; line count 282; cfg key count 74 unchanged.
  - retroarch.cfg: header + paired stamps v5.4 -> v5.5, target tvOS 27;
    body byte-identical.
  - Companion v5.5: 7 `.cfg` header + paired stamps v5.4 -> v5.5;
    Mupen64Plus-Next.opt header note corrected, other 6 `.opt`
    byte-identical; README tvOS 27, Angrylion label, Mupen driver note;
    config/.gitkeep removed.
  - CHANGELOG.md: trim v5.0 per 5-release retention; retained entries are
    now v5.1-v5.5.


# 5.4 - 2026-09-05

  - v5.4: completeness release - additions only, no removals. retroarch.cfg
    74 keys unchanged. Lockstep with companion retroarch-configs v5.4.
  - README.md: Systems table gains a System Name (Manual Scan) column with
    the libretro-database names of all 8 systems; new Manual Scan
    subsection (Content Directory / System Name / Default Core / Start
    Scan, File Extensions split for pce/, Scan Inside Archives off for
    arcade, FBNeo Arcade-only DAT + Arcade DAT Filter, prefer .chd).
  - README.md: new Troubleshooting section - 9 symptom -> fix rows, each
    pointing at the owning section. Quick Start step 1 names the IP source
    (tvOS Settings -> Network), step 3 the relaunch cue (XMB Gray Dark),
    step 5 links Manual Scan. File Transfers gains Linux clients (Dolphin
    webdav://, GNOME Files dav://, curl -T); tree gains playlists/ and
    screenshots/; purge list gains playlists. Shaders: Remove Core Preset.
    Badge 5.3 -> 5.4.
  - Verified: all System Name strings against libretro-database/rdb; DAT
    file name against FBNeo/dats; menu labels (Manual Scan, System Name,
    Default Core, File Extensions, Arcade DAT File / Filter, Scan Inside
    Archives, Start Scan, Remove Core Preset) against intl/msg_hash_us.h
    @v1.22.2.
  - README.md: byte size 14927; line count 282; cfg key count 74 unchanged.
  - retroarch.cfg: header + paired stamps v5.3 -> v5.4; body byte-identical.
  - Companion v5.4: 7 `.cfg` header + paired stamps v5.3 -> v5.4; 7 `.opt`
    byte-identical; README gains a core-options check step, a Systems
    cross-link, the global_core_options note and per-game .opt / removal
    paths.
  - CHANGELOG.md: trim v4.6 per 5-release retention; retained entries are
    now v5.0-v5.4.
