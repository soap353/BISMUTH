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
- Optional Bedrock-to-Java crossplay, live web maps, and playit.gg tunneling
- Scheduled per-weekday starts and stops with in-game countdown warnings
- Updates and rolls back between releases right inside Settings (pulls from this repo)
- Dark and light mode, works on desktop and phone screens over your local network

## Requirements

- Windows 10/11 or Linux
- Node.js 26 LTS (or 22+)

### Hardware by active players

Total host RAM below includes ~3.5 GB reserved for Windows/Linux and background apps. Derived from `CapacityService` sizing profiles (`electron/services/capacityService.ts`).

| Game | 1–5 players | 5–10 players | 10–20 players | 20–40 players | Disk |
| --- | --- | --- | --- | --- | --- |
| Minecraft Bedrock | 2 cores · 6 GB RAM (1 GB server) | 2 cores · 6 GB RAM (1.5 GB server) | 2–4 cores · 8 GB RAM (2 GB server) | 4 cores · 8 GB RAM (3.5 GB server) | ~2 GB |
| Minecraft Java (Paper) | 2 cores · 6 GB RAM (2.5 GB server) | 2–4 cores · 8 GB RAM (3.5 GB server) | 4 cores · 10 GB RAM (5 GB server) | 4–6 cores · 14 GB RAM (9 GB server) | ~5 GB |
| Minecraft Java (Vanilla) | 2 cores · 8 GB RAM (3 GB server) | 2–4 cores · 8 GB RAM (4 GB server) | 4 cores · 12 GB RAM (6.5 GB server) | 6 cores · 16 GB RAM (11 GB server) | ~5 GB |
| Minecraft Java (Fabric / Forge / NeoForge) | 2–4 cores · 8 GB RAM (4.5 GB server) | 4 cores · 10 GB RAM (6 GB server) | 4–6 cores · 14 GB RAM (9.5 GB server) | 6–8 cores · 20 GB RAM (16 GB server) | ~8–10 GB |
| Rust Dedicated | 2–4 cores · 10 GB RAM (5 GB server) | 4 cores · 10 GB RAM (6 GB server) | 4–6 cores · 12 GB RAM (7.5 GB server) | 6–8 cores · 16 GB RAM (10.5 GB server) | ~15 GB+ |

Strong single-core CPU speed helps Minecraft tick performance more than high core counts past 8 cores.

## Download and run

### Windows (recommended)
1. Download [BISMUTH-Setup.exe](https://github.com/soap353/BISMUTH/releases/latest/download/BISMUTH-Setup.exe) and run it.
2. Pick optional extras in the wizard if you need them (Node.js LTS, Java OpenJDK 21, SteamCMD, or Steam).
3. Launch BISMUTH from the Start Menu or desktop shortcut. It runs in the system tray and opens the dashboard in your browser.

### Windows (portable zip)
1. Download [BISMUTH-Portable.zip](https://github.com/soap353/BISMUTH/releases/latest/download/BISMUTH-Portable.zip).
2. Unzip it somewhere you want to keep it.
3. Run `BISMUTH.exe` (requires Node.js 26 LTS, or 22+).

> Note: BISMUTH builds are not code-signed yet, so Windows SmartScreen or Defender may show a warning for an unknown app. You can inspect the installer script (`scripts/installer.iss`) and launcher (`scripts/build-launcher.js`) or run from source if you prefer.

### Linux
1. Download [BISMUTH-Linux-Portable.zip](https://github.com/soap353/BISMUTH/releases/latest/download/BISMUTH-Linux-Portable.zip).
2. Unzip it.
3. Run `./start-bismuth.sh` (or open `BISMUTH-Linux.desktop`).

## Updating

Open **Settings** in BISMUTH and check the **Releases** section. You can install the latest release or roll back to an older tag. Your servers, worlds, and settings stay untouched, and if an update fails, BISMUTH restores the previous files.

## Network access

The web dashboard only accepts connections from your local network by default. Public internet access to the dashboard is blocked unless you turn it on yourself with `BISMUTH_ALLOW_PUBLIC_REMOTE=true`. You can also set a dashboard password for other devices on your Wi-Fi.

For game traffic without router port forwarding, you can enable optional **playit.gg** tunneling inside a server's **Network** tab (or install/update it under **Settings → Dependencies**). Sign-in uses playit.gg's browser claim link; BISMUTH never stores your playit.gg password.

## Older releases

Browse every published build on the [Releases page](https://github.com/soap353/BISMUTH/releases).

## License

MIT. See [LICENSE](./LICENSE).
