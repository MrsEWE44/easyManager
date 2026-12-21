<h1 align="center">Light Breeze</h1>

<p align="center">
A lightweight, focused, simple and easy-to-use Android system toolbox
</p>

<p align="center">
🇺🇸 <a href="./README_EN.md">English</a> |
🇨🇳 <a href="./README.md">简体中文</a>
</p>

<p align="center">

<a href="https://github.com/MrsEWE44/easyManager/releases">
<img alt="GitHub Release" src="https://img.shields.io/github/v/release/MrsEWE44/easyManager">
</a>

<img alt="GitHub Stars" src="https://img.shields.io/github/stars/MrsEWE44/easyManager">

<img alt="GitHub Forks" src="https://img.shields.io/github/forks/MrsEWE44/easyManager">

<img alt="GitHub Downloads" src="https://img.shields.io/github/downloads/MrsEWE44/easyManager/total">

<img alt="GitHub Watchers" src="https://img.shields.io/github/watchers/MrsEWE44/easyManager">

</p>

## Introduction

Light Breeze is a local system management toolbox for advanced Android users. It brings common management tasks that are usually scattered across system settings and command-line tools into a clean, straightforward interface:

- Batch management of apps, permissions, background processes, and network access
- Create and manage App Cloning spaces and Virtual Clones
- Back up and restore apps and their data
- Share files, run shell commands, and adjust network, time, refresh rate, and more

Since V1.2.8b, Light Breeze has been split into two independently maintained versions:

| Version | Latest | Runtime Environment | Scope |
| :--- | :---: | :--- | :--- |
| **Full Version** | V1.3.7 | ROOT / ADB / Device Owner | Most complete feature set, including ROOT-only tools such as Backup & Restore and USB Image Tools |
| **No ROOT Version** | V2.0.7 | Normal / Shizuku / Dhizuku | No Root required; on-demand authorization through Shizuku or Dhizuku; supports Android 8.0+ |

Everything runs locally on your device and only performs actions you initiate. No personal data is uploaded. Actual permissions depend on the active mode and system authorization; please review the impact before using advanced features.

Just like its name:

> Light breeze blows gently and leaves quietly.  
> No forced changes, no unauthorized intervention.  
> Just do your own thing, stay restrained, and stay pure.

---

## Feature Overview

The features below are shared by both versions; version differences and exclusive capabilities are marked where applicable.

### App Manager

- Batch enable/disable apps with filters for user apps, system apps, disabled apps, and running status; the No ROOT version also supports user filtering and batch selection by scope.
- Network control: allow or block network access per app (ROOT / ADB in the Full version; Android 15+ and Shizuku mode in the No ROOT version).
- Batch uninstall apps and restore uninstalled apps that are still retained on the device; the No ROOT version includes built-in uninstall templates and supports custom template import.
- Extract installed APKs for backup or inspection, and silently install local APK files (ROOT / ADB in the Full version; depends on the active authorization mode in the No ROOT version).
- App Details: view app information, UID, version, components (Activity / Service / Broadcast), and permissions, and modify component or permission states as needed (Dhizuku mode in the No ROOT version supports only some detail actions).
- Config import/export: supports a JSON array of package names or a one-package-per-line template for migrating and reusing batch operation lists.

### Permission Manager

Requires Android 6.0 or later (ROOT / ADB in the Full version; Shizuku in the No ROOT version).

- Batch allow, deny, ignore, or restore default permissions, with search, select-all, permission group filters, and batch apply.
- Supports file and sensor permission restrictions to reduce unnecessary sensor access such as shake-to-open ads (actual support depends on the Android version).
- Supports config import/export; the No ROOT version shows success count, failure count, and failure reasons after execution, and suggests reopening the target app if a change does not take effect immediately.

### Background Manager

Available in ROOT / ADB mode for the Full version and Shizuku mode for the No ROOT version.

- View running app processes and live memory usage.
- Force-stop, freeze, disable, or combine actions for selected apps, immediately or on a schedule; scheduled tasks have a minimum interval of 3 seconds and support custom intervals.
- Manage the list of apps under background control, and unfreeze, re-enable, or remove them at any time; in the No ROOT version, tapping a managed app unfreezes/enables and launches it, and the background list can be cleaned up.

### App Cloning (System Cloning)

ROOT / ADB in the Full version (Android 5.0+); Shizuku in the No ROOT version (Android 8.0+).

- Create work-profile / system clone spaces; each creation creates one clone space and installs the selected apps. Manage existing clone spaces, add or remove apps, view clone UIDs, delete spaces, and create home-screen shortcuts.
- Android 11+ supports Clone profile spaces; the Full version additionally supports Hook mode (requires the matching PC tool).
- The Full version supports shared clone spaces or independent spaces for different apps; the No ROOT version supports work-profile and clone-profile spaces, and lets you launch apps, uninstall apps, or create shortcuts from a clone's expanded menu.

### Virtual Clone

Android 5.0+ in the Full version and Android 8.0+ in the No ROOT version; works in any mode without ROOT, ADB, or Device Owner, and the No ROOT version also requires neither Shizuku nor Dhizuku.

- Run app copies inside Light Breeze without modifying the system; multiple independent clones can be created for the same app.
- Create, launch, stop, rename, clear data, delete, enable background keep-alive, and create home-screen shortcuts.
- Use shared host storage or isolated data storage per clone.
- Supports backup and restore (`.tar.gz` archives; the No ROOT version saves to `lightbreeze/virtual_clone_backup` by default). The Full version supports backup migration; the No ROOT version supports clone permission management and host app update syncing.
- Note: Some preinstalled system apps may not launch in the virtual environment if their APK is incomplete (for example, old odexed apps).

### Backup and Restore (Full Version Only)

Requires ROOT in the Full version.

- Backup content options: Data + App, Data only, or App only.
- Supports tar.xz, tar.gz, and tar.bz formats; multiple app backups can be merged into a single archive with a manifest for easier storage and migration.
- Scan the local backup directory, or choose another backup file or folder.
- Restore options: batch restore by original UID, restore by backup count, auto-create clone spaces and restore, or restore a single backup.
- Restoring starts the target user, stops the app, repairs data ownership and permissions, and covers internal data plus `Android/data` and `Android/obb` external data.

### USB Image Tools (Full Version Only)

Requires ROOT in the Full version.

- Mount local image files.
- Create image files with a specified name and size for system boot or installation assistance and related scenarios.

> Use image-related features only when you understand their purpose and data risks.

### File Share

Works in any mode without Shizuku, Dhizuku, or any other authorization.

- Share files, folders, or installed app APKs over LAN with the built-in HTTP server; the default port is `25444` and custom ports are supported.
- Open the address shown on the page in a browser on a computer or another device on the same network; upload files to subdirectories from the web page; stop sharing with one tap when finished.

### Practical Tools

- **Fix Network & Time**: compatible with Android 5.0+ (ROOT / ADB in the Full version; Shizuku in the No ROOT version). Configure the time zone (set to `Asia/Shanghai` in the No ROOT version), automatic time, NTP servers, and Captive Portal settings, then reconnect the network. Android 12+ actively requests a network-time refresh, while older versions trigger time sync by re-enabling automatic time; the No ROOT version includes Android 14 / 15 and MIUI compatibility adaptations.
- **Modify Refresh Rate**: Android 9.0+ (ROOT / ADB in the Full version; Shizuku in the No ROOT version). Enter or choose a refresh rate value (48–165 in the No ROOT version); actual effect depends on the device panel and system support.
- **Run Command**: run shell commands within the current mode's privileges and view the output, and stop a running command at any time.
- **Own Device**: Android 7.0+; manage device restrictions (such as disabling app installation or USB debugging) in Device Owner mode for the Full version or Dhizuku mode for the No ROOT version.
- **ColorOS Permission Monitor Option**: quickly expose the permission monitor entry in ColorOS / OxygenOS Developer Options.
- **Remove vivo 666 Clone Space**: for OriginOS 4 / 5 / 6; removes the system-reserved XSpace user 666 in one tap.

### Help and Personalization

- Tutorial-style Help Center and FAQ (the Full version includes 8 FAQ entries) covering feature entries, activation methods, configuration, and troubleshooting; the No ROOT version provides help instructions via the top-right menu on each feature page.
- Theme modes: Follow System / Light / Dark.
- UI languages: English, Simplified Chinese, and Traditional Chinese (Hong Kong).
- Clean app cache files, the original author's shop entry, and WeChat / Alipay donation support.

---

## Operation Modes

### Full Version

- **ROOT Mode**: Full feature set, including App Manager, Permission Manager, Background Manager, Backup & Restore, App Cloning, Virtual Clone, Fix Network & Time, File Share, Shell, USB Image Tools, and more.
- **ADB Mode**: No ROOT required; runs with ADB Shell privileges. Supports App Manager, Permission Manager (Android 6.0+), Background Manager, App Cloning, File Share, Fix Network & Time, Modify Refresh Rate (device support), Shell, and more. ROOT-only features such as Backup & Restore and USB Image Tools are unavailable.
- **Device Owner Mode**: No ROOT required; runs with Device Owner / device administrator capabilities. Supports part of App Manager (enable/disable, uninstall, APK extraction), App Details permission management, Shell, Own Device restrictions, and more, subject to system policies.

### No ROOT Version

- **Normal Mode**: Requires no authorization. Virtual Clone and File Share are available directly, and the authorization step can be skipped.
- **Shizuku Mode**: Start Shizuku via Wireless Debugging or ADB, then grant its ADB-level permission to Light Breeze. Recommended for most devices with the fullest feature set: App Manager, Permission Manager, Background Manager, App Cloning, Fix Network & Time, Modify Refresh Rate, File Share, Run Command, ColorOS Permission Monitor, and Remove vivo 666 Clone Space.
- **Dhizuku Mode**: Set Dhizuku as Device Owner, then grant its permission to Light Breeze. Useful when you do not want to connect to a computer and only need device policy and app management capabilities: enable/disable apps, uninstall, APK extraction, some App Details permission actions, device policy restriction management, and Run Command (limited by Device Owner privileges).

> Permission Manager, App Cloning, Background Manager, network configuration, Fix Network & Time, ColorOS Permission Monitor, and Remove vivo 666 Clone Space are not available in Dhizuku mode in the No ROOT version; switch to Shizuku to use them. Virtual Clone and File Share require no authorization and work in Normal, Shizuku, and Dhizuku modes.

---

## Environment and Compatibility

### Full Version

- Base support: Android 4.0 and above (`minSdk 14`).
- Feature requirements:
  - Permission Manager: Android 6.0+
  - Virtual Clone: Android 5.0+
  - App Cloning: Android 5.0+; Clone profile / Hook mode require Android 11+
  - Fix Network & Time: Android 5.0+
  - Own Device: Android 7.0+ (Device Owner mode)
  - Modify Refresh Rate: Android 9.0+, depending on device and panel support
  - Backup & Restore / USB Image Tools: ROOT mode only

### No ROOT Version

- System requirements: Android 8.0 and above (`minSdk 26`, `compileSdk 37`, `targetSdk 37`).
- Tech stack: Java 21, Shizuku / Dhizuku API, Binder / AIDL / Hidden API Bypass, Virtual Clone Engine, Apache Commons Compress / XZ, Material Design 3.
- Feature requirements:
  - App network configuration: Android 15+ (Shizuku mode)
  - App Cloning: Android 8.0+ (Shizuku mode); Clone profile spaces require Android 11+
  - Background Manager: Shizuku mode
  - Permission Manager: Android 6.0+ (Shizuku mode)
  - Virtual Clone / File Share: available in any mode
  - Own Device: Dhizuku mode
  - Adapted for Android 13 / 14 / 15 / 16 / 17 and MIUI differences

> Actual availability may vary across Android versions, OEM customizations, Root environments, and system security restrictions.

---

## Screenshots

### Full Version (V1.3.7)

| Feature Overview | App Manager | Permission Manager |
| :---: | :---: | :---: |
| <img src="images/full/home.png" width="230" alt="Feature Overview"> | <img src="images/full/app-manager.png" width="230" alt="App Manager"> | <img src="images/full/permission-manager.png" width="230" alt="Permission Manager"> |
| App management, backup & restore, and tools at a glance | Batch enable/disable, network control, extract, install, and uninstall | Batch allow/deny/ignore permissions with category filters |
| **Background Manager** | **App Cloning** | **Virtual Clone** |
| <img src="images/full/background-manager.png" width="230" alt="Background Manager"> | <img src="images/full/app-cloning.png" width="230" alt="App Cloning"> | <img src="images/full/virtual-clone.png" width="230" alt="Virtual Clone"> |
| View processes and memory; force-stop, freeze, or disable on demand or on a schedule | Create work-profile clone spaces and batch install apps | Run app copies without ROOT, with keep-alive, backup, and restore |
| **App Backup** | **File Share** | **Help and Theme** |
| <img src="images/full/backup.png" width="230" alt="App Backup"> | <img src="images/full/file-share.png" width="230" alt="File Share"> | <img src="images/full/help.png" width="230" alt="Help and Theme"> |
| Data + app backup, multiple archive formats, and merged backups | Share files and app APKs over LAN HTTP | Tutorial-style FAQ, theme switching, shop, and donation entries |

> Full Version screenshots were taken on an Android 16 emulator with the Chinese UI. Actual UI may vary slightly by Android version, device, and theme settings.

### No ROOT Version (V2.0.7)

| Home | Authorization Center | App Manager | Permission Manager |
| :---: | :---: | :---: | :---: |
| <img src="images/noroot/home.png" width="190" alt="Home"> | <img src="images/noroot/modes.png" width="190" alt="Authorization Center"> | <img src="images/noroot/app-manager.png" width="190" alt="App Manager"> | <img src="images/noroot/permission-manager.png" width="190" alt="Permission Manager"> |
| Clear and centralized feature entries | Shizuku and Dhizuku dual authorization modes | Batch enable/disable, uninstall, extract, and install | Batch permission and sensor restrictions |

| Background Manager | App Cloning | Virtual Clone | File Share |
| :---: | :---: | :---: | :---: |
| <img src="images/noroot/background-manager.png" width="190" alt="Background Manager"> | <img src="images/noroot/app-clone.png" width="190" alt="App Cloning"> | <img src="images/noroot/virtual-clone.png" width="190" alt="Virtual Clone"> | <img src="images/noroot/file-share.png" width="190" alt="File Share"> |
| View running apps and memory usage in real time | Create and manage work-profile / clone-profile spaces | Run app copies without authorization | LAN HTTP sharing with web upload |

> No ROOT Version screenshots show the new Material Design 3 UI. Actual UI may vary slightly by Android version, device, theme, and language settings.

---

## Usage Tips

1. Choose the version that fits your needs: activate ROOT, ADB, or Device Owner mode for the Full version; in the No ROOT version, select Shizuku or Dhizuku in Authorization Center and follow the prompts (skip authorization if you only use Virtual Clone or File Share).
2. Back up important data before operations involving app data, clones, or system settings.
3. Some features take effect only after restarting the app, rebooting the device, or reconnecting the network.
4. A grayed-out icon or button usually means the current authorization mode or Android version does not support that feature.
5. Use only on devices you own, comply with local laws and regulations, and understand the impact and risks before using advanced features.

---

## Changelog

> Since V1.2.8b, Light Breeze has been split into the Full Version and the No ROOT Version maintained independently. Changes are listed below by version.

### Full Version

#### V1.3.7

1. Added a Help Center that turns the home page, feature pages, and FAQ into easy-to-follow step-by-step tutorials, available in English, Simplified Chinese, and Traditional Chinese (Hong Kong).
2. Added Permission Manager to batch allow, deny, ignore, or restore default app permissions, with permission category filters and config import/export.
3. Added Background Manager to view running apps and memory usage, and force-stop, freeze, or disable apps on demand or on a schedule.
4. Added Virtual Clone, allowing app copies to run inside Light Breeze without ROOT, with launch, stop, rename, background keep-alive, storage path, backup/restore, and home-screen shortcuts.
5. Added Backup and Restore with multiple archive formats, merged multi-app backups, local backup scanning, and restore by original UID, by backup count, with auto-created clone spaces, or from a single backup.
6. Added File Share to share files, folders, and app APKs over LAN from a browser, with custom port support.
7. Added practical tools including Fix Network & Time, Modify Refresh Rate, ColorOS Permission Monitor Option, and Remove vivo 666 Clone Space.
8. Improved App Manager with batch enable/disable, network access control, APK extraction, uninstall and restore uninstalled apps, local APK installation, App Details, and config import/export.
9. Refined App Cloning and Virtual Clone, improving clone creation, app management, storage paths, backup/restore, clear data, and shortcut operations.
10. Improved theme modes and UI display with Follow System, Light, and Dark themes, and fixed the navigation-bar overlap on Android 4.0.
11. Reduced APK size and improved performance by compressing image and native library resources, and cleaned up duplicate code, unused resources, and unnecessary files.
12. Fixed known issues, including a crash in the original author's shop when no browser is available, an Android 5.x app-uninstall crash, background control issues on some devices, and Virtual Clone backup/restore issues.
13. Updated the version number to 1.3.7.

#### V1.3.6

1. Added device permission management for more convenient control over device permissions, such as disabling app installation and restricting USB connections.
2. Refined the app and optimized logic.
3. Updated the version number to 1.3.6.

### No ROOT Version

#### V2.0.7

- **Refreshed UI and interaction**: redesigned the Home page, Authorization Center, Help page, and light/dark themes for clearer feature entries, with improved English, Simplified Chinese, and Traditional Chinese (Hong Kong) text.
- **Dual authorization modes**: improved the Shizuku and Dhizuku Authorization Center with online status, one-tap switching, and authorization guidance; removed obsolete Root / legacy device-admin code.
- **Upgraded App Manager**: supports enable/disable, uninstall, APK extraction, local APK installation, restoring uninstalled apps, App Details, and component/permission inspection; added uninstall templates, batch operations, and config import/export.
- **New Permission Manager**: batch-configure Allow / Deny / Ignore / Default and sensor restrictions by permission group, with Android version and ROM compatibility handling, failure summaries, and config import/export.
- **New Background Manager**: force-stop, freeze, or disable apps immediately or on a schedule, manage the managed-app list, and view running processes with memory usage.
- **App Cloning and Virtual Clone**: App Cloning now supports creating/managing clone spaces, adding/removing apps, and shortcuts; added authorization-free Virtual Clone with multiple instances, isolated/shared storage, background keep-alive, permission management, host app update sync, and `.tar.gz` backup/restore.
- **File Share**: added built-in HTTP LAN file sharing for files, folders, or installed apps, with web upload to subdirectories and custom ports.
- **Enhanced tools**: improved Fix Network & Time (time-zone correction, domestic NTP and connectivity check URLs, Android 14 / 15 and MIUI compatibility), Modify Refresh Rate, ColorOS Permission Monitor, Remove vivo 666 Clone Space, Run Command stop support, and device policy restrictions.
- **Compatibility and stability**: adapted for Android 13 / 14 / 15 / 16 / 17 (SDK 37), fixed Android 15+ permission grant issues, network configuration version gating, background list cleanup, and command stopping, and removed unused resources and legacy code.

---

## Open Source Acknowledgements

Light Breeze refers to and learns from the following excellent open-source projects. Our sincere thanks go to them:

- [Shizuku](https://github.com/rikkaapps/shizuku)
- [Dhizuku](https://github.com/iamr0s/Dhizuku)
- [AndroidHiddenApiBypass](https://github.com/LSPosed/AndroidHiddenApiBypass)
- [AppOpsX](https://github.com/8enet/AppOpsX)
- [Hail](https://github.com/aistra0528/Hail)
- [InstallerX](https://github.com/wxxsfxyzm/InstallerX-Revived)

Thanks to these projects for their exploration and practice in advanced Android permission management.

---

## Precautions

Light Breeze is an advanced system tool. Actual functionality may be affected by:

- Android version
- OEM customization policies
- Root environment and system security restrictions

Support may vary across devices. Before using advanced features, please make sure you understand the impact of the relevant operations and accept the associated risks.

---

## Support the Author

If Light Breeze has helped you, you are welcome to support its development:

<p align="center">

<img src="app/src/main/assets/wechatqr.jpg" width="200" alt="WeChat support QR">

<img src="app/src/main/assets/aliqr.jpg" width="200" alt="Alipay support QR">

</p>
