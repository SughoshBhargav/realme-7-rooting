# realme 7 rooting: PixelOS 16 + Magisk

A tested, step-by-step record of installing **PixelOS 16** (Android 16) on a **realme 7 (RMX2151, codename `salaa`)**
and rooting it with **Magisk**. It also applies to the rest of the MediaTek MT6785 "RM6785" family
(realme 6 / 6i / 6s, Narzo 20 Pro, Narzo 30 4G).

## What's here

| File | What it is |
|---|---|
| [`REALME7_PIXELOS_NOTES.md`](REALME7_PIXELOS_NOTES.md) | The full guide: device facts, tools, how to enter each mode, the working procedure, every problem hit and its fix, maintenance, Play Integrity, safety |
| [`CLAUDE_ROOTING_PROMPT.md`](CLAUDE_ROOTING_PROMPT.md) | A single prompt for [Claude Code](https://claude.com/claude-code) that runs the whole process phase by phase, checking after every step and asking before every write to the phone |
| [`tools/backup-script.txt`](tools/backup-script.txt) | mtkclient script: back up the device-unique partitions (IMEI/calibration) |
| [`tools/flash-c16-script.txt`](tools/flash-c16-script.txt) | mtkclient script: flash the RUI2 (C.16) firmware, keeping the preloader and device-unique partitions |

## The one thing to know

> If the bootloader was unlocked with **mtkclient** (not realme's Deep Testing app), the stock `lk` refuses to boot
> any unsigned recovery or ROM. You must **flash a patched lk first**.

Without it, every custom recovery flashes fine but then shows the orange-state screen and powers off or reboots to
Android. See §0 and §6 of the guide.

## Procedure at a glance

1. Back up the device-unique partitions with mtkclient (BROM mode).
2. Get to realme UI 2.0 firmware (C.16).
3. Flash the **patched lk** (to `lk` only, never `lk2`).
4. Flash and boot a recovery that matches the current firmware (TWRP, RUI2).
5. In recovery: wipe → sideload PixelOS → write the PixelOS recovery → reboot to recovery → format data (f2fs) → boot.
6. Patch `boot.img` in Magisk → `fastboot flash boot` → verify `su -c id`.
7. Optional: Zygisk + PlayIntegrityFork (only **Basic** integrity is realistic on Android 13+ with an unlocked bootloader).

## Not included

ROMs, firmware, images, recoveries and backups are **not** in this repo (size, licensing, and backups hold
device-unique IMEI data). Download links and Telegram post references are in the guide.

## Disclaimer

Flashing firmware, unlocking and rooting can brick your device, void your warranty and wipe your data. Back up first,
keep the battery above 50%, and follow the steps at your own risk.

## Credits

[RM6785 community docs](https://github.com/realme-mt6785-devs/RM6785-docs) ·
[PixelOS](https://pixelos.net/) ·
[Magisk](https://github.com/topjohnwu/Magisk) ·
[mtkclient](https://github.com/bkerler/mtkclient) ·
[PlayIntegrityFork](https://github.com/osm0sis/PlayIntegrityFork) ·
[TWRP](https://twrp.me/) / [PBRP](https://pitchblackrecoverydevices.github.io/RMX2151)
