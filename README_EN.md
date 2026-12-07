<div align="center">

# Galaxy Font

**Change the system font on your Samsung phone: download, build, apply — all in one app.**

Root once to register, then never again — reboots and OTA updates are fine

[![Release](https://img.shields.io/github/v/release/laobaibaibai-maker/GalaxyFont?style=flat-square&color=1428A0)](https://github.com/laobaibaibai-maker/GalaxyFont/releases)
[![Android](https://img.shields.io/badge/Android-8.0%2B-3DDC84?style=flat-square&logo=android&logoColor=white)](#download)
[![APK](https://img.shields.io/badge/APK-34.4%20MB-lightgrey?style=flat-square)](#download)
[![Root](https://img.shields.io/badge/Root%20%2F%20UID%201000-dual%20channel-FF6B00?style=flat-square)](#three-ways-to-change-the-font)
![Langs](https://img.shields.io/badge/EN·简体·繁體-3%20languages-4B8BBE?style=flat-square)

<img src="docs/screenshots/share-library.jpg" width="15%" alt="Shared font library" />&nbsp;
<img src="docs/screenshots/home.jpg" width="15%" alt="Installed fonts and channel switch" />&nbsp;
<img src="docs/screenshots/online-library.jpg" width="15%" alt="Online font library" />&nbsp;
<img src="docs/screenshots/queue.jpg" width="15%" alt="Pending install list" />&nbsp;
<img src="docs/screenshots/root-tools.jpg" width="15%" alt="Bundled temporary-root kit" />&nbsp;
<img src="docs/screenshots/about.jpg" width="15%" alt="About" />

</div>

---

## What is this

A system font changer for Samsung Galaxy phones. Import a TTF / OTF, tune weight and size, pack it into a font package the system accepts, then apply it to the whole device — home screen, settings, WeChat, and most third-party apps follow along.

There are three channels: **Temporary Root**, **System Identity (UID 1000)**, and **Root-free (Knox)**. Samsung has patched the root-free path, so in practice the first two are what work today — and System Identity only needs root once, at registration. After that, reboots and OTA updates don't need root anymore.

Galaxy Font is split out of **App Freezer**: most people only want to build and apply fonts, not the app-freezing toolkit, so it ships as its own clean app.

No login, no sign-up, no data collection.

## What it does

**Build fonts**

- Imports TTF / OTF only — other formats are rejected outright (no `.ttc`, no archives, no images)
- Font editor: weight, size, baseline, spacing, with live preview on the right
- Custom preview text: change it once and the editor, the build preview, and the online library all follow
- Batch build: drop a pile of fonts into a queue and it runs in the background, surviving page switches
- Finished fonts go straight to the install list — one tap to apply

**Apply fonts**

- **Root mode**: writes system fonts directly under temporary root; persists until you switch back
- **System Identity (UID 1000) mode**: register a small host package into the system once with temporary root, then call Samsung's official `misc_policy` interface as `system`. Survives reboots and OTA updates — only a factory reset or manual "Restore" breaks it
- Each channel tracks its own current font and apply state; switching back and forth doesn't cross-contaminate
- Automatic residue scan and clean before every apply, so you don't apply a new font on top of leftovers
- Pick "apps that must follow globally" (WeChat official accounts and the like) and they get force-restarted so the new font takes effect

**Online library**

- 400+ fonts in the online library, 130+ in the shared library, searchable by name and filterable by downloaded / not downloaded
- Download → preview → build → apply, one continuous flow
- Font packages can be shared: send a built font to someone else and they can import it directly

**Extras**

- **Residue detection**: scans `/data/app_fonts` for leftover font directories, lists them, one-tap clean, then re-scans to verify
- **Font anomaly protection**: if the device ever boots into safe mode, the host restores the default font and cleans residue automatically
- **Font weight tuning**: system-level weight adjustment (up to 600), no adb, no commands
- **Custom app icon**: change Galaxy Font's own icon and label without a second launcher
- In-app update check, runtime log, one-tap log upload (type a sentence and it goes straight to the author)
- Simplified Chinese / Traditional Chinese / English, follows system light and dark

## Three ways to change the font

| Channel | Requires | After reboot | Best for |
| --- | --- | --- | --- |
| **Root** | Temporary root (KernelSU / DFRoot / GhostSam / Samsung Root) | Need root again before the next change | You already have root, most direct |
| **System Identity (UID 1000)** | One-time temporary root to register | No root needed, works directly | Long-term, root-free |
| **Root-free (Knox)** | Nothing | — | Patched by Samsung, entry removed |

The temporary-root kit is bundled: three options in the "More" page, one tap to install, no hunting for APKs. The risk notice has to be accepted once before first use.

## How to use

1. Install the app, open "More", install one of the temporary-root kits, and follow its tutorial to get temporary root
2. If you want to stay root-free, switch to "System Identity" on the main screen and tap "Acquire" — one root session registers it, then reboot as prompted
3. Get fonts one of three ways: import your own TTF / OTF, download from the online library, or import a shared package
4. Tap "Build", wait for the queue, then tap "Apply" in the installed list
5. If some app still shows the old font, tick it in "apps that must follow globally" — the app will restart it for you

## Download

Grab the latest from [Releases](https://github.com/laobaibaibai-maker/GalaxyFont/releases):

| Version | File | Size | Date |
| --- | --- | --- | --- |
| **2.7.6** | `FreezerFont-2.7.6.apk` | 34.4 MB | 2026-11-12 |

You'll need to allow "install from unknown sources". Android 8.0+ installs fine; in practice One UI 8.5 and newer on Samsung devices is recommended.

Every earlier build is in [Releases](https://github.com/laobaibaibai-maker/GalaxyFont/releases) with its own notes (APK files keep the `FreezerFont` prefix; the app name and package ID are unchanged); the full per-version history is in [CHANGELOG.md](CHANGELOG.md) (Chinese).

## FAQ

**WeChat official-account pages still show the old font after applying?**
Those pages read fonts inside their own rendering layer instead of the system path. Tick WeChat under "apps that must follow globally" — the app force-restarts it and the pages pick up the new font. A few Flutter-rendered pages simply can't be changed; that's expected.

**It says "System Identity not acquired"?**
That needs one temporary-root session: switch to "System Identity" on the main screen and tap "Acquire". Reboot as prompted after registration, and you won't need root for font changes again.

**It booted into safe mode, or the font looks broken?**
The host package receives a boot broadcast and restores the default font, clearing residue; one more manual reboot leaves the device clean. System Identity carries a very small chance of preventing boot, in which case only a factory reset recovers — so read the full risk notice before tapping "Acquire".

**Should I restore the font before uninstalling?**
Yes. Tap "Restore default" in the app first, then uninstall. Uninstalling directly leaves the system package registration and residue directories behind.

**Does the font survive an OTA update?**
System Identity does. Root mode may lose it if the update rewrites the font partition — just apply again.

## Notes

- **Font changes touch the system font path**: Root mode writes to the mounted system font directory; System Identity goes through Samsung's own font interface. Neither modifies system partition files.
- **System Identity edits system package records**: there is a very small chance it prevents boot, in which case only a factory reset recovers. A full risk notice is shown before "Acquire".
- **Safe-mode recovery is a safety net, not magic**: one more reboot is still needed afterwards.
- **Everything stays local**: fonts, settings, and logs live on the device. A log is sent only when you tap "Upload log", and it contains the log text plus the sentence you typed.

## Changelog

### 2.7.6 · 2026-11-12

- New "Residue detection": scans `/data/app_fonts` for leftover font directories, lists them, one-tap clean, re-scans to verify
- New "Auto-clean residue before apply" switch (on by default): clean first, then apply; leftovers that can't be removed only warn, never block
- System Identity mode supports residue detection and cleaning too — runs through the host when there's no root
- Fixed font changes failing after reboot on some devices: if the font interface registers late at boot, the app now waits (up to ~3 minutes) instead of wrongly reporting "interface missing"
- Runtime log now records every wait round and every clean result

### 2.7.5 · 2026-10-29

- Fixed System Identity mode doing nothing: the pre-apply "service probe" could never return under the host's identity, so the real font call was never sent
- The probe is no longer a gate — the app reads `misc_policy` state once and records "service missing / blocked / rejected by Knox" separately
- New interface capability check: if the interface genuinely doesn't exist on a device, "Acquire" says so up front
- When the host channel is blocked by the system, the app falls back to `su 1000` once and notes that this run depended on root

### 2.7.4 · 2026-10-28

- Fixed System Identity showing "not active" after a hard reboot: the host package now uses the standard two-level `/data/app/~~xxx/` layout so boot scans stop deleting it
- Automatically switches to the channel after a successful acquire
- Fixed false "not authorized in KernelSU" reports in System Identity mode
- Reboot dialog now offers Later / Soft reboot / Hard reboot

Full history from 2.2.0 is in [CHANGELOG.md](CHANGELOG.md).

## Scope

This tool is only for changing the system font on devices you own and for building and importing font packages.

Do not use it for anything illegal, infringing, authorization-bypassing, or that weakens device security. Changing the system font modifies system behaviour and carries a risk of boot failure or safe mode; any device damage or data loss caused by using this tool is the user's own responsibility.

Font copyrights belong to their respective authors. This tool only provides build and install capabilities and takes no responsibility for the origin or licensing of fonts you import.

Full terms in [DISCLAIMER.md](DISCLAIMER.md).

## Credits

- Online library fonts come from Coolapk and public shares; copyright belongs to the original authors
- Temporary-root kits: **KernelSU**, **DFRoot**, **GhostSam** (Coolapk 月遇從云), **Samsung Root** (Coolapk 大尾巴狼＿)
- System Identity is built on Samsung's `misc_policy` interface

Author: 老白白 (same name on Coolapk and Xiaohongshu)
