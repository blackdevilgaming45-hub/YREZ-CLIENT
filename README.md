# YREZ CLIENT

YREZ CLIENT is a black-and-red themed build of the Polyfrost OneClient launcher
(OneLauncher). It is based on upstream tag `oneclient-2.16.1`
(commit `e738553a48b8265617bc50c0a6744237df6ef7c6`) and keeps the original
Minecraft 1.8.9 setup, loader, mods, configs, HUD, login, downloads, updates and
Java settings. The in-game OneConfig (Right Shift) menu keeps its own YREZ theme.

This repository is a modified version of https://github.com/Polyfrost/OneLauncher
and is licensed under GPL-3.0-only, like the original. Copyright belongs to
Polyfrost Inc. and the Polyfrost contributors. YREZ CLIENT is not an independent
launcher and does not claim to be.

## Branches

- `main`: this file and the build workflow.
- `yrez-client`: the complete modified source tree. The workflow publishes it.

## Windows build

Run the **YREZ CLIENT Windows Build** workflow (Actions tab or
`workflow_dispatch`). It builds on `windows-latest` and uploads one artifact,
`YREZ-CLIENT-Windows-x64`, with:

- `YREZ-CLIENT-Setup.exe` - NSIS installer with the app-local VC++ runtime
- `YREZ-CLIENT-Portable.exe` - standalone app binary
- `YREZ-CLIENT-Portable.zip` - portable folder (app binary + VC++ runtime DLLs)
- `SHA256SUMS.txt`, `launch-test.txt`, `build-info.txt`

Local build steps are the same as upstream:

```
cargo build --release --bin oneclient_app --locked
python distribution/windows/bundle-crt.py --arch x64
cargo packager --release --formats nsis --verbose
```
