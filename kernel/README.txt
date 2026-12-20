Kernel changes for ASUS MeMO Pad FHD 10 LTE (ME302KL, duma) on top of
retiredtab's flo kernel (followmsi-13 branch, Linux 3.4, base commit 47d2ae7d).

duma-on-flo-kernel-v15.patch - source changes (apply with: git apply on the flo kernel tree)
duma_v15.config              - kernel config used for the v15 build
repack_boot.py               - replaces only the kernel inside a boot.img  (in ../tools)
make_system_img.py           - builds system.img from a LineageOS OTA zip (in ../tools)

Build notes: use bash, not sh. Build with LineageOS gcc 4.9 (arm-linux-androideabi-),
make CC="${CROSS_COMPILE}gcc" (scripts/gcc-wrapper.py needs Python 2), and "make oldconfig"
(not olddefconfig) for 3.4.

Based on: retiredtab flo kernel, yatto/ElementalX duma kernel (GPL-2.0).
