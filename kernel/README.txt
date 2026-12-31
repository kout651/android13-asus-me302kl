Kernel changes for ASUS MeMO Pad FHD 10 LTE (ME302KL, duma) on top of
retiredtab's flo kernel (followmsi-13 branch, Linux 3.4).

Base commit: 47d2ae7d0d85cc002be1112a034b34fd0bb7395f
https://github.com/retiredtab/android_kernel_google_msm/commit/47d2ae7d0d85cc002be1112a034b34fd0bb7395f

duma-on-flo-kernel-v17.patch  - source changes, v17 (apply with: git apply on the base tree)
duma_v17.config               - kernel config used for v17
duma-on-flo-kernel-v15.patch, duma_v15.config - older v15 files, kept for reference

The Panel43 patch (front camera MI1040 no longer drives PM8921 GPIO 43, which is the LCD
power on duma), the build notes and the repacker are in duma-v17-panel43-kernel-sources.zip,
attached to the release. Apply v17 first, then Panel43.

repack_boot.py  - replaces only the kernel inside a boot.img (in ../tools)

Build notes: use bash, not sh. Build with LineageOS gcc 4.9 (arm-linux-androideabi-),
make CC="${CROSS_COMPILE}gcc" (scripts/gcc-wrapper.py needs Python 2), and "make oldconfig"
(not olddefconfig) for 3.4.

Based on: retiredtab flo kernel, yatto/ElementalX duma kernel (GPL-2.0).
