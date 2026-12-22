# Auger - Releases

Public downloads for **Auger**, a single-binary **7 Days to Die Dedicated Server Manager** for Windows and Linux.

- **Latest release**: [v2.17.10](https://github.com/RBND/Auger-Releases/releases/latest)
- **Nexus Mods**: [Auger Server Manager](https://www.nexusmods.com/7daystodie/mods/11982)
- **Player app (Auger Client)**: [RBND/Auger-Client-Releases](https://github.com/RBND/Auger-Client-Releases/releases/latest) or [Nexus Mods](https://www.nexusmods.com/7daystodie/mods/14184)

## What It Does

- **1-click install and updates** via SteamCMD (Windows) or DepotDownloader (Linux), with automatic Steam build update checks.
- **Multi-instance servers** with separate saves, configs, and conflict-free ports.
- **Desktop GUI, Web Admin (`/admin`), and CLI** in one executable.
- **Safe lifecycle control**: Runs `saveworld` and `shutdown` over local Telnet before stopping or restarting.
- **Config, player, and backup management**: Edit `serverconfig.auger.xml` and `serveradmin.xml`, kick/ban players live, schedule restarts/commands, and create/restore backup zips.
- **Mod manager**: Install from local zips, URLs, GitHub, or Nexus Mods (with search and multi-select optional file picker). Checks updates accurately, handles optional addons, and keeps official TFP built-ins (`0_TFP_Harmony`, etc.) Steam-managed per instance.
- **Companion mod sync (`:26905`)**: Streams required mods to **Auger Client** with an upload bandwidth cap and a live download monitor (IP, progress, bandwidth, disk usage).
- **SHA-256 verified self-updates** and **11 languages**.

## Quick Start

**Windows**
1. Download `Auger-vX.Y.Z-Win.zip` and extract it (for example `C:\Auger`).
2. Run `Auger.exe`.
3. Click **Install** on the dashboard, run through the setup wizard, and click **Start Server**.

**Linux (desktop or headless)**
1. Download `Auger-vX.Y.Z-Linux.zip`, extract it, and run `chmod +x Auger`.
2. Run `./Auger` for the GUI, or use CLI commands like `./Auger install`, `./Auger start`, `./Auger stop`, `./Auger players`, and `./Auger serve`.
3. On minimal X11 desktops (e.g. XFCE/xrdp), install `libxkbcommon-x11-0` if prompted.

## Requirements

- **Windows**: Windows 10, 11, or Server 2016+ (x64).
- **Linux**: Any distribution with `glibc 2.28+` (Ubuntu 20.04+, Debian 10+, Fedora 29+, RHEL 8+, Arch).

## License

Free for personal and non-commercial community server use under `LICENSE.txt`. Commercial licensing: `license@rbnd.cc`.
