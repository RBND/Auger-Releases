# Auger — 7 Days to Die Dedicated Server Manager

Auger is a native, single-binary **Rust** application (`eframe`/`egui`) for Windows and Linux that streamlines installing, updating, configuring, running, and administrating a **7 Days to Die Dedicated Server** (`AppID 294420`).

---

## Key Features

- **Smart 1-Click Install & Update**: Automatically downloads the platform's depot tool (**SteamCMD** on Windows, 64-bit **DepotDownloader** on Linux) and installs the 7DTD Dedicated Server in one click. Queries Steam's remote depot `buildid` and compares it against the installed manifest so the primary button automatically switches to **Update Server** whenever a new game update drops.
- **Guided Pre-Launch Setup Wizard**: Walks you step-by-step through Server Identity, World Generation (`Navezgane`, `RWG`, `Pregen`), and Difficulty/Blood Moon settings before launching the server for the first time.
- **Safe Start / Stop / Restart Controls**: Automatically provisions a local Telnet management channel (`127.0.0.1`) so clicking **Stop** or **Restart** runs `saveworld` and `shutdown` cleanly—preventing world save corruption.
- **Live Player & Access Administration**: Polls currently connected players in real time (`lp`) with 1-click **Kick**, **Ban** (with duration & reason), and live **Permission Level** assignment (`0` Superadmin, `10` Admin, `100` Moderator, `1000` Player), plus full offline/online editing of `serveradmin.xml` (Admins, Whitelist, Blacklist, Command Permissions).
- **Categorized Configuration + Local Text Editor Integration**: Full GUI editor for `serverconfig.auger.xml` (preserving XML comments and surviving Steam updates) with 1-click buttons to open `serverconfig.auger.xml` or `serveradmin.xml` in your system text editor (automatically reloading external edits).
- **GitHub Self-Updater**: Checks `RBND/Auger-Releases` GitHub Releases on startup and provides a 1-click in-place self-update and restart when a new version is published.
- **AV-Clean Native Executable**: Compiled with the MSVC toolchain (`x86_64-pc-windows-msvc`) and embedded `VS_VERSION_INFO` resources (`winres`)—zero `%TEMP%` unpacking, zero external runtimes.

---

## Building from Source

```powershell
# Run unit tests
cargo test

# Build both Windows (Auger.exe) and Linux (Auger-linux-x86_64) release binaries & zip packages into dist/
.\scripts\build-all.ps1
```

The compiled executables and release packages are placed at:
- `target/release/Auger.exe` (Windows executable)
- `target/x86_64-unknown-linux-gnu/release/Auger` (Linux executable)
- `dist/Auger-v<version>-Win.zip` (Windows release package: `Auger.exe`, `README.md`, `LICENSE.txt`)
- `dist/Auger-v<version>-Linux.zip` (Linux release package: `Auger`, `README.md`, `LICENSE.txt`)

On Linux desktops, launching `./Auger` automatically installs its 64x64 icon and creates both an Application Menu entry (`~/.local/share/applications/auger.desktop`) and a double-clickable Desktop shortcut (`~/Desktop/Auger.desktop`).

---

## Headless / CLI Usage

The same `Auger` binary works on headless Linux servers and terminal sessions:

```bash
# Launch the desktop GUI (default when no arguments are passed)
./Auger

# Show server installation & remote Steam build status
./Auger status

# 1-Click download tool + install/update 7DTD Dedicated Server
./Auger install --branch public

# Start the 7DTD Dedicated Server
./Auger start

# Save world and gracefully stop the server via local Telnet
./Auger stop

# List currently connected players via local Telnet
./Auger players
```
