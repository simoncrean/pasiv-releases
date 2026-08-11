# Pasiv — releases

Public **download + auto-update channel** for [Pasiv](https://pasiv.network), the
desktop miner that turns idle CPU/GPU into crypto.

The Pasiv source lives in a private repo. Its release CI builds, signs, and
notarizes each version, then publishes the installers and the Tauri updater
manifest here as a GitHub Release:

- **Download:** grab the latest installer from **[Releases](../../releases/latest)**
  (macOS `.dmg`, Windows `.exe`, Linux `.deb`), or use the OS-aware buttons on
  [pasiv.network](https://pasiv.network).
- **macOS via Homebrew:**
  ```
  brew tap simoncrean/pasiv
  brew install --cask pasiv
  ```
- **Headless node (servers / homelab):** `curl -fsSL https://pasiv.network/pasivd.sh | sh`
  — hardened systemd unit, mines nothing until you claim it from the phone app.
- **Phone companion:** [iOS — TestFlight](https://testflight.apple.com/join/CxAf4K5h) ·
  [Android — signed APK](../../releases/latest/download/PasivCompanion.apk).
  Monitor and control every rig; approves headless nodes.
- **Auto-update:** the in-app updater reads
  `releases/latest/download/latest.json` from this repo, so installed apps update
  themselves. The same manifest drives the website's download buttons — a new
  release refreshes both live, with no redeploy.

Every asset is signed (minisign updater signature in `latest.json`; the macOS
`.dmg` is Apple Developer ID–signed and notarized). This repo holds no source
code — only published release artifacts.