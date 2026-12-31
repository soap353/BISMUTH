# BISMUTH

Run Minecraft and Rust game servers on your own PC and manage them from a browser on your home network.

## Supported games

- Minecraft Java Edition (Vanilla, Paper, Fabric, Forge, NeoForge)
- Minecraft Bedrock Edition
- Rust (Vanilla, Oxide, Carbon)

## What it does

- Downloads server software and portable runtimes (Java and SteamCMD) for you
- Starts, stops, restarts, and updates servers with a live console
- Backs up worlds to ZIP files and lets you import or export worlds
- Manages mods, plugins, add-ons, allowlists, and IP blocks
- Shows live CPU, RAM, and player stats (with CSV export)
- Optional Bedrock-to-Java crossplay and live web maps
- Updates and rolls back between releases right inside Settings (pulls from this repo)
- Dark and light mode, works on desktop and phone screens over your local network

## Requirements

- Windows 10/11 or Linux
- Node.js 22 LTS

## Download and run

### Windows (recommended)
1. Download [BISMUTH-Setup.exe](https://github.com/soap353/BISMUTH/releases/latest/download/BISMUTH-Setup.exe) and run it.
2. Pick optional extras in the wizard if you need them (Node.js LTS, Java OpenJDK 21, SteamCMD, or Steam).
3. Launch BISMUTH from the Start Menu or desktop shortcut. It runs in the system tray and opens the dashboard in your browser.

### Windows (portable zip)
1. Download [BISMUTH-Portable.zip](https://github.com/soap353/BISMUTH/releases/latest/download/BISMUTH-Portable.zip).
2. Unzip it somewhere you want to keep it.
3. Run `BISMUTH.exe` (requires Node.js 22 LTS).

> Note: BISMUTH builds are not code-signed yet, so Windows SmartScreen or Defender may show a warning for an unknown app. You can inspect the installer script (`scripts/installer.iss`) and launcher (`scripts/build-launcher.js`) or run from source if you prefer.

### Linux
1. Download [BISMUTH-Linux-Portable.zip](https://github.com/soap353/BISMUTH/releases/latest/download/BISMUTH-Linux-Portable.zip).
2. Unzip it.
3. Run `./start-bismuth.sh` (or open `BISMUTH-Linux.desktop`).

## Updating

Open **Settings** in BISMUTH and check the **Releases** section. You can install the latest release or roll back to an older tag. Your servers, worlds, and settings stay untouched, and if an update fails, BISMUTH restores the previous files.

## Network access

The web dashboard only accepts connections from your local network by default. Public internet access to the dashboard is blocked unless you turn it on yourself with `BISMUTH_ALLOW_PUBLIC_REMOTE=true`. You can also set a dashboard password for other devices on your Wi-Fi.

## Older releases

Browse every published build on the [Releases page](https://github.com/soap353/BISMUTH/releases).

## License

MIT. See [LICENSE](./LICENSE).

