# 01 – Custom Buildroot Linux & USB Serial Gadget (Raspberry Pi Zero W)

## Goal
Build a custom, minimal embedded Linux image for the **Raspberry Pi Zero W** (2017, ARMv6, 512 MB RAM) using Buildroot, and establish a working login shell over the middle micro-USB port (`USB` OTG) without needing an external USB-to-TTL serial adapter.

## 1. Host Environment Setup

| Item | Value |
| :--- | :--- |
| **Laptop** | AMD Ryzen 3 7320U, 8 GB RAM, 477 GB NVMe SSD (`C:`, `D:`, `E:` partitions) |
| **Host OS** | Windows + WSL2, Ubuntu 24.04.5 LTS (Python 3.12.3, gcc 13.3.0, git 2.43.0) |
| **WSL Virtual Disk** | `D:\wsl\Ubuntu2404\ext4.vhdx` |
| **WSL Resource Limits** | `.wslconfig`: `memory=5GB`, `processors=6`, `swap=4GB` |

## 2. USB Serial Gadget Architecture (`v0.2`)
1. **Kernel Modules (`=m`) with BusyBox Init:** Both `CONFIG_USB_DWC2=m` (`CONFIG_USB_DWC2_DUAL_ROLE=y`) and `CONFIG_USB_G_SERIAL=m` are built as loadable modules, while the system uses `BR2_INIT_BUSYBOX=y` and `BR2_ROOTFS_DEVICE_CREATION_DYNAMIC_DEVTMPFS=y` (no `systemd` or `mdev`). Therefore, `modules-load=dwc2,g_serial` in `cmdline.txt` is ignored at boot and an explicit `modprobe` init script is required.
2. **Boot Overlay (`board/pizero-w/boot/config.txt`):** Appended `dtoverlay=dwc2` to switch the DWC2 USB controller into OTG/device mode.
3. **Init Script (`board/pizero-w/rootfs-overlay/etc/init.d/S05usbgadget`):** Loads `dwc2` and `g_serial` during `/etc/init.d/rcS` to create `/dev/ttyGS0` before `getty` spawns at `115200` baud.

## 3. Baseline Target Measurements (`v0.2`)

| Metric | Measured Value |
| :--- | :--- |
| **Kernel** | Linux 6.12.61 (`armv6l`) |
| **Memory (RAM)** | 392 MB total, 10 MB used, 377 MB free |
| **Root Filesystem** | 107 MB total, 27.8 MB used (28%) |
| **Serial Device Node** | `/dev/ttyGS0` active over middle `USB` micro-USB port |
