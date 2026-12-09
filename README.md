# AOSP ERHU / GUITAR

Android 13 (TrebleDroid GSI) build for Redmi / Xiaomi `erhu` and `guitar` tablets (`erhu_id`, `2604ERP4DG`).

## What is changed from base TrebleDroid AOSP

- Signed all system APKs and APEX modules with release-keys (no AOSP test-keys).
- Working Play Integrity Basic (`MEETS_BASIC_INTEGRITY`) without root via AOSP `RemoteProvisioner` (RKP).
- Fixed 3.5mm audio jack, microphone, and headset status bar icon.
- Fixed battery capacity reporting (`7600 mAh`).
- Fixed Smart Cover crash in Settings and unwanted screen wake when disabled.
- Added Settings options for Refresh Rate (`Auto` / `120 Hz` / `90 Hz` / `60 Hz`), Lockscreen Double Tap to Wake, Lockscreen Double Tap to Sleep, and Three-Finger Screenshot.
- Replaced stock AOSP apps with GrapheneOS Camera and Google apps (Gallery Go, Calendar, Clock, Contacts, Phone, Messages) with Contacts sync working.

## Download

See [Releases](https://github.com/cutefishaep/AOSP-ERHU-GUITAR/releases) for `.img.xz` downloads, SHA256 checksums, and full changelogs.

## Installation

Back up your data first. Flashing requires wiping userdata.

1. Extract the image:
   ```bash
   xz -d system-td-arm64-ab-erhu-releasekeys.img.xz
   ```
2. Reboot to `fastbootd`:
   ```bash
   adb reboot fastboot
   ```
3. Flash `system`:
   ```bash
   fastboot flash system system-td-arm64-ab-erhu-releasekeys.img
   ```
4. Reboot to bootloader, wipe data, and boot:
   ```bash
   fastboot reboot bootloader
   fastboot -w
   fastboot reboot
   ```

## Notes

- On an unlocked bootloader, Play Integrity passes `MEETS_BASIC_INTEGRITY` (same as stock HyperOS when unlocked). `DEVICE` and `STRONG` integrity require root spoofing modules on Android 13+.
- On first boot, connect to Wi-Fi and wait ~10 seconds for `RemoteProvisioner` to fetch RKP keys before running Play Integrity checks.

## Credits

- [TrebleDroid](https://github.com/TrebleDroid)
- [GrapheneOS](https://grapheneos.org/)
- [NikGApps](https://nikgapps.com/)
