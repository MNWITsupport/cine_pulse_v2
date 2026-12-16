# CinePulse: downloads

This repository only hosts the downloadable files for **CinePulse Admin** and **CinePulse Counter**. There is no source code here.

## Download the latest version

These links never change. The files behind them are replaced on every release, so they always give the newest version.

| App | Windows (.exe) | Ubuntu (.deb) |
|---|---|---|
| **Admin** (theatre server) | [CinePulse-Admin-Windows.exe](https://github.com/MNWITsupport/cine_pulse_v2/releases/download/installers-latest/CinePulse-Admin-Windows.exe) | [CinePulse-Admin-Ubuntu.deb](https://github.com/MNWITsupport/cine_pulse_v2/releases/download/installers-latest/CinePulse-Admin-Ubuntu.deb) |
| **Counter** (ticket desk) | [CinePulse-Counter-Windows.exe](https://github.com/MNWITsupport/cine_pulse_v2/releases/download/installers-latest/CinePulse-Counter-Windows.exe) | [CinePulse-Counter-Ubuntu.deb](https://github.com/MNWITsupport/cine_pulse_v2/releases/download/installers-latest/CinePulse-Counter-Ubuntu.deb) |

## New install

1. Download the file for your system and app (table above).
2. **Windows:** run the `.exe`. If SmartScreen warns, click **More info**, then **Run anyway**.
   **Ubuntu:** `cd ~/Downloads && sudo apt install ./CinePulse-Admin-Ubuntu.deb` (keep the `./`).
3. Open the app.
   - **Admin:** the first run downloads its database and server pack (about 80 MB, internet needed once).
   - **Counter:** it asks for the Admin PC's address, for example `http://192.168.1.20:3002` (port **3002**).

## Update an installed app (your data is kept)

| App | Windows | Ubuntu |
|---|---|---|
| **Admin** | Open the app and click **Update now** (app and server pack). No download needed. | Click **Update now** for the server pack. For the app itself, download the new `.deb` and run `sudo apt install ./CinePulse-Admin-Ubuntu.deb` again. |
| **Counter** | From version 1.0.2 it offers updates by itself. On 1.0.0 or 1.0.1, install the new `.exe` once. | Download the new `.deb` and install it again. |

## What the releases contain

| Release | Contents |
|---|---|
| `installers-latest` | The four fixed-name downloads above (always the newest) |
| `app-v*` / `counter-v*` | Every version of the installers, for history |
| `app-latest`, `counter-latest` | `latest.json`, used by the apps to check for updates |
| `runtime-*` / `runtime-latest` | Server packs (PostgreSQL, backend, web) and their manifests |
