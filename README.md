# CinePulse: downloads

This repository only hosts the downloadable files for **CinePulse Admin** and **CinePulse Counter**. There is no source code here.

## Download the latest version

These links never change. The files behind them are replaced on every release, so they always give the newest version.

| App | Windows (.exe) | Ubuntu (.deb) |
|---|---|---|
| **Admin** (theatre server) | [CinePulse-Admin-Windows.exe](https://github.com/MNWITsupport/cine_pulse_v2/releases/download/installers-latest/CinePulse-Admin-Windows.exe) | [CinePulse-Admin-Ubuntu.deb](https://github.com/MNWITsupport/cine_pulse_v2/releases/download/installers-latest/CinePulse-Admin-Ubuntu.deb) |
| **Counter** (ticket desk) | [CinePulse-Counter-Windows.exe](https://github.com/MNWITsupport/cine_pulse_v2/releases/download/installers-latest/CinePulse-Counter-Windows.exe) | [CinePulse-Counter-Ubuntu.deb](https://github.com/MNWITsupport/cine_pulse_v2/releases/download/installers-latest/CinePulse-Counter-Ubuntu.deb) |

## Current versions

These badges read the live release files, so they change by themselves after each release (allow a few minutes).

| Part | Version | How it updates |
|---|---|---|
| Admin app | ![Admin app version](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fgithub.com%2FMNWITsupport%2Fcine_pulse_v2%2Freleases%2Fdownload%2Fapp-latest%2Flatest.json&query=%24.version&label=version&prefix=v&color=blue) | Windows: **Update now** in the app. Ubuntu: install the new `.deb`. |
| Server pack (database, backend, web screens) | ![Server pack version](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fgithub.com%2FMNWITsupport%2Fcine_pulse_v2%2Freleases%2Fdownload%2Fruntime-latest%2Fruntime-manifest-win-x64.json&query=%24.version&label=version&prefix=v&color=blue) | **Update now** in the Admin, on Windows and Ubuntu. |
| Counter app | ![Counter app version](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fgithub.com%2FMNWITsupport%2Fcine_pulse_v2%2Freleases%2Fdownload%2Fcounter-latest%2Flatest.json&query=%24.version&label=version&prefix=v&color=blue) | **Update now** on its start screen, on Windows and Ubuntu. |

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
| **Counter** | **Update now** appears on the start screen when a newer version exists (also **App → Check for updates…**). | The same screen: **Update now** downloads the new `.deb`, installs it with apt and asks for your password. |

- **Counter 1.0.0 or 1.0.1** has no update screen. Install the Counter file from the table above once; after that it updates itself.
- The Counter's screens (selling, shifts, reports) come from the Admin's server pack, so the Admin's **Update now** updates them too.
- After updating, delete the old Windows desktop shortcut and make a new one so the new icon shows.

## What the releases contain

| Release | Contents |
|---|---|
| `installers-latest` | The four fixed-name downloads above (always the newest) |
| `app-v*` / `counter-v*` | Every version of the installers, for history |
| `app-latest`, `counter-latest` | `latest.json`, used by the apps to check for updates |
| `runtime-*` / `runtime-latest` | Server packs (PostgreSQL, backend, web) and their manifests |
