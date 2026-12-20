# Wraith Helper (Geode v6.1.0 Fork)

> **Unofficial fork** updated for **Geode v6.1.0** and **Geometry Dash 2.2091** by **[waolth](https://github.com/waolth)**.
>
> All credit for the original mod goes to **Dulak** ([dulakgg/Wraith-codes](https://github.com/dulakgg/Wraith-codes)).

Adds an in-game button in the Wraith vault to browse available codes and track which ones you have already redeemed.

## What's Changed in This Fork

- Updated for **Geometry Dash 2.2091** and **Geode v6.1.0**.
- Added the missing **`shrimple`** Wraith code (Ship 107) as a built-in fallback with unlock detection via `GameManager::isIconUnlocked` (code source: [Wraith Codes Spreadsheet](https://docs.google.com/spreadsheets/d/1HOYEmdIgHZH4HakXolG-05m4WiQ7pTmvR2RalztEV38/edit?pli=1&gid=0#gid=0)).
- Built as a single multi-platform `.geode` package.

## Compatibility

- **Geometry Dash**: `2.2091`
- **Geode**: `v6.1.0`
- **Supported Platforms**: Windows, macOS (Apple Silicon & Intel), Android (32-bit & 64-bit), iOS

## Dependencies

Make sure these mods are installed from the Geode Index:
- `geode.node-ids` (`>=1.25.1` on the Geode Index)

## Installation (All Platforms)

The single `waolth.wraith-help.geode` file in [Releases](https://github.com/waolth/Wraith-codes-2.2091/releases/latest) contains binaries for all supported platforms.

Before installing on any platform:
1. Make sure you have **Geometry Dash 2.2091** and **Geode v6.1.0+** installed.
2. Download `waolth.wraith-help.geode` from the [Releases](https://github.com/waolth/Wraith-codes-2.2091/releases/latest) page.
3. Remove any older `dulak.wraith-help.geode` from your Geode `mods` folder to avoid duplicate hooks or conflicts.

### Windows
1. Copy `waolth.wraith-help.geode` into your Geode mods folder:
   ```text
   C:\Program Files (x86)\Steam\steamapps\common\Geometry Dash\geode\mods\
   ```
2. Launch (or restart) Geometry Dash.

### macOS (Apple Silicon & Intel)
1. Open Geode in-game and click **Open Mods Folder** (or open `~/Library/Application Support/Steam/steamapps/common/Geometry Dash/Geometry Dash.app/Contents/geode/mods/`).
2. Drop `waolth.wraith-help.geode` into that folder and restart Geometry Dash.

### Android (32-bit & 64-bit)
1. Open the Geode Launcher, go to **Installed -> Install from File**, and select `waolth.wraith-help.geode` (or copy it into `Android/media/com.geode.launcher/game/geode/mods/`).
2. Restart Geometry Dash.
### iOS
1. Open the Geode iOS launcher and tap **Installed -> Install from File** (or copy `waolth.wraith-help.geode` into Geode's `mods` folder using the Files app).
2. Restart Geometry Dash.

## Building from Source

Make sure you have the [Geode CLI](https://docs.geode-sdk.org/getting-started/geode-cli/) and **Geode SDK v6.1.0** installed, then run:

```bash
geode build
```

## Issues

For bugs related to this fork, please open an issue on [waolth/Wraith-codes-2.2091/issues](https://github.com/waolth/Wraith-codes-2.2091/issues).

## Credits

- **Original Author**: **Dulak** - [dulakgg/Wraith-codes](https://github.com/dulakgg/Wraith-codes)
- **Geode v6.1.0 / GD 2.2091 Fork Maintainer**: **[waolth](https://github.com/waolth)**
- **Missing Wraith code (`shrimple`) source**: [Wraith Codes Spreadsheet](https://docs.google.com/spreadsheets/d/1HOYEmdIgHZH4HakXolG-05m4WiQ7pTmvR2RalztEV38/edit?pli=1&gid=0#gid=0)
- Built with the [Geode SDK](https://geode-sdk.org/)
