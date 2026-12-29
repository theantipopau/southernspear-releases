# Southern Spear — pre-alpha releases

Public download and update channel for **Southern Spear** pre-alpha builds.

## Download the launcher

[**Southern Spear Launcher v0.1.1**](https://github.com/theantipopau/southernspear-releases/releases/download/launcher-v0.1.1/SouthernSpearLauncher-0.1.1-win-x64.zip)
(Windows x64, single exe, no install needed — unzip and run `SouthernSpearLauncher.exe`)

The launcher checks for updates on every start. It reads [`channel/stable.json`](channel/stable.json):
when a newer game build is listed there, its main button becomes **UPDATE** and it downloads, verifies (SHA-256)
and installs the build silently, then starts the game.

The exe is not code-signed yet: Windows SmartScreen will warn on first run ("More info" → "Run anyway").

## Status (29 Dec 2026)

- **Game build:** none published yet (`"game": null` in the channel manifest). The first build appears here when an
  installer is produced. A GitHub release asset must be under 2 GB.
- **Launcher:** v0.1.1 — game auto-update, Play, account sign-in with a recovery code and player stats, server browser
  (reads `GET /v1/servers` from the backend). The backend address is fixed in the launcher
  (`http://127.0.0.1:8788`, the local test backend; **no production backend or public server registry exists yet**).
- No game servers are listed here. Nothing here is endorsed by the Australian Defence Force or any government;
  Southern Spear is a fictional work.

## Files

| path | purpose |
| --- | --- |
| `channel/stable.json` | update manifest the launcher reads on every start (schema 1: `game`, `launcher`: version, url, sha256, size, notes) |
| Releases → `v<version>` | game builds: `SouthernSpear-Setup-<version>.exe` (per-user Inno Setup installer) |
| Releases → `launcher-v<version>` | launcher builds: `SouthernSpearLauncher-<version>-win-x64.zip` |

## Publishing a new build

Run from the main project checkout (needs `gh auth login`):

```bash
python Tools/Release/publish_release.py --game-version 0.2.0 \
  --installer Build/Installer/SouthernSpear-Setup-0.2.0.exe --notes-file Build/Installer/release_notes.md --prerelease
```

The script creates the release, uploads the asset, updates `channel/stable.json` (URL, SHA-256, size, notes) and
pushes the commit. Launcher builds use `--launcher-version 0.1.2 --launcher-zip <zip>`.
