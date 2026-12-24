# iPod Nano 4G Rockbox — Port & Flash (Weekend Project)

This repository documents a from-scratch Rockbox bring-up on an **Apple iPod Nano 4th generation (8GB, S5L8720, 2008)**.
It includes the Rockbox source tree patches, a working wInd3x-based RAM-boot workflow, a dual-boot bootloader, and an **in-progress** Nano 4G NOR dual-boot installer (high-risk).

## iPod specs
- Model: Apple iPod Nano 4th gen (8GB)
- USB (disk mode): `05ac:1263`
- DFU: `05ac:1225`, WTF: `05ac:1243`
- Serial: `000A27001D4DD130`
- Volume name: `NEIL'S IPOD`, FAT32 8.0 GB, ~380 MB used
- Backup: `~/Documents/Neil_iPod_backup` (230 MB)

## Why battery dies every ~5 seconds
Classic aged Li-ion failure (18-year-old Nano 4G): voltage sag/brownout causes reset/boot loop. Not software-fixable; battery replacement required.

## What works
- Rockbox UI boots on Nano 4G (RAM boot via wInd3x haxed DFU).
- Dual-boot bootloader: hold **Hold switch during boot** → original Apple OS.
- FAT writeback panic patched (FTL is read-only on this path).
- One-command RAM boot: `scripts/boot-rockbox-nano4g.sh`.

## What does NOT work (yet)
- **Permanent on-device (NOR) dual-boot install.** mks5lboot has no `nn4g` installer target. The Nano 4G NOR installer is being ported (see `src/dualboot.c`, `src/mks5lboot/`). High brick risk. Use RAM boot until installer is verified.

## Quick start
```bash
# 1. Put iPod in DFU: Menu+Select until reboot, then Center+Play on black screen.
# 2. Run:
./scripts/boot-rockbox-nano4g.sh
```

## Build (from source)
```bash
cd rockbox
# toolchain
brew install arm-none-eabi-gcc libusb
mkdir -p /tmp/armelfbin
for x in /opt/homebrew/bin/arm-none-eabi-*; do ln -sf "$x" /tmp/armelfbin/arm-elf-eabi-"${x##*arm-none-eabi-}"; done

# bootloader
mkdir build-nano4g && cd build-nano4g
../tools/configure --target=ipodnano4g --type=b
make -j8

# app
mkdir ../build-nano4g-app && cd ../build-nano4g-app
../tools/configure --target=ipodnano4g --type=n
make -j8
```

## Patches
- `src/ipod-s5l87xx.c` — dev-menu / hold-switch dual-boot experiments (restored to normal).
- `src/fat.c` — FAT writeback non-fatal (was panicking on read-only Nano 4G FTL).
- `src/mks5lboot/ipoddfu.c` — accept WTF PID `0x1243` in `ipoddfu_send_n4g()`.
- `src/dualboot.c` — Nano 4G (S5L8720) path work-in-progress.

## Artifacts
- `artifacts/bootloader-n4g-dualboot.img1` — clean dual-boot bootloader (81854 bytes)
- `artifacts/bootloader-n4g-dev.img1` — dev-menu bootloader (83262 bytes)
- `artifacts/mks5lboot` — patched mks5lboot binary
- `artifacts/rockbox-ipodnano4g.zip` — Rockbox daily build

## Risks
NOR write/install may brick the iPod. User acknowledged. Keep backup + recovery artifacts. Use `wInd3x restore` / iTunes restore if bricked.

## Credits
Rockbox, wInd3x (freemyipod), mks5lboot.
