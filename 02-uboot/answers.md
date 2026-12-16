# HW02 — U-Boot Build from Source (Raspberry Pi 3B+)

## 1. Build the binaries

### 1.1 Clone
```bash
git clone --depth 1 --branch v2026.07 https://git.u-boot-project.org/u-boot/u-boot.git
```
- U-Boot version: v2026.07
- **Full vs shallow clone trade-off:** If I needed to perform development on the U-Boot project itself (bisecting, browsing history, switching between releases, sending patches), I would need a full clone. However, since I am only compiling one release of U-Boot for my RPi 3B+ board, I opted for a shallow, single-branch clone of the latest stable tag — only its most recent commit. This saved disk space and was much faster to download, as it didn't require fetching the entire repository history.

### 1.2 Board identification
| Item | Value |
|---|---|
| Board | `Raspberry Pi 3 Model B+` |
| Architecture | `64-bit` |
| defconfig | `rpi_3_b_plus_defconfig` |

### 1.3 Toolchain
- Toolchain used: `aarch64--glibc--stable-2024.05-1` (Bootlin)
- **Why ARM32 or ARM64:** The RPi 3B+ (Cortex-A53) is a 64-bit board and I build U-Boot for 64-bit mode (`rpi_3_b_plus_defconfig`, `arm_64bit=1`), so an ARM64 (AArch64) cross toolchain is needed. I reused the same toolchain from assignment 1.

### 1.4–1.5 Configure and build
```bash
export PATH=$HOME/yocto-introduction-course/aarch64--glibc--stable-2024.05-1/bin:$PATH
export CROSS_COMPILE=aarch64-linux-
export ARCH=arm64
mkdir -p $HOME/yocto-introduction-course/02-uboot/boot
cd $HOME/yocto-introduction-course/02-uboot/u-boot/
make O=build rpi_3_b_plus_defconfig
make O=build -j$(nproc)
cp build/u-boot.bin $HOME/yocto-introduction-course/02-uboot/boot/
```

### 1.6 Outputs
- U-Boot binary: `$HOME/yocto-introduction-course/02-uboot/boot/u-boot.bin` (built as `u-boot/build/u-boot.bin`)
- DTB: `$HOME/yocto-introduction-course/02-uboot/boot/bcm2710-rpi-3-b-plus.dtb`, taken from the Raspberry Pi firmware repo (`firmware/boot/`). U-Boot also builds its own copy as `build/arch/arm/dts/bcm2837-rpi-3-b-plus.dtb`; the firmware passes its DTB to U-Boot at runtime, so I used the firmware one.
- **DTB naming pattern:** `<SoC>-<board_family>-<model_number>-<model_letter>[-<variant>].dtb`
- **Raspberry Pi 2 Model B DTB name:** `bcm2836-rpi-2-b.dtb`

---

## 2. Prepare binaries and flash the SD card

### 2.1 Firmware
```bash
git clone --depth 1 --single-branch --branch master https://github.com/raspberrypi/firmware.git
```

### 2.2 Firmware blobs
| File | RPi 3B+ (BCM2837B0) | RPi 4 (BCM2711) | Why |
|---|---|---|---|
| `bootcode.bin` | Yes | No | On Pi 1/2/3 the boot ROM can only load this second-stage bootloader from the SD card; it then loads the GPU firmware. The Pi 4 has the second stage in its on-board SPI EEPROM, so it skips `bootcode.bin`. |
| `start*.elf` | `start.elf` | `start4.elf` | GPU (VideoCore) firmware: reads `config.txt`, loads the DTB and overlays, then starts `u-boot.bin` on the ARM cores. The Pi 4 uses a different GPU (VideoCore VI vs IV) and memory/boot design, so it needs its own build, `start4.elf`. |
| `fixup*.dat` | `fixup.dat` | `fixup4.dat` | Linker/memory-split data that must match the `start*.elf` it is paired with. |
| `overlays/disable-bt.dtbo` | Yes | Yes | Both boards connect the full PL011 UART to Bluetooth by default and leave GPIO14/15 on the weaker mini-UART. This overlay disables Bluetooth so the PL011 goes to GPIO14/15, giving U-Boot and the kernel one stable serial console. |

- **Which files does the Rpi 4 need/skip?** The Rpi 4 needs `start4.elf`, `fixup4.dat` and `overlays/disable-bt.dtbo` (plus `u-boot.bin`, `bcm2711-rpi-4-b.dtb` and `config.txt`). It skips `bootcode.bin`, because its second-stage bootloader lives in the on-board SPI EEPROM instead of on the SD card. It also does not use `start.elf` / `fixup.dat`, which are built for the VideoCore IV GPU of the Pi 1/2/3.

  > **Note:** My board is a **Raspberry Pi 3B+**, not a Rpi 4, so I used the Pi 3 set instead: `bootcode.bin`, `start.elf`, `fixup.dat` and `overlays/disable-bt.dtbo` (plus `u-boot.bin`, `bcm2710-rpi-3-b-plus.dtb` and `config.txt`). The 3B+ has no boot EEPROM, so it cannot skip `bootcode.bin`; my first attempt with the Rpi 4 files (`start4.elf` / `fixup4.dat`) gave no serial output at all.

- **Why is the `start*.elf` name different across models?** `start*.elf` is the firmware that runs on the VideoCore GPU, not on the ARM cores, so it must be built for the specific GPU and boot flow of the SoC. The Pi 1/2/3 (BCM2835/2836/2837, VideoCore IV) share `start.elf`; the Pi 4 (BCM2711, VideoCore VI, new memory map and EEPROM-based boot) needs a separate build, `start4.elf`. The `fixup*.dat` file must match its `start*.elf`, which is why they come in pairs (`start.elf`/`fixup.dat`, `start4.elf`/`fixup4.dat`). Extra suffixes select feature variants of the same firmware: `_x` adds camera/codec support, `_cd` is a cut-down version, `_db` is a debug build. On my Raspberry Pi 3B+ (BCM2837B0) I used `start.elf` + `fixup.dat`.

### 2.3 config.txt
```ini
enable_uart=1
kernel=u-boot.bin
arm_64bit=1
dtoverlay=disable-bt
```

### 2.4 Identify and format the SD card
I ran `lsblk` before and after inserting the card. The new device was `/dev/sda`, and its size matched my SD card, so I confirmed it was the card and not a system disk before formatting.

```bash
lsblk
sudo umount /dev/sda1
sudo parted /dev/sda --script mklabel msdos mkpart primary fat32 1MiB 100%
sudo mkfs.vfat -F 32 /dev/sda1
sudo mkdir -p /mnt/boot
```

### 2.5 Copy boot files
```bash
sudo mount /dev/sda1 /mnt/boot
sudo cp -r $HOME/yocto-introduction-course/02-uboot/boot/* /mnt/boot/
sync
sudo umount /mnt/boot
```

Final SD card layout:
```text
├── bcm2710-rpi-3-b-plus.dtb
├── bootcode.bin
├── config.txt
├── fixup.dat
├── overlays
│   └── disable-bt.dtbo
├── start.elf
└── u-boot.bin

2 directories, 7 files
```

### 2.6 Serial console output
- Serial adapter / terminal / settings: USB-TTL adapter on GPIO14/15/GND, `sudo tio -b 115200 /dev/ttyUSB0` (115200 8N1)
```text
U-Boot 2026.07 (Dec 17 2026 - 00:12:34 +0300)

DRAM:  948 MiB
RPI 3 Model B+ (0xa020d4)
Core:  88 devices, 13 uclasses, devicetree: board
MMC:   mmc@7e202000: 0, mmcnr@7e300000: 1
Loading Environment from FAT... Unable to read "uboot.env" from mmc0:1... 
In:    serial,usbkbd
Out:   serial,vidconsole
Err:   serial,vidconsole
Net:   No ethernet found.

starting USB...
USB DWC2
Bus usb@7e980000: 4 USB Device(s) found
       scanning usb for storage devices... 0 Storage Device(s) found
Hit any key to stop autoboot: 0
U-Boot>
```

---

## 3. Changes from the Rpi 4 instructions
My board is a **Raspberry Pi 3B+ (BCM2837B0, 64-bit Cortex-A53)**, so I adapted the Rpi 4 steps:

| Item | Rpi 4 (task) | Rpi 3B+ (mine) |
|---|---|---|
| defconfig | `rpi_arm64_defconfig` | `rpi_3_b_plus_defconfig` |
| Architecture / toolchain | ARM64, `aarch64-*` | Same: ARM64, `aarch64-*` |
| DTB | `bcm2711-rpi-4-b.dtb` | `bcm2710-rpi-3-b-plus.dtb` (from the firmware repo) |
| Second-stage bootloader | none (SPI EEPROM) | `bootcode.bin` required |
| GPU firmware | `start4.elf` + `fixup4.dat` | `start.elf` + `fixup.dat` |
| Overlay | `overlays/disable-bt.dtbo` | Same |
| `config.txt` | `enable_uart=1`, `kernel=u-boot.bin`, `arm_64bit=1`, `dtoverlay=disable-bt` | Same |

## 4. Problems encountered and solutions
| Problem | Cause | Solution |
|---|---|---|
| No output at all on the serial console after power-on | The SD card had the Rpi 4 firmware (`start4.elf`, `fixup4.dat`) and no `bootcode.bin`; the 3B+ boot ROM could not find its second stage, so U-Boot never started | Copied `bootcode.bin`, `start.elf` and `fixup.dat` from `firmware/boot/` to the boot partition |
| `disable-bt` overlay was not applied | `disable-bt.dtbo` was in the root (later in `overlay/`), but the firmware only looks in `overlays/` | Moved it to `overlays/disable-bt.dtbo` |

## 5. Open questions for the class
- U-Boot builds `bcm2837-rpi-3-b-plus.dtb`, but the firmware ships `bcm2710-rpi-3-b-plus.dtb` for the same board. Why are there two names, and which DTB does U-Boot actually use at runtime (firmware-provided vs built-in)?
- What does `Unable to read "uboot.env" from mmc0:1` mean? Where should the U-Boot environment be stored, and how do we create it (`saveenv`)?
- Without `disable-bt`, the console is on the mini-UART, whose baud rate depends on the VPU core clock. How exactly does `enable_uart=1` keep it stable, and what are the trade-offs of each UART?
