<div align="center">
  <img src="./assets/logibattery-banner-en.svg" alt="LogiBattery: supported device battery levels at a glance" width="100%" />
  <br />
  <p>
    <a href="https://github.com/shiker1996/logi-battery/releases/latest"><img src="https://img.shields.io/github/v/release/shiker1996/logi-battery?style=flat-square&color=26A69A" alt="Latest release" /></a>
    <img src="https://img.shields.io/badge/platform-Windows-2563EB?style=flat-square&logo=windows&logoColor=white" alt="Windows" />
    <img src="https://img.shields.io/badge/connection-USB%20%2F%20receiver-475569?style=flat-square" alt="USB and receiver" />
  </p>
  <p><strong>A lightweight battery panel for Logitech / Logi keyboards and mice.</strong></p>
  <p>If you normally open G HUB or Logi Options+ just to check battery levels, LogiBattery shows the battery level and charging status of supported devices, and sends a Windows notification when the battery runs low.</p>
  <p><a href="#download-and-usage">Download</a> · <a href="#supported-devices">Supported devices</a> · <a href="#low-battery-alerts">Low battery alerts</a> · <a href="#build-it-yourself">Build from source</a></p>
  <p><a href="./README.md">简体中文</a> · English</p>
</div>

---

## Features

| Battery panel | Low battery alerts | Lightweight |
| --- | --- | --- |
| Device name, battery level, charging status, and progress bar | Adjustable threshold with Windows notifications | Refreshes every 3 minutes; minimizes to the system tray when the window is closed |

LogiBattery focuses on battery display and alerts. It does not handle DPI, button remapping, macros, or firmware updates—keep using the official Logitech software for those. For supported devices, you don't need G HUB or Logi Options+ running in the background just to check the battery.

## Download and usage

Go to [GitHub Releases](https://github.com/shiker1996/logi-battery/releases) and download the latest `LogiBattery-<version>-windows-x64.exe`. The Windows single-file build is about 20 MB; double-click to run. It does not require Python, Logitech software, or extra drivers. On first launch, Windows SmartScreen may ask you to confirm.

The device battery panel opens on startup. At the bottom you can set the low battery alert threshold (5%–100%, in 5% steps) and click "Test notification" to check Windows notifications. Closing the panel keeps the app in the tray; reopen it from the tray, or check "Start automatically when I sign in to Windows".

To run from source, double-click `setup.bat` to install dependencies, then double-click `启动电量显示.bat`.

## Supported devices

- HID++ devices on Logitech Logi Bolt, Unifying, and some Lightspeed receivers.
- Logitech devices connected directly via USB cable that support HID++.
- Battery percentage reported by the device firmware is preferred. When a device only reports battery voltage, it is converted with a generic single-cell lithium battery curve and marked as "approx."; estimates vary with battery model, load, and temperature.
- 2.4 GHz receivers from other brands use different protocols; those devices need separate support.

LogiBattery uses read-only HID++ requests to read battery level, device name, and device type. It does not pair devices or change device settings.

## Low battery alerts

When an unplugged device drops to the configured threshold, the app sends one Windows notification. Alerts re-arm once the battery rises 5 percentage points above the threshold, or when the device starts charging.

Windows "Do not disturb" or focus mode may hide notification banners. To keep LogiBattery banners visible during do-not-disturb, add LogiBattery to the allowed apps under Windows Settings → System → Notifications → Do not disturb → Set priority notifications.

## Publishing Windows builds from GitHub

Push a version tag starting with `v` and GitHub Actions will build the single-file app on a Windows runner and attach `LogiBattery-<version>-windows-x64.exe` to the corresponding Release. For example:

```powershell
git tag v1.0.1
git push origin v1.0.1
```

The workflow is configured in `.github/workflows/release.yml`.

If the Release for that tag was already created on the web, or you need to rebuild, go to **Actions → Build and publish Windows release → Run workflow** in the repository and enter the tag (for example `v1.0.0`). The workflow uploads the exe to the existing Release; a file with the same name is replaced.

## Build it yourself

On a Windows development machine with Python installed, double-click `build_windows.bat`. The script produces a diagnostic folder build and a single-file build at `dist\debug\LogiBattery-debug\LogiBattery-debug.exe` and `dist\LogiBattery.exe` respectively.

If the single-file build won't start, run the diagnostic folder build first. Logs are saved to `%LOCALAPPDATA%\LogiBattery\battery_monitor.log`. The app needs no administrator rights or kernel drivers; devices that are powered off or asleep may not respond immediately and will be retried on the next refresh.
