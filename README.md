# Android 13 (LineageOS 20) for ASUS MeMO Pad FHD 10 LTE (ME302KL, "duma")

[Русская версия](README.ru.md)

Unofficial port of Android 13 (LineageOS 20, Nexus 7 "deb" LTE build 2023-08-30) to the ASUS MeMO Pad FHD 10 LTE (ME302KL, APQ8064), running on a custom 3.4 kernel (flo followmsi-13 kernel + duma board / Orise panel support).

> Unofficial and experimental. Flash at your own risk. Everything is tested on one device only.

## Status

**Working:** display, touch, Wi-Fi, Bluetooth, audio, GPS, sensors, cameras, USB, microSD (FAT, needs `duma_sdcard_fstab.zip`). Boots to a fully usable system.

**Not working / known issues:**
- Sometimes in the camera, especially after rotating the tablet, the screen goes black with the backlight on, or blue stripes appear. Android composes the frame correctly (screenshots look fine) and the kernel log shows no errors. A short press of the power button helps. Cause under investigation
- Device still shown as "Nexus 7" in Settings (rename zip provided: `duma_device_name_v2.zip`)
- SELinux permissive, no KCAL (color calibration)
- No exFAT/NTFS in the kernel, FAT only

## What you need

- An ME302KL with an unlocked bootloader and TWRP 3.2.3 installed (SevenMaxs build, link in the 4PDA thread).
- A Windows PC and a USB cable.
- **Platform-Tools (adb and fastboot):** https://developer.android.com/tools/releases/platform-tools. Unpack it, for example, to `C:\platform-tools`.
- **USB driver:** ASUS USB Driver (from the ASUS site) or the Google USB Driver (https://developer.android.com/studio/run/win-usb). Check: run `adb reboot bootloader`, Device Manager should show "Android Bootloader Interface" without a yellow mark. If it has one, install the driver manually (right click, Update driver, Let me pick from a list).
- Battery charge of at least 25% is recommended.
- A backup of your data and a TWRP backup of the current system. `system.img` is about 1.3 GB, leave room on your PC.

## Installation (Windows, fastboot + TWRP 3.2.3)

1. Make a backup in TWRP (Backup).
2. Flash `system.img` in TWRP.
3. Flash the kernel: `adb reboot bootloader`, then `fastboot flash boot boot_a13_v15.img`. The warning about `super` is harmless. You can instead install `duma-v15-AK3.zip` from TWRP, but it has not been tested on the device.
4. Boot into TWRP again and flash `duma_firmware_a13.zip` (needed for Wi-Fi, audio and sensors).
5. For microSD flash `duma_sdcard_fstab.zip` (adds the slot to `fstab.flo`). Without it the kernel sees the card, but Android does not.
6. Optional: `duma_device_name_v2.zip` to change the model name shown in Settings.
7. Reboot. The first boot takes 2-3 minutes.

Download files from the Releases page. SHA-256 checksums are in the release description. To check a file on Windows: `certutil -hashfile boot_a13_v15.img SHA256` (the value must match).

## After the first boot

- Do not interrupt the first boot, it takes 2-3 minutes.
- microSD (FAT) appears in Settings, Storage after `duma_sdcard_fstab.zip` is installed. exFAT and NTFS cards are not readable by this kernel.
- If the screen goes black with the backlight on, or blue stripes appear, press the power button briefly.
- When reporting a problem in the 4PDA thread, attach `adb shell dmesg > dmesg.txt` and a screenshot. For a black screen take the log before pressing the power button.

## Rollback

- **Go back to the previous kernel:** `adb reboot bootloader`, then `fastboot flash boot boot_a13_v9.img` (from release v1.0) or another image you need, then `fastboot reboot`. The system is not touched, this is usually enough if the tablet does not boot with the new kernel.
- **Go back to the previous system completely:** boot into TWRP (`adb reboot recovery`), choose Restore and the backup from step 1 of the installation.
- **If nothing boots:** the bootloader and TWRP are not touched by the installation, so fastboot and TWRP stay available. Flash the last working `boot` image.
- The microSD line in `fstab.flo` is harmless, there is no need to remove it (it disappears when `system.img` is flashed again).

## Changes in v15

- microSD: TLMM GPIO 34, used as card detect, is the WPC_POK pin on duma. Card detect was removed and the slot is polled (`CONFIG_MMC_MSM_SDC3_POLLING=y`). For Android to see the card, `fstab.flo` needs the line `/devices/platform/msm_sdcc.3/mmc_host/mmc1* auto auto defaults voldmanaged=sdcard1:auto`, which `duma_sdcard_fstab.zip` adds.

## Changes in v10-v14

**Touch (`ektf3k.c`)**
- Removed the `printk "dt2w x=%d y=%d"`.
- New resume: 30 ms pause after the power command, up to 3 re-reads before a reset, 8 attempts instead of 5, the hello packet `55 55 55 55` counts as success.
- Race fixed: the IRQ handler remembers the chip's power-state reply (`elan_wake_pwr_state`) and resume accepts it instead of doing an extra reset.

**Board (`board-duma.c`)**
- `add_i2c_anx7808_device` returns at once on duma: slimport no longer takes GPIO 7.
- `duma_touch_power_cycle` now does `gpio_request` for the touch power and reset lines.

**Build and config**
- `arch/arm/tools/mach-types`: added the `apq8064_duma ... 7803` line (the v9 patch did not build without it).
- `duma_defconfig`: `CONFIG_RT_GROUP_SCHED` disabled (it made Bluetooth abort on Android 13), `CONFIG_LOG_BUF_SHIFT=20` (1 MB log buffer instead of 128 KB).

**Log cleanup** (moved to `pr_debug`, silent by default)
- `ektf3k.c`: empty `FF` packets, resume service lines.
- `bq27541_battery.c`: `BAT_NOTICE` macro (battery dump every 10 s).
- `smb345-charger.c`: 8 periodic thermal-control lines, new `SMB_DBG` macro.
- `wakeup.c`: the `msm_hsic_host activate skipped` message.
- `msm_iommu.c`: the IOMMU fault dump is printed at most 16 times per 60 s (fault handling itself unchanged).

**Not kernel**
- `duma_device_name_v2.zip`: changes `ro.product.*.model` in all six `build.prop` files, including the two `odm` ones the old zip skipped.

Display (`mdp4_*`) and camera code did not change in v10-v14. In the patch the display code comes from the duma kernel (ElementalX), not from the base flo kernel.

## Source code (GPL-2.0)

- `kernel/duma-on-flo-kernel-v15.patch` - kernel changes (diff against the flo followmsi-13 kernel, Linux 3.4)
- `kernel/duma_v15.config` - kernel config used for the v15 build
- `tools/repack_boot.py` - replaces only the kernel inside a boot.img
- `tools/make_system_img.py` - builds system.img from a LineageOS OTA zip

## Credits and thanks

- **LineageOS** team - the base system (LineageOS 20, Nexus 7 "deb" build)
- **retiredtab** - Android 13 for Nexus 7 and the flo kernel (followmsi-13 branch)
- **followmsi** - flo kernel work
- **yatto / ElementalX** - duma kernel (GPL-2.0), the source of the board support
- **ASUS** - original duma kernel and firmware sources
- **4PDA community** - testing and feedback, in particular the ME302KL thread
- **Claude (Anthropic)** - kernel porting assistance (board/panel/touch support, debugging)

Port and testing by **xiamist** (kout651).

## License

Kernel changes are GPL-2.0, like the Linux kernel. LineageOS and Android components keep their original licenses (Apache-2.0 and others). This is not an official LineageOS build.
