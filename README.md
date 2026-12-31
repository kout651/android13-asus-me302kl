# Android 13 for ASUS MeMO Pad FHD 10 LTE (ME302KL)

[Русский](README.ru.md)

**Unofficial LineageOS 20 port for the ASUS ME302KL (K005, codename duma).** Not for the ME302C or any Nexus 7.

The userspace is the 30 August 2023 LineageOS 20 build for Nexus 7 LTE (deb). It runs on a Linux 3.4 kernel adapted for the duma board, the Orise LCD and the Elan touchscreen. This is an experimental port tested on one tablet, not an official LineageOS release.

> **Status.** The maintainer installed this release on one ME302KL in the order below (system image, kernel ZIP, GApps, Wipe Data) and the tablet booted and worked. It is still an experimental port tested on a single tablet. Rollback has not been tested. Make backups first.

## What's new in v17 + Panel43

- **Camera switching.** The MI1040 front-camera driver no longer toggles the PMIC GPIO that powers the LCD on duma. The blackout when switching cameras did not recur in the tested scenarios. This does not fix the intermittent blue bands.
- **One system image.** The ME302KL device name, firmware files and the microSD mount entry are built into `system.img`. Do not flash the old v15 device-name, firmware or fstab ZIPs over it.
- **Kernel as a TWRP ZIP.** `duma-v17-panel43-twrp.zip` writes the Boot partition only. It checks the board, the partition and the payload, and verifies the written bytes afterwards. It does not touch System or Data.
- **Google Apps are separate and optional.** They are not part of the ROM.
- **Easter egg (optional).** A hidden photo is bundled as a static file. No startup script, no wallpaper change, no automatic Gallery import.

## Downloads

Take all files from **one** tag on the [Releases](https://github.com/kout651/android13-asus-me302kl/releases) page. Do not mix this release with the older v15 or v1.0 files. The automatic "Source code" archives are not installation files.

| File | Purpose | SHA-256 |
| --- | --- | --- |
| `system.img` | Android 13 system image | `f58f35b3828919b22246ead7078daa2fb79fd8560991b5a581a0ed4f815829a4` |
| `duma-v17-panel43-twrp.zip` | Kernel installer for TWRP | `0d3bcbc0564ce22fd378cda586152ee9b4ad35ba69f138bb8d42f873a6feeca4` |
| `duma-v17-panel43-kernel-sources.zip` | Both kernel patches, config, build notes, repacker | see release |
| GApps installer (optional) | Android 13, ARM 32-bit (API 33); installed separately in TWRP | publish the SHA-256 of the exact verified ZIP |

To check a file on Windows, open CMD in the download folder:

```cmd
certutil -hashfile system.img SHA256
certutil -hashfile duma-v17-panel43-twrp.zip SHA256
```

The value must match the table.

## What you need

- An **ME302KL** with an unlocked bootloader ([unlock instructions on 4PDA](https://4pda.to/forum/index.php?showtopic=545744&view=findpost&p=145549678)) and TWRP for this model: [ME302KL_TWRP-3.2.3.0-P by SevenMaxs](https://4pda.to/forum/dl/post/14429198/ME302KL_TWRP-3.2.3.0-P_by_SevenMaxs.zip) (link from the 4PDA forum, the site may ask you to sign in). The TWRP build belongs to its author, it is not part of this release.
- A Windows PC and a USB cable.
- **Platform-Tools** (adb and fastboot): https://developer.android.com/tools/releases/platform-tools
- **USB driver:** ASUS USB Driver or the [Google USB Driver](https://developer.android.com/studio/run/win-usb). Check: run `adb reboot bootloader`; Device Manager should show "Android Bootloader Interface" without a yellow mark. If it has one, install the driver manually (Update driver, "Let me pick from a list").
- Battery at **25% or more**.
- A TWRP backup of **System** and **Boot**, and your personal files copied to the PC. `system.img` is about 1.3 GB.

## Installation

The maintainer installed in exactly this order on one ME302KL and the tablet booted and worked.

1. In TWRP open **Backup** and save **System** and **Boot**. Copy your personal files to the PC separately (a Data backup does not necessarily include internal storage). Check that the backups are visible in **Restore**.
2. **Install → Install Image → System**, choose `system.img`. Do not select it as a normal ZIP.
3. Back in **Install**, choose `duma-v17-panel43-twrp.zip` as a ZIP. Wait for TWRP to confirm the verified Boot write. If TWRP reports an error, stop.
4. **Optional, GApps.** Stay in TWRP, connect the tablet to the PC and run the GApps installer script from the PC. Do not flash the outer Windows wrapper in recovery. Read the result on the TWRP screen: the old script could print a success message on the PC even when recovery returned an error.
5. The maintainer then ran **Wipe Data** and **Reboot System**. This erases apps and settings. Do not use **Format Data** instead, it also erases internal storage. Whether Data must be wiped when updating an already installed copy of this release has not been tested.

## After the first boot

- Do not interrupt it, the first boot takes a few minutes.
- Check the screen, touch after sleep and Wi-Fi. If you installed GApps, also check that the Play Store starts.
- If the screen shows a blue band, a short press of the power button helps (see the issue below).

## Rollback

- Kernel only changed: restore **Boot** in TWRP (**Restore**).
- ROM and kernel changed: restore the previous matching pair **System + Boot**.
- The bootloader and TWRP are not touched by the installation, so TWRP stays reachable.

This rollback has **not** been tested.

## Tested and known issues

- **Checked on the maintainer's installation:** the screen and buttons, multi-touch (10 fingers registered), rotation, brightness, camera preview, switching and short video recording, Wi-Fi, Bluetooth audio, charging, USB/MTP. GPS and OTG were reported working by the maintainer.
- **microSD:** one known-good 4 GB FAT32 card worked. This does not establish support for other cards or file systems.
- **Blue bands** appeared intermittently, including after wake. At the latest wake there was none, and four Elan presses and releases were recorded without fresh I²C errors. The issue is still open. A separate experimental tracing kernel also lost touch after sleep a couple of times.
- Short videos may have audible crackling (also heard over Bluetooth headphones). SIM/LTE and micro-HDMI were not tested.
- Userdebug build, SELinux permissive. Apps that depend on integrity checks are not guaranteed to work.

## Reporting a bug

Give the model, the exact release tag, the time and what happened: sleep or wake, camera, rotation, whether a microSD was inserted, and whether touch still responds under the band. If the tablet still responds, **do not reboot** before saving the log:

```cmd
adb shell dmesg > dmesg-display.txt
```

If a screenshot looks normal, a photo of the physical screen is more useful. Remove personal data from logs before posting.

## Kernel source and credits

`duma-v17-panel43-kernel-sources.zip` contains the v17 patch, the Panel43 patch, the exact `duma_v17.config`, build notes, the boot repacker and the GPL-2.0 license. Apply v17 first, then Panel43, to the [exact retiredtab base commit](https://github.com/retiredtab/android_kernel_google_msm/commit/47d2ae7d0d85cc002be1112a034b34fd0bb7395f). Do not substitute the older public v15 config or a diagnostic kernel without checking the build definitions.

Kernel changes are GPL-2.0. Android and LineageOS components keep their own licenses. Thanks to LineageOS, retiredtab, followmsi, yatto, ElementalX, ASUS and the forum testers. Port maintainer: **xiamist**.
