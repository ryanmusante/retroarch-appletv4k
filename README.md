# RetroArch on Apple TV 4K

A global RetroArch configuration and a setup guide for the Apple TV 4K (3rd generation).

**[Read the guide (PDF, 33 pages)](RetroArch_Apple_TV_4K_v5.8_Edition_6.pdf)** · [Back up](#back-up) · [Install](#install) · [Restore](#restore-your-earlier-configuration) · [Troubleshooting](#troubleshooting) · [Changelog](CHANGELOG.md)

Profile v5.8 · Guide edition 6 · December 22, 2026

The settings, menu names and file paths were checked against the source code of RetroArch 1.22.2 and current Apple and Libretro documentation. They were not tested on a physical Apple TV. Check the cores, controls, saves and speed on your own device.

## What is included

| File | Contents |
| --- | --- |
| [`retroarch.cfg`](retroarch.cfg) | The global profile v5.8, with 74 settings |
| [`RetroArch_Apple_TV_4K_v5.8_Edition_6.pdf`](RetroArch_Apple_TV_4K_v5.8_Edition_6.pdf) | The full guide: first game, backup, installation, folders, firmware, playlists, controllers, latency, shaders, troubleshooting, every setting and all sources |
| [`CHANGELOG.md`](CHANGELOG.md), [`LICENSE`](LICENSE) | Version history and the MIT License |

If you are new to RetroArch on Apple TV, play one game with the default settings first. The guide starts with that.

## Requirements

- Apple TV 4K (3rd generation), [model A2737 or A2843](https://support.apple.com/en-us/101605), with [tvOS 27](https://support.apple.com/en-us/106336). The 4th-generation model A3593 is not covered.
- [RetroArch 1.22.2](https://apps.apple.com/us/app/retroarch/id6499539433?platform=tv) from the App Store.
- A gamepad. The profile’s menu shortcut needs clickable sticks.
- A computer on the same trusted network, with a WebDAV client or a web browser. The scripts need Linux with fish 3.1 or later, curl, Coreutils, GNU grep and GNU Diffutils.

## Check the download

On the repository page, choose **Code → Download ZIP**. Test the archive before you extract it. For a good archive, the last line starts with `No errors detected`. If your download has another name, use that name.

```bash
unzip -t retroarch-appletv4k-main.zip
```

Then run this in the extracted folder, on Linux or another system that has `sha256sum`. Expect `OK` for both files.

```bash
printf '%s *%s\n' \
    31e0ad0b13d5ac44aa71f91459e668820e1fa78d5b885126b1687694a1a7ae1d retroarch.cfg \
    26e236f98618b6432a4ee1bd220db65f7e1ba1273f1542b01fb373697d48b917 RetroArch_Apple_TV_4K_v5.8_Edition_6.pdf |
    sha256sum --check
```

The checksums show whether a file is unchanged. They do not show who made it.

## What the profile does

The profile replaces the whole global configuration. It sets 74 options, and 35 of them differ from the RetroArch defaults for tvOS. **Every other setting returns to its default**, including folders, button bindings and account sign-ins.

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

The 74 settings are the same since version 5.4. If you installed one of these versions, you do not need to install the profile again.

## Back up

> [!WARNING]
> tvOS can delete RetroArch’s files, including saves and states, [without warning](https://docs.libretro.com/guides/install-ios/#tvos). RetroArch’s browser page (port 80) and WebDAV service (port 8080) have no password and no encryption. Use a trusted home network, do not forward the ports, and quit RetroArch when you finish.

1. If a game is open, copy any `.state.auto` file you need. Save in the game and choose **Quick Menu → Close Content**.
2. Choose **Main Menu → Configuration File → Save Current Configuration**. RetroArch does not write settings to the file as you change them.
3. Keep RetroArch on the screen. It shows its address at launch and under **Main Menu → Information → Network Information**. Connect a WebDAV client to `http://<Apple TV address>:8080/` and copy everything, including hidden files, to a private folder.
4. Download everything a second time and [compare the two copies](#compare-two-copies).

The profile affects this data:

| Setting | What to protect |
| --- | --- |
| Favorites and History, 10 entries each | The first session cuts both lists to ten entries for good. After that, Favorites accepts no new entry while it holds ten. Copy `content_favorites.lpl` and `content_history.lpl` from `/playlists/builtin/`. |
| Numbered states, 10 for each game | RetroArch deletes older numbered states. Copy the whole `/states/` folder. |
| Compressed saves and playlists | RetroArch reads old and new files. Other emulators and text editors may not read the new ones. |
| Automatic state, save interval of 300 seconds | The tvOS default for in-game saves is 10 seconds. After you save in a game, use **Quick Menu → Close Content**. It also writes the automatic state, which the TV button alone does not. |
| Cloud Sync off | If you use Cloud Sync, let it finish first. It does not replace a backup, because it also copies deletions. |
| Switches that the profile omits | **Load Override Files Automatically** returns to On, **Use Global Core Options File** to Off and **Load Content-Specific Core Options Automatically** to On. Write down your own values. If a switch is missing, turn on **Settings → User Interface → Show Advanced Settings**. |

A saved `retroarch.cfg` can contain [account tokens, passwords and streaming keys](https://github.com/libretro/RetroArch/blob/v1.22.2/configuration.c#L1594-L1609). Keep backups out of shared folders and Git repositories.

tvOS [updates apps by itself](https://support.apple.com/guide/tv/adjust-settings-for-specific-apps-atvbee653159/tvos) by default. A new version of RetroArch brings new cores, and save states may not work with them, so rely on in-game saves and keep the backup recent.

### Compare two copies

Name the two downloads `copy1` and `copy2` and run this in the folder that contains them:

```bash
test -s copy1/config/retroarch.cfg &&
diff --recursive --brief copy1 copy2 &&
echo "Both copies match."
```

`diff` names every file that is missing or different. Check that the copy contains your `saves` folder and that the files in it are not empty. Open a save in the game to confirm your progress.

## Install

1. Finish the backup. Turn **Settings → Configuration → Save Configuration on Quit** off, so that the open session cannot overwrite the new file. On a new installation, first wait until RetroArch has extracted its assets.
2. With no game open, replace `/config/retroarch.cfg` over WebDAV, by hand or with the [script](#install-with-fish-on-linux). The browser page never replaces a file. It stores the upload as `retroarch (1).cfg`, which RetroArch ignores.
3. Download the file under a new name and compare it with the supplied one:

   ```bash
   cmp retroarch.cfg readback.cfg && echo "Files match."
   ```

4. Press the TV button on the remote twice, highlight RetroArch and [swipe up](https://support.apple.com/guide/tv/force-quit-an-app-atvb39f389ec/tvos). Then open it again. Do not save the configuration before this step.
5. Wait until RetroArch has extracted its assets. It then rewrites the file with all of its settings, so the file no longer matches the supplied one.
6. Do not open a game yet. Check that the menu uses XMB in Gray Dark and that **Save Configuration on Quit** is off.
7. Check **Settings → Directory** and the three switches. Then choose **Main Menu → Configuration File → Save Current Configuration**.
8. Open a game without progress to lose. **L3 + R3** opens the Quick Menu.

Later, change settings only with no game open, and save them the same way. While a core, folder or game override is active, RetroArch refuses to save, and it drops your changes when the game closes.

### Install with fish on Linux

The script backs up the current file, installs the profile and checks the result. It does not copy games or saves. Copy the supplied `retroarch.cfg` into an empty private folder, finish step 1 above, replace `192.168.1.50` with the address of your Apple TV, and run the whole block in that folder.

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

Success looks like this. Continue with step 4 above and keep the `retroarch-before` folder.

```text
./retroarch-before.XXXXXXXX/profile.cfg: OK
Backup saved in ./retroarch-before.XXXXXXXX/original.cfg
Upload verified.
```

| If the script prints STOP | What to do |
| --- | --- |
| `Nothing was uploaded.` | The file on the Apple TV has not changed. Correct the cause and run the script again. Status none means that `retroarch.cfg` is not in the folder or is not the supplied file. Status 404 means a wrong address or a missing file. Status 000 means no answer. Status 200 means that the two downloads differ or that the current file has no menu or video driver line. |
| `Upload not confirmed.` | Keep RetroArch open and do not run the script again. Compare the file on the Apple TV with `profile.cfg`. If they match, continue with step 4 above. If they differ, restore the backup. |

If you stop the script with Ctrl+C, no STOP line appears. If `Backup saved in` was already shown, treat the upload as not confirmed.

### Restore your earlier configuration

Keep RetroArch open and check that **Settings → Configuration → Save Configuration on Quit** is off. Replace the address, and use the folder name that `Backup saved in` showed.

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

Look for `Original restored.` The block restores only `retroarch.cfg`. If you want your earlier Favorites and History back, copy `content_favorites.lpl` and `content_history.lpl` from your backup to `/playlists/builtin/` now. While the profile is in use, the next game would cut them again.

Then quit RetroArch, open it again and choose **Save Current Configuration** with no game open, so that the copy in the tvOS app preferences also holds your restored settings.

If the block prints STOP, keep RetroArch open, check the address and the folder name, and run it again. To restore by hand, follow the installation steps with your own file.

## Core profiles

The companion project, [retroarch-configs](https://github.com/ryanmusante/retroarch-configs), supplies optional overrides and core options for seven cores. Install this global profile first, save the configuration, and then add one core at a time. The guides of both projects describe the steps.

## Troubleshooting

| Symptom | What to do |
| --- | --- |
| The computer cannot connect | Bring RetroArch to the front, because the file services stop in the background. Check the address and the port. |
| The old settings return | Look for `retroarch (1).cfg`. Check that **Save Configuration on Quit** was off before the upload. |
| The menu shortcut does not work | Press both sticks at the same time and release **Hotkey Enable**. If **Down + Y + L1 + R1** opens the menu, the profile is not active. Quit RetroArch and open it again. |
| RetroArch closes to the Home Screen | Pressing B on the first item of the Main Menu does this by design. |
| Progress is missing | Do not start other games. RetroArch looks only in the folder of the core, such as `/saves/Mesen/`. Compare it with your backup. |
| Icons are missing | tvOS may have deleted files, including saves. Check `/saves/` first. |
| No shaders are listed | The app does not contain them. Run **Main Menu → Online Updater → Update Slang Shaders**. |
| You cannot reach the menu | Quit RetroArch. On the Apple TV, turn **Settings → Apps → RetroArch → Restore Default Config** on, then open RetroArch. |

## Sources

Checked on December 22, 2026. The guide lists every source with its address.

- Apple: [model identification](https://support.apple.com/en-us/101605), [game controllers](https://support.apple.com/en-us/111099)
- Libretro: [RetroArch on Apple TV](https://docs.libretro.com/guides/install-ios/#tvos), [run-ahead](https://docs.libretro.com/guides/runahead/), [shaders](https://docs.libretro.com/guides/shaders/)
- RetroArch 1.22.2 source: [settings](https://github.com/libretro/RetroArch/blob/v1.22.2/configuration.c#L1538-L2753), [defaults](https://github.com/libretro/RetroArch/blob/v1.22.2/config.def.h), [file services](https://github.com/libretro/RetroArch/blob/v1.22.2/pkg/apple/WebServer/WebServer.m#L26-L64)

## License

[MIT](LICENSE). Copyright (c) 2026 Ryan Musante. The license covers this guide and the configuration file. RetroArch and its cores have their own licenses. This is an independent project, not affiliated with Apple or Libretro.
