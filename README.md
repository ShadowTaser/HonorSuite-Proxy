# HonorSuite Proxy

**HonorSuite Proxy** is a portable Windows app that works alongside HonorSuite to help you install Honor firmware updates that may not be offered for your Honor phone or region.

Built by **ShadowTaser** · Telegram: [@ShadowTaser](https://t.me/ShadowTaser)

> **Important safety notice:** Flashing firmware can damage or brick your phone. Only use this app on a device you own and can recover. Choosing the wrong model, region, or firmware version can cause data loss, boot loops, or a device that no longer starts. Proceed at your own risk.

## HonorSuite Proxy screenshots

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/screenshots/main-window-dark.png">
  <source media="(prefers-color-scheme: light)" srcset="docs/screenshots/main-window-light.png">
  <img alt="HonorSuite Proxy main window showing device details, firmware targets, and package sources" src="docs/screenshots/main-window-light.png">
</picture>

*Main window — device details, found firmware targets, and package sources.*

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/screenshots/advance-find-dark.png">
  <source media="(prefers-color-scheme: light)" srcset="docs/screenshots/advance-find-light.png">
  <img alt="Advance Find catalog browser in HonorSuite Proxy" src="docs/screenshots/advance-find-light.png">
</picture>

*Advance Find — search and review firmware catalog targets before using one.*

## HonorSuite Proxy features

- Simple guided workflow for selecting firmware and starting a session.
- Read-only fastboot / rescue mode detection, so **Scan device** can show a phone that is not booted into Android (flashing still requires Android mode).
- Find available firmware for your connected Honor phone.
- Choose where each firmware package comes from: Honor's cloud, a direct URL, or a local file.
- Advanced options for custom firmware targets, downgrades, cross-region firmware, and offline packages.
- Backup and restore support for your saved device profile.
- Clear, readable activity log with sensitive device information hidden by default.
- Modern interface with light and dark themes.
- Single portable `.exe` — no installer and no extra tools to install.

## Requirements

- Windows 10 (64-bit) or Windows 11
- A connected Honor phone with USB debugging / HDB enabled
- HonorSuite installed and able to detect your phone
- For fastboot / rescue detection only: a phone in Honor fastboot/rescue mode (no Android boot required; flashing is not available in this mode)
- An internet connection
- A valid activation key
- Administrator permission (Windows shows a UAC prompt when the app starts)

## Download

Download the latest `HonorSuite Proxy.exe` from the **Releases** page:

[Download the latest release](https://github.com/ShadowTaser/HonorSuite-Proxy/releases/latest)

Copy the `.exe` to any folder and run it. No installation is required.

## Activation

HonorSuite Proxy requires a valid activation key and an internet connection.

1. Launch the app.
2. Enter your activation key in the activation window.
3. Click **Activate**.
4. The app checks your license online before opening. Your license is also rechecked automatically while the app is running.
5. If your license requires a newer app version, the app opens the update page so you can update with one click.
6. If your license is paused, the app shows a **Licences paused** window. Click **Retry** while connected to the internet to check again, or contact [@ShadowTaser on Telegram](https://t.me/ShadowTaser).
7. If you need to activate a different key, use the **logout icon** in the footer to clear the current activation.

There is no offline mode. If the license cannot be verified online, the app will not open and any active session will stop until the license is validated again. A brief internet drop while the app is running does not stop your session right away; license verification is retried automatically while the app stays open.

Need a key? Contact [@ShadowTaser on Telegram](https://t.me/ShadowTaser).

## Updates

HonorSuite Proxy checks for required updates when it starts.

- If a newer version is required, the app shows **Update required / New update available**.
- License checks may also require a minimum app version; if your installed version is older, the same update page opens with the latest release.
- Click **Update** to download and install the new version. The app will restart automatically.
- Closing the update window exits the app without opening the main workspace.
- You must be on the latest version to use the app.

Keep an internet connection available while updating.

## Quick start with HonorSuite Proxy

1. **Launch HonorSuite Proxy** and complete activation.
2. **Launch HonorSuite**, connect your phone, and wait until it is detected and connected in HonorSuite.
3. In **HonorSuite Proxy**, open the **Session** card and click **Start session**.
4. In **HonorSuite**, click **System update** once.
5. Return to **HonorSuite Proxy**. In the **Device** card, click **Scan device**.
6. In the **Firmware** card, find and select a target version, or configure a custom target in **Advanced options**.
7. In the **Packages** card, select Cloud, URL, or Local for each package.
8. In **HonorSuite**, click **System update** again to send the selected target.
9. Follow the prompts in HonorSuite.
10. When you are finished, click **Stop session** in HonorSuite Proxy.

## Main cards

- **Session** — Start or stop the local session and see the current status.
- **Device** — Scan the connected phone, view device details, manage backup/restore, or clear the current device profile.
- **Firmware** — Find a target version, review available targets, and select what HonorSuite should offer.
- **Packages** — Choose where each package should come from: Honor's cloud, a direct URL, or a local file.
- **Advanced options** — Manual device/version overrides, custom targeting, and tools.
- **Activity log** — Expand to view recent session activity; use **Clear** or **Copy** inside the card.

## Tips

- Use **Backup** in the Device card before making major firmware changes.
- Keep the phone connected and unlocked during the entire process.
- Use the **Clear device** button to remove the current device profile and its related settings from the app. Backups saved on your Desktop are kept.
- HonorSuite Proxy requests administrator elevation automatically on launch. Run HonorSuite with the same privilege level if you get connection or session errors.
- If a firmware lookup fails, check the model and region details, or try a custom target with URL or local packages.
- If **Scan device** shows **Fastboot**, the phone is in Honor fastboot/rescue mode. HonorSuite Proxy can read its model/region/version details and start a session, but System update and firmware flashing need the phone booted into Android. HonorSuite's System Recovery feature is controlled by HonorSuite and is not available for every phone or HonorSuite build.

## HonorSuite Proxy troubleshooting

**The app will not open**
- Make sure you are connected to the internet.
- Complete activation with a valid key.
- If an update is required, click **Update** and let the app restart.
- If a **Licences paused** window appears, connect to the internet, click **Retry** once the pause is removed, or contact [@ShadowTaser on Telegram](https://t.me/ShadowTaser).

**No phone detected**
- Unlock the phone and reconnect the USB cable.
- Enable HDB/USB debugging and accept the prompt on the phone.
- Check that the phone is in HONOR Suite Mode.
- If the phone cannot boot Android, power it off and enter Honor fastboot/rescue mode (hold Volume Down while connecting USB, or Power + Volume Down); **Scan device** can read its details there, but System update/flashing still needs Android mode.

**Session will not start**
- Close HonorSuite and HonorSuite Proxy, then open both with the same privilege level (HonorSuite Proxy elevates automatically).
- If HonorSuite is running as administrator, run HonorSuite as administrator too.

**Firmware not found**
- Check that the model and region are correct.
- Try entering the full firmware identifier.
- Use **Advanced options** to configure a custom target or local packages.

**Update failed**
- Check your internet connection and click **Update** again.
- Make sure the folder containing `HonorSuite Proxy.exe` is writable.

## Privacy

- Your device serial is masked by default and is only revealed when you explicitly choose to show it.
- Activity logs are sanitized to avoid showing sensitive device information.
- Your license activation is stored locally on your PC. During online license activation and validation, the app sends its app version and basic device details (such as operating system, architecture, locale, and time zone) to the license service for license checks and version-usage analytics. License checks may also require a minimum app version and prompt you to update, or pause access until you click **Retry** in the **Licences paused** window.
- **Clear device** removes the current device profile and related data from the app.
- The footer logout icon clears the saved activation from the app.

## Support

For help, license keys, and updates:

- Telegram: [@ShadowTaser](https://t.me/ShadowTaser)
- GitHub Releases: [ShadowTaser/HonorSuite-Proxy Releases](https://github.com/ShadowTaser/HonorSuite-Proxy/releases)

---

Developed by **@ShadowTaser**
