# AOSP ERHU / GUITAR

Custom **Android 13 (TrebleDroid GSI)** build tailored for **Redmi / Xiaomi `erhu` & `guitar`** tablets — rebuilt with full release-key signing, native hardware fixes, clean Google apps, custom Settings features, and out-of-the-box **Play Integrity Basic** without requiring root.

---

## Highlights

- **Release-Keys Signed** — All 510 system APKs and 8 APEX modules re-signed with custom release keys (zero AOSP `test-keys`).
- **Native Play Integrity Basic (No Root / No Zygisk)** — Includes patched AOSP Android 13 `RemoteProvisioner` (RKP) and aligned device build properties so Google RKP hardware attestation works out of the box.
- **Hardware Fixes Baked In** — Working 3.5mm audio jack & mic (with status bar headset icon), accurate **7600 mAh** battery profile, and fixed Smart Cover wake behavior.
- **Native UI Controls in Settings** — Refresh Rate (`Auto` / `120 Hz` / `90 Hz` / `60 Hz`), Lockscreen Double Tap to Wake, Lockscreen Double Tap to Sleep, and Three-Finger Screenshot.
- **Clean Experience** — Stock AOSP apps replaced with GrapheneOS Camera and official Google apps, clean Pixel Launcher homescreen, Google Contacts sync fixed, and sensible out-of-the-box defaults.

---

## Download

Grab the latest compressed image (`.img.xz`) and full changelog from the **[Releases](https://github.com/cutefishaep/AOSP-ERHU-GUITAR/releases)** page.

---

## Flashing Instructions

> **Warning:** Flashing a new ROM requires wiping userdata. Back up important data first.

1. Extract the downloaded `.img.xz` archive to get `system-td-arm64-ab-erhu-releasekeys.img`:
   ```bash
   xz -d system-td-arm64-ab-erhu-releasekeys.img.xz
   ```
2. Reboot your tablet into **fastbootd**:
   ```bash
   adb reboot fastboot
   ```
3. Flash the system image:
   ```bash
   fastboot flash system system-td-arm64-ab-erhu-releasekeys.img
   ```
4. Reboot to bootloader and wipe data:
   ```bash
   fastboot reboot bootloader
   fastboot -w
   fastboot reboot
   ```

---

## Notes

- **Play Integrity:** Passes `MEETS_BASIC_INTEGRITY` natively on an unlocked bootloader (identical to stock HyperOS when unlocked) via hardware RKP. `MEETS_DEVICE_INTEGRITY` / `MEETS_STRONG_INTEGRITY` require root-level spoofing modules on unlocked bootloaders due to Google's Android 13+ attestation policy.
- **First Boot:** After connecting to Wi-Fi, allow ~10 seconds for `RemoteProvisioner` to fetch initial RKP certificates from Google before checking Play Integrity.

---

## Credits

- [TrebleDroid](https://github.com/TrebleDroid) for the Android 13 GSI base
- [GrapheneOS](https://grapheneos.org/) for GrapheneOS Camera
- [NikGApps](https://nikgapps.com/) for Google app overlays and permissions
