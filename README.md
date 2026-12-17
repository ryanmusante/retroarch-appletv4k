# RetroArch on Apple TV 4K

**[Open the 25-page guide](RetroArch_Apple_TV_4K_v5.8_Edition_5.pdf)** · [Back up first](#backup) · [Install or restore](#install) · [Troubleshooting](#troubleshoot) · [Changelog](CHANGELOG.md)

Ryan Musante · Profile v5.8 · Edition 5 · Revised 16 December 2026

Set up a gamepad, install the optional v5.8 profile and recover a game on Apple TV 4K (3rd generation).

**[high]** This guide follows [RetroArch 1.22.2](#source-04) on tvOS 27. Apple released [tvOS 27.3](https://support.apple.com/en-us/150146) on December 14, 2026. **[medium]** Test controller response, timing and save recovery on your device. See the [review scope](#edition).

## Start here

- For a new installation, [play one game](#first-game) before importing a collection. Protect any existing progress first.
- Before replacing a profile, [protect your data](#backup). The file limits Favorites and History to 10 entries each and switches cloud sync off.
- To undo a change, [restore the original file](#install) or [recover game progress](#recovery).
- Before importing a collection, [check one title on each system](#acceptance-checklist).
- For an individual term, use the [subject index](#subject-index).

## Package contents

These five files belong together. Locate the extracted folder that contains `retroarch.cfg`. The archive name and top-level directory can vary. Run the checksum checks here. Use a [private working folder](#transfer) for the installer.

| File | Purpose |
| --- | --- |
| [RetroArch_Apple_TV_4K_v5.8_Edition_5.pdf](RetroArch_Apple_TV_4K_v5.8_Edition_5.pdf) | 25-page guide with linked contents, sources and index. |
| `README.md` | Full instructions, copyable fish blocks and settings. |
| [CHANGELOG.md](CHANGELOG.md) | [Edition 5 changes](CHANGELOG.md#edition-5) and historical releases. |
| [LICENSE](LICENSE) | Original MIT license. |
| [retroarch.cfg](retroarch.cfg) | Unmodified global v5.8 profile. [Verify the digest](#verify-the-supplied-configuration) before use. |

If you downloaded a ZIP, run this check in the download directory before extraction. Replace the example name with the actual ZIP filename. This checks readability and CRCs. Verify the profile separately after extraction.

```fish
unzip -t "your-download.zip"
```

Use your own authorized games and firmware.

### Verify the guide

Run this check beside the PDF to verify the revised Edition 5 guide. The global profile has its own checksum below. Expect one `OK` result.

```fish
printf '%s\n' '221723efb4a0b7a1ac6217b5d25c23bbaaad21e3b5b0b089ae5206c16cde499d  RetroArch_Apple_TV_4K_v5.8_Edition_5.pdf' | sha256sum --check -
```

### Pairing with retroarch-configs

This project supplies the **global** `/config/retroarch.cfg`. Its companion [retroarch-configs](https://github.com/ryanmusante/retroarch-configs) supplies optional per-core `.cfg` overrides and `.opt` files. The projects share a v5.8 baseline. Install them in this order if you want both.

1. [Back up](#backup) the global profile, core files, saves and states. Record the [three loading switches](#existing-core-settings) before replacing the global file.
2. [Install the global profile](#install) and compare its downloaded bytes. Fully relaunch before saving anything.
3. Verify XMB Gray Dark, L3 + R3 and the active directories. Restore your intended loading switches. Save your personalized settings with content closed. Relaunch and test a familiar NES game with Mesen. Choose a game and folder without custom overrides or options. Keep a copy of this working setup.
4. With content closed, [choose the Mesen files](#shaders) from the [v5.8 companion snapshot](#source-46). Skip `Mesen.opt` if keeping shared options. Keep the per-core files under their own core directory. Never rename either file to `retroarch.cfg`.
5. Reopen the same NES game with Mesen. Confirm that the active override is `Mesen.cfg`. If you installed `Mesen.opt`, check its values in **Core Options**. If you kept shared options, confirm that your previous choices still apply. Restore your backups if the results differ from what you intended. Test each additional core separately.

## Contents

| PDF page | Section |
| --- | --- |
| 2 | [Play one game first](#first-game) |
| 3 | [Protect existing data](#backup) |
| 4 | [Replace or restore a profile](#install) |
| 5 | [Verify a WebDAV transfer](#transfer) |
| 6 | [Set the data directories](#paths) |
| 7 | [Restore one game safely](#recovery) |
| 8 | [Cartridge and handheld games](#cartridges) |
| 9 | [Disc and arcade games](#discs) |
| 10 | [Build a playlist](#scan) |
| 11 | [Controllers and hotkeys](#input) |
| 12 | [What the profile changes](#profile) |
| 13 | [TV output and latency](#tuning) |
| 14 | [Shaders and core overrides](#shaders) |
| 15 | [Troubleshooting and reset](#troubleshoot) |
| 16 | [Menu, video and audio](#appendix-a) |
| 17 | [Latency, input and saves](#appendix-b) |
| 18 | [Apple TV and RetroArch](#sources-platform) |
| 19 | [Cores, settings and tools](#sources-cores) |
| 20 | [Edition notes and license](#edition) |
| 21 | [Subject index](#subject-index) |
| 22 | [Make a private recovery copy](#private-copy) |
| 23 | [Repair a multidisc playlist](#disc-swap) |
| 24 | [Map two controllers to two players](#two-players) |
| 25 | [Measure a game’s input delay](#frame-test) |

<a id="quick-start"></a>

<a id="first-game-check"></a>

<a id="first-game"></a>

## Play one game first

Use one small cartridge game with an in-game save. A successful first launch gives you a baseline before you change settings or import a collection.

### 1. Check the hardware and app

Open **Settings → General → About** on Apple TV and record the model and tvOS version. This guide covers both third-generation Apple TV 4K models with the A15 Bionic chip.

| Model | Storage | Network hardware |
| --- | --- | --- |
| A2737 | 64 GB | Wi-Fi |
| A2843 | 128 GB | Wi-Fi and Gigabit Ethernet |

Install **RetroArch** by **Libretro** from the App Store. The US listing shows version 1.22.2, dated November 18, 2025, and requires tvOS 13.0 or later. This profile targets tvOS 27. Apple released tvOS 27.3 on December 14, 2026 for Apple TV 4K (2nd generation and later).

### 2. Connect a gamepad and a computer

Put the pad in pairing mode. On tvOS 27, hold the TV button on the remote, open **Game Controllers** in Control Center and select the pad. Check the [default menu shortcut](#troubleshoot) or your [custom controls](#input).

Keep RetroArch open on a trusted network. On a computer on that network, open the browser address shown by RetroArch. If the device name fails or the prompt is hidden, use the Apple TV’s current IPv4 address from **Settings → Network**. Read the [network precautions](#backup) before copying files.

### 3. Choose your settings and launch

Keep your existing configuration or [back it up](#backup) before installing v5.8. Before launching, copy any existing saves and states to your computer. Upload a game you have permission to use into its [game folder](#paths). A ROM is the game image. A core runs it. Some systems also need firmware, often called a BIOS.

Choose **Main Menu → Load Core** and select an installed core such as Snes9x. Choose **Load Content** and open the matching ROM. You can play without a playlist or extra core profiles.

> **First-game check**  
> Save in an unused in-game slot. If the game has only one slot, choose a test game with no progress to lose. Copy any `.state.auto` you need to your computer before closing. A normal close can replace it.
>
> Choose **Quick Menu → Close Content** and wait for writes to finish. Note your current **Settings → Saving → Auto Load State** preference and switch it off temporarily. Open the same file through **Load Content** with the same core. Check for a [fresh start](#fresh-start), then load the save from the game’s own menu. Automatic resume can hide a missing in-game save.
>
> Test a [save state](#recovery) separately if the core supports it. Restore your previous Auto Load State preference after the test.

**Sources** · [01 Apple TV identification](#source-01) · [02 Technical specifications](#source-02) · [03 Apple release history](#source-03) · [04 US App Store for Apple TV](#source-04) · [05 Libretro on tvOS](#source-05) · [07 Bluetooth on Apple TV](#source-07) · [19 msg_hash_us.h](#source-19)

[Contents](#contents) · [Subject index](#subject-index)

<a id="storage-persistence"></a>

<a id="backup"></a>

## Protect existing data

tvOS can reclaim RetroArch’s cache without warning. That includes games, firmware, playlists, states and in-game saves. Keep a dated copy on a computer you control. Refresh it after important saves and before updates. Retain the last known-good copy.

### Before replacing a working profile

The supplied file replaces the global configuration. It can change the location of your saves and remove custom bindings. Review the limits before it runs.

| Setting in v5.8 | What to protect |
| --- | --- |
| Favorites and History, 10 each | A lower limit can discard existing entries. Copy both lists. Keep your current profile if you need the larger limits. |
| Auto-indexed states, 10 | Older slots can rotate out. Closing a game can also replace its automatic state. Copy the entire states folder. |
| Cloud sync off | Keep an independent local copy. Check any existing sync plan before changing profiles or restoring files. |

<a id="existing-core-settings"></a>

**Existing core settings.** Record these switches under **Settings → Configuration**. The supplied global file omits all three. After a fresh launch, the [1.22.2 defaults](https://github.com/libretro/RetroArch/blob/v1.22.2/config.def.h#L910-L914) can activate files already on the TV.

| Switch | Default | Check before opening a game |
| --- | --- | --- |
| Load Override Files Automatically | On | Existing core, folder or game `.cfg` files can change the frontend settings. |
| Use Global Core Options File | Off | To keep using a shared file, preserve it and turn this switch on before play. |
| Load Content-Specific Core Options Automatically | On | A game or folder `.opt` can take priority even in shared mode. |

If your previous configuration set `core_options_path`, back up the file at that path too. Check the [shared options location](https://github.com/libretro/RetroArch/blob/v1.22.2/runloop.c#L1206-L1236) before switching modes. Save your intended settings with content closed after confirming the uploaded profile loaded.

### Copy your data to a computer

If playing, download any `.state.auto` you need before closing the game. Save in the game, choose **Quick Menu → Close Content** and wait for writes to finish. Leave the app visible. Replace `192.168.1.50` with the Apple TV’s IPv4 address in these examples.

| Service | Address on the computer |
| --- | --- |
| Browser, port 80 | `http://192.168.1.50/` for individual files |
| WebDAV, port 8080 | Finder → Go → Connect to Server → `http://192.168.1.50:8080/` |
| Linux file managers | Dolphin uses `webdav://192.168.1.50:8080/` and GNOME Files uses `dav://192.168.1.50:8080/` with DAV support. |

Use WebDAV to copy the contents of the shared root, including hidden items, into a new dated folder. Include any custom locations. Record the app and core versions, exact game names and paths. [Check the backup](#recovery) before you replace anything.

> **Use a trusted LAN**  
> These HTTP services have no login or transport encryption. Avoid public networks and port forwarding. **Don’t Show Again** hides the prompt. The servers still start, even with network commands disabled. Quit the app when finished.

**Keep personal backups private.** A saved `retroarch.cfg` can contain [account tokens, WebDAV credentials and streaming keys](https://github.com/libretro/RetroArch/blob/v1.22.2/configuration.c#L1594-L1609). Store copies outside shared folders and Git repositories. Share only the specific non-sensitive settings needed to diagnose a problem. The WebDAV account fields are for a remote service. They do not protect the [Apple TV file server](#source-15).

**Sources** · [05 Libretro on tvOS](#source-05) · [15 WebServer.m](#source-15) · [16 cocoa_common.m](#source-16) · [17 configuration.c](#source-17) · [19 msg_hash_us.h](#source-19) · [27 command.c](#source-27) · [50 GNOME GVfs](#source-50) · [51 KDE KIO](#source-51)

[Contents](#contents) · [Subject index](#subject-index)

<a id="rollback"></a>

<a id="install"></a>

## Replace or restore a profile

Keep game content closed. Use the exact remote path `/config/retroarch.cfg`. Here and throughout the guide, `/` means the root of RetroArch’s file service.

### 1. Prepare the running app

Finish the [backup](#backup). On a fresh installation with no configuration file, choose **Main Menu → Configuration File → Save Current Configuration** once. Confirm that the file appears.

In **Settings → Configuration**, turn **Save Configuration on Quit** off now. The running session can otherwise write its old settings over your upload. For a manual v5.8 installation, [verify the file first](#appendix-a).

### 2. Transfer one file

| Goal | Method |
| --- | --- |
| Install the supplied profile | Run the [fish installer](#transfer) or copy the supplied `retroarch.cfg` to `/config/` using WebDAV. Allow replacement only after backup. |
| Restore your own profile | With WebDAV, put your saved file back as `/config/retroarch.cfg`. The installer’s first `original.cfg` is one possible backup. |
| Use the browser | A name collision can create `retroarch (1).cfg`. After backing up, rename the remote original to a unique spare name if possible. Then upload the intended file as `retroarch.cfg`. If you cannot rename, use WebDAV. |

For a manual transfer, download the exact remote file under a new local name. Compare it byte for byte with the intended upload. The fish installer compares both files automatically. On a mismatch, keep the app open and follow [transfer recovery](#transfer).

### 3. Relaunch before saving anything

Use **Quit RetroArch** if available. Otherwise, after all transfers finish, press the remote’s TV button twice, highlight RetroArch and swipe up on the clickpad or touch surface. Reopen the app. Going Home alone can leave the old session suspended.

> **Confirm the right file loaded**  
> For v5.8, check XMB, the Gray Dark theme, **L3 + R3** and save on quit off. For a restored file, check your own distinctive path or binding. Check [directories](#paths) and restore the [loading switches](#existing-core-settings) you want to keep. With content closed, use **Save Current Configuration**. This also refreshes the tvOS settings copy.

**Sources** · [06 Force quit an app](#source-06) · [17 configuration.c](#source-17) · [18 config.def.h](#source-18) · [19 msg_hash_us.h](#source-19) · [20 retroarch.c](#source-20) · [21 GCDWebUploader.m](#source-21) · [22 GCDWebDAVServer.m](#source-22) · [24 cocoa_common.m](#source-24) · [29 input_defines.h](#source-29) · [31 menu_defines.h](#source-31)

[Contents](#contents) · [Subject index](#subject-index)

<a id="file-transfers"></a>

<a id="transfer"></a>

## Verify a WebDAV transfer

Use fish on Linux with curl, GNU Coreutils, GNU grep and `cmp` from GNU Diffutils. To back up without uploading, use the [copy procedure](#backup).

**Choose a private working folder.** Copy the supplied `retroarch.cfg` into an empty local folder outside any Git checkout or shared drive. Run the block there. It creates a `retroarch-before.*` subfolder containing the TV’s previous settings. Keep it for rollback, including after a failed transfer.

### Install the supplied profile

Back up your files and [turn off save on quit](#install). Replace `192.168.1.50` with the verified Apple TV address. Run the entire block. It verifies a private copy of v5.8, checks the remote profile for a full line with a quoted, nonempty menu or video driver name and compares two downloads before uploading. A profile with only unquoted values, trailing comments on both driver lines or other custom syntax needs [manual verification](#install). This test recognizes a conventional assignment. It cannot validate every setting or tell whether the rest of the file is complete.

Keep other clients idle. The comparison can detect a changing backup, but the server does not lock the file between the check and the write. The installer backs up the profile only. It cannot validate the identity of a plain HTTP server or back up your games.

```fish
begin
    set -l url http://192.168.1.50:8080/config/retroarch.cfg
    set -l sha 650dc805bdb75b8ce57cd0b81a544f17839e28228577ec3cec0ba0f2cbf28b0a
    set -l opts --disable --noproxy '*' --fail --silent --show-error
    set -a opts --max-time 30 --write-out '%{http_code}'
    set -l dir (mktemp --directory ./retroarch-before.XXXXXXXX)
    and cp -- retroarch.cfg "$dir/profile.cfg"
    and printf '%s *%s\n' $sha "$dir/profile.cfg" | sha256sum --check
    and set -l old "$dir/original.cfg"
    and set -l code (curl $opts --output "$old" "$url")
    and test "$code" = 200
    and grep -IE '^\s*(menu|video)_driver\s*=\s*"[-[:alnum:]_]+"\s*$' "$old" >/dev/null
    and set code (curl $opts --output "$dir/check.cfg" "$url")
    and test "$code" = 200
    and cmp "$old" "$dir/check.cfg"
    and echo "Backup saved in $old"
    # DANGER Replaces the active file on the Apple TV.
    and set code (curl $opts --output /dev/null --upload-file "$dir/profile.cfg" "$url")
    and test "$code" = 204
    and set code (curl $opts --output "$dir/readback.cfg" "$url")
    and test "$code" = 200
    and cmp "$dir/profile.cfg" "$dir/readback.cfg"
    and echo 'Upload verified.'
    or begin
        echo 'STOP. Keep RetroArch open and check the backup and remote file.' >&2
        false
    end
end
```

**Success.** Look for the backup path and `Upload verified.` Expect HTTP 200 for each of the two backup reads, 204 for replacement and 200 for read-back. A 201 indicates that the server created a new file. Treat it as an unexpected write and verify the remote file. [Relaunch before saving](#install).

> **If any check fails**  
> Keep the app open. An initial 404 means the current file was not backed up. Check the address, path and fresh-install step. If the backup reads disagree, stop other writers and inspect both files. The installer stops before uploading in either case.
>
> After an attempted upload, preserve the first backup and download the remote file again. A failed replacement can leave it missing. If missing or different, [restore the original](#install) and compare it again before relaunching. Running the installer again could back up the wrong file.

**Sources** · [05 Libretro on tvOS](#source-05) · [15 WebServer.m](#source-15) · [20 retroarch.c](#source-20) · [22 GCDWebDAVServer.m](#source-22) · [48 curl manual](#source-48) · [49 fish command reference](#source-49)

[Contents](#contents) · [Subject index](#subject-index)

<a id="file-directories"></a>

<a id="paths"></a>

## Set the data directories

The browser and WebDAV share one root. Open `config/` directly. Keep any custom directories that already contain your games or saves.

| Web path | Use |
| --- | --- |
| `/config/retroarch.cfg` | Global settings. Upload the file here without adding another RetroArch folder. |
| `/config/ROMs/snes/` | Example game folder. Create one subfolder per system under `/config/ROMs/`. |
| `/system/` | Default firmware location on this frontend. |
| `/config/BIOS/` | Optional firmware folder used in the examples. Create it only if you choose this layout. |
| `/saves/` and `/states/` | Default in-game saves and emulator snapshots. Look inside per-core subfolders with this profile. |
| `/playlists/` | Playlist files with the `.lpl` extension. Check for custom locations of Favorites and History. |
| `/config/Mesen/` | Example core overrides and options. Input remaps normally live under `/config/remaps/`. |
| `/shaders/` and `/screenshots/` | Shader resources and captured images. Back up personal presets separately if stored elsewhere. |

### Point the app at the right folders

Open **Settings → Directory**. Set **Start Directory** to your ROMs folder. Set **System/BIOS** to your chosen firmware folder. Browse into each folder and select `<Use This Directory>`. Check **Save Files** and **Save States** against your backup.

With content closed, choose **Main Menu → Configuration File → Save Current Configuration**. Reopen RetroArch and check the paths. RetroArch can add default settings and personal information when saving. Keep a private backup of the personalized file separate from the original profile.

### Keep two versions of a game separate

With this profile and the [1.22.2 folder defaults](https://github.com/libretro/RetroArch/blob/v1.22.2/config.def.h#L917-L924), RetroArch groups saves and states by core. For example, `Original/Demo.nes` and `Patched/Demo.nes` can both use `/saves/Mesen/Demo.srm` and `/states/Mesen/Demo.state.auto`. Closing the second version can replace the first version’s automatic state. See how RetroArch [builds the save and state paths](https://github.com/libretro/RetroArch/blob/v1.22.2/runloop.c#L8245-L8375).

Before the first launch, give the new cartridge image a distinct filename such as `Demo Patched.nes`. Keep the original and its existing saves together in your [backup](#backup). If you already played both copies, preserve the current files before reopening either game. Check an earlier backup for missing progress.

> **Missing icons or databases**  
> In **Main Menu → Online Updater**, run only the relevant available action. Look for **Update Assets**, **Update Core Info Files**, **Update Databases** or **Update Slang Shaders**. Check **Load Core** for actual emulators. Updating metadata does not install cores.

**Sources** · [05 Libretro on tvOS](#source-05) · [17 configuration.c](#source-17) · [19 msg_hash_us.h](#source-19) · [23 platform_darwin.m](#source-23) · [24 cocoa_common.m](#source-24)

[Contents](#contents) · [Subject index](#subject-index)

<a id="restore-one-game"></a>

<a id="recovery"></a>

## Restore one game safely

Games often store progress in SaveRAM or on a virtual memory card. A save state captures the running emulator. Check them separately so an automatic resume cannot hide a missing save.

<a id="private-copy"></a>

### Check the backup first

Compare file counts, open the copied configuration and locate a known save and state. Download one file again to a separate folder. In fish, replace the sample paths and run the full block. The [size check](https://fishshell.com/docs/current/cmds/test.html) rejects an empty source. Without it, [`cmp`](https://man.archlinux.org/man/cmp.1.en) would report two empty files as identical.

```fish
test -s snapshot/config/retroarch.cfg
and cmp -- snapshot/config/retroarch.cfg check/retroarch.cfg
and echo 'Copies match.'
```

Look for `Copies match.` If it is missing, check the paths, sizes and any read errors before relying on the backup. Repeat for an important save. Matching copies can still contain damaged data. Load the save with the same game revision and core to verify your progress.

**Check two independent downloads together (page 22).** With content closed, copy the same folders from the TV into two fresh private directories, `copy1/` and `copy2/`. Keep the older working backup. From the parent directory, substitute your actual paths for the example below. Quote names that contain spaces.

```fish
test -s copy1/config/retroarch.cfg
and test -s copy1/saves/Mesen/Demo.srm
and cmp -- copy1/config/retroarch.cfg copy2/config/retroarch.cfg
and cmp -- copy1/saves/Mesen/Demo.srm copy2/saves/Mesen/Demo.srm
and echo 'Both files match.'
```

Look for `Both files match.` If the message is missing, check file sizes and paths. Repeat both downloads with the game closed. A match covers only the files compared.

<a id="fresh-start"></a>

**Confirm a fresh start.** In 1.22.2 a [playlist entry can request a numbered state](https://github.com/libretro/RetroArch/blob/v1.22.2/runloop.c#L4310-L4367) even with Auto Load State off. Start from **Load Content**. If a previous scene resumes, the native save is still untested.

With content closed, check the saved global and applicable override files for `savestate_auto_load`. [Loading an override rereads the global file](https://github.com/libretro/RetroArch/blob/v1.22.2/configuration.c#L4727-L4740), so a temporary menu change can revert. For an isolated test, first verify an off-device copy of this game’s states. Temporarily move only those states outside the active folder, including any [numbered entry state](https://github.com/libretro/RetroArch/blob/v1.22.2/command.c#L1421-L1456). Leave the in-game save in place. After testing, close content and preserve any new automatic state separately before returning the originals.

### Restore in this order

1. **Protect surviving files.** Make a fresh [snapshot](#backup) before overwriting anything. Check the [active directories](#paths). Keep any existing `.state.auto` safe. A normal close can replace it.
2. **Test the in-game save.** With content closed, restore the game, firmware and save to their original paths. Preserve exact names and core subfolders. Switch **Settings → Saving → Auto Load State** off for this test. Start the same game and core [without resuming a state](#fresh-start), then load progress from the game’s own menu.
3. **Test a state.** Close content before copying the saved state back. Use the same core version if possible. Reopen the game. In **Quick Menu → Save States**, set **State Slot** to the recorded number or **Auto** for the automatic snapshot. Then choose **Load State**. The actions may appear directly in Quick Menu if the submenu is disabled.
4. **Finish the restore.** With content closed, copy back any remaining files. Return Auto Load State to its original setting. Save intentional global changes manually and test one more game.

> **When making a new state**  
> Choose **Save State** and record the slot *after* the write. Automatic indexing advances it first. Move to a different scene and reload that slot. Confirm that the original scene returns.

### If the menu returns but the game does not

After cache loss, RetroArch can recover its main configuration from tvOS user defaults. That copy does not include game progress. Check the saved paths and restore the missing files from your computer.

**Sources** · [05 Libretro on tvOS](#source-05) · [17 configuration.c](#source-17) · [18 config.def.h](#source-18) · [19 msg_hash_us.h](#source-19) · [24 cocoa_common.m](#source-24) · [27 command.c](#source-27) · [28 menu_displaylist.c](#source-28)

[Contents](#contents) · [Subject index](#subject-index)

<a id="systems"></a>

<a id="cartridges"></a>

## Cartridge and handheld games

Create these folders under `/config/ROMs/`. Check **Main Menu → Load Core** on the device first. The extension filters below are useful subsets for uncompressed files. Use a separate scan for each System Name.

| Folder | Default Core | Extensions | System Name in Manual Scan |
| --- | --- | --- | --- |
| `nes/` | Mesen | `nes unf unif` | Nintendo - Nintendo Entertainment System |
| `snes/` | Snes9x | `sfc smc` | Nintendo - Super Nintendo Entertainment System |
| `gb/` | mGBA | `gb` | Nintendo - Game Boy |
| `gbc/` | mGBA | `gbc` | Nintendo - Game Boy Color |
| `gba/` | mGBA | `gba` | Nintendo - Game Boy Advance |
| `megadrive/` | Genesis Plus GX | `md gen bin` | Sega - Mega Drive - Genesis |
| `mastersystem/` | Genesis Plus GX | `sms` | Sega - Master System - Mark III |
| `pce/` | Beetle PCE Fast | `pce` | NEC - PC Engine - TurboGrafx 16 |
| `n64/` | Mupen64Plus-Next | `n64 z64 v64` | Nintendo - Nintendo 64 |

### When to add firmware

Try ordinary cartridge games first without a BIOS. For mGBA, optional boot files are `gb_bios.bin`, `gbc_bios.bin` and `gba_bios.bin` for GB, GBC and GBA respectively. Put them in **System/BIOS** and enable [**Use BIOS File if Found (Restart)**](https://github.com/libretro/mgba/blob/1cf9aba08f86ce07e855cb255bfc254c56e24cd8/src/platform/libretro/libretro_core_options.h#L105-L108) under Core Options if you want to use them. Close and reopen the game after changing this setting.

Load the core, then check **Main Menu → Information → Core Information** for supported files and firmware status. Special media and add-ons can have extra requirements. Keep Sega CD tracks out of the Mega Drive folder because its filter accepts `bin`.

> **Nintendo 64 on the App Store build**  
> App Store builds run without just-in-time compilation. Start with one title, no shader and run-ahead off. If the renderer fails, check **Settings → Core → Allow Cores to Switch the Video Driver** where available. Test sound, input and speed in a busy scene before changing other settings.

**Sources** · [04 US App Store for Apple TV](#source-04) · [05 Libretro on tvOS](#source-05) · [19 msg_hash_us.h](#source-19) · [33 Libretro core metadata](#source-33) · [34 Libretro database](#source-34) · [35 Apple core selection](#source-35) · [36 mGBA](#source-36) · [37 Genesis Plus GX](#source-37) · [38 Beetle PCE Fast](#source-38)

[Contents](#contents) · [Subject index](#subject-index)

<a id="discs"></a>

## Disc and arcade games

Choose firmware by system and region. A core that also runs cartridges can describe a disc BIOS as optional even when a particular game requires it.

| Folder | Default Core | Extensions | System Name in Manual Scan |
| --- | --- | --- | --- |
| `segacd/` | Genesis Plus GX | `cue chd` | Sega - Mega-CD - Sega CD |
| `pce/` | Beetle PCE Fast | `cue chd` | NEC - PC Engine CD - TurboGrafx-CD |
| `neogeo/` | FinalBurn Neo | `zip` | SNK - Neo Geo |
| `fbneo/` | FinalBurn Neo | `zip` | FBNeo - Arcade Games |

### Disc firmware and track files

| System | Files in the active System/BIOS folder |
| --- | --- |
| Sega CD | USA uses `bios_CD_U.bin`, Europe uses `bios_CD_E.bin` and Japan uses `bios_CD_J.bin`. Match the disc region and case. |
| PC Engine CD | For Super CD-ROM², use `syscard3.pce`. Set [**CD BIOS (Restart Required)**](https://github.com/libretro/beetle-pce-fast-libretro/blob/2e08e70fdb558ad865b738d48ffab5b03c4716e7/libretro_core_options.h#L602-L617) to **System Card 3** and reopen the game. The [core guide](#source-38) calls this setting **CD Bios (Restart)**. |

For CUE/BIN, open the `.cue` file. Keep every track at the exact relative path and case the descriptor specifies. A supported `.chd` also works. For a supported multidisc set, list one relative disc path per line in an `.m3u` and launch that file.

<a id="disc-swap"></a>

**If the second disc is missing (page 23),** back up the playlists and saves first. Check that the library entry opens the [Genesis Plus GX](https://docs.libretro.com/library/genesis_plus_gx/) `.m3u` list. For two cue sheets in the same folder as the list, the plain text file might contain these two lines.

```text
Example (Disc 1).cue
Example (Disc 2).cue
```

At the disc prompt use **Quick Menu → Disc Control → Eject Disc**, change **Current Disc Index** and choose **Insert Disc**. If the core misses a change, [resume play for a few seconds between actions](https://github.com/libretro/RetroArch/blob/v1.22.2/intl/msg_hash_us.h#L10039-L10075).

**Preserve Sega CD saves before changing profiles.** If the game is open and the files on disk may hold older progress, copy them and any needed automatic state first. After saving in the game, use **Quick Menu → Close Content** and wait for writes to finish. Copy the entire save directory into a second folder. Genesis Plus GX [writes changed, formatted BRAM](https://github.com/libretro/Genesis-Plus-GX/blob/51348f65738b0c75f4b8b4488fbc67645e3769af/libretro/libretro.c#L1135-L1183) when [the core unloads the game](https://github.com/libretro/Genesis-Plus-GX/blob/51348f65738b0c75f4b8b4488fbc67645e3769af/libretro/libretro.c#L3702-L3743). The 300-second SaveRAM timer cannot confirm that a `.brm` file was written. Genesis Plus GX can share internal memory by region and a backup cartridge across games. The optional v5.8 core profile selects **Per-Game** for both. If a save disappears, restore the previous [BRAM modes](#source-37) and cartridge size, then relaunch the original title before saving again. The [core’s filename rules](https://github.com/libretro/Genesis-Plus-GX/blob/51348f65738b0c75f4b8b4488fbc67645e3769af/libretro/libretro.c#L1380-L1497) explain why an old `.brm` file can still be present.

**Check a dump in fish.** From the BIOS folder, compare the result to the documented revision. For example, one US Sega CD BIOS has MD5 `854b9150240a198070150e4566ae1290`. Other revisions can differ. Use this to identify a dump, never to establish its origin.

```fish
md5sum bios_CD_U.bin
```

### Arcade dependencies

Keep ZIPs intact and select FinalBurn Neo explicitly for both playlists. For Neo Geo, prefer `fbneo/neogeo.zip` inside **System/BIOS**. The [BIOS search order](#source-39) gives priority to a copy beside the game. If patched ROM sets are enabled, the core checks `fbneo/patched/` first. Keep one verified BIOS outside the scanned game folders.

For CPS1, CPS2 and CPS3, use matching FBNeo sets with any required parent archives. Only Neo Geo titles need the Neo Geo BIOS. Check the [arcade DAT](#scan) before importing.

**Sources** · [19 msg_hash_us.h](#source-19) · [33 Libretro core metadata](#source-33) · [34 Libretro database](#source-34) · [37 Genesis Plus GX](#source-37) · [38 Beetle PCE Fast](#source-38) · [39 FinalBurn Neo](#source-39) · [40 FBNeo DAT files](#source-40) · [42 Disc images](#source-42)

[Contents](#contents) · [Subject index](#subject-index)

<a id="manual-scan"></a>

<a id="scan"></a>

## Build a playlist

A direct launch tests the game and core. A scan creates a list of entries. Test one known title each way before importing the rest.

### 1. Select the source and destination

Open **Import Content → Manual Scan**. Look under Playlists, the Main Menu or the XMB import tab. Newer documentation may call this **Content Scan**. Choose **Content Directory**, the exact **System Name** from the [cartridge](#cartridges) or [disc and arcade](#discs) table and an installed **Default Core**. This core can affect the entire playlist.

### 2. Narrow the scan

Use space-separated **File Extensions** without leading dots. Restrict the filter even when a core is selected. Use **Scan Recursively** only to include subfolders.

| Content | Filter | Why it matters |
| --- | --- | --- |
| PC Engine HuCard | `pce` | Separates cartridges from discs in `pce/`. |
| PC Engine CD or Sega CD | `cue chd` | Keeps raw BIN tracks out of disc playlists. |
| Mixed single and multidisc | `cue chd m3u` | Includes playlists for cores that support them. |
| Neo Geo or CPS | `zip` | Set **Scan Inside Archives** off to scan ZIPs as sets. |

### 3. Apply an arcade DAT when needed

For FBNeo, copy a matching `FinalBurn Neo (ClrMame Pro XML, Arcade only).dat` to the device. Select **Arcade DAT File** and enable **Arcade DAT Filter**. The DAT matches short set names and can supply readable titles. It cannot verify the ROMs inside an archive. Match the installed core revision and test any dependencies by launching a game.

> **Before repeating a scan**  
> Back up the `.lpl` first. For additions, switch **Overwrite Existing Playlist** and **Validate Existing Entries** off. Validation can remove playlist entries for missing files or excluded extensions. The game files stay on disk. Scanning an M3U can still remove individual disc entries that it references.

### 4. Check the result

Choose **Start Scan**. Inspect the resulting name, core and path, then launch your test title. If direct loading works but the playlist fails, correct that entry or rebuild from the backup.

### Acceptance checklist

Before importing a collection or tuning individual games, test one familiar title on each system.

| Test | Expected result |
| --- | --- |
| Quit and relaunch RetroArch. | Directory paths and the menu shortcut still work. |
| Compare [game filenames](#keep-two-versions-of-a-game-separate) across folders that use the same core. | Different editions have distinct names and each loads its own save. |
| Test each controller alone, then together. | Each pad controls its assigned player. |
| Confirm the required firmware and launch the game directly, then from its playlist. | Both launches open the same title with the intended core. |
| [Recover an in-game save](#recovery), then test a separate state if supported. | The game loads the expected progress from its own menu. The state restores the saved scene. |
| Compare play with shaders off and with the chosen preset. | Audio stays clear, scrolling remains smooth and fast-forward still works. |
| Make a dated [backup](#backup) with the app, core and profile versions. | A known save matches a fresh download byte for byte. |

**Sources** · [19 msg_hash_us.h](#source-19) · [33 Libretro core metadata](#source-33) · [34 Libretro database](#source-34) · [39 FinalBurn Neo](#source-39) · [40 FBNeo DAT files](#source-40) · [41 Manual scan implementation](#source-41) · [42 Disc images](#source-42)

[Contents](#contents) · [Subject index](#subject-index)

<a id="controllers"></a>

<a id="input"></a>

## Controllers and hotkeys

In v5.8, press both sticks together to open the Quick Menu. After a reset, use the [default combo](#troubleshoot). If the pad lacks stick clicks, first change **Settings → Input → Hotkeys → Menu Toggle (Controller Combo)** to a combination the pad reports.

### Put a controller in pairing mode

| Controller | Action before selecting it on Apple TV |
| --- | --- |
| DualSense or DualShock 4 | With the pad off, hold PS and Create on DualSense, or PS and Share on DualShock 4, until the light flashes. |
| Xbox Wireless, Series X or S | Turn it on, then hold the Connect button until the Xbox button flashes. |
| 8BitDo Pro 2 Bluetooth | On tvOS 16.3 or later, use D mode, press Start and hold Pair for three seconds for the first pairing. |
| SteelSeries Nimbus+ | Use its Bluetooth pairing control, then test both stick clicks in RetroArch. |

<a id="two-players"></a>

### Map two controllers to two players

If both pads move player one, turn off [Buddy Controller](https://support.apple.com/en-us/111099) for this pair and disconnect Bluetooth audio for the test. Use a game that accepts simultaneous input.

1. Under **Settings → Input → RetroPad Binds**, assign a different **Device Index** to each player’s port.
2. Under **Quick Menu → Controls**, check each port’s [**Mapped Port**](https://github.com/libretro/RetroArch/blob/v1.22.2/intl/msg_hash_us.h#L4345-L4390). Route the first pad to port 1 and the second to port 2.
3. Move each player separately. Repeat in a second title before changing a global setting. Page 24 shows how to keep a remap specific to one game.

### Assign optional shortcuts

Under **Settings → Input → Hotkeys**, assign **Hotkey Enable** to a reported button such as Select, Back or View. Bind each action to its own button. In play, hold the modifier with that button. Only the L3 + R3 menu combo is supplied here.

| With the modifier held | Suggested action |
| --- | --- |
| R1 or L1 | Save State or Load State, respectively. Test with disposable progress. |
| Right or Left | Next Save State Slot or Previous Save State Slot. |
| R2 or L2 | Fast-Forward (Toggle) or Rewind. Rewinding requires Rewind Support. |
| Start | Close Content. Skip this binding if a game uses the same combination. |

Check whether the modifier interferes with gameplay. On Switch-layout pads, check which inputs the menu reports. Home can trigger a system action. After testing, close content and save the configuration manually.

> **Two pads control one player**  
> Check Buddy Controller in tvOS. Then inspect **Settings → Input → RetroPad Binds → Port 1 Controls → Device Index** and the other ports. Apple supports up to four Bluetooth gamepads, or one with Bluetooth audio in use. Try one pad at a time with Bluetooth audio disconnected. Compare input in tvOS and RetroArch before remapping.
>
> **[medium]** Earlier user reports describe a [fourth pad going undetected](https://github.com/libretro/RetroArch/issues/16685), [inputs reaching the wrong player](https://github.com/libretro/RetroArch/issues/18447) and [Back returning to tvOS](https://github.com/libretro/RetroArch/issues/18286). The first report used 1.19.1. Treat them as troubleshooting clues. The controller count supported by tvOS does not establish how many will work in a particular game.

**Sources** · [07 Bluetooth on Apple TV](#source-07) · [08 Apple controller limits](#source-08) · [09 PlayStation controllers](#source-09) · [10 Xbox controllers](#source-10) · [11 8BitDo Pro 2 Bluetooth](#source-11) · [12 SteelSeries Nimbus+](#source-12) · [14 MFi controller mapping](#source-14) · [19 msg_hash_us.h](#source-19) · [29 input_defines.h](#source-29)

[Contents](#contents) · [Subject index](#subject-index)

<a id="configuration"></a>

<a id="profile"></a>

## What the profile changes

These are requests in the supplied file. A build can omit a feature, a core can require different settings, and an override can change the effective value.

| Group | Keys | Starting values and effects |
| --- | --- | --- |
| Menu | 18 | XMB, Gray Dark, fewer animations and pause in menu. Manual configuration saves. Favorites and History each have a limit of 10. |
| Video | 14 | Metal, integer scaling, core-provided aspect ratio, smoothing off, VSync and automatic frame delay on. FPS visible. Threaded video and HDR off. |
| Audio | 5 | CoreAudio, sync on, 48 kHz, normal resampling quality and a requested maximum audio latency of 64 ms. |
| Latency | 7 | Run-ahead and preemptive frames off. Both use the same two-frame setting when selected. Fast-forward limit of 4×. |
| Input | 5 | MFi, L3 + R3, overlays off and automatic Game Focus off. The profile requests four software ports. Support varies by game and core. |
| Saves | 11 | Compression for standard SaveRAM and save states, per-core sorting, periodic SaveRAM writes every 300 seconds where supported, auto state on close, 10 auto-indexed states and rewind off. |
| Network | 4 | Network commands, remote input, on-demand thumbnail downloads and cloud sync off. File services remain separate. |
| Null drivers | 6 | Bluetooth, Wi-Fi, MIDI, recording, camera and location request null drivers. tvOS still controls network and controller radios. |
| Netplay | 3 | Public announcement, NAT traversal and relay use off. |
| Logging | 1 | Verbose logging off. |

**HDR across versions.** Keep `video_hdr_enable` for [RetroArch 1.22.2](https://github.com/libretro/RetroArch/blob/v1.22.2/configuration.c#L1911). The [development revision checked on December 15](https://github.com/libretro/RetroArch/blob/677d663b1c7cf982018f75ad91edba1102614a90/configuration.c#L4623) reads `video_hdr_mode`. If testing a different build, check its own saved configuration and the active display settings before transferring a profile.

### What loading a state can change

Cores can write additional data outside RetroArch’s SaveRAM system. For example, [Sega CD backup memory](#disc-swap) can use separate `.brm` files.

`block_sram_overwrite` asks RetroArch to preserve standard SaveRAM when loading a state. Some games can behave unexpectedly, and cores with private storage can behave differently. Keep a separate in-game save. **Auto Load State** is absent from the file and defaults to off in 1.22.2.

The two appendices list all 74 assignments. See [part one](#appendix-a) for the interface, video and audio, and [part two](#appendix-b) for the remaining settings. Recheck values after loading a game.

**Sources** · [14 MFi controller mapping](#source-14) · [17 configuration.c](#source-17) · [18 config.def.h](#source-18) · [19 msg_hash_us.h](#source-19) · [27 command.c](#source-27) · [29 input_defines.h](#source-29) · [30 video_defines.h](#source-30) · [31 menu_defines.h](#source-31) · [32 menu_setting.c](#source-32)

[Contents](#contents) · [Subject index](#subject-index)

<a id="tuning"></a>

## TV output and latency

Pick a familiar scene with moving edges, short sounds and repeatable input. Record the original settings and change one variable per test. Use the values below as starting points.

### Start with the display

Open **Settings → Video and Audio** on Apple TV. Record the mode reported by your television as well. A RetroArch refresh setting of `60.000000` cannot establish the HDMI signal rate.

| Control | Test | What to watch |
| --- | --- | --- |
| Format | Try 4K SDR at 60 Hz when supported. | If a 50 Hz game judders, test a supported 50 Hz output. Confirm the mode on the TV. |
| Match Content | For a fixed-output test, temporarily disable Match Frame Rate and Match Dynamic Range. | Check the actual signal after launching a game. Restore your usual settings for movies afterward. |
| TV and HDMI | Try Game Mode on the TV input. Apple prefers YCbCr for most TVs. | Compare small colored text at 4:4:4 if available. With RGB, match the TV’s black-level range. |
| Scaling | Keep VSync and integer scaling on initially. | Borders can be normal. If edges disappear, check TV overscan and per-core scaling overrides. |

### Diagnose crackle before lowering latency

Start without shaders or optional overrides. Leave the VRR runloop off for this test. If playback falls below full speed, try disabling automatic frame delay. Test the supplied 64 ms setting first. If audio still breaks up, try 96 ms. If audio is stable, try 48 ms. Return to the last reliable setting if you hear clicks or gaps.

[Audio Latency](https://github.com/libretro/RetroArch/blob/v1.22.2/intl/msg_hash_us.h#L3061-L3065) sets a requested maximum. The driver aims for about half that value when possible. Neither number measures the delay between pressing a button and seeing the result on screen.

> **Test run-ahead or preemptive frames**  
> Check **Core Information** for deterministic save states. Enable [**Show Advanced Settings**](#source-32) under **Settings → User Interface**. Perform the [frame test](#frame-test) offline. If the shortest count allows at least one frame, keep the game open and choose **Settings → Latency → Run-Ahead**. Select **Single Instance Mode** or **Preemptive Frames Mode** and try one frame. [Hide Run-Ahead Warnings](https://github.com/libretro/RetroArch/blob/v1.22.2/menu/menu_displaylist.c#L10663-L10694) appears while a mode is active. Turn it off for the test. Resume play and check for warnings. Restore the warning setting before switching the mode off. Compare the same input in the same scene. Leave the mode off if input skips, audio breaks up or play slows down.

<a id="frame-test"></a>

**Measure the game’s internal lag.** With both modes off, bind **Pause** and **Frame Advance**. Pause a familiar scene, hold a direction and count advances until the first visible response. Repeat several times. Subtract one from the shortest count. If the character moves on the first advance, leave both modes off. The six 2D companion profiles inherit two frames from this global file. That can skip animation in a game with less lag. For example, counts of 2, 3 and 2 suggest a maximum trial of one frame. Compare the other examples on page 25 and [Libretro’s frame test](#source-47).

**Sources** · [13 Apple TV video settings](#source-13) · [17 configuration.c](#source-17) · [19 msg_hash_us.h](#source-19) · [28 menu_displaylist.c](#source-28) · [30 video_defines.h](#source-30) · [32 menu_setting.c](#source-32) · [47 Run-ahead guide](#source-47)

[Contents](#contents) · [Subject index](#subject-index)

<a id="shaders"></a>

## Shaders and core overrides

A shader changes the picture. A frontend override changes RetroArch settings. A core option changes the emulator itself. Test each separately with the same game.

### Compare a shader preset

With a game running, open **Quick Menu → Shaders → Load Preset**. In `shaders_slang/`, choose one preset below. Keep the underlying shader files with it. The active video driver must support the shader format.

| Relative path | Look for |
| --- | --- |
| `crt/zfast-crt.slangp` | Scanline consistency on scrolling edges and text. |
| `handheld/lcd-grid-v2.slangp` | Grid spacing, brightness and legibility of small text. |

Compare the same scene with the effect disabled. Adjust **Shader Parameters** if needed. Under **Shaders → Manage Presets**, save a game preset for one title or **Save Core Preset** for the core. Check **Load Shader Presets Automatically** under Settings → Configuration. A game or directory preset can take priority.

### Add a companion profile only if needed

Use the [paired setup order](#pairing-with-retroarch-configs). Close content and check **Settings → Directory → Configuration files**. Back up the target files and record any missing ones. Merge the desired settings into copies of existing files, preserving unrelated values and keeping one entry per key.

For Mesen, choose the files from the companion’s `config/` directory before transferring anything. With shared options, use only `Mesen.cfg`. For per-core options, add `Mesen.opt`. Upload the selected files separately to the `Mesen/` folder in the active configuration directory, normally `/config/Mesen/`. Download each file before opening a game and compare it with the exact copy you sent.

| File | Settings → Configuration | Check in the game |
| --- | --- | --- |
| `.cfg` | Enable **Load Override Files Automatically**. | **Quick Menu → Overrides → Active Override File**. Mesen requests overscaling and run-ahead. |
| `.opt` | Disable **Use Global Core Options File** for per-core options. | **Quick Menu → Core Options**. The Mesen example removes the sprite limit. |

A game or folder option file can take precedence in either mode. Save intentional global preferences with content closed. The [loading switches](#existing-core-settings) affect other cores as well.

| Companion profile | Exception to check |
| --- | --- |
| FinalBurn Neo | Install only `FinalBurn Neo.cfg`. The supplied `.opt` contains one comment. Its presence can prevent [initialization from shared options](https://github.com/libretro/RetroArch/blob/v1.22.2/runloop.c#L1195-L1236). Preserve existing options. |
| Genesis Plus GX | [Check the previous Sega CD memory settings](#discs) before changing the save layout. |
| Mupen64Plus-Next | Periodic SaveRAM writes are off. Save in the game, close content normally and copy the latest progress off the TV. If a game needs a Controller Pak, use **memory** for that player in a game-specific options file. The supplied profile requests rumble on every port. |

**Check the active options.** In 1.22.2, **Quick Menu → Core Options → Manage Core Options → Active Options File** identifies the selected file. RetroArch hides **Manage Core Options** when **Settings → Configuration → Load Content-Specific Core Options Automatically** is off. Enabling it can activate saved game or directory settings. Leave it off if that is intentional and verify the option values directly. See the [menu visibility check](https://github.com/libretro/RetroArch/blob/v1.22.2/menu/menu_displaylist.c#L14198-L14208).

> **Undo one change**  
> For a core preset, use **Manage Presets → Remove Core Preset**. Remove game or folder presets at their own scope. To undo a pair, protect current saves and states, then close content. Move only newly installed files aside. Restore your backups of merged or replaced files and revert the switches you changed. Reopen the game and check the active settings. Keep newer progress.

**Sources** · [19 msg_hash_us.h](#source-19) · [28 menu_displaylist.c](#source-28) · [30 video_defines.h](#source-30) · [32 menu_setting.c](#source-32) · [43 Libretro shader guide](#source-43) · [44 Slang shader collection](#source-44) · [45 Overrides and options](#source-45) · [46 Companion profiles v5.8](#source-46) · [47 Run-ahead guide](#source-47)

[Contents](#contents) · [Subject index](#subject-index)

<a id="troubleshoot"></a>

## Troubleshooting and reset

Preserve any accessible files first. Start with the smallest reversible test. If a game or save disappears, avoid opening more content until you have checked your backup.

| Symptom | First checks |
| --- | --- |
| Cannot reach the device | Keep RetroArch visible. Confirm the current IPv4 address and [port](#backup). Check that both devices can communicate on your trusted LAN. Guest isolation can block direct access. |
| Old profile returns | Check the exact filename and look for a numbered duplicate. Compare the [download](#transfer) again. Confirm the old session had save on quit off. Fully relaunch before saving. |
| Menu shortcut fails | For v5.8, verify both stick clicks. Check [Hotkey Enable](#input), Game Focus and the controller combo. If Back exits to tvOS, reopen the app. |
| Game fails to launch | Try **Load Core → Load Content** with the actual file. Check the core, [firmware and dependencies](#discs), region and track paths. If it works directly, inspect the playlist entry. |
| Progress is missing | Check the ROM basename, core subfolder, slot and [save directories](#paths). Turn Auto Load State off and [test the game save](#recovery). A restored menu alone cannot confirm save recovery. |
| Icons or text are missing | Check free space and [refresh assets](#paths). Look for other missing cached files before continuing. |
| Picture or sound stutters | Turn off shaders and overrides. Verify the HDMI rate and test [frame delay and audio](#tuning) separately. |

### If the configuration locks you out

Back up everything still reachable. Close RetroArch. In tvOS, select **Settings → Apps → RetroArch → Restore Default Config** and reopen it. Version 1.22.2 clears the saved settings copy and attempts to rename the previous file to `/config/RetroArch-HHmm-yyMMdd.cfg`. The rename can fail. Keep your independent backup.

> **Menu shortcut after a reset**  
> Try **Down + Y + L1 + R1**. On the usual MFi layout, RetroPad Y is the left face button, often Xbox X or PlayStation Square. L1 and R1 are the upper shoulder buttons. Verify navigation before [restoring a known-good profile](#install).

**Sources** · [05 Libretro on tvOS](#source-05) · [14 MFi controller mapping](#source-14) · [16 cocoa_common.m](#source-16) · [18 config.def.h](#source-18) · [19 msg_hash_us.h](#source-19) · [21 GCDWebUploader.m](#source-21) · [22 GCDWebDAVServer.m](#source-22) · [25 ui_cocoatouch.m](#source-25) · [26 tvOS Settings bundle](#source-26) · [29 input_defines.h](#source-29)

[Contents](#contents) · [Subject index](#subject-index)

<a id="verify-the-extracted-release"></a>

<a id="appendix-a"></a>

## Menu, video and audio

The first 37 assignments in `retroarch.cfg` control the interface, picture and sound. Use the supplied file for installation. These values are for inspection.

### Menu and interface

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

### Verify the supplied configuration

Run this in fish from the extracted package folder. This checksum covers the original `retroarch.cfg` only. A file saved by RetroArch can have a different digest.

```fish
set -l sha 650dc805bdb75b8ce57cd0b81a544f17839e28228577ec3cec0ba0f2cbf28b0a
printf '%s *retroarch.cfg\n' $sha | sha256sum --check
```

Expected output

```text
retroarch.cfg: OK
```

**Sources** · [17 configuration.c](#source-17) · [18 config.def.h](#source-18) · [30 video_defines.h](#source-30) · [31 menu_defines.h](#source-31) · [52 Apple build settings](#source-52)

[Contents](#contents) · [Subject index](#subject-index)

<a id="appendix-b"></a>

## Latency, input and saves

The remaining 37 assignments include network and logging controls. Personal paths, optional hotkeys and companion overrides are separate.

### Latency and run-ahead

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

### Saves and states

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

### Network features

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

> **After installation**  
> The file disables automatic configuration saves on quit. Save intentional changes with content closed. Back up the personalized file under a new name and keep the original v5.8 file unchanged.

**Sources** · [17 configuration.c](#source-17) · [18 config.def.h](#source-18) · [19 msg_hash_us.h](#source-19) · [27 command.c](#source-27) · [29 input_defines.h](#source-29) · [32 menu_setting.c](#source-32)

[Contents](#contents) · [Subject index](#subject-index)

<a id="sources-platform"></a>

## Apple TV and RetroArch

These links cover the Apple TV, controller support and the RetroArch frontend. Source code references use the 1.22.2 tag unless identified separately.

<a id="source-01"></a>

**01 · [Apple TV identification](https://support.apple.com/en-us/101605)**  
Model numbers and storage.

<a id="source-02"></a>

**02 · [Technical specifications](https://support.apple.com/en-us/111839)**  
A15 Bionic and physical connections.

<a id="source-03"></a>

**03 · [Apple release history](https://support.apple.com/en-us/100100)**  
tvOS 27 and 27.3 dates and devices.

<a id="source-04"></a>

**04 · [US App Store for Apple TV](https://apps.apple.com/us/app/retroarch/id6499539433?platform=tv)**  
Publisher, history and OS minimum.

<a id="source-05"></a>

**05 · [Libretro on tvOS](https://docs.libretro.com/guides/install-ios/#tvos)**  
Transfers, cache behavior and JIT.

<a id="source-06"></a>

**06 · [Force quit an app](https://support.apple.com/en-ca/guide/tv/atvb39f389ec/27/tvos/27)**  
App switcher and swipe gesture.

<a id="source-07"></a>

**07 · [Bluetooth on Apple TV](https://support.apple.com/guide/tv/connect-bluetooth-devices-atvbbf148994/tvos)**  
Pairing from Control Center.

<a id="source-08"></a>

**08 · [Apple controller limits](https://support.apple.com/en-us/111099)**  
Bluetooth audio and Buddy Controller.

<a id="source-09"></a>

**09 · [PlayStation controllers](https://support.apple.com/en-us/111100)**  
DualSense and DualShock 4 pairing.

<a id="source-10"></a>

**10 · [Xbox controllers](https://support.apple.com/en-us/111101)**  
Wireless models and Connect button.

<a id="source-11"></a>

**11 · [8BitDo Pro 2 Bluetooth](https://manual.8bitdo.com/pro2/pro2_bluetooth_apple.html)**  
D mode and initial pairing.

<a id="source-12"></a>

**12 · [SteelSeries Nimbus+](https://steelseries.com/gaming-controllers/nimbus)**  
Apple TV support and stick buttons.

<a id="source-13"></a>

**13 · [Apple TV video settings](https://support.apple.com/guide/tv/atvb553e7afe/tvos)**  
Format, HDMI output and chroma.

<a id="source-14"></a>

**14 · [MFi controller mapping](https://github.com/libretro/retroarch-joypad-autoconfig/blob/master/mfi/MFi_Controller.cfg)**  
RetroPad face and shoulder labels.

<a id="source-15"></a>

**15 · [WebServer.m](https://github.com/libretro/RetroArch/blob/v1.22.2/pkg/apple/WebServer/WebServer.m#L26-L64)**  
Shared cache root and ports 80 and 8080.

<a id="source-16"></a>

**16 · [cocoa_common.m](https://github.com/libretro/RetroArch/blob/v1.22.2/ui/drivers/cocoa/cocoa_common.m#L752-L790)**  
Server startup and welcome prompt.

<a id="source-17"></a>

**17 · [configuration.c](https://github.com/libretro/RetroArch/blob/v1.22.2/configuration.c)**  
Key readers, paths and settings backup.

<a id="source-18"></a>

**18 · [config.def.h](https://github.com/libretro/RetroArch/blob/v1.22.2/config.def.h)**  
Menu combo and auto-load defaults.

<a id="source-19"></a>

**19 · [msg_hash_us.h](https://github.com/libretro/RetroArch/blob/v1.22.2/intl/msg_hash_us.h)**  
English labels and setting descriptions.

<a id="source-20"></a>

**20 · [retroarch.c](https://github.com/libretro/RetroArch/blob/v1.22.2/retroarch.c#L8658-L8675)**  
Saving on exit in the current session.

<a id="source-21"></a>

**21 · [GCDWebUploader.m](https://github.com/libretro/RetroArch/blob/v1.22.2/pkg/apple/WebServer/GCDWebUploader/GCDWebUploader.m#L206-L221)**  
Duplicate browser uploads.

<a id="source-22"></a>

**22 · [GCDWebDAVServer.m](https://github.com/libretro/RetroArch/blob/v1.22.2/pkg/apple/WebServer/GCDWebDAVServer/GCDWebDAVServer.m#L182-L252)**  
GET and PUT behavior and status codes.

<a id="source-23"></a>

**23 · [platform_darwin.m](https://github.com/libretro/RetroArch/blob/v1.22.2/frontend/drivers/platform_darwin.m#L385-L437)**  
Default directories on Apple devices.

<a id="source-24"></a>

**24 · [cocoa_common.m](https://github.com/libretro/RetroArch/blob/v1.22.2/ui/drivers/cocoa/cocoa_common.m#L1046-L1070)**  
Fallback to the tvOS settings copy.

<a id="source-25"></a>

**25 · [ui_cocoatouch.m](https://github.com/libretro/RetroArch/blob/v1.22.2/ui/drivers/ui_cocoatouch.m#L786-L816)**  
Reset and timestamped rename.

<a id="source-26"></a>

**26 · [tvOS Settings bundle](https://github.com/libretro/RetroArch/blob/v1.22.2/pkg/apple/tvOS/Settings.bundle/Root.plist#L9-L18)**  
Restore Default Config switch.

[Contents](#contents) · [Subject index](#subject-index)

<a id="sources-cores"></a>

## Cores, settings and tools

Check the device for installed cores and current menu labels. Repository catalogs can change independently of the App Store build.

<a id="source-27"></a>

**27 · [command.c](https://github.com/libretro/RetroArch/blob/v1.22.2/command.c#L1614-L1775)**  
Save-state indexing and rotation.

<a id="source-28"></a>

**28 · [menu_displaylist.c](https://github.com/libretro/RetroArch/blob/v1.22.2/menu/menu_displaylist.c)**  
State, latency and options menus.

<a id="source-29"></a>

**29 · [input_defines.h](https://github.com/libretro/RetroArch/blob/v1.22.2/input/input_defines.h#L213-L224)**  
Controller combo number 2.

<a id="source-30"></a>

**30 · [video_defines.h](https://github.com/libretro/RetroArch/blob/v1.22.2/gfx/video_defines.h#L40-L85)**  
Aspect ratio and integer scaling.

<a id="source-31"></a>

**31 · [menu_defines.h](https://github.com/libretro/RetroArch/blob/v1.22.2/menu/menu_defines.h#L313-L335)**  
XMB theme number 20.

<a id="source-32"></a>

**32 · [menu_setting.c](https://github.com/libretro/RetroArch/blob/v1.22.2/menu/menu_setting.c#L16533-L16570)**  
Shared latency frame count.

<a id="source-33"></a>

**33 · [Libretro core metadata](https://github.com/libretro/libretro-core-info)**  
Supported extensions and firmware.

<a id="source-34"></a>

**34 · [Libretro database](https://github.com/libretro/libretro-database/tree/master/rdb)**  
System names from RDB filenames.

<a id="source-35"></a>

**35 · [Apple core selection](https://github.com/libretro/RetroArch/blob/v1.22.2/pkg/apple/update-cores.sh#L176-L296)**  
App Store build candidates.

<a id="source-36"></a>

**36 · [mGBA](https://docs.libretro.com/library/mgba/)**  
Optional firmware and boot options.

<a id="source-37"></a>

**37 · [Genesis Plus GX](https://docs.libretro.com/library/genesis_plus_gx/)**  
Regional BIOS hashes and backup RAM.

<a id="source-38"></a>

**38 · [Beetle PCE Fast](https://docs.libretro.com/library/beetle_pce_fast/)**  
Disc firmware and system cards.

<a id="source-39"></a>

**39 · [FinalBurn Neo](https://docs.libretro.com/library/fbneo/)**  
Set dependencies and BIOS search.

<a id="source-40"></a>

**40 · [FBNeo DAT files](https://github.com/libretro/FBNeo/tree/master/dats)**  
Arcade XML naming and revisions.

<a id="source-41"></a>

**41 · [Manual scan implementation](https://github.com/libretro/RetroArch/blob/v1.22.2/tasks/task_manual_content_scan.c#L241-L467)**  
Validation, overwrite and M3U cleanup.

<a id="source-42"></a>

**42 · [Disc images](https://docs.libretro.com/guides/disc-images/)**  
CUE sheets, CHD and M3U playlists.

<a id="source-43"></a>

**43 · [Libretro shader guide](https://docs.libretro.com/guides/shaders/)**  
Loading, saving and preset priority.

<a id="source-44"></a>

**44 · [Slang shader collection](https://github.com/libretro/slang-shaders)**  
CRT and handheld preset trees.

<a id="source-45"></a>

**45 · [Overrides and options](https://docs.libretro.com/guides/overrides/)**  
Configuration scope and priority.

<a id="source-46"></a>

**46 · [Companion profiles v5.8](https://github.com/ryanmusante/retroarch-configs/tree/fe7435986755a6187afca264f6d896368aa5f636)**<br>
Ryan Musante, retroarch-configs revision fe74359.

<a id="source-47"></a>

**47 · [Run-ahead guide](https://docs.libretro.com/guides/runahead/)**  
Internal lag and core requirements.

<a id="source-48"></a>

**48 · [curl manual](https://curl.se/docs/manpage.html)**  
Transfers, proxy bypass and status.

<a id="source-49"></a>

**49 · [fish command reference](https://fishshell.com/docs/current/cmds/and.html)**  
Conditional execution with and.

<a id="source-50"></a>

**50 · [GNOME GVfs](https://github.com/GNOME/gvfs/blob/5c598f1a72447b7a48c18ba50ad12ec310fe6d1f/test/gvfs-test#L1495-L1498)**  
DAV addresses in the test suite.

<a id="source-51"></a>

**51 · [KDE KIO](https://github.com/KDE/kio/blob/5c398cd73ecd32cb88d71042307d051bd95434fa/docs/kioworker6/webdav/index.docbook#L25-L28)**  
Dolphin WebDAV address format.

<a id="source-52"></a>

**52 · [Apple build settings](https://github.com/libretro/RetroArch/blob/v1.22.2/pkg/apple/BaseConfig.xcconfig)**  
Metal, MFi, CoreAudio and Slang.

[Contents](#contents) · [Subject index](#subject-index)

<a id="pdf-corrections"></a>

<a id="edition"></a>

## Edition notes and license

This independent guide by Ryan Musante accompanies the v5.8 global profile, dated October 29, 2026 in the project history. Edition 5 first appeared on December 12, 2026. The December 16 expansion keeps the December 15 corrections and adds four worked examples on pages 22–25. The global profile is unchanged.

### Scope and confidence

**[high] Files and sources.** All 74 assignments match the [published v5.8 file](https://github.com/ryanmusante/retroarch-appletv4k/blob/73b0b231ef6ec2d3ee5059d01d77e2ccd9c7beb2/retroarch.cfg) and have readers in the tagged source. All 13 playlist names match the database. The extension filters match the [seven cores’ metadata](https://github.com/libretro/libretro-core-info/tree/949b1ff9db5ff6790e78c874c6a16dbe5cf3bb21). The [changelog](CHANGELOG.md) records 50 earlier installer checks. This review tested 45 installer cases against a local simulation of the WebDAV endpoint in each of three fish releases (3.6.0, 4.0.2 and 4.9.3). Tests included changed backups, failed uploads and mismatched downloads.

**[medium] Device behavior.** This review used documentation, code and local tests. It did not include a physical Apple TV. Confirm core availability, input, game saves and playback on your equipment. Results can vary by title, firmware, core and display.

### Distribution

The five project files are the PDF guide, `README.md`, `CHANGELOG.md`, `LICENSE` and `retroarch.cfg`. The configuration and license retain their original bytes. Bring your own authorized games and firmware. The optional companion profiles are available separately.

### MIT License

Copyright (c) 2026 Ryan Musante

Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated documentation files (the "Software"), to deal in the Software without restriction, including without limitation the rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the Software, and to permit persons to whom the Software is furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.

[Contents](#contents) · [Subject index](#subject-index)

## Subject index

Select a page number to go directly to that topic. The [contents](#contents) list the sections in reading order, including the four new examples.

| Subject | PDF pages and linked sections |
| --- | --- |
| A15 Bionic | [2](#first-game) |
| Arcade DAT | [9](#discs), [10](#scan) |
| Aspect ratio | [12](#profile), [13](#tuning), [16](#appendix-a) |
| Assets, missing | [6](#paths), [15](#troubleshoot) |
| Audio buffer | [12](#profile), [13](#tuning), [16](#appendix-a) |
| Auto Load State | [7](#recovery), [12](#profile) |
| Automatic states | [3](#backup), [7](#recovery), [17](#appendix-b), [22](#private-copy) |
| Backups | [3](#backup), [4](#install), [7](#recovery), [22](#private-copy) |
| Beetle PCE Fast | [8](#cartridges), [9](#discs) |
| BIOS directories | [6](#paths), [8](#cartridges), [9](#discs) |
| Bluetooth audio | [11](#input) |
| Browser uploads | [3](#backup), [4](#install) |
| Buddy Controller | [11](#input), [24](#two-players) |
| Cache loss | [3](#backup), [7](#recovery), [15](#troubleshoot) |
| CHD files | [9](#discs), [10](#scan) |
| Checksums | [5](#transfer), [9](#discs), [16](#appendix-a) |
| Cloud sync | [3](#backup), [12](#profile), [17](#appendix-b) |
| Companion profiles | [14](#shaders), [19](#sources-cores) |
| Configuration, global | [4](#install), [5](#transfer), [12](#profile) |
| Controller pairing | [2](#first-game), [11](#input), [24](#two-players) |
| Core Information | [8](#cartridges), [13](#tuning) |
| Core options and Active Options File | [14](#shaders) |
| Crackling sound | [13](#tuning), [15](#troubleshoot) |
| CUE sheets | [9](#discs), [10](#scan), [23](#disc-swap) |
| Default configuration | [15](#troubleshoot) |
| Device Index | [11](#input), [24](#two-players) |
| Directories | [6](#paths), [7](#recovery) |
| Display settings | [13](#tuning) |
| Favorites and History | [3](#backup), [12](#profile), [16](#appendix-a) |
| FinalBurn Neo | [9](#discs), [10](#scan) |
| Firmware | [6](#paths), [8](#cartridges), [9](#discs) |
| Fish installer | [5](#transfer) |
| Frame delay | [12](#profile), [13](#tuning) |
| Game Boy family | [8](#cartridges) |
| Game Focus | [12](#profile), [15](#troubleshoot) |
| Genesis Plus GX | [8](#cartridges), [9](#discs) |
| Gray Dark theme | [4](#install), [12](#profile) |
| HDMI output | [13](#tuning) |
| Hotkeys | [11](#input), [15](#troubleshoot) |
| Integer scaling | [12](#profile), [13](#tuning) |
| L3 + R3 | [4](#install), [11](#input), [15](#troubleshoot) |
| Latency | [13](#tuning), [17](#appendix-b), [25](#frame-test) |
| License | [20](#edition) |
| M3U playlists | [9](#discs), [10](#scan), [23](#disc-swap) |
| Manual Scan and [pre-import checks](#acceptance-checklist) | [8](#cartridges), [9](#discs), [10](#scan) |
| Menu shortcut | [11](#input), [15](#troubleshoot) |
| Mesen | [8](#cartridges), [14](#shaders) |
| Metal | [12](#profile), [16](#appendix-a) |
| mGBA | [8](#cartridges) |
| Model numbers | [2](#first-game) |
| Mupen64Plus-Next | [8](#cartridges), [14](#shaders) |
| Neo Geo | [9](#discs), [10](#scan) |
| Nintendo 64 | [8](#cartridges), [14](#shaders) |
| Overrides | [14](#shaders) |
| Playlists, rebuilding | [10](#scan) |
| Preemptive frames | [12](#profile), [13](#tuning) |
| Profile, rollback | [4](#install), [5](#transfer) |
| Quick Menu | [2](#first-game), [7](#recovery), [11](#input) |
| Read-back check | [4](#install), [5](#transfer) |
| Reset, lost access | [15](#troubleshoot) |
| Run-ahead | [13](#tuning), [14](#shaders), [25](#frame-test) |
| Save Configuration on Quit | [4](#install) |
| Save states | [3](#backup), [7](#recovery), [17](#appendix-b) |
| SaveRAM | [7](#recovery), [12](#profile), [14](#shaders) |
| Sega CD | [9](#discs), [10](#scan), [23](#disc-swap) |
| SHA-256 | [5](#transfer), [16](#appendix-a) |
| Shaders | [13](#tuning), [14](#shaders) |
| System Name | [8](#cartridges), [9](#discs), [10](#scan) |
| TurboGrafx-CD | [9](#discs) |
| tvOS version | [2](#first-game) |
| WebDAV | [3](#backup), [4](#install), [5](#transfer) |
| XMB | [4](#install), [12](#profile), [16](#appendix-a) |

[Contents](#contents)
