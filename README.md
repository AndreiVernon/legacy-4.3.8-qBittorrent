<p align="center">
  <a href="https://github.com/qbittorrent/qBittorrent">
    <img src="https://raw.githubusercontent.com/qbittorrent/qBittorrent/488464731d1271f2ecd435beb3c956e7a1958bc5/src/icons/qbittorrent-tray.svg" width="150" alt="qBittorrent logo" />
  </a>
</p>

# legacy-4.3.8-qBittorrent theme

<!-- BEGIN LATEST DOWNLOAD LINK -->
**[Download latest](https://github.com/AndreiVernon/legacy-4.3.8-qBittorrent/releases/download/v2.0/legacy-4.3.8-qBittorrent-vernon-v2.0.qbtheme)**
<!-- END LATEST DOWNLOAD LINK -->

Bring back the look of qBittorrent 4.3.8 in qBittorrent 5.x as a theme!

This is a fork of [Bluewave2/legacy-4.3.8-qBittorrent](https://github.com/Bluewave2/legacy-4.3.8-qBittorrent). Selected rows use the light blue Windows Explorer highlight, so the coloured status text (downloading, seeding, paused and so on) stays readable, and the colours and icons are taken from qBittorrent 4.3.8's source code.
********************************
![qBittorrent 5.2.3 with the legacy 4.3.8 theme](screenshot.png)

## How to use
1. Download the **.qbtheme** file with the link above (older versions are under [releases](https://github.com/AndreiVernon/legacy-4.3.8-qBittorrent/releases))
2. Save the **.qbtheme** file to a permanent location (such as **%appdata%\qBittorrent** on Windows). qBittorrent loads it from there every time it starts
3. Add it as a [custom UI theme](https://github.com/qbittorrent/qBittorrent/wiki/How-to-use-custom-UI-themes) in qBittorrent (**Tools > Options > Behavior > Use custom UI Theme**)
4. Restart qBittorrent and enjoy your new theme

### Tip: the old Windows widget style
On Windows 11, qBittorrent 5.x uses Qt 6's Windows 11 style (Windows 10 already gets the old style) for scroll bars, buttons, tabs and check boxes, and a theme can't change that. For the 4.3.8 look there too, start qBittorrent with `-style windowsvista`, for example by adding it to the end of the Target field in your qBittorrent shortcut (right-click the shortcut > Properties):

```
"C:\Program Files\qBittorrent\qbittorrent.exe" -style windowsvista
```

This style only has a light mode, so qBittorrent stays light even when Windows is set to dark. The flag only applies when qBittorrent is started from that shortcut, so starting it at login or by opening a .torrent file still uses the Windows 11 style.

## Changelog
### v2.0
First release of this fork, based on Bluewave2's v1.20.
- Selected rows use the Windows Explorer colours (light blue, or grey when the list isn't focused)
- Selected rows keep their torrent state colour (green for downloading, red for errors and so on), as in 4.3.8
- Torrent states the theme didn't cover (queued, checking, forced, downloading metadata) now use their 4.3.8 colours instead of the modern ones
- 4.3.8's log colours, progress bar colour and dark mode colours
- Icons that didn't come from 4.3.8 are replaced with the 4.3.8 ones: reannounce, refresh, search plugins, RSS, speed chart and the loading animation
- Added 4.3.8's icons for pause session, the window and tray logos, and RSS articles

## Based on
- [Bluewave2/legacy-4.3.8-qBittorrent](https://github.com/Bluewave2/legacy-4.3.8-qBittorrent), the theme this fork builds on
- [FoxInFlame/legacy-qBittorrent](https://github.com/FoxInFlame/legacy-qBittorrent), which Bluewave2's theme is based on

## Support the project
- ⭐️ Star on GitHub
- 🧰 Contribute to the project
- 😋 Spread the word!

------------------------------------------
AndreiVernon - 2026, based on Bluewave2's theme (2023)
