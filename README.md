# rpi0w-buildroot

Custom minimal embedded Linux image for the **Raspberry Pi Zero W** (ARMv6, 512 MB RAM) built with **Buildroot (`2026.02.3` LTS)**, featuring **USB OTG Serial Gadget (`ttyGS0`)** access without an external USB-to-TTL adapter.

## Features
- **Target:** Raspberry Pi Zero W (`bcm2708-rpi-zero-w`, Linux `6.12.61` `armv6l`)
- **Init & `/dev`:** BusyBox `init` + `devtmpfs` with custom `S05usbgadget` module loader (`dwc2` + `g_serial`)
- **Headless USB Serial Console:** `getty` spawned on `/dev/ttyGS0` at `115200` baud over the middle micro-USB (`USB`) port
- **Footprint (`v0.2`):** ~153 MB SD image (`boot.vfat` + `rootfs.ext4`), 27.8 MB rootfs used, ~10 MB RAM used at idle

## Repository Layout
```text
rpi0w-buildroot/
├── README.md
├── LICENSE
├── configs/
│   └── pizero_w_usbserial_defconfig
├── board/pizero-w/
│   ├── boot/
│   │   ├── config.txt
│   │   └── cmdline.txt
│   └── rootfs-overlay/
│       └── etc/init.d/S05usbgadget
└── docs/
    └── 01-setup-and-usb-serial.md
```

## Quick Build
```bash
git clone https://github.com ~/buildroot
git clone https://github.com ~/rpi0w-buildroot
cd ~/buildroot && git checkout 2026.02.3
make defconfig BR2_DEFCONFIG=\$HOME/rpi0w-buildroot/configs/pizero_w_usbserial_defconfig
make -j\$(nproc)
```

## Documentation
- [01 – Host Environment Setup & USB Serial Gadget](docs/01-setup-and-usb-serial.md)

## Author
**sknovacore** – [@sknovacore](https://github.com)
