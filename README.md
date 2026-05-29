# Heaven — Releases

Public distribution channel for **Heaven** (the YouTube channel automation studio).

The application source lives in a separate **private** repository. This repo exists
only to host installers and the auto-updater manifest as **GitHub Releases**.

## What's here

- Nothing large is committed to git. Installers (`Heaven_x.y.z_x64-setup.exe`) and the
  updater manifest (`latest.json`) are attached as **Release assets**, not source files.
- The desktop app checks this repo's "latest" release on launch and self-updates.

## Download

Grab the newest installer from the [Releases page](../../releases/latest).

## How a release is published

1. Bump `version` in the app's `tauri.conf.json` and build (signed) installers.
2. Create a new GitHub Release here tagged `vX.Y.Z`.
3. Upload the installer + `latest.json` as assets.
4. Existing installs detect the new version and update automatically.
