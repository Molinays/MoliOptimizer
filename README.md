<p align="center">
  <img src="docs/images/logo.png" alt="MoliOptimizer" width="96" height="96">
</p>

<h1 align="center">MoliOptimizer 5.4</h1>

<p align="center">
  <strong>User guide.</strong><br>
  Scan your PC, apply only the optimizations you pick, back up and restore. + Ram Gaming Optimization
</p>

<p align="center">
  <img alt="Windows" src="https://img.shields.io/badge/WINDOWS-7%20%7C%2010%20%7C%2011-0078D4?style=flat-square&logo=windows&logoColor=white">
  <img alt="Version" src="https://img.shields.io/badge/VERSION-5.4.8-2563EB?style=flat-square">
</p>

---

## Contents

1. [Which file to download](#1-which-file-to-download)
2. [First launch](#2-first-launch)
3. [The Optimizations screen](#3-the-optimizations-screen)
4. [Debloat, Privacy, Performance, Services, Startup, Cleanup](#4-debloat-privacy-performance-services-startup-cleanup)
5. [App Store](#5-app-store)
6. [ISO](#6-iso)
7. [Playbook](#7-playbook)
8. [Activation and Office](#8-activation-and-office)
9. [Dangerous](#9-dangerous)
10. [Run Script](#10-run-script)
11. [Restore](#11-restore)
12. [Updates](#12-updates)
13. [Questions and common issues](#13-questions-and-common-issues)
14. [License](#14-license)

---

## 1. Which file to download

Each package is **a single `.exe`**: no extra files, no installer, no folders next to it. Copy the exe wherever you like and double-click it.

| File | Interface | Windows | Notes |
|---|---|---|---|
| **[MoliOptimizer.exe](dist/v5.4.8/MoliOptimizer.exe)** | Web (HTML) | 10 and 11, 64-bit | Uses WebView2: if it is missing, as on a freshly installed Windows, the app downloads and installs it from Microsoft at first start. The recommended file on modern PCs. |
| **[MoliOptimizerFast-IT.exe](dist/v5.4.8/classic/MoliOptimizerFast-IT.exe)** | Classic, Italian | 7, 8.1, 10 and 11 | No WebView2. Needs PowerShell 5.1, included in Windows 7 and later. |
| **[MoliOptimizerFast-EN.exe](dist/v5.4.8/classic/MoliOptimizerFast-EN.exe)** | Classic, English | 7, 8.1, 10 and 11 | Same as above, with an English interface. |

Verify downloads with the [SHA-256 checksums](dist/v5.4.8/SHA256SUMS.txt).

- There is nothing to install and no service keeps running after you close the app.
- If Windows shows **"Windows protected your PC"**, click **More info → Run anyway**: the exe is not digitally signed. Check it against the [published SHA-256 checksums](dist/v5.4.8/SHA256SUMS.txt) before running it (see [Questions and common issues](#12-questions-and-common-issues)).
- The Fast editions ask for administrator rights at startup (UAC). The Web edition asks on its first screen, before the scan. If you decline, you can try again or continue in read-only mode.

---

## 2. First launch

1. Start the exe and confirm the administrator prompt, if it appears.
2. The interface opens as soon as it is ready while the read-only PC scan continues in the background.
3. You can browse the app during the scan; applying system changes stays paused until the personalized plan is ready.

The initial scan is **read-only**: it reads hardware, disks, installed apps, services, startup entries and caches. It changes nothing.

---

## 3. The Optimizations screen

<p align="center">
  <img src="docs/images/readme-01-piano.png" alt="Optimizations screen with a personalized plan" width="1000">
</p>

At the top there are three tiles: **PC score**, **free RAM** and **recoverable cache**. Below them are the tabs with every available item.

| Tab | What it contains |
|---|---|
| **For your PC** | The recommended plan, built from your hardware and the real state of the PC. |
| **Debloat** | Preinstalled Windows apps you can remove. |
| **Privacy** | Telemetry, advertising ID, suggestions, history, AutoPlay and similar items. |
| **Performance** | Power plan, Game Mode, TRIM, animations, network latency and hardware tweaks. |
| **Services** | Windows services with the recommended startup type. |
| **Startup** | Programs that start with Windows; marks entries and services whose program no longer exists. |
| **Cleanup** | Temporary files, app and developer caches, old update installers and leftovers; duplicate power plans and drive optimization. Heavy operations warn you if a game is running. |
| **Restore** | Back to the backup or to Windows defaults. |

**How to apply something**

1. Tick the items you want (or **Select all**).
2. Click **Apply recommended** for the plan items, **Apply all** for every selection across the tabs, or **Apply** inside a single tab.
3. Confirm the summary.
4. Read the result in the results window and in the **Console** at the bottom: every item reports `OK` or the reason it failed.

Changes need administrator rights, granted once on the first screen. In read-only mode, or if the administrator session closes after 45 minutes of inactivity, the app asks again when you apply something.

Nothing is applied without an explicit selection and a confirmation.

---

## 4. Debloat, Privacy, Performance, Services, Startup, Cleanup

**Debloat** — select the apps and click **Apply**. Removed apps cannot be restored automatically: reinstall them from Microsoft Store. Protected or non-removable items are reported, not counted as done.

**Privacy and Performance** — every item shows the value that will be written. After applying, the value is read back: a failure is never reported as success.

**Services** — pick the startup type (automatic, manual, disabled) and apply. The service is stopped when needed and the final state is verified.

**Startup** — disable entries you do not need. The entry is disabled through `StartupApproved`, without deleting the program.

**Cleanup** — select the items (or the app caches found by the scan) and click **Apply**. The result shows the space actually freed; folders in use may be skipped.

**RAM** — the Memory section shows current usage and offers two profiles; it is separate from the optimizations.

- **Gaming (no lag)** — the default. Trims only background programs over 64 MB that were idle during a one-second CPU sample. The window in use, the Windows shell, games, anti-cheat, game launchers and streaming tools are left alone, as are the standby list and the file cache, so there is no 3–5 second slowdown afterwards.
- **Deep clean** — the full multi-pass clean: registry and hive, standby/modified/inactive lists, combined pages, system file cache and every process working set. It recovers more RAM, but the first seconds afterwards can feel slow.

It can also **re-optimize automatically**: turn on **Re-optimize automatically**, pick the profile to repeat in the selector and choose the interval in seconds (30 to 86400, with the equivalent in minutes next to it). You can also make it run only when free RAM drops below 2, 4, 6 or 8 GB. The app then repeats that profile on its own. A red **Stop** button appears while the interval is active. The setting is saved and restored at the next start. While waiting the timer does not poll: it wakes up only at the chosen interval, the RAM readout is refreshed only while this section is open, and no background loop runs. In the web edition the automatic run uses the **administrator session** already active (Request admin); without it the run is skipped instead of showing repeated UAC prompts.

**Games** — the Games section has profiles for 33 competitive FPS and PvP titles and detects the installed ones. Each profile separates what the app applies (GPU preference on PCs with two or more cards, fullscreen-optimization flag, existing entries in the game's configuration file where that is tolerated, always with a backup and an undo) from the settings to change in the game. It also checks display refresh rate, background recording, Game Mode, GPU scheduling, memory speed and driver age. No injection and no changes to game processes; no FPS percentage is promised. Criteria and sources: [docs/game-profiles-sources.md](docs/game-profiles-sources.md).

---

## 5. App Store

<p align="center">
  <img src="docs/images/readme-04-app-store.png" alt="App Store with the program catalog" width="1000">
</p>

A catalog of popular programs installable with **winget**: browsers, Windows and developer tools, office and PDF apps, creative software, media players, security tools, communication apps, cloud clients and game launchers. Examples include Chrome, Firefox, 7-Zip, Microsoft 365, Adobe Acrobat Reader, Visual Studio, Android Studio, Figma, Spotify, Steam and Minecraft Launcher.

The catalog contains 280 apps. Their icons are bundled locally so the cards still have artwork when you are offline.

1. Search by name or pick a category.
2. Select one or more cards.
3. Click **Install**.
4. winget downloads and installs the programs from their official sites; the result appears in the Console.

The catalog is curated from packages available in the winget community repository; availability and publisher terms depend on each package. If winget is missing, as on a freshly installed Windows, the app downloads it from Microsoft's official GitHub repository (about 300 MB), checks the Microsoft signature and installs it in the background at startup, on Windows 10 1809 or later. You can keep using the app meanwhile. The App Store only installs the programs you select: it does not update or remove what is already installed.

---

## 6. ISO

<p align="center">
  <img src="docs/images/readme-05-iso.png" alt="ISO catalog with Linux distributions and recovery systems" width="1000">
</p>

A list of ISO images to install or try a system, with a link to the **official vendor download**. It includes Windows, Linux distributions, gaming distros and recovery tools.

1. Search by name or filter by category (`OS`, `Linux`, `Gaming`, `Security`, `Server`, `Recovery`).
2. Click **Download** on a card: the official page opens in your browser.
3. Write the ISO to a USB drive with Rufus (available in the App Store) or with the tool the vendor provides.

MoliOptimizer does not download or host ISOs: it only opens the official page.

---

## 7. Playbook

A collection of community guides, projects and tools, with search and filters. Each card opens the project page. It is reference material: nothing is executed automatically.

---

## 8. Activation and Office

<p align="center">
  <img src="docs/images/readme-03-attivazione.png" alt="Activation tab with Windows and Office status" width="1000">
</p>

This tab reads the real license state: edition, version and build, channel, partial key, expiry and the time of the last check. If Windows is already activated it says so and the button becomes **Re-confirm activation**.

- **Check status** reads the license again.
- **Re-confirm activation / Activate online** runs `slmgr.vbs /ato`, Microsoft's official tool.
- **Change Windows edition** opens `changepk.exe`.
- **More options** collects the official links: activation settings, support, Store, license details.
- **Office / Microsoft 365** shows whether Office is installed and its license state. If it is missing, **Install Office** uses winget to install the official Microsoft package; **Official page** opens the Microsoft site.


---

## 9. Dangerous

<p align="center">
  <img src="docs/images/readme-02-pericolosa.png" alt="Dangerous zone with Windows account and extreme optimizations" width="1000">
</p>

The dangerous zone holds the extreme items (Windows Update, search, printing, remote desktop, telemetry, hardware tweaks). The items in the list are saved in the backup and can be undone with **Restore**, but they can break Windows features: read them before applying.

### Full removal (irreversible)

These two actions **cannot be undone with Restore**. Back up your data first.

**Uninstall all Microsoft Store apps** removes every Store app for all users, including the ones you installed, together with the data stored inside them. You see the exact list before confirming. Microsoft Store, winget, display languages, codecs, Windows Security and driver control panels (NVIDIA, AMD, Intel, Realtek...) are kept, so you can reinstall what you need.

**Tiny10 Mode** strips Windows down to the minimum. It requires Windows 10 (1809 or later) or 11, can take more than half an hour and starts only after you type `TINY10`.

| Step | What happens | Restore |
|---|---|---|
| Microsoft Store apps | All removed, including the Store | No |
| Microsoft Edge | Browser uninstalled; WebView2 stays | No |
| OneDrive | Program uninstalled; your files stay. Skipped if Desktop, Documents or Pictures are inside OneDrive | No |
| Optional features | Internet Explorer, Media Player, WordPad, Paint, fax and scan, speech, face and handwriting recognition | No |
| Services | Telemetry, Xbox, maps, indexing, Remote Desktop and similar disabled | Yes |
| Privacy and tasks | Every tweak in the Privacy tab, plus visual effects and background apps | Yes |
| Deep cleanup | Temporary files, caches, old component versions; installed updates can no longer be uninstalled | No |

File Explorer, Settings, network, audio, printing, Windows Update, Microsoft Defender, winget, drivers, your programs and your files are kept. If one step fails the others continue, and the summary lists what failed. Restart Windows when it finishes. Edge is removed too: install another browser first, or later from the **App Store** page. To get the Store back, run `wsreset -i`.

### Windows account

At the top of the tab you manage the account you sign in with:

- **Sign out of the Microsoft account.** If the account is linked to Microsoft, this button opens the official Windows screen to **switch to a local account**. Windows asks for the Microsoft account password and the **new user name**: that is where you choose the name. MoliOptimizer does not know or ask for your password.
- **Rename local account.** If the account is already local, type the new name in the field and click **Rename local account**. Administrator rights are required. The profile folder (`C:\Users\...`) keeps its name: sign out and back in to use the new name.

If the account is already local, the sign-out button stays disabled: there is nothing to unlink.

---

### Windows Update profiles

The Dangerous tab includes three Windows Update profiles. Review the description before choosing one: pausing updates can delay security fixes. The app asks for confirmation, saves the previous settings and provides a targeted restore action.

---

## 10. Run Script

The **Run Script** page accepts PowerShell code or an HTTPS URL. Load the preview first and inspect the exact code that will run. Execution requires administrator rights and a separate confirmation; arbitrary scripts can make irreversible changes, and this feature does not create an automatic backup. Run only code you understand and trust.

---

## 11. Restore

The Restore tab offers two paths:

- **Restore** returns registry, services, startup entries and power settings to the state saved before the optimizations.
- **Defaults** removes the applied tweaks and restores the typical Windows values.

Before changes are made, a Windows restore point is also created when possible. Apps removed with Debloat do not come back with a restore: reinstall them.

The backup is stored in `%ProgramData%\MoliOptimizer\optimization-backup.xml`.

---

## 12. Updates

The app version is **5.4.8**.

- The 5.4.8 executables can be downloaded from the links in [Which file to download](#1-which-file-to-download). Their checksums are in [`dist/v5.4.8/SHA256SUMS.txt`](dist/v5.4.8/SHA256SUMS.txt).
- **Web:** the Info tab checks the latest release, compares versions and, if a newer one exists, shows **Download update**.
- **Fast:** the Info tab has **Check for updates**. When a new version exists, **Download update** saves the exe of the same edition to `%LOCALAPPDATA%\MoliOptimizer\Updates`, verifies the SHA-256 published with the release and starts the new file.

In-app updates use GitHub Releases; a version is offered there only after it has been published as a release. The download starts only after you confirm and never overwrites the exe that is running. If GitHub is unreachable the app stays usable and explains why.

Releases page: https://github.com/Molinays/MoliOptimizer/releases/latest

---

## 13. Questions and common issues

**Why does it ask for administrator rights?**
Services, registry, Appx and power settings need elevation. Without UAC the app stays read-only.

**The scan is slow.**
It depends on CPU, disks and the number of installed apps; the first run is the longest. The window opens when the scan is complete.

**I applied an item and see no effect.**
Some items need a sign-out or a restart (network latency, for example). The Console reports the verification of the value that was written.

**Antivirus or SmartScreen flag the exe.**
The executable is currently unsigned, so Windows may show a publisher warning and some engines may flag it incorrectly. Download it only from the official repository or releases and compare the SHA-256 hash with the [published checksums](dist/v5.4.8/SHA256SUMS.txt):

```powershell
Get-FileHash .\MoliOptimizerFast-IT.exe -Algorithm SHA256
```

If the file came from a browser it may be marked as downloaded: right-click the exe → **Properties** → **Unblock** only after verifying its source and hash. Do not disable antivirus protection or add an exclusion to run an unverified file; submit suspected false positives to the vendor with the release file, detection name and hash. See [the false-positive guide](docs/security/false-positive-mcafee-secureage.md).

**Where are the logs?**
- Scan errors: `%TEMP%\MoliOptimizer-scan-error.log` (classic) or `%TEMP%\MoliOptimizer-bridge-error.log` (web).
- Headless diagnosis: run the exe with `--scan-test`; the result is written to `%TEMP%\MoliOptimizer-scan-test.log`.

**Can I use it on a company PC?**
Yes, but domain administrators may block service and policy changes. Check with whoever manages the network before applying the extreme items.

---

## 14. License

**MoliOptimizer is proprietary software.**

Copyright © 2026 Molinays. All rights reserved.

The compiled application may be used for personal or internal business purposes. Redistributing the compiled application, with or without modifications, requires prior written permission from Molinays. The full text is in [LICENSE](LICENSE).

MoliOptimizer is not affiliated with Microsoft. Windows is a trademark of Microsoft Corporation.

The optimizations change registry, services and power settings: use them on a PC you control and always read an item's description before applying it. Use is at your own risk.

<p align="center">
  <sub>MoliOptimizer 5.4.8 · Windows 7/10/11</sub>
</p>
