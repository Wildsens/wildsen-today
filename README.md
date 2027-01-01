# WILDSEN | Today

**Your day, your style.** A customizable Android productivity companion for Obsidian.

[**Download official APK (current release 1.45)**](https://github.com/Wildsens/wildsen-today/releases/tag/v1.45) · [Latest release](https://github.com/Wildsens/wildsen-today/releases/latest) · [Product information and privacy](https://wildsens.github.io/)

## Choose your setup

Android Today uses an Obsidian vault accessible on your phone. The desktop Activity Timer plugin and Daily HUD are optional, independent tools. Wallpaper Sync only bridges Obsidian to the HUD on the same Windows PC; it is not an Android or cross-device sync service.

**Complete setup guides:** [English](docs/guide.en.md) · [Українська](docs/guide.uk.md) · [Русский](docs/guide.ru.md).

## Features

- Daily checklist and one-tap task completion
- Activity timer, full-screen focus mode and history
- Customizable colors, headers, app icons and widget wallpapers
- English, Ukrainian and Russian interfaces
- Local mode and optional Google Drive sync
- Optional General English (40 lessons), Technical English (365-day course), separate progress and offline adaptive review
- Daily and streak widgets, optional reminders, optional Fox/Wisp/Phantom companions with directional motion, petting and quiet focus
- Safer Markdown parsing and interrupted-write recovery; custom task statuses remain read-only

## Install

1. Open [Releases](https://github.com/Wildsens/wildsen-today/releases/latest) on your Android device.
2. Download the signed APK under **Assets**.
3. Open the file and follow Android's installation prompt. Android may ask to allow installation from your browser; you can revoke this permission afterward.
4. In Obsidian on Android create a disposable vault in shared device storage (not app-private storage), enable Daily Notes, create today’s note in `YYYY-MM-DD` format and add a simple `- [ ] Test task`.
5. Open Wildsen Today → Choose vault; select that exact vault root (contains `.obsidian`) and choose Phone only. Refresh to check the task. If prompted to allow writes, choose the same vault root, not its parent or the Daily folder.
6. Confirm checkbox and timer writes on the test note before connecting valuable data. Set Settings → Advanced for custom Daily Notes folder/date format.

Android 8.0+ is required; animated WebP companions need Android 9+. Version 1.45 APK: **117,825,301 bytes**, SHA-256: `adab0755a447c8c334d0106a41cb39d3c0b1753f5cd015f7485b8490a8b6494a`. Download only from GitHub and leave Play Protect active. Back up first; install updates over the previous official signed app rather than uninstalling or clearing its data. Physical handset and live vault testing remain pending.

Google Drive sign-in for new users is awaiting Google verification. Local mode remains available, independently of Google Drive. Drive requests broad access; do not bypass unverified-app warnings. Start in Phone only mode. This is an early public release; live sync and device-specific behavior have not been exhaustively tested.

## Companion projects

- [Wildsen Activity Timer for Obsidian](https://github.com/Wildsens/wildsen-activity-timer)
- [Wildsen Wallpaper Sync for Obsidian](https://github.com/Wildsens/wildsen-wallpaper-sync)
- [WILDSEN Daily HUD for Wallpaper Engine](https://steamcommunity.com/sharedfiles/filedetails/?id=3861554113)

## Safety and updates

Settings → Update app checks for official updates. The vault stays the source of truth; preserve timer markers and keep a separate backup. Lock screen task previews can expose private text. Clearing app storage or uninstalling may remove app-local progress.

## Support

Report bugs via [Issues](https://github.com/Wildsens/wildsen-today/issues). Do not include personal notes, access tokens, or private files in issue reports.

This repository distributes signed APKs and public documentation. The application source code and signing keys are not included.
