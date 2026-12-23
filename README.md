# RetroArch on Apple TV 4K

**[Open the setup and recovery guide · PDF · 23 pages](RetroArch_Apple_TV_4K_v5.8_Edition_6.pdf)**

Global profile **v5.8** · Edition 6 (revised) · December 22, 2026

Set up RetroArch on a third-generation Apple TV 4K. The global profile selects the XMB menu, Metal video and a separate save folder for each core. **Back up first.** Installing it replaces your entire global configuration.

[Check the download](#check-the-download) · [Back up](#back-up) · [Install](#install) · [Use fish](#install-with-fish-on-linux) · [Restore](#restore-your-earlier-configuration) · [Troubleshoot](#troubleshooting) · [Changelog](CHANGELOG.md)

The guide covers the settings, menu names and file paths in RetroArch 1.22.2. It draws on the [source code and documentation](#sources). No physical Apple TV was used for testing. Check the controls, saves and speed of each core on your device.

## What is included

| File | Contents |
| --- | --- |
| [`retroarch.cfg`](retroarch.cfg) | The global profile v5.8, with 74 settings |
| [`RetroArch_Apple_TV_4K_v5.8_Edition_6.pdf`](RetroArch_Apple_TV_4K_v5.8_Edition_6.pdf) | First game, backup, installation, folders, firmware, playlists, controllers, latency, shaders, recovery, all 74 settings, sources and a subject index |
| [`CHANGELOG.md`](CHANGELOG.md), [`LICENSE`](LICENSE) | Version history and the MIT License |

For a first installation, start with one game and the default settings. Follow **Play one game first** in the guide. Add [core profiles](#core-profiles) only after you have verified the global setup.

## Requirements

- Apple TV 4K (3rd generation), [model A2737 or A2843](https://support.apple.com/en-us/101605), with [tvOS 27](https://support.apple.com/en-us/106336). The 4th-generation model A3593 is not covered.
- [RetroArch 1.22.2](https://apps.apple.com/us/app/retroarch/id6499539433?platform=tv) from the App Store.
- A gamepad. The profile’s menu shortcut needs clickable sticks.
- A computer on the same trusted network with a WebDAV client or a browser. Use WebDAV for full backups and file replacement.
- For the examples, use fish 3.1 or later on Linux with `unzip`, `curl`, GNU Coreutils, GNU grep and GNU Diffutils.

## Check the download

On GitHub, choose **Code → Download ZIP**. Before extracting the archive, run the following check with your download’s filename. The last line should start with `No errors detected`.

```fish
unzip -t retroarch-appletv4k-main.zip
```

In the extracted folder containing this README, check both files with `sha256sum`. Expect two lines ending in `OK`.

```fish
printf '%s *%s\n' \
    31e0ad0b13d5ac44aa71f91459e668820e1fa78d5b885126b1687694a1a7ae1d retroarch.cfg \
    7553c38e14e39dd3e9d6a13678132ca953991819eb40cc2f0311d4dd55f7a5f0 RetroArch_Apple_TV_4K_v5.8_Edition_6.pdf |
    sha256sum --check
```

The checksums show whether a file is unchanged. They do not show who made it.

## What the profile does

Of the 74 profile settings, 35 differ from the RetroArch defaults for tvOS. **Settings omitted from the profile return to their defaults.** Check custom folders, button bindings and account sign-ins.

| Group | Settings | Main values |
| --- | ---: | --- |
| Menu, configuration and playlists | 18 | XMB menu in Gray Dark with few animations and without explanations under the entries. Settings are saved only when you choose to. Favorites and History keep 10 entries each. |
| Video | 14 | Metal, integer scaling, core-provided aspect ratio, VSync and automatic frame delay. Shaders are allowed, but none is loaded. The frame rate is shown. |
| Audio | 5 | CoreAudio, synchronization on, 48 kHz, 64 ms latency |
| Latency and run-ahead | 7 | Run-ahead and preemptive frames off, Single Instance Mode and two frames preset, run-ahead warnings hidden, fast-forward up to 4× |
| Input | 5 | **L3 + R3** opens the Quick Menu, up to four players |
| Saves and states | 11 | One folder for each core, compressed files, an automatic state when a game closes, 10 numbered states, in-game saves written every 300 seconds |
| Network | 4 | Network commands, network controller, thumbnail downloads and Cloud Sync off |
| Null drivers | 6 | Recording and location off. The others match the tvOS defaults. |
| Netplay | 3 | No public listing, port opening or relay server |
| Logging | 1 | Off |

The guide lists every setting with its value, its default and its meaning. Folder and game overrides can still change them.

The 74 settings have stayed the same since v5.4. If you use v5.4 through v5.8, there is no need to reinstall the profile.

## Back up

> [!WARNING]
> tvOS can [delete RetroArch’s files without warning](https://docs.libretro.com/guides/install-ios/#tvos), including saves and states. Keep a dated backup off the Apple TV.
>
> The [browser and WebDAV services](https://github.com/libretro/RetroArch/blob/v1.22.2/pkg/apple/WebServer/WebServer.m#L26-L64) use ports 80 and 8080 respectively. Both allow access without passwords or encryption. Use a trusted network. Never forward these ports. Keep RetroArch in the foreground during transfers. [Force-quit the app](https://support.apple.com/guide/tv/force-quit-an-app-atvb39f389ec/tvos) when you finish.

1. If a game is open, copy any `.state.auto` file you need before closing it. Save in a spare in-game slot and choose **Quick Menu → Close Content**.
2. Choose **Main Menu → Configuration File → Save Current Configuration**. RetroArch does not write settings to the file as you change them.
3. Keep RetroArch on the screen. It shows its address at launch and under **Main Menu → Information → Network Information**. Connect a WebDAV client to `http://<Apple TV address>:8080/` and copy everything, including hidden files, to a dated private folder. Include any custom folders listed under **Settings → Directory**.
4. Download everything a second time and [compare the two copies](#compare-two-copies).

### What to protect

| Setting | What to protect |
| --- | --- |
| Favorites and History, 10 entries each | The first session cuts both lists to ten entries for good. After that, Favorites accepts no new entry while it holds ten. Copy `content_favorites.lpl` and `content_history.lpl` from `/playlists/builtin/`. |
| Numbered states, 10 for each game | Saving a new numbered state can replace or delete an older one. Copy the whole `/states/` folder. |
| Compressed saves and playlists | RetroArch reads old and new files. Other emulators and text editors may not read the new ones. |
| Automatic state, save interval of 300 seconds | The tvOS default for in-game saves is 10 seconds. After you save in a game, use **Quick Menu → Close Content**. It also writes the automatic state, which the TV button alone does not. |
| Cloud Sync off | Let Cloud Sync finish first. It can propagate deletions and copy games under `/config/ROMs/` when **Sync: Configuration Files** is on. Switch to manual sync before moving files and keep a separate backup. Renamed configurations in `/config/` can sync with their secrets. Remove those temporary copies after verifying the replacement and before restarting sync. |
| Switches that the profile omits | **Load Override Files Automatically** returns to On, **Use Global Core Options File** to Off and **Load Content-Specific Core Options Automatically** to On. Write down your own values. If a switch is missing, turn on **Settings → User Interface → Show Advanced Settings**. |

A saved `retroarch.cfg` can contain [account tokens, passwords and streaming keys](https://github.com/libretro/RetroArch/blob/v1.22.2/configuration.c#L1594-L1609). Keep backups out of shared folders and Git repositories.

tvOS [updates apps by itself](https://support.apple.com/guide/tv/adjust-settings-for-specific-apps-atvbee653159/tvos) by default. A new version of RetroArch brings new cores, and save states may not work with them, so rely on in-game saves and keep the backup recent.

### Compare two copies

Name the two downloads `copy1` and `copy2`. Run the check from their parent folder.

```fish
test -s copy1/config/retroarch.cfg &&
diff --recursive --brief copy1 copy2 &&
echo "Both copies match."
```

Continue only after `Both copies match.` appears. `diff` names files that are missing or different. Matching downloads can still omit the same folder. Check that `saves` contains nonempty files. When testing a save, verify your progress from the game’s own load menu.

## Install

1. Finish the backup and wait for any asset extraction to complete. With no game open, turn **Settings → Configuration → Save Configuration on Quit** off. This keeps the running session from overwriting the replacement.
2. Use WebDAV to replace `/config/retroarch.cfg`. The [fish script](#install-with-fish-on-linux) can do steps 2 and 3 for you. The browser stores a duplicate as `retroarch (1).cfg`, which RetroArch ignores.
3. Download the uploaded file as `readback.cfg` beside the supplied one. If the comparison fails, keep RetroArch open. Verify the destination and retry the transfer or [restore your backup](#restore-your-earlier-configuration).

   ```fish
   cmp retroarch.cfg readback.cfg && echo "Files match."
   ```

4. Press the TV button on the remote twice, highlight RetroArch and [swipe up](https://support.apple.com/guide/tv/force-quit-an-app-atvb39f389ec/tvos). Then open it again. Do not save the configuration before this step.
5. Wait until RetroArch has extracted its assets. It then rewrites the file with all of its settings, so the file no longer matches the supplied one.
6. Do not open a game yet. Check that the menu uses XMB in Gray Dark and that **Save Configuration on Quit** is off.
7. Check **Settings → Directory** and the [three loading switches](#what-to-protect). Under **Settings → Saving**, confirm **Don’t Overwrite SaveRAM on Loading Save State** is on and **Auto Load State** is off for the test. Then choose **Main Menu → Configuration File → Save Current Configuration**.
8. Choose **Load Content** and open a game without progress to lose. Save in a spare slot, press **L3 + R3** and choose **Close Content**. Reopen the same file with **Load Content** and load your save from the game’s own menu.

Close the game before restoring any temporary test settings. Save your changes as in step 7. While a core, folder or game override is active, RetroArch refuses to save, and it drops your changes when the game closes.

### Install with fish on Linux

The script backs up only the current configuration, replaces it and checks the result. It leaves games and saves out of the backup. Copy the supplied `retroarch.cfg` into an empty private folder, finish step 1 above, replace `192.168.1.50` with the address of your Apple TV, and run the whole block in that folder.

```fish
begin
    set -l url http://192.168.1.50:8080/config/retroarch.cfg
    set -l sha 31e0ad0b13d5ac44aa71f91459e668820e1fa78d5b885126b1687694a1a7ae1d
    # --disable must stay first, or curl reads ~/.curlrc.
    set -l opts --disable --noproxy '*' --fail --silent --show-error
    set -a opts --max-time 30 --write-out '%{http_code}'
    set -l result 'Nothing was uploaded.'
    set -l code none
    set -l dir (mktemp --directory ./retroarch-before.XXXXXXXX)
    and cp -- retroarch.cfg "$dir/profile.cfg"
    and printf '%s *%s\n' $sha "$dir/profile.cfg" | sha256sum --check
    and set code (curl $opts --output "$dir/read1.cfg" "$url")
    and test "$code" = 200
    and grep -qIE '^\s*(menu|video)_driver\s*=\s*"[-[:alnum:]_]+"\s*$' "$dir/read1.cfg"
    and set code (curl $opts --output "$dir/read2.cfg" "$url")
    and test "$code" = 200
    and cmp "$dir/read1.cfg" "$dir/read2.cfg"
    and mv -- "$dir/read1.cfg" "$dir/original.cfg"
    and echo "Backup saved in $dir/original.cfg"
    # DANGER: the next curl command replaces the active file on the Apple TV.
    and set result 'Upload not confirmed.'
    and set code (curl $opts --output /dev/null --upload-file "$dir/profile.cfg" "$url")
    and test "$code" = 204
    and set code (curl $opts --output "$dir/readback.cfg" "$url")
    and test "$code" = 200
    and cmp "$dir/profile.cfg" "$dir/readback.cfg"
    and echo 'Upload verified.'
    or begin
        echo "STOP. $result Last HTTP status: $code. Keep RetroArch open." >&2
        false
    end
end
```

On success, expect the following output. Keep the `retroarch-before` folder and continue with [installation step 4](#install).

```text
./retroarch-before.XXXXXXXX/profile.cfg: OK
Backup saved in ./retroarch-before.XXXXXXXX/original.cfg
Upload verified.
```

| STOP message | Last HTTP status | What to do |
| --- | --- | --- |
| `Nothing was uploaded.` | `none` | Check the local working folder, write permissions and supplied `retroarch.cfg` checksum. |
| `Nothing was uploaded.` | `000` | Bring RetroArch to the foreground and check the address. The transfer received no HTTP response. |
| `Nothing was uploaded.` | `404` | Check the address and file path. If the file is missing, choose **Save Current Configuration** with no game open. |
| `Nothing was uploaded.` | `200` | Check for a curl error, differing downloads or a missing quoted menu or video driver line. Stop other devices writing to the Apple TV. |
| `Nothing was uploaded.` | Other | Resolve the error and run the script again only after checking the cause. |
| `Upload not confirmed.` | Any | Keep RetroArch open. **Do not rerun the installer.** Download the active file and compare it with the saved `profile.cfg`. If they match, continue with [step 4](#install). Otherwise restore `original.cfg`. |

If you stop the script with Ctrl+C, no STOP line appears. If `Backup saved in` was already shown, treat the upload as not confirmed.

## Restore your earlier configuration

With no game open, keep RetroArch in the foreground and turn **Settings → Configuration → Save Configuration on Quit** off. To restore manually, upload your backed-up file over WebDAV and compare the downloaded copy with **that backup**. Do not run the installer again. If you used the installer, replace the address and the folder name below with the values from your installation.

```fish
begin
    set -l url http://192.168.1.50:8080/config/retroarch.cfg
    set -l old ./retroarch-before.XXXXXXXX/original.cfg
    set -l opts --disable --noproxy '*' --fail --silent --show-error --max-time 30
    test -s "$old"
    # DANGER: the next command replaces the active file on the Apple TV.
    and curl $opts --output /dev/null --upload-file "$old" "$url"
    and curl $opts --output "$old.readback" "$url"
    and cmp "$old" "$old.readback"
    and echo 'Original restored.'
    or begin
        echo 'STOP. Restore not confirmed. Keep RetroArch open.' >&2
        false
    end
end
```

If the block prints `STOP`, keep RetroArch open. Check the address and backup path before retrying the restore. Proceed only after `Original restored.` or a successful manual comparison.

1. The block restores only `retroarch.cfg`. To recover Favorites and History, copy `content_favorites.lpl` and `content_history.lpl` from your backup to `/playlists/builtin/` **before relaunching**. Opening a game under the v5.8 limits can trim both lists again. Recover lost numbered states from the backup separately.
2. Use the tvOS app switcher to quit RetroArch, then reopen it. Confirm one of your own folders or button bindings.
3. With no game open, choose **Save Current Configuration** to update the copy in tvOS app preferences.

## Core profiles

The companion project, [retroarch-configs](https://github.com/ryanmusante/retroarch-configs), supplies optional overrides and options for seven cores. Save the global configuration first. Add one core at a time, starting with Mesen. Use a test game and folder with no separate options or overrides. If you keep shared options, upload only the override and merge any wanted keys into a copy of the shared file. Skip `FinalBurn Neo.opt`. Review the Sega CD and Nintendo 64 save precautions before copying either of those profiles.

## Troubleshooting

| Symptom | What to do |
| --- | --- |
| The computer cannot connect | Keep RetroArch in the foreground during transfers. Check the address and the port. |
| The old settings return | Look for `retroarch (1).cfg`. Check that **Save Configuration on Quit** was off before the upload. |
| The menu shortcut does not work | Press both sticks at the same time and release **Hotkey Enable**. If **Down + Y + L1 + R1** opens the menu, the profile is not active. Quit RetroArch and open it again. |
| RetroArch closes to the Home Screen | Pressing B on the first item of the Main Menu does this by design. |
| Progress is missing | Do not start other games. Check **Settings → Directory → Save Files** and the active core’s folder, such as `/saves/Mesen/`. Compare it with your backup. |
| Icons are missing | tvOS may have deleted files, including saves. Check `/saves/` first. |
| No shaders are listed | The app does not contain them. Run **Main Menu → Online Updater → Update Slang Shaders**. |
| You cannot reach the menu | Quit RetroArch. On the Apple TV, turn **Settings → Apps → RetroArch → Restore Default Config** on, then open RetroArch. |

## Sources

The guide lists the source addresses for the December 22, 2026 review.

- **Apple** · [model identification](https://support.apple.com/en-us/101605), [game controllers](https://support.apple.com/en-us/111099)
- **Libretro** · [RetroArch on Apple TV](https://docs.libretro.com/guides/install-ios/#tvos), [run-ahead](https://docs.libretro.com/guides/runahead/), [shaders](https://docs.libretro.com/guides/shaders/)
- **RetroArch 1.22.2** · [settings](https://github.com/libretro/RetroArch/blob/v1.22.2/configuration.c#L1538-L2753), [defaults](https://github.com/libretro/RetroArch/blob/v1.22.2/config.def.h), [file services](https://github.com/libretro/RetroArch/blob/v1.22.2/pkg/apple/WebServer/WebServer.m#L26-L64)

## License

[MIT](LICENSE). Copyright (c) 2026 Ryan Musante. The license covers this guide and the configuration file. RetroArch and its cores have their own licenses. This is an independent project, not affiliated with Apple or Libretro.
