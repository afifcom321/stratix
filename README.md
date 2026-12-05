<p align="center">
  <img src="webroot/banner.jpg" alt="STRATIX" width="100%">
</p>

<h1 align="center">STRATIX</h1>

<p align="center">
  <b>STRATIX is a performance module developed by <a href="https://github.com/afifcom321">afifcom321</a></b><br>
  Per-game performance profiles with a KernelSU WebUI
</p>

---

STRATIX is a KernelSU performance module. From its WebUI you can pick a profile for **each game** (for example Zenless Zone Zero → Performance), set a default profile for every other app, and configure thermal behavior. It was built for the **Infinix GT 30 Pro (MediaTek MT6897)**. Its mascot is **Chisato**, who comments on whichever profile is active.

> ⚠️ **Read first:** the Performance profile deliberately ignores thermal limits and battery saving. Expect a hotter phone and faster battery drain. See [Warnings](#warnings).

## Features

- **Per-game profiles.** Choose Follow default, Stock, Balanced, or Performance for each app. A daemon detects the foreground app and applies its profile automatically.
- **3 profiles**

  | Profile | What it does |
  |---|---|
  | **Stock** | Restores every value to the phone's defaults. |
  | **Balanced** | Raises the CPU minimum frequency to about 55% of max. Stock thermal. |
  | **Performance** | Locks CPU, GPU (Mali), and DDR at max frequency, enables MTK performance mode, turns thermal off, ignores battery saving. |

- **Thermal settings**

  | Mode | Meaning |
  |---|---|
  | **Follow profile** (default) | Thermal is off only in Performance. |
  | **Stock** | Thermal always stock. |
  | **Off** | Thermal off in every profile. |
  | **Limit** | Lower trip points are raised up to your chosen temperature (50–110 °C). |

- **Ignore battery saver** (in Performance): turns off battery saver, adaptive battery, and low-battery power limits.
- **Emergency limit** (optional, off by default): if the SoC or battery temperature passes the limit, STRATIX falls back to the Stock profile until it cools down.
- **Two languages.** Indonesian (default) and English, switched with the **ID / EN** button.
- **Changeable banner** and the **Chisato mascot** on the main page.
- **Live status:** active profile, foreground app, SoC temperature, battery temperature, battery level, and log.
- **Safely reversible.** Stock values are recorded on every boot. Closing a game, disabling the module, or uninstalling it restores everything.

## Requirements

- Root with **KernelSU** or **KernelSU Next** that supports **WebUI**.
- Built and tuned for the Infinix GT 30 Pro (MT6897). Other MediaTek devices may work, but sysfs paths can differ.

## Installation

1. Download the latest zip from **Releases**.
2. Open KernelSU Manager → **Module** → **Install** → pick the STRATIX zip.
3. **Reboot.**
4. Open KernelSU Manager → **Module** → STRATIX → **WebUI** button.

If **GT30Pro_ThermalKill** is still enabled, disable it first. It keeps thermal off permanently, so STRATIX's thermal settings would have no effect. If the older **GT30Pro_Performance** module is installed, remove it first; its settings are migrated to STRATIX automatically.

## Usage

1. **Per-game profile:** in the *Per-game profile* card, the **Games** tab lists popular installed games (Zenless Zone Zero, Genshin Impact, Honkai: Star Rail, Wuthering Waves, Mobile Legends, PUBG Mobile, Free Fire, Call of Duty Mobile, Wild Rift, Brawl Stars, Minecraft). The **All apps** tab lists every user app. Pick a profile from each row's dropdown.
2. **Quick setup:** *Set all installed games to Performance* handles every popular game at once.
3. **Other apps:** use the *Profile for other apps* card.
4. **Thermal and battery:** use their own cards.

Changes made in the WebUI apply immediately. Switching between apps can take up to about 3 seconds.

## Changing the banner

Tap **Change banner** on the banner, then choose one of:

- **Choose image** from your gallery. It is stored inside the WebUI only, and not every KernelSU Manager version supports the file picker.
- **Use path**, for example `/sdcard/Download/banner.jpg`. Permanent and independent of the manager version. Requirements: no spaces in the path, png/jpg/webp/gif, 8 MB max.
- **Default** to restore the STRATIX banner.

## Warnings

- Turning thermal off means the phone can get **very hot**. The risk is yours. Enable the **Emergency limit** if you want an automatic safety net.
- STRATIX **does not touch** `critical`/`shutdown` trips (forced-shutdown protection) or charger/battery/USB cooling devices, so charging stays protected.
- MediaTek sysfs paths vary between kernels. Every write is guarded so it is safe if a path does not exist. Check the **Module log** in the WebUI: `node_ditulis=N` shows how many nodes were actually changed, and the **Changed nodes** button lists them.
- This module changes kernel values at runtime. Use it at your own risk.

## Configuration and CLI

Data lives in `/data/adb/stratix/`:

| File | Contents |
|---|---|
| `settings.conf` | Settings (default profile, thermal, battery, language, banner, etc.) |
| `games.conf` | Per-game profiles (`package=profile`) |
| `perf.log` | Daemon log |
| `banner.*` | Copy of the custom banner |

Manual commands (as root):

```sh
sh /data/adb/modules/STRATIX/scripts/perfctl.sh <command>
```

| Command | Purpose |
|---|---|
| `all` / `status` | Status, settings, and game list as JSON |
| `set <key> <value>` | Change a setting |
| `game <package> <stock\|balanced\|performance\|default>` | Set one game's profile |
| `games-bulk <profile> <package...>` | Set many games |
| `apps` | List user apps |
| `log` / `nodes` | Log and list of changed nodes |
| `banner-set <path>` / `banner-reset` | Change or restore the banner |

## Credits

- Developed by **[afifcom321](https://github.com/afifcom321)**.
- Mascot: **Chisato**.
