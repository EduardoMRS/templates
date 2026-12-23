# Hytale Server Template for PufferPanel

Unofficial template for running Hytale Server (Early Access) on PufferPanel, based on the [official Hytale Server Manual](https://support.hytale.com/hc/en-us/articles/45326769420827-Hytale-Server-Manual).

## Features
- Automatic official server download via `hytale-downloader` (supports `release` and `pre-release` patchlines)
- Docker and Host support (direct `java` invocation, no shell wrappers)
- Optional panel-managed configuration (`config.json` and `universe/worlds/default/config.json`)
- Native automatic backup system (`--backup`, `--backup-dir`, `--backup-frequency`, `--backup-max-count`)
- Configurable UDP port (QUIC protocol, default `5520`)
- Auth mode support (`authenticated` / `offline`) and operator toggle (`--allow-op`)

## Requirements
- PufferPanel v3 (recommended; v2 has known Docker execution issues)
- Linux amd64 (`glibc >= 2.36`, e.g., Ubuntu 24.04+ / Debian 12+ when running in `host` mode; required by the bundled `libzstd.so`)
- Minimum 4 GB RAM recommended
- Docker (optional; uses `eclipse-temurin:25`)

## First-Time Authentication
1. During installation, `hytale-downloader` prints an OAuth2 device verification URL and code in the console. Open the URL and authenticate with your Hytale account to download the server files.
2. After the first server boot, if `Authentication Mode` is `authenticated`, run the following in the server console:
   ```text
   /auth login device
   ```
3. To persist credentials across restarts:
   ```text
   /auth persistence Encrypted
   ```

## Configurable Settings

### General
- **Manage Config from Panel**: When enabled (default), panel settings are synced to `config.json` and `universe/worlds/default/config.json` on startup via PufferPanel's `alterfile` operation. Disable this to edit those files manually without the panel overwriting your changes.
- **Allow OP**: Enable/disable operator commands (`--allow-op`).
- **Authentication Mode**: `authenticated` or `offline`.
- **Memory**: Maximum JVM heap allocation in MB (default `4096`).
- **Server Port (UDP)**: UDP port for QUIC connections (default `5520`).
- **Patchline**: `release` or `pre-release`.
- **Enable Backup**: Toggle native automatic backups.
- **Extra Arguments**: Additional startup flags (e.g. `--disable-sentry`, `--accept-early-plugins`).

### Server & Gameplay
Only shown and synced when **Manage Config from Panel** is enabled:
- **Server Name**, **MOTD**, **Password**, **Maximum Players**, **View Radius**, **Game Mode** (`Adventure` / `Creative`), **Gameplay Config** (default `Default`)
- **World Seed** (only applied when creating a new world, i.e., when `universe/worlds/default/config.json` does not exist; existing worlds are never overwritten), **Fall Damage**, **PvP Enabled**, **NPC Spawning**, **Freeze All NPCs**, **Pause Game Time**
- **Death Respawn Type**, **Items Loss Mode** (`Configured` / `All` / `None`)

### Death Item Loss
Only shown and synced when **Manage Config from Panel** is enabled and **Items Loss Mode** is `Configured`:
- **Items Amount Loss %**, **Items Durability Loss %**

### Day & Night Cycle
Only shown and synced when **Manage Config from Panel** is enabled and **Pause Game Time** is disabled:
- **Daytime Duration (s)**, **Nighttime Duration (s)**

### Backup
Only shown when **Enable Backup** is enabled:
- **Backup Folder**: Relative backup directory (default `backups`).
- **Backup Frequency (min)**: Interval between automatic backups (default `30`).
- **Max Backups Kept**: Maximum backup archives kept natively by the server (default `5`).

## Notes
- This template does not include proprietary files.
- Server files are downloaded directly from official Hypixel sources (`downloader.hytale.com`).
- Hytale is in Early Access; flags and config schemas may change between versions.
- If upgrading from an earlier version of this PR template that extracted files into `./Server/Server/`, reinstall the server so files match the standard layout (`./Server/HytaleServer.jar`, `./Assets.zip`, `./config.json`).

## Legal Notice
Hytale is a registered trademark of Hypixel Studios.
This template is not officially affiliated with Hypixel Studios.
