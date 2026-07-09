# aosp-17-gsi
Android 17 (AOSP) Generic System Image (GSI) built from official Google sources.

# Android 17 (AOSP) Generic System Image (GSI)

An experimental, clean Generic System Image (GSI) built directly from the official Google AOSP sources for Android 17. Since compiled Android 17 targets are extremely rare at this stage, this project aims to provide developers and enthusiasts with early access to test system components and behavior.

---

## ⚙️ Build Information
* **Android Version:** 17 (AOSP)
* **Build Date:** 2026-07-08
* **Target Architecture:** ARM64 (a64)
* **Flavor:** Vanilla (AOSP Clean, No GApps included)

---

## 📦 Package Contents
The release contains the following essential partition images:
* `system.img`: The core Android 17 system partition.
* `system.img.gz`: Compressed system image for faster download and deployment.
* `vbmeta.img`: Verified Boot metadata image to disable AVB (Android Verified Boot) during flashing.

---

## 🚀 Flash Instructions

> ⚠️ **Warning:** This is an early experimental build. Back up all your data before proceeding. Ensure your device has an unlocked bootloader and supports Project Treble.

### Step 1: Reboot to Fastbootd
Connect your device to your PC and boot into userspace fastboot mode:
```bash
adb reboot fastboot
Step 2: Disable Android Verified Boot (AVB)
Flash the provided vbmeta.img to prevent bootloops caused by verification checks:

Bash
fastboot --disable-verity --disable-verification flash vbmeta vbmeta.img
Step 3: Flash the System Partition
Extract system.img.gz and flash the raw image to the system slot:

Bash
fastboot erase system
fastboot flash system system.img
Step 4: Factory Reset & Boot
Format user data to prevent compatibility conflicts from previous Android versions, then reboot:

Bash
fastboot -w
fastboot reboot
🛠️ Known Issues & Troubleshooting
GApps: This is a vanilla build. Google Play Services are not pre-installed.

MTP/USB Debugging: If USB debugging doesn't trigger, verify your vendor implementation's compatibility with newer target SDK levels.

As an early source build, expect minor hardware abstraction bugs (e.g., Bluetooth audio or specific camera sensors) depending on your device's vendor implementation.

📜 Credits & License
Source Code: Android Open Source Project (AOSP)
Compiled by: DarkMorpheus (Bulut Ars. E.)
