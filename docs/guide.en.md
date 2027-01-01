# WILDSEN Today — User guide

**Unified setup • Android 1.45 • Activity Timer 1.5.0 • Wallpaper Sync 1.0.2**

WILDSEN Today is an independent, free Android companion for Obsidian daily notes. It puts your tasks, focus timer and optional English practice on one screen. It is not an official Obsidian product, plugin or replacement for Obsidian. Keep Obsidian as your editor and your vault as your source of truth.

## 1. Install the official release

- [Version 1.45 release and changes](https://github.com/Wildsens/wildsen-today/releases/tag/v1.45)
- [Download signed APK](https://github.com/Wildsens/wildsen-today/releases/download/v1.45/Wildsen-Today-1.45.apk)

Android 8.0+ is required; Android 9+ is needed for animated WebP companions. The APK is approximately 117.83 MB; leave additional free space for installation. Download only from this repository. On Windows, verify the file before transferring it to your phone:

```powershell
Get-FileHash .\Wildsen-Today-1.45.apk -Algorithm SHA256
```

The SHA-256 must match exactly:

```
adab0755a447c8c334d0106a41cb39d3c0b1753f5cd015f7485b8490a8b6494a
```

Open the APK with your browser or Files app. Android may request permission for that app to install unknown apps. Grant only if you trust and have checked the download; revoke afterwards if desired. Do not disable Play Protect. Stop if Android warns of a harmful app or an unexpected signature. Existing users should install over the previous official signed version, not uninstall. Menu names vary by phone.

## 2. Prepare your Obsidian vault

1. Install [Obsidian](https://obsidian.md/download). Create a new local test vault, for example TodayDemo, in phone shared storage (e.g. Documents/TodayDemo). On Android choose Device storage, not Obsidian's app-private storage, if you want Today to access it.
2. In Obsidian, enable the core **Daily notes** plugin. Open its settings. For the first test, use date format `YYYY-MM-DD` and new file location `Daily` (create the folder first). Alternatively leave the folder empty to store daily notes at the vault root.
3. Open today's daily note in Obsidian. Add a simple checklist in source or live preview mode:

```markdown
## Tasks
- [ ] Read for 10 minutes
- [ ] Practise English
- [x] Plan the day
```

4. Save the note. Example path: `Daily/2027-01-01.md` on 1 January 2027. Use today's actual date, not the example. Your vault root is the folder containing both `.obsidian` and your notes; it is not the Daily folder.
5. Open WILDSEN Today, choose **Choose vault**, find that exact folder and confirm the Android folder picker. Choose **Phone only**. No Google account is required for this local flow.

Verify that the three test tasks appear. Use Refresh tasks to reload; **Open in Obsidian** takes you back to your editor. If the note is missing, create today's note in Obsidian first. Today reads existing Markdown task checkboxes, not arbitrary plugin-generated queries. Custom task statuses are read-only; do not force conversion.

## 3. Daily-note calendar and permissions

Today attempts to detect folder/date settings from `.obsidian/daily-notes.json`. If it cannot find today's note, open **Settings → Advanced**. Set Daily note folder to `Daily` (or empty for root), Date format to `YYYY-MM-DD` and Save override. Use automatic to restore detection. Choose simple date formats; not every advanced Moment.js token or community plugin's workflow is supported. Include exact folder capitalization. Don't rename or move an existing note just to make the app find it without first backing it up.

The first selection grants access to read your vault. To change checkboxes, tap a task in Today and accept **Allow task updates?**, then select the **same exact vault root** in Android's picker. First confirm the change on a test note in Obsidian. Timer writing also requests access via its own button. Folder permission covers files inside that selected folder, not just the one daily note; choose the smallest dedicated vault you want the app to access. Never grant a parent folder containing unrelated documents. Re-select the exact vault if automatic discovery originally found it inside a parent.

## 4. Focus timer

Open **Timer** from Today. Select **Allow local timer writes**, if prompted, and pick exactly the connected vault. Enter an activity label, e.g. Reading, and tap Start. Pause/resume with the main control; **Fullscreen focus** is an optional display mode. Tap **Save to daily note** when done and check **TODAY // SAVED SESSIONS**. Open the daily note in Obsidian to confirm the entry. The app maintains timer state in `All/systems/Activity Timer State.md`, and logs named sessions under `## Spending time on activities` in your daily note, using internal Markdown comments. Keep these intact. Discard timer does not save a session. Delete saved session asks which saved entry to remove; use with care. A missing note, revoked permission or unresolved conflict can prevent saving. Do not clear app storage to fix it before checking your notes and active session.

## 5. Widgets, streaks and companions

In Settings, select Home screen widget or Streak widget. Follow the launcher prompt; alternatively long press an empty space on your home screen, choose Widgets, find Wildsen Today and add one. Resize where supported. The task widget shows today's checklist progress. The streak widget uses amber for tasks, cyan for enabled English, and gray when today's streak has not yet been continued. Preview streak celebration is only a preview and does not grant progress. Widgets may refresh later due to Android power management.

Turn on **Hoodie companion** if you want one. Choose Fox, Wisp or Phantom, rename it and drag it to a comfortable spot. Direction-sensitive movement and emotion clips provide feedback; written reactions are optional, not voice calls. Version 1.45 also includes native petting/curiosity reactions and quiet focus mode. Turn off Interface animations in Settings if motion distracts you. Optional daily reminders and lock screen task display are controlled separately; keep lock screen tasks off if your notes are private.

## 6. Optional English course

Settings → English learning toggles the module. Open English from Today to work through a technical vocabulary lesson: study words and translations, then translation, gaps and written recall exercises. The General English course has 40 original lessons covering vocabulary, grammar, conversation and writing, alongside the existing 365-day Technical English course. They maintain separate progress. Optional offline adaptive review uses typed recall, feedback and confidence-based intervals. Use lesson navigation to revisit available days. The module can be disabled without erasing its local progress. It is not required to complete your tasks streak. Settings → Language changes the app interface independently (English, Ukrainian, Russian).

## 7. Updates and optional cloud sync

Settings → Update app checks for an official update and displays download progress. Read What's new, keep enough storage, and confirm Android's installer. If the update fails, note the error, retry on a reliable connection, and use the official release page if necessary. Never download an APK from a forwarded chat or delete your vault to make room. The update mechanism checks official metadata, SHA-256 and signing certificate. It cleans its own temporary update files rather than user notes.

Local mode is the recommended starting point. Google Drive sync is optional, separate from Obsidian Sync, and Google's OAuth verification is pending. It requests a broad Drive scope; do not proceed with unknown-app warnings or grant access to an account with important documents just to test it. Prefer Phone only until verification is confirmed. If later testing sync with approved access, back up both copies, use a dedicated vault, review any conflict before resuming writes, and avoid running several simultaneous sync tools on the same folder. Disconnecting Today's vault leaves notes in place but clears its pairing and previews.

## 8. Safety, troubleshooting and support

- Back up your vault (including hidden configuration) before installing a new release or experimenting with sync. Keep a protected, independent copy; a synced folder alone is not a backup.
- Your notes remain local in Phone only mode; optional update and companion downloads can use the network. Google Drive is a separate opt-in. App preferences and English/streak progress can be lost when clearing app storage or uninstalling; no complete progress backup is promised.
- **Nothing appears:** create today's note in Obsidian, check the exact path in Advanced and refresh. If necessary reconnect the vault. Don't point at a system or parent folder.
- **Checkbox or timer won't save:** grant write access for the exact connected root, check conflicts and open the note in Obsidian. Don't repeatedly overwrite the same file from different apps.
- **Install blocked:** verify official APK and signature; keep Play Protect active. Don't install an unsigned development build or bypass security policy.
- **Widget unavailable:** check launcher support, add via the widget picker and grant notifications only if needed.
- **Companion performance:** turn off animations or the companion. On Android 8, static appearance can be expected.
- **Report a bug:** [GitHub issues](https://github.com/Wildsens/wildsen-today/issues). Include app version, Android version, device model if comfortable, a description, reproduction steps, expected/actual behaviour and a redacted screenshot. Never post real notes, vault archives, account tokens, emails or private notifications. Use a disposable test vault for examples.

[Project repository](https://github.com/Wildsens/wildsen-today) · [Product and privacy](https://wildsens.github.io/) · [Privacy policy](https://wildsens.github.io/privacy.html) · [Terms](https://wildsens.github.io/terms.html)

Official reference: [Obsidian on Android](https://obsidian.md/help/android), [create a vault](https://obsidian.md/help/vault), [daily notes](https://obsidian.md/help/Plugins/Daily%2Bnotes), [how notes are stored](https://obsidian.md/help/How%20Obsidian%20stores%20data), [Google Play Protect](https://support.google.com/android/answer/2812853).

Release-specific guide. App labels may differ slightly in translated interfaces. Free access is not conditional on financial support.

## 9. Choose your desktop setup

These are four separate components; install only the ones you need.

| Component | Use | Required companions? |
|---|---|---|
| Android Today 1.45 | Local daily notes, timer, optional courses and companions | Phone-accessible vault; desktop plugins and wallpaper not required |
| Activity Timer 1.5.0 | Timer inside Obsidian | Obsidian 1.5.0+; no wallpaper or APK required |
| Daily HUD | Wallpaper Engine desktop checklist | Wallpaper Engine on Windows; standalone checklist works without Obsidian |
| Wallpaper Sync 1.0.2 | Optional live checklist connection | Windows Obsidian 1.5.0+ and Daily HUD on the same PC |

None of the plugins installs the Android app. The desktop bridge is not a phone-to-PC sync service. If you independently synchronize your vault between devices, wait for updates to complete before editing the same file elsewhere. Use a disposable vault for first tests.

## 10. Install Wildsen Activity Timer

1. In desktop Obsidian, open or create your test vault. Set Daily Notes as described in section 2 and create today's note.
2. Visit [Activity Timer 1.5.0](https://github.com/Wildsens/wildsen-activity-timer/releases/tag/1.5.0). Under Assets download [main.js](https://github.com/Wildsens/wildsen-activity-timer/releases/download/1.5.0/main.js), [manifest.json](https://github.com/Wildsens/wildsen-activity-timer/releases/download/1.5.0/manifest.json) and [styles.css](https://github.com/Wildsens/wildsen-activity-timer/releases/download/1.5.0/styles.css). Do not substitute the automatic Source code archive.
3. In your vault create `.obsidian/plugins/wildsen-activity-timer/` (default Obsidian configuration folder; use your configured folder if different). Put the three files directly inside, not another nested folder. Windows may hide file extensions and hidden folders.
4. Review the plugin source and the permissions; only if you trust it, turn off Restricted Mode in Obsidian Settings → Community plugins, reload/reopen Obsidian if necessary, and enable **Wildsen Activity Timer**. These are manual releases, not a claim of community directory approval.
5. In Obsidian select the Activity Timer ribbon icon, or press Ctrl+P and run **Open Activity Timer**. Enter a name or choose a recent activity; click START, pause/resume as needed, then SAVE. FOCUS / FULL SCREEN hides controls; tap the clock to return. Inspect today's note and the saved-session history.

Both the plugin and Android app use ordinary Markdown for timer records. The plugin stores active state in `All/systems/Activity Timer State.md` and adds uniquely marked session lines. Keep these markers. Do not run competing timers or edit the same active state on different devices simultaneously. Distinct vault copies are independent unless you separately configure synchronization. The plugin manifest does not require desktop mode; this guide covers desktop and does not promise physical mobile testing.

## 11. Install the Daily HUD and pair local Obsidian

**Wallpaper only:** you need an existing Steam installation and Wallpaper Engine on Windows. Open [WILDSEN | Daily HUD, Workshop item 3861554113](https://steamcommunity.com/sharedfiles/filedetails/?id=3861554113). If the listing is available, subscribe through Steam and wait for the download. Open Wallpaper Engine → Installed, choose the HUD, apply it to the desired monitor, and use its local checklist. No plugin is needed in standalone mode. Wallpaper Engine itself is a separate product.

**Optional live pairing:**

1. Download [Wallpaper Sync 1.0.2](https://github.com/Wildsens/wildsen-wallpaper-sync/releases/tag/1.0.2): [main.js](https://github.com/Wildsens/wildsen-wallpaper-sync/releases/download/1.0.2/main.js) and [manifest.json](https://github.com/Wildsens/wildsen-wallpaper-sync/releases/download/1.0.2/manifest.json).
2. Put them directly in `.obsidian/plugins/wildsen-wallpaper-sync/` in the desktop test vault. Review code; then enable Wildsen Wallpaper Sync in Settings → Community plugins.
3. Create/open today's daily note with at least one real Markdown checkbox in Obsidian. Keep Obsidian open in that vault.
4. Press Ctrl+P in Obsidian, run **Pair wallpaper with local code**. Open Daily HUD → LOCAL SYNC / SETTINGS → **Pair local Obsidian**, then **Send to Obsidian**. Ignore the older Copy button if present.
5. Compare the final eight characters in the two pairing displays. If they match and you initiated this request, click **Pair wallpaper** in Obsidian, then **Connect** in Daily HUD. Never share the actual code, and cancel unexpected or mismatched prompts. The pairing window expires after two minutes; start again if it closes.
6. In the HUD change one harmless test checkbox and check the actual note. Then change it in Obsidian and check the HUD. To add a task using a keyboard, run **Open synchronized task editor** from Ctrl+P in Obsidian.

The bridge is restricted to loopback `127.0.0.1:17841`, requires a local bearer credential, checks task revision and operates on today's note only. No forwarding, router changes or cloud server are necessary. Re-pairing rotates the credential; other wallpapers may need to pair again. A PC with the plugin disabled/closed cannot serve the HUD; this is not cross-device synchronization.

## 12. Desktop troubleshooting, updates and removal

- **Plugin missing:** confirm Obsidian 1.5.0+, correct vault configuration folder, exact plugin subfolder and expected files. Reopen Obsidian; review the code before enabling. Do not disable Restricted Mode for an unknown plugin.
- **HUD missing:** finish Steam Workshop download, verify Installed wallpapers, restart Wallpaper Engine if needed. If the Workshop page is unavailable, use the project's README to check the official link; do not install unofficial copies.
- **No connection:** keep both apps on the same Windows PC, open the correct note/vault, retry pairing privately. Check if another bridge/service already occupies port 17841; close only a known conflicting service you control. Do not open firewall ports or expose loopback externally.
- **No tasks:** use real Markdown checkbox lines; ensure today's filename/folder matches Daily Notes settings. Front matter and fenced code are ignored. If a revision conflict appears, refresh/reopen the note and review changes before trying again.
- **Timer fails:** back up the vault; confirm write access and note existence. Save once and verify the log before retrying. Resolve sync conflicts first, don't erase the active-state file.
- **Updating plugins:** back up, disable the specific plugin, download all files from the same official release, replace identical filenames inside that plugin folder, then re-enable. No automatic update mechanism is promised.
- **Removing:** for Daily HUD choose Disconnect, then disable Wallpaper Sync; remove only its plugin installation files if desired, not your notes. If removing the wallpaper, unsubscribe in Steam and select another wallpaper. Stop/save any active timer before disabling/removing Activity Timer. Keep timer logs and the state file unless you explicitly intend to remove them. On Android disconnect the selected vault and revoke permissions; app uninstall/clear storage may erase local app progress. Back up first.
- **Report issues:** [Activity Timer](https://github.com/Wildsens/wildsen-activity-timer/issues), [Wallpaper Sync](https://github.com/Wildsens/wildsen-wallpaper-sync/issues), [Android Today](https://github.com/Wildsens/wildsen-today/issues). Record versions, OS, synthetic reproduction steps and redacted images only. Never expose real notes, bearer credentials, pairing codes, account information or actual vault screenshots.

Official references: [Obsidian community plugins](https://obsidian.md/help/community-plugins), [plugin security](https://obsidian.md/help/plugin-security), [Obsidian plugin development/install folder](https://docs.obsidian.md/plugins/build), [Wallpaper Engine help](https://help.wallpaperengine.io/). These instructions were reviewed against public release documentation; they are not a new physical-device test or security certification.
