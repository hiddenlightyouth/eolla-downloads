# eolla-downloads

Windows installers and update packages for [Eolla](https://eolla.hidly.dev), a little block pet that lives in the corner of your desktop and grows up while your computer is on.

Eolla for Windows is in beta. The Mac version is a separate app for macOS 15 or later (see the website).

## Download

The easiest way is the Windows download button on https://eolla.hidly.dev, which always points to the latest release here. To download by hand, open the [latest release](https://github.com/hiddenlightyouth/eolla-downloads/releases/latest) and pick the setup file for your PC.

| Your PC | File |
| --- | --- |
| Intel or AMD (most PCs) | `dev.hidly.eolla-win-x64-Setup.exe` |
| Arm (for example Snapdragon) | `dev.hidly.eolla-win-arm64-Setup.exe` |

Requires Windows 10 version 1809 or later. Not sure which one you have? Open Settings, System, About and look at System type.

## Installing

1. Run the setup file. It installs for your Windows account only and does not need administrator rights.
2. The app is not code signed yet, so Windows SmartScreen may say it protected your PC. Click More info, then Run anyway. This only happens on the first install.
3. Eolla opens a welcome window where your first egg arrives. After that, the tray icon opens the main window.

## Updates

Installed apps check for a new version when they start and every six hours, and download it in the background. You can install it right away from the tray menu or Settings, and otherwise it installs the next time Eolla starts. You only need to download the setup once.

## What's in each release

| File | Used for |
| --- | --- |
| `dev.hidly.eolla-win-<arch>-Setup.exe` | First install |
| `dev.hidly.eolla-<version>-win-<arch>-full.nupkg` | Full update package used by the app's updater |
| `releases.win-<arch>.json` | Update list the app reads to find the newest version |

Releases are built and published automatically. Please don't open pull requests here.

## Privacy and terms

1. Privacy policy: https://eolla.hidly.dev/privacy/
2. Terms of use: https://eolla.hidly.dev/terms/

All rights reserved.
