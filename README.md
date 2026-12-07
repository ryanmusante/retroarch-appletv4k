# RetroArch on Apple TV 4K

Setup, configuration and recovery for the third-generation Apple TV 4K. Ryan Musante’s v5.8 profile targets tvOS 27. The guide uses RetroArch 1.22.2 menu names. Documentation edition 4 is dated 6 December 2026.

## Package contents

The ZIP contains five files in the `retroarch-appletv4k-v5.8-edition4/` folder.

| File | Use |
| --- | --- |
| [RetroArch_Apple_TV_4K_v5.8_Edition_4.pdf](RetroArch_Apple_TV_4K_v5.8_Edition_4.pdf) | 19-page field guide with bookmarks, a linked contents page and a configuration appendix. |
| `README.md` | Current installation and recovery instructions, configuration reference and sources. |
| [CHANGELOG.md](CHANGELOG.md) | [Current packaging changes](CHANGELOG.md#edition-4-package) and dated release history. |
| [LICENSE](LICENSE) | MIT license for this guide and configuration. |
| [retroarch.cfg](retroarch.cfg) | Global v5.8 configuration with 74 settings. Install this file at `/config/retroarch.cfg` on the device. |

Supply your own authorized games and required firmware. The optional [companion core profiles](#source-29) are distributed separately.

## Start here

| If you are… | Start with… |
| --- | --- |
| Setting up a new device | [First launch to first game](#first-game). Test one game before building playlists. |
| Replacing an existing profile | [Back up the device](#recovery), then [prepare the running configuration](#install) before uploading. |
| Recovering from a bad upload | [Restore your previous configuration](#rollback) using the off-device copy. |
| Recovering game progress | [Restore one game](#restore-one-game) and test its in-game save and save state separately. |

<a id="pdf-corrections"></a>

### Using the PDF alongside this README

The PDF and this README cover the same installation. For commands you can copy and paste, use the links below.

| PDF page | Where to look in the README |
| --- | --- |
| 4 · File transfer | Use the [complete fish transfer block](#transfer). It checks the supplied configuration directly before contacting the Apple TV. |
| 15 · Configuration appendix | Run the [configuration check](#verify-the-supplied-configuration) to compare your file with the printed SHA-256 digest. |
| 19 · Edition notes | The [five-file inventory](#package-contents) above lists the complete distribution. |

<a id="verify-the-extracted-release"></a>

## Verify the supplied configuration

Run this in the extracted folder to compare `retroarch.cfg` with the published v5.8 SHA-256 digest.

```fish
echo '650dc805bdb75b8ce57cd0b81a544f17839e28228577ec3cec0ba0f2cbf28b0a  retroarch.cfg' | sha256sum --check
```

Expected output

```text
retroarch.cfg: OK
```

After RetroArch saves your personal settings, verify that configuration against a dated copy of your own file.

To test the ZIP itself for read or CRC errors, run this from the directory containing the download.

```fish
unzip -t retroarch-appletv4k-v5.8-edition4.zip
```

## Contents

Choose a topic to jump within this README. The page numbers locate the same topics in the PDF.

| PDF page | Topic |
| --- | --- |
| 2 | [First launch to first game](#first-game) |
| 3 | [Replace the global profile](#install) |
| 4 | [Verify a file transfer](#transfer) |
| 5 | [Set the data directories](#paths) |
| 6 | [Back up and restore progress](#recovery) |
| 7 | [Cartridge and handheld cores](#cartridges) |
| 8 | [Disc and arcade cores](#discs) |
| 9 | [Build a playlist](#scan) |
| 10 | [Controllers and hotkeys](#input) |
| 11 | [What the profile sets](#profile) |
| 12 | [TV output and latency](#tuning) |
| 13 | [Shaders and core overrides](#shaders) |
| 14 | [Troubleshooting](#troubleshoot) |
| 15 | [Menu, video and audio](#appendix-a) |
| 16 | [Input, saves and network](#appendix-b) |
| 17 | [Platform and implementation sources](#sources-platform) |
| 18 | [Core and workflow sources](#sources-cores) |
| 19 | [Edition notes and license](#edition) |

<a id="quick-start"></a>
<a id="first-game"></a>

## First launch to first game

Use one small, authorized cartridge game with an in-game save to check the installation before copying your collection.

### 1. Identify the device and app

The reference unit is the A15-based, 64 GB Wi-Fi Apple TV 4K (3rd generation, A2737). A2843 is the 128 GB Wi-Fi + Ethernet variant. In tvOS Settings → General → About, record your model and tvOS version. Install RetroArch by Libretro from the App Store.

### 2. Connect a controller and computer

Pair a gamepad in tvOS Settings → Remotes and Devices → Bluetooth. Keep RetroArch in the foreground. On a computer on the same trusted LAN, open the browser address shown by the app. The IP and device-name addresses are two routes to the same web interface.

### 3. Install the profile, or keep your current one

To install the supplied profile, [prepare the running app](#install), then [transfer and verify the file](#transfer). To keep your existing profile, go straight to [data directories](#paths) and use your current menu shortcut. The App Store listing gives tvOS 13 as its minimum.

### 4. Open one game directly

Create the [game and firmware folders](#paths), then upload one supported ROM. From Main Menu → Load Core, choose an installed core such as Snes9x. Open Main Menu → Load Content and select the matching game. A playlist and the companion profiles are optional.

### First-game check

Reach the Quick Menu, return to play, make an in-game save, then close the content normally. Reopen the game and load that save from its own menu. If the core supports save states, [test a manual state separately](#recovery) before bulk import.

**Terms used in the menus.** A core is the emulator that runs a game. A ROM is a game image. Some cores also require firmware, often called a BIOS. An in-game save stores progress through the game’s own save system. A save state captures a moment in the running emulator.

Sources · [01 Apple TV models](#source-01) · [02 RetroArch on the App Store](#source-02) · [03 RetroArch on iOS and tvOS](#source-03) · [12 Pair game controllers](#source-12)

<a id="install"></a>

## Replace the global profile

Use this sequence when installing the included file or restoring a personalized configuration. Keep all game content closed until the new settings are active.

### 1. Back up the current setup

If you already play on this device, [copy its web root to a dated folder on the computer](#recovery). At minimum, download `/config/retroarch.cfg` and the active saves and states directories. If a fresh installation has no global file, select Main Menu → Configuration File → Save Current Configuration once, then check that the file exists.

### 2. Turn off automatic saving in the running app

Go to Settings → Configuration → Save Configuration on Quit and switch it off. Do this before putting the new file on the device. The old session still controls what gets written when it exits.

### 3. Transfer and compare the exact file

For the supplied configuration, use the [WebDAV transfer block](#transfer) or the browser procedure below. For a personal backup, follow the [rollback steps](#rollback). Compare a download of `/config/retroarch.cfg` with the file you intended to install. If they differ, keep the app open and resolve the discrepancy.

### 4. Relaunch before saving

After the comparison succeeds, leave the configuration menu untouched. Quit RetroArch and open it again. If Quit RetroArch is hidden, with content already closed, press the remote’s TV button twice, select RetroArch, swipe up, then reopen it. Returning to the Home Screen alone can leave the old session suspended.

### Browser upload alternative

A duplicate upload can become `retroarch (1).cfg`. Download the existing file to the computer, rename the device copy to a unique spare name in the browser, then upload. Verify the exact filename and compare its downloaded bytes. If the browser offers no rename action, use WebDAV.

**Confirm the supplied profile is active.** XMB opens with the Gray Dark theme. Confirm Save Configuration on Quit is off and the menu combo is L3 + R3. Set the [game and firmware directories](#paths) and check the [controller shortcut](#input), then save the active configuration with content closed.

<a id="rollback"></a>

### Restore your previous configuration

1. Close content and confirm **Save Configuration on Quit** is off in the running session.
2. In a WebDAV client, upload your off-device backup to the exact remote path `/config/retroarch.cfg`. The fish installer saves the previous file as `original.cfg` in the local folder it creates.
3. Download the remote file to a new local filename and compare it with your personal backup. After they match, fully quit and reopen RetroArch. Check a setting specific to that backup, such as a custom directory or menu shortcut.
4. With content closed, choose **Main Menu → Configuration File → Save Current Configuration** once. This updates the tvOS settings mirror with the restored profile so those settings can return after cache loss.

Sources · [04 Saving the running configuration](#source-04) · [05 Browser upload name collisions](#source-05) · [06 WebDAV file replacement](#source-06) · [10 Quit an Apple TV app](#source-10) · [14 Configuration defaults](#source-14)

<a id="file-transfers"></a>
<a id="transfer"></a>

## Verify a file transfer

Run the block in **fish on the Linux computer**, from the extracted folder that contains `retroarch.cfg`. First complete the [backup and save-on-quit steps](#install).

| Service | Connect from the computer |
| --- | --- |
| Browser uploader · 80 | Open the `http://` address displayed by RetroArch. Use the IP address if the device name does not resolve. |
| WebDAV · 8080 | Use RetroArch 1.20.0 or newer. Finder → Go → Connect to Server (Command-K) uses `http://IP:8080`. GNOME Files accepts `dav://IP:8080`. In Dolphin, use `webdav://IP:8080`. |

Replace `192.168.1.50` with the Apple TV’s IPv4 address. The download of the current file is a read-only backup. The marked command replaces the remote file. To keep the current configuration, stop after the backup. Paste the full block for an installation.

**Linux · fish**

```fish
set url http://192.168.1.50:8080/config/retroarch.cfg
set opts --fail --silent --show-error
echo '650dc805bdb75b8ce57cd0b81a544f17839e28228577ec3cec0ba0f2cbf28b0a  retroarch.cfg' | sha256sum --check
and set keep (mktemp -d ./retroarch-before.XXXXXXXX)
and curl $opts --output "$keep/original.cfg" "$url"
and grep -Eq '^[[:space:]]*[[:alnum:]_]+[[:space:]]*=' "$keep/original.cfg"
and echo "Backup: $keep/original.cfg"
# DANGER: replaces the device's global configuration.
and curl $opts --upload-file retroarch.cfg "$url"
and curl $opts --output "$keep/readback.cfg" "$url"
and cmp retroarch.cfg "$keep/readback.cfg"
and echo 'Upload verified.'
```

**Expected result.** The first line reads `retroarch.cfg: OK`. The block prints the path to `original.cfg` before it uploads anything. A successful upload and byte comparison ends with `Upload verified.`

**If the block stops**, keep RetroArch open. An initial 404 means the backup was never made. Check the address and path, then follow the [fresh-install instructions](#install) if needed. If you saw the backup path and the upload or read-back failed, keep that first backup. Download the remote file to a separate local name and compare it with the file you intended to install. If the remote copy is missing or differs, [restore the first backup](#rollback) before relaunching. Starting the installer again can back up the replacement instead of your original profile.

### Network access

Use a trusted local network. The v1.22.2 file services use HTTP and allow uploads without a login. Keep the app visible while copying. Leave router port forwarding disabled. The profile’s network-command and netplay settings control other features.

Sources · [03 RetroArch on iOS and tvOS](#source-03) · [05 Browser upload name collisions](#source-05) · [06 WebDAV file replacement](#source-06)

<a id="file-directories"></a>
<a id="paths"></a>

## Set the data directories

A leading `/` below means the root shown in RetroArch’s file service. Open `config/` directly from that root.

| Path in web root | Who creates it | Purpose |
| --- | --- | --- |
| `/config/retroarch.cfg` | App or installer | Active global configuration. The distributed profile contains 74 assignments. |
| `/config/ROMs/<system>/` | You | Create one folder per system. Put the authorized game files here. |
| `/config/BIOS/` | You | Firmware location used by this guide. The default Apple frontend location is /system/. |
| `/saves/` and `/states/` | RetroArch or core | In-game save data and snapshots. The profile requests per-core sorting for both. |
| `/playlists/` | RetroArch | Playlist files (.lpl). Re-scan when old entries point to missing content. |
| `/config/<core name>/` | You or RetroArch | Core overrides (.cfg) and core options (.opt). Input remaps can live under /config/remaps/. |
| `/shaders/` and `/screenshots/` | RetroArch | Shader assets and captured images. Also back up personalized presets, wherever they were saved. |

### 1. Point RetroArch at the folders

In Settings → Directory, set Start Directory to the ROMs folder and System/BIOS to the BIOS folder. Browse into each actual folder and select Use This Directory. Keep existing custom locations if they already hold your files.

### 2. Save and verify

With content closed, choose Main Menu → Configuration File → Save Current Configuration. Reopen the app and recheck both paths. An in-app save expands the configuration with additional settings. Verify that personalized file against its own backup.

### If assets are missing

In Main Menu → Online Updater, use Update Assets, Update Core Info Files, Update Databases or Update Slang Shaders as needed and available. For a core, check Load Core in the installed App Store build.

Sources · [03 RetroArch on iOS and tvOS](#source-03) · [07 Files and user defaults](#source-07) · [09 Apple frontend directories](#source-09) · [13 RetroArch menu labels](#source-13)

<a id="storage-persistence"></a>
<a id="recovery"></a>

## Back up and restore progress

tvOS can reclaim the files in RetroArch’s cache, including saves. Keep an independent copy on a computer and keep earlier dated backups.

| Type | How to save it | How to verify it |
| --- | --- | --- |
| In-game save | Save through the game’s own menu. Close Content to finish the session. | Reopen the same ROM and core. Load the save from the game’s menu before loading any state. |
| Save state | Use Quick Menu → Save State. Record the numbered slot. Compatible cores can also create .state.auto when content closes. | Change scene, select the recorded slot, then Load State. For the automatic snapshot select the Auto slot. Core changes can affect compatibility. |
| Main config | Use Save Current Configuration after loading the intended profile. v1.22.2 mirrors a successful main-config write to tvOS user defaults. | Reopen and check a path or hotkey. User defaults can restore the main settings after a cache loss. Saves, states and ROMs need their own backup. |

### 1. Capture a dated snapshot

After Close Content, leave the app open. Use a WebDAV file manager to copy the entire web root into a new, dated computer folder. Check any custom save paths. Record app/core versions, ROM filename, core name and the date. Keep the ROM and firmware originals separately.

### 2. Check the copy

Open the downloaded configuration, compare folder/file counts and inspect a known save and state. Download one of those files again into a separate directory and compare its bytes with the snapshot. On Linux, `cmp` reports a mismatch and stays silent for identical files.

<a id="restore-one-game"></a>

### 3. Restore a single game first

Preserve any surviving files in a new snapshot. With content closed, copy the game, required firmware and its in-game save back to their original paths. Keep the filenames and subfolders. If **Settings → Saving → Auto Load State** is on, switch it off for this test. Launch the game and load the restored progress from the game’s own menu. If you also backed up a save state, close content before copying it back. Reopen the game with the same core, select the recorded slot and load the state. Restore your Auto Load State preference and the remaining files after these checks.

For a lost global profile, [restore its saved copy](#rollback). If assets are incomplete after the app rebuilds them, [refresh the missing assets](#paths). Compare directory settings after reinstalling or moving any files.

Sources · [03 RetroArch on iOS and tvOS](#source-03) · [07 Files and user defaults](#source-07) · [08 tvOS configuration mirror](#source-08) · [09 Apple frontend directories](#source-09) · [13 RetroArch menu labels](#source-13)

<a id="systems"></a>
<a id="cartridges"></a>

## Cartridge and handheld cores

Create these game folders beneath /config/ROMs/. Enter the listed extensions without dots when narrowing a Manual Scan.

| System and folder | Default Core | Extensions | System Name in Manual Scan |
| --- | --- | --- | --- |
| NES · nes/ | Mesen | nes unf unif | Nintendo - Nintendo Entertainment System |
| SNES · snes/ | Snes9x | sfc smc | Nintendo - Super Nintendo Entertainment System |
| GB · gb/ | mGBA | gb | Nintendo - Game Boy |
| GBC · gbc/ | mGBA | gbc | Nintendo - Game Boy Color |
| GBA · gba/ | mGBA | gba | Nintendo - Game Boy Advance |
| Genesis / MD · megadrive/ | Genesis Plus GX | md gen bin | Sega - Mega Drive - Genesis |
| Master System · mastersystem/ | Genesis Plus GX | sms | Sega - Master System - Mark III |
| PC Engine · pce/ | Beetle PCE Fast | pce | NEC - PC Engine - TurboGrafx 16 |
| Nintendo 64 · n64/ | Mupen64Plus-Next | n64 z64 v64 | Nintendo - Nintendo 64 |

### Optional firmware

Ordinary cartridge games in these profiles can be tried first without a BIOS. mGBA can use `gb_bios.bin`, `gbc_bios.bin` or `gba_bios.bin` for the corresponding system. Put any of your optional firmware in the configured System/BIOS folder and inspect the loaded core’s Core Information. Special media and add-ons can have separate requirements.

### Nintendo 64 on the App Store build

Check Main Menu → Load Core for Mupen64Plus-Next. App Store builds run without JIT. Start with one game and no shader or run-ahead, then judge sound, input and speed in a demanding scene. Results vary by title, renderer and build.

Sources · [03 RetroArch on iOS and tvOS](#source-03) · [15 Cartridge and disc core metadata](#source-15) · [16 Playlist database names](#source-16) · [17 mGBA](#source-17) · [18 Genesis Plus GX](#source-18)

<a id="discs"></a>

## Disc and arcade cores

Check the loaded core in Main Menu → Information → Core Information. Compare its firmware status and the reported system directory with your own files.

| System and folder | Default Core | Extensions | System Name in Manual Scan |
| --- | --- | --- | --- |
| Sega CD · segacd/ | Genesis Plus GX | cue chd | Sega - Mega-CD - Sega CD |
| TurboGrafx-CD · pce/ | Beetle PCE Fast | cue chd | NEC - PC Engine CD - TurboGrafx-CD |
| Neo Geo · neogeo/ | FinalBurn Neo | zip | SNK - Neo Geo |
| CPS arcade · fbneo/ | FinalBurn Neo | zip | FBNeo - Arcade Games |

### Firmware and dependencies

| System | What a working set needs |
| --- | --- |
| Sega CD | Use the BIOS matching the disc’s region. USA → `bios_CD_U.bin`, Europe → `bios_CD_E.bin`, Japan → `bios_CD_J.bin`. Use the exact spelling in System/BIOS. |
| TurboGrafx-CD | For the standard Super CD-ROM² setup, place `syscard3.pce` in System/BIOS. The cartridge scan of the same folder uses pce only. |
| Neo Geo | Place the matching `neogeo.zip` under System/BIOS/fbneo/ or alongside the ROM set. Keep the archive intact. If using the guide’s BIOS path, this is /config/BIOS/fbneo/neogeo.zip. |
| CPS1 / CPS2 / CPS3 | Use FBNeo-compatible game ZIPs and required parents or other dependencies for the chosen set. A Neo Geo BIOS applies to Neo Geo titles. |

### When disc audio or boot fails

Load the .cue descriptor or a supported .chd. With CUE/BIN, keep every referenced track beside its descriptor with the same filename and case. For a multidisc set, use an .m3u only when the chosen core supports it. Add m3u to the scan filter for that collection.

A firmware file can have the right name and still be the wrong dump. For example, run `md5sum bios_CD_U.bin` on the computer and compare its result with the USA BIOS entry in the Genesis Plus GX reference below.

Sources · [18 Genesis Plus GX](#source-18) · [19 Beetle PCE Fast](#source-19) · [20 FinalBurn Neo](#source-20) · [24 Disc images](#source-24)

<a id="scan"></a>

## Build a playlist

A direct launch tests a game and core. A manual scan adds named entries to a playlist. Test both with one title before scanning the rest.

### 1. Choose the folder and the playlist

Open Import Content → Manual Scan. Depending on the menu layout, Import Content appears under Playlists, on the Main Menu or as an XMB tab. Choose Content Directory, the System Name from the [cartridge](#cartridges) or [disc and arcade](#discs) table, and the installed Default Core.

### 2. Limit the extensions

File Extensions takes space-separated entries without leading dots. A selected core may support several systems. Enter a filter for the intended playlist and keep its folder name independent of the database name.

| Folder or content | File Extensions | Result |
| --- | --- | --- |
| pce/ · HuCard | pce | Only cartridge files appear. |
| pce/ · CD or segacd/ | cue chd | Includes disc descriptors and CHD files. Raw .bin tracks stay out. |
| neogeo/ or fbneo/ | zip | One entry per game archive. Set Scan Inside Archives to Off. |

### 3. Apply a DAT for FBNeo

Choose an arcade-only DAT matching the installed core revision, such as FinalBurn Neo (ClrMame Pro XML, Arcade only).dat. Copy it to the device, select Arcade DAT File and enable Arcade DAT Filter. The filter matches set names. Launch the set to check ROM contents, parents and firmware.

### 4. Start the scan and inspect one entry

Leave Overwrite Existing Playlist off to retain existing entries. Start Scan, open the resulting playlist and launch a known title. A deliberate rebuild can remove existing entries. Download the .lpl before enabling overwrite. If the title fails, try Load Core → Load Content with the same file.

Sources · [16 Playlist database names](#source-16) · [20 FinalBurn Neo](#source-20) · [21 FBNeo arcade DATs](#source-21) · [22 Manual scanner](#source-22) · [23 Importing content](#source-23)

<a id="controllers"></a>
<a id="input"></a>

## Controllers and hotkeys

Test one pad in a running game. Press both stick buttons together to open the Quick Menu, then confirm you can return to play.

**Pairing.** In tvOS Settings → Remotes and Devices → Bluetooth, select the controller while it is in pairing mode. DualSense and Xbox Series controllers are practical starting points. Apple documents up to four Bluetooth gamepads, or one when Bluetooth audio is in use. RetroArch’s four-user setting is a separate software limit.

| Action | Physical input | Where it comes from |
| --- | --- | --- |
| Open Quick Menu | L3 + R3 | Supplied profile · press both sticks. On a pad without stick clicks, select a supported Menu Toggle combo before launching. |
| Hotkey Enable | Select / Back / View | Optional · choose a button the pad reports to RetroArch. |
| Save / Load State | Select + R1 / L1 | Optional · bind Save State to R1 and Load State to L1 individually. |
| Next / previous slot | Select + Right / Left | Optional · move the selected slot before loading. |
| Fast-forward toggle / rewind | Select + R2 / L2 | Optional · rewind also requires Rewind Support, disabled in the supplied profile. |
| Close Content | Select + Start | Optional · pick a different binding if the game uses this chord. |

Under Settings → Input → Hotkeys, bind the modifier first, then each action button by itself. During play, hold the modifier with the action button. Home-button behavior varies by controller and tvOS. For a Switch-layout pad, use the physical action reported by the menu.

The original project also lists DualShock 4, Nimbus+ and 8BitDo Pro 2. For the Pro 2, check the pairing mode specified for Apple devices in the manual for your firmware. Test both stick clicks and the modifier before relying on the example bindings.

### Before adding a second pad

Verify the menu shortcut, save and load one expendable state, then close content and Save Current Configuration. For mixed or missing inputs, disconnect Bluetooth audio, add pads one at a time, and check each port’s Device Index in Settings → Input. Check for an intentional tvOS Buddy Controller pairing.

Sources · [12 Pair game controllers](#source-12) · [13 RetroArch menu labels](#source-13) · [30 Apple gamepad driver](#source-30)

<a id="configuration"></a>
<a id="profile"></a>

## What the profile sets

The editable file in the archive is the installation source. These are the global settings before personal paths, hotkeys or core-specific overrides.

| Group | Keys | Behavior in the supplied file |
| --- | --- | --- |
| Menu / UI | 18 | XMB with Gray Dark, fewer animations, pause in menu and manual saving of the global configuration. Favorites and history limits are 10. |
| Video | 14 | Metal, integer scale, core-provided aspect, nearest filtering, vsync, automatic frame delay and FPS display. HDR and threaded video are off. |
| Audio | 5 | CoreAudio, 48 kHz output, audio sync, resampler quality 3 and a 64 ms latency request. |
| Latency / Run Ahead | 7 | Run-ahead and preemptive frames are off. Enabling either mode uses the configured two-frame count. Fast-forward is capped at 4×. |
| Input | 5 | MFi joypad driver, L3 + R3 for the menu, overlays off, automatic Game Focus off and four available user ports. |
| Saves / Savestates | 11 | SaveRAM and state compression, per-core sorting, 300-second periodic SaveRAM writes where supported, auto states on close, numbered-state retention 10. |
| Security | 4 | Network commands, network remote, automatic thumbnail downloads and cloud sync are off. |
| Null drivers | 6 | RetroArch selects null Bluetooth, Wi-Fi, MIDI, recording, camera and location drivers. tvOS still manages the network and controller radios. |
| Netplay | 3 | Public announcement, NAT traversal and the relay option are off. |
| Logging | 1 | Verbose logging is off. |

### Save behavior depends on the core

The file sets `block_sram_overwrite` to protect standard SaveRAM when loading states. A core with its own storage can behave differently. Auto Load State is absent from the 74 keys and defaults to off in v1.22.2. Check Settings → Saving if a game resumes unexpectedly.

Sources · [07 Files and user defaults](#source-07) · [13 RetroArch menu labels](#source-13) · [14 Configuration defaults](#source-14) · [Shared frame-count setting in RetroArch 1.22.2](https://github.com/libretro/RetroArch/blob/v1.22.2/menu/menu_setting.c#L16533-L16570)

<a id="tuning"></a>

## TV output and latency

Use one familiar scene with scrolling, short sound effects and repeatable input. Record the original value, change one setting, then replay the same scene.

| Control | Starting point | What to watch or change |
| --- | --- | --- |
| tvOS Format | 4K SDR at 60 Hz when supported | A starting point for 60 Hz content. A 50 Hz title can judder at 60 Hz. Test a supported 50 Hz output and restore your usual format afterward. |
| Match Content | Record current values | For a fixed-output test, temporarily turn Match Frame Rate and Match Dynamic Range off. Restore your normal movie and TV settings afterward. |
| HDMI and TV | Game Mode on the TV input | Apple recommends YCbCr for most TVs. Chroma 4:4:4 controls color detail where offered. With RGB, match the TV’s black-level range. Check fine colored text and shadow detail. |
| Audio | 64 ms in RetroArch | For crackle, bypass shaders and check full-speed playback. If sound still breaks up, try 96 ms. Try 48 ms only with stable audio. Return to 64 ms if worse. |
| Scaling and timing | Integer scale, vsync on | Borders can be normal. The 60.000000 value is a RetroArch timing setting. Read the HDMI output mode on the TV separately. |
| Latency features | Run-ahead and preemptive frames off | Try a single feature only on a core with working states. Start with a small change, check for repeated input or stutter, then undo it if play worsens. |

The profile requests automatic frame delay. For an overloaded core, first try without a shader, then test with automatic frame delay off. Keep the VRR runloop off for this profile. To isolate an audio-format issue, try stereo with Reduce Loud Sounds off in tvOS. Restore the original audio settings after the test.

### Preserve a working setup

Take a config backup before tuning. Test without optional core overrides, then apply one change at a time. Save a per-game or per-core override only at the scope that needs the change. tvOS display and audio preferences also affect other apps.

Sources · [07 Files and user defaults](#source-07) · [13 RetroArch menu labels](#source-13) · [25 Apple TV video settings](#source-25) · [28 Overrides and options](#source-28)

<a id="shaders"></a>

## Shaders and core overrides

Begin with the [first-game check](#first-game-check). A shader changes the picture. A core option can change how the emulator runs the game.

### 1. Compare one preset with the original picture

With a game running, open Quick Menu → Shaders → Load Preset. In shaders_slang choose an example below. Compare it with shaders disabled in the same moving scene, at the same output resolution. Listen for audio breakup and watch scrolling. Use Shader Parameters to adjust the effect.

| Preset relative to shaders_slang/ | What to inspect |
| --- | --- |
| `crt/zfast-crt.slangp` | A light CRT-style effect. Check scanline consistency on scrolling edges and text. |
| `handheld/lcd-grid-v2.slangp` | An LCD grid for handheld games. Check small type, grid spacing and brightness. |

### 2. Keep or remove the effect

Quick Menu → Shaders → Manage Presets → Save Core Preset applies the result to the core. Choose a game preset for one title. If the picture is wrong, remove the preset at the same scope, then reload the content. An existing game or directory preset can mask a core preset.

### 3. Install an optional companion pair

Back up existing overrides and close content. The separate v5.8 companion supplies per-core files. For Mesen, place `Mesen.cfg` and `Mesen.opt` in `/config/Mesen/` when using the default config directory. Match the exact core directory and filenames. A fresh baseline needs neither file.

In **Settings → Configuration**, turn **Load Override Files Automatically** on for the `.cfg` and **Use Global Core Options File** off for the per-core `.opt`. If you prefer your existing global core options, keep that preference and skip the companion `.opt`.

### 4. Check which settings are active

Launch the game. Under Quick Menu → Overrides inspect Active Override File where available. Open Core Options and check one expected value. A game setting can override directory and core settings. For example, the companion Mupen64Plus-Next profile sets `autosave_interval` to 0, disabling periodic SaveRAM writes. Close content normally before copying saves.

### Undo one change

Close content, move the added file or pair into a dated backup on the computer, restore any previous pair, then reopen the game. Shader presets, core options and frontend overrides each have their own save and removal action.

Sources · [13 RetroArch menu labels](#source-13) · [26 Shaders and preset scopes](#source-26) · [27 Slang shader presets](#source-27) · [28 Overrides and options](#source-28) · [29 Companion core profiles](#source-29)

<a id="troubleshoot"></a>

## Troubleshooting

Start with the smallest check that could explain the symptom. Preserve existing saves and configuration before a reset or replacement.

| Symptom | Check next |
| --- | --- |
| Web service is unreachable | Open RetroArch in the foreground. Use the current IP, browser port 80 or WebDAV port 8080. Check that both devices are on the same trusted LAN and client isolation permits the connection. |
| The old menu returns | Compare the exact remote filename, look for a numbered duplicate and verify the old running profile had save on quit off. Repeat the [installation](#install) and [read-back check](#transfer). Check XMB and a second profile setting after a full relaunch. |
| Menu or hotkeys fail | Test L3 + R3 with the supplied profile. Verify that the pad reports both clicks. Check the Hotkey Enable binding and whether Game Focus is active. If Back at the menu root returns you to tvOS, reopen the app. |
| A playlist entry will not boot | Try the actual file through Load Content. Check core, extension and System/BIOS. For CD, check region and CUE tracks. For arcade, check the matching DAT and any required parent or BIOS archives. |
| A save or state is missing | Check selected slot, ROM basename, core name and Settings → Directory. Check the computer backup before launching more games. A missing cache file can coexist with restored global settings. |
| Crackle or uneven motion | Compare the same scene with shaders and optional overrides off. Check HDMI refresh against content and [test the audio buffer](#tuning) separately. |

### If the configuration locks you out

Back up all accessible files. Close the app, then choose tvOS Settings → Apps → RetroArch → Restore Default Config and reopen it. In v1.22.2 the app clears the settings mirror and attempts to rename the old file to config/RetroArch-HHmm-yyMMdd.cfg. The tvOS default menu combo is Down + Y + L1 + R1. Verify the default menu before restoring a known-good profile.

Sources · [03 RetroArch on iOS and tvOS](#source-03) · [05 Browser upload name collisions](#source-05) · [11 Restore Default Config](#source-11) · [13 RetroArch menu labels](#source-13) · [14 Configuration defaults](#source-14)

<a id="appendix-a"></a>

## Menu, video and audio

These three groups contain 37 of the 74 assignments in the supplied file. Install [retroarch.cfg](retroarch.cfg) and use this appendix to inspect individual values.

### Menu / UI

```ini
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
```

### Video

```ini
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
```

### Audio

```ini
audio_driver = "coreaudio"
audio_sync = "true"
audio_out_rate = "48000"
audio_resampler_quality = "3"
audio_latency = "64"
```

**Original retroarch.cfg · SHA-256**

```text
650dc805bdb75b8ce57cd0b81a544f17839e28228577ec3cec0ba0f2cbf28b0a
```

The [configuration check](#verify-the-supplied-configuration) uses this digest directly. An in-app save writes a personalized configuration with a different checksum.

<a id="appendix-b"></a>

## Input, saves and network

The remaining 37 assignments cover latency, controller input, saves, network features, optional drivers and logging.

### Latency / Run Ahead

```ini
vrr_runloop_enable = "false"
preemptive_frames_enable = "false"
run_ahead_enabled = "false"
run_ahead_frames = "2"
run_ahead_secondary_instance = "false"
run_ahead_hide_warnings = "true"
fastforward_ratio = "4.0"
```

### Input bindings

```ini
input_menu_toggle_gamepad_combo = "2"
input_joypad_driver = "mfi"
input_auto_game_focus = "0"
input_overlay_enable = "false"
input_max_users = "4"
```

### Saves / Savestates

```ini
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
```

### Security

```ini
network_cmd_enable = "false"
network_remote_enable = "false"
network_on_demand_thumbnails = "false"
cloud_sync_enable = "false"
```

### Null drivers

```ini
bluetooth_driver = "null"
wifi_driver = "null"
midi_driver = "null"
record_driver = "null"
camera_driver = "null"
location_driver = "null"
```

### Netplay

```ini
netplay_public_announce = "false"
netplay_nat_traversal = "false"
netplay_use_mitm_server = "false"
```

### Logging

```ini
log_verbosity = "false"
```

The supplied file contains ten configuration groups. Personal paths, optional hotkeys and core profiles are applied separately after installation.

<a id="sources-platform"></a>

## Platform and implementation sources

The numbered links open the corresponding Apple, Libretro or tagged source reference. The links with a v1.22.2 tag point to the source used for this edition.

<a id="source-01"></a>

### 01 · Apple TV models

Apple Support · Identify your Apple TV model. Match A2737 or A2843 to the ports on your unit.

<https://support.apple.com/en-us/101605>

<a id="source-02"></a>

### 02 · RetroArch on the App Store

Apple · US listing, Libretro publisher, version history and tvOS compatibility.

<https://apps.apple.com/us/app/retroarch/id6499539433>

<a id="source-03"></a>

### 03 · RetroArch on iOS and tvOS

Libretro Docs · Adding content, the web uploader, WebDAV, purgeable storage and JIT.

<https://docs.libretro.com/guides/install-ios/#tvos>

<a id="source-04"></a>

### 04 · Saving the running configuration

RetroArch v1.22.2 · retroarch.c, quit handling. The running save-on-quit setting controls the write.

<https://github.com/libretro/RetroArch/blob/v1.22.2/retroarch.c#L8658-L8675>

<a id="source-05"></a>

### 05 · Browser upload name collisions

RetroArch v1.22.2 · GCDWebUploader.m, collision handling for the browser uploader.

<https://github.com/libretro/RetroArch/blob/v1.22.2/pkg/apple/WebServer/GCDWebUploader/GCDWebUploader.m#L206-L221>

<a id="source-06"></a>

### 06 · WebDAV file replacement

RetroArch v1.22.2 · GCDWebDAVServer.m, PUT handling for an existing file.

<https://github.com/libretro/RetroArch/blob/v1.22.2/pkg/apple/WebServer/GCDWebDAVServer/GCDWebDAVServer.m#L213-L252>

<a id="source-07"></a>

### 07 · Files and user defaults

RetroArch v1.22.2 · configuration.c, registered keys, main-config save and fallback to user defaults.

<https://github.com/libretro/RetroArch/blob/v1.22.2/configuration.c>

<a id="source-08"></a>

### 08 · tvOS configuration mirror

RetroArch v1.22.2 · cocoa_common.m, restoring settings, extracting assets and updating the mirror.

<https://github.com/libretro/RetroArch/blob/v1.22.2/ui/drivers/cocoa/cocoa_common.m#L1046-L1070>

<a id="source-09"></a>

### 09 · Apple frontend directories

RetroArch v1.22.2 · platform_darwin.m, default system, saves, states, configuration and playlist paths.

<https://github.com/libretro/RetroArch/blob/v1.22.2/frontend/drivers/platform_darwin.m#L385-L423>

<a id="source-10"></a>

### 10 · Quit an Apple TV app

Apple TV User Guide · App switcher and the gesture to close an app.

<https://support.apple.com/guide/tv/atvb39f389ec/tvos>

<a id="source-11"></a>

### 11 · Restore Default Config

RetroArch v1.22.2 · ui_cocoatouch.m, the next-launch reset and timestamped backup filename.

<https://github.com/libretro/RetroArch/blob/v1.22.2/ui/drivers/ui_cocoatouch.m#L786-L816>

<a id="source-12"></a>

### 12 · Pair game controllers

Apple Support · Pairing, wireless controller limits and the Bluetooth audio exception.

<https://support.apple.com/en-us/111099>

<a id="source-13"></a>

### 13 · RetroArch menu labels

RetroArch v1.22.2 · msg_hash_us.h, English menu labels and descriptions.

<https://github.com/libretro/RetroArch/blob/v1.22.2/intl/msg_hash_us.h>

<a id="source-14"></a>

### 14 · Configuration defaults

RetroArch v1.22.2 · config.def.h, including Save Configuration on Quit and Auto Load State.

<https://github.com/libretro/RetroArch/blob/v1.22.2/config.def.h>

<a id="sources-cores"></a>

## Core and workflow sources

Core availability, firmware status, controller behavior and frame pacing can be checked on the Apple TV using the tests in this guide.

<a id="source-15"></a>

### 15 · Cartridge and disc core metadata

Libretro · Core information files, extensions and firmware. The installed app determines available cores.

<https://github.com/libretro/libretro-core-info>

<a id="source-16"></a>

### 16 · Playlist database names

Libretro Database · Match the System Name to the .rdb filename without the extension.

<https://github.com/libretro/libretro-database/tree/master/rdb>

<a id="source-17"></a>

### 17 · mGBA

Libretro Docs · Optional Game Boy, Game Boy Color and Game Boy Advance BIOS filenames.

<https://docs.libretro.com/library/mgba/>

<a id="source-18"></a>

### 18 · Genesis Plus GX

Libretro Docs · Mega Drive, Master System and Sega CD support, including regional firmware.

<https://docs.libretro.com/library/genesis_plus_gx/>

<a id="source-19"></a>

### 19 · Beetle PCE Fast

Libretro Docs · HuCard and CD formats, system cards and firmware identification.

<https://docs.libretro.com/library/beetle_pce_fast/>

<a id="source-20"></a>

### 20 · FinalBurn Neo

Libretro Docs · Compatible sets, parent dependencies, BIOS lookup paths and DAT matching.

<https://docs.libretro.com/library/fbneo/>

<a id="source-21"></a>

### 21 · FBNeo arcade DATs

FBNeo · Current definitions. Select a DAT corresponding to your installed core revision.

<https://github.com/libretro/FBNeo/tree/master/dats>

<a id="source-22"></a>

### 22 · Manual scanner

Libretro · Manual scanner reference for extension filters, DATs and playlist overwrite.

<https://www.libretro.com/index.php/retroarch-1-8-2-released/>

<a id="source-23"></a>

### 23 · Importing content

Libretro Docs · Databases, playlist menus and scan entry points.

<https://docs.libretro.com/guides/import-content/>

<a id="source-24"></a>

### 24 · Disc images

Libretro Docs · How CUE descriptors, BIN tracks, CHD files and multidisc sets fit together.

<https://docs.libretro.com/guides/disc-images/>

<a id="source-25"></a>

### 25 · Apple TV video settings

Apple TV User Guide · Format, chroma, HDMI output, Match Content and display compatibility.

<https://support.apple.com/guide/tv/atvb553e7afe/tvos>

<a id="source-26"></a>

### 26 · Shaders and preset scopes

Libretro Docs · Load, modify and save shader presets at global, core, directory or game scope.

<https://docs.libretro.com/guides/shaders/>

<a id="source-27"></a>

### 27 · Slang shader presets

Libretro · crt/zfast-crt.slangp and handheld/lcd-grid-v2.slangp in the shader collection.

<https://github.com/libretro/slang-shaders>

<a id="source-28"></a>

### 28 · Overrides and options

Libretro Docs · Global, core, directory and game settings, input remaps and .opt files.

<https://docs.libretro.com/guides/overrides/>

<a id="source-29"></a>

### 29 · Companion core profiles

Ryan Musante · Separately distributed v5.8 per-core settings at a fixed repository revision.

<https://github.com/ryanmusante/retroarch-configs/tree/37f0fb07341352e594c8ae4cfb5ec1806d24c04d>

<a id="source-30"></a>

### 30 · Apple gamepad driver

RetroArch v1.22.2 · mfi_joypad.m, system gesture preferences for the Home, Menu and Options buttons.

<https://github.com/libretro/RetroArch/blob/v1.22.2/input/drivers_joypad/mfi_joypad.m#L216-L250>

## Additional platform and controller references

Apple’s hardware specifications identify the A15 Bionic. Its controller guide covers assigning two controllers to one player through Buddy Controller.

- [Apple TV 4K (3rd generation) technical specifications](https://support.apple.com/en-us/111839)
- [Connect game controllers to Apple TV](https://support.apple.com/guide/tv/atvbc9f8f810/tvos)
- [RetroArch v1.22.2 Apple web-service setup and port selection](https://github.com/libretro/RetroArch/blob/v1.22.2/pkg/apple/WebServer/WebServer.m#L26-L64)

The original project also cited three individual issue reports. Compare the reported app version, controller and reproduction conditions with your own setup.

- [Three-controller recognition report, issue 16685](https://github.com/libretro/RetroArch/issues/16685)
- [Input from another pad reaching player one, issue 18447](https://github.com/libretro/RetroArch/issues/18447)
- [Back button returning to tvOS, issue 18286](https://github.com/libretro/RetroArch/issues/18286)

<a id="edition"></a>

## Edition notes and license

Documentation edition 4 accompanies the v5.8 configuration release dated 29 October 2026 in the supplied project history.

### Scope of the audit

**[high] File and source checks.** The 74 settings were checked against the supplied file and the RetroArch v1.22.2 configuration reader. The thirteen playlist names were compared with Libretro’s database. The local transfer test exercised file backup, replacement, read-back comparison and failure handling.

**[medium] Applicability to your setup.** The procedures follow the documented Apple frontend. This edition was audited off-device. Follow the [first-game check](#first-game-check) and [save recovery test](#restore-one-game) on your device. Use the [output and latency tests](#tuning) with your own display. Performance and latency depend on the hardware, core and game.

### About this guide

Ryan Musante’s independent community guide covers the App Store version of RetroArch. Apple and Libretro publish their own product documentation. The [release history](CHANGELOG.md) records the five-file packaging update.

### MIT License

Copyright (c) 2026 Ryan Musante

Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated documentation files (the "Software"), to deal in the Software without restriction, including without limitation the rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the Software, and to permit persons to whom the Software is furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.
