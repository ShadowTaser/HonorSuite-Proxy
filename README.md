# HonorSuite Proxy

**HonorSuite Proxy** is a portable Windows app that works alongside HonorSuite to install Honor firmware updates that may not be offered for your phone or region.

Built by **ShadowTaser** · [Telegram](https://t.me/ShadowTaser)

> **Warning:** Firmware flashing can cause data loss, boot loops, or permanently damage your phone. Use the correct model, region, and firmware version, and only proceed with a device you own and can recover. Back up your data first. Use at your own risk.

## Screenshots

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/screenshots/main-window-dark.png">
  <source media="(prefers-color-scheme: light)" srcset="docs/screenshots/main-window-light.png">
  <img alt="HonorSuite Proxy main window showing device details, firmware targets, and package sources" src="docs/screenshots/main-window-light.png">
</picture>

*Main window — device details, firmware targets, and package sources.*

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/screenshots/advance-find-dark.png">
  <source media="(prefers-color-scheme: light)" srcset="docs/screenshots/advance-find-light.png">
  <img alt="Advance Find catalog browser in HonorSuite Proxy" src="docs/screenshots/advance-find-light.png">
</picture>

*Advance Find — search and review firmware targets.*

## Features

- Find firmware for a connected Honor phone or configure a custom target, downgrade, or cross-region firmware.
- Choose Honor's cloud, a direct URL, or a local file for each package.
- Detect devices in fastboot/rescue mode and read their details. **Flashing requires Android mode.**
- Back up and restore a saved device profile.
- View a sanitized activity log and use light or dark themes.
- Run a single portable `.exe` without an installer or extra tools.

## Requirements

- Windows 10 (64-bit) or Windows 11
- HonorSuite installed and able to detect your phone
- A connected Honor phone with HDB/USB debugging enabled
- Internet access and a valid activation key
- Administrator permission (requested on launch)

Fastboot/rescue mode is supported for detection only; it does not require Android to boot.

## Download and activation

Download [`HonorSuite Proxy.exe` from the latest release](https://github.com/ShadowTaser/HonorSuite-Proxy/releases/latest), copy it to a folder, and run it. Enter your key and click **Activate**; contact [@ShadowTaser](https://t.me/ShadowTaser) if you need a key.

1. Open HonorSuite Proxy and activate it.
2. Open HonorSuite, connect your phone, and wait for it to be detected.
3. In HonorSuite Proxy, open **Session** and click **Start session**.
4. In HonorSuite, click **System update** once.
5. Return to HonorSuite Proxy and click **Scan device** in the **Device** card.
6. In **Firmware**, find and select a target, or set a custom target under **Advanced options**.
7. In **Packages**, choose **Cloud**, **URL**, or **Local** for each package.
8. In HonorSuite, click **System update** again and follow its prompts.
9. When finished, click **Stop session** in HonorSuite Proxy.

## Tips and troubleshooting

- Use **Backup** in the Device card before major firmware changes. This backs up the saved device profile; separately back up your phone's data.
- Keep the phone connected and unlocked throughout the process.
- **No phone detected?** Reconnect the cable, enable HDB/USB debugging, accept the phone's prompt, and check that the phone is in HONOR Suite Mode.
- **Phone cannot boot Android?** Enter Honor fastboot/rescue mode with Volume Down while connecting USB, or Power + Volume Down. **Scan device** can read its details, but system updates and flashing require Android mode. HonorSuite controls System Recovery, which is not available for every phone or HonorSuite build.
- **Session won't start?** Close both apps and reopen them with the same privilege level. HonorSuite Proxy requests administrator permission automatically.
- **Firmware not found?** Check the model and region, enter the full firmware identifier, or use **Advanced options** for a custom target or local packages.
- **Update failed?** Check your connection, ensure the app's folder is writable, and retry.
- **Clear device** removes the current device profile and related settings; Desktop backups are kept. The **Activity log** card lets you view, clear, or copy recent activity.

## Privacy

- Your device serial is masked by default, and activity logs are sanitized to hide sensitive device information.
- Activation is stored locally. For online license checks and version-usage analytics, the app sends its version and basic device details, such as OS, architecture, locale, and time zone, to the license service.
- **Clear device** removes the current device profile and related data; the footer logout icon clears the saved activation.

## Support

For help or license keys, contact [@ShadowTaser on Telegram](https://t.me/ShadowTaser). Find downloads on [GitHub Releases](https://github.com/ShadowTaser/HonorSuite-Proxy/releases).

---

Developed by **@ShadowTaser**
