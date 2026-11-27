# Realme 7 (RMX2151): PixelOS 16 + Magisk root guide

A guide to installing a custom ROM on the realme 7 and rooting it, written from a real run on this phone.
It covers the working procedure, every problem hit along the way, and how each one was solved.

- **Final state (2026-11-27):** PixelOS 16.2 (Android 16, build `BP4A.251205.006`), rooted with **Magisk 31.1**,
  Zygisk on, PlayIntegrityFork v19 installed (passes **Basic** integrity only; see §8).
- **Companion file:** `CLAUDE_ROOTING_PROMPT.md` is a single prompt that has Claude Code run this whole process with checks.

---

## 0. TL;DR: the one thing that matters

> **If the bootloader was unlocked with mtkclient (not realme's Deep Testing app), the stock `lk` will NOT boot any
> unsigned recovery or ROM. You must flash a *patched lk* first.**

Symptom without it: every custom recovery flashes fine (`OKAY`), but booting it shows the orange-state screen, then
the phone **powers off** or **watchdog-resets into Android** (`ro.boot.bootreason=wdt` / `Watchdog`).
Stock (realme-signed) recovery and Android keep booting normally, which makes it look like a recovery problem.
It isn't one: the fix is the patched lk.

How to tell which unlock you have: Deep Testing app not installed + `ro.boot.flash.locked=0` ⇒ mtkclient (seccfg) unlock.

---

## 1. Device facts

| Property | Value |
|---|---|
| Model | **RMX2151** (realme 7), device `RMX2151L1` |
| Custom-ROM codename | **`salaa`** (shared with RMX2153/2155/2156/2161/2163, Narzo 20 Pro, Narzo 30 4G) |
| SoC | MediaTek **MT6785** (Helio G95), family "RM6785"; BROM hwcode `0x813` (SBC on, SLA off, DAA on: mtkclient bypass works) |
| Storage | UFS, 4096-byte sectors |
| Partition scheme | Non-A/B, dynamic partitions (`super`), Treble |
| `recovery` | 0x6200000 = 102,760,448 bytes (`recovery_a` is a different 32 MB partition: never touch it) |
| `boot` | 32 MiB |
| Original firmware | `RMX2151PU_11_A.91` (realme UI **1.0**, Android 10) |
| USB IDs | Android/adb `VID_22D9`; fastbootd/lk fastboot `VID_18D1&PID_4EE0`; recovery adb `VID_18D1&PID_D001`; MTK BROM/preloader `VID_0E8D` (`PID_20FF` HID = off-charging, not BROM) |

### Firmware generations (important)
Custom recoveries and ROMs are built per **realme UI (RUI)** firmware generation. A recovery for the wrong
generation hangs. Firmware = lk, tee, gz, scp, sspm, spmfw, md1img, dtbo, preloader and similar.

| RUI | Android | Example build | Notes |
|---|---|---|---|
| RUI1 | 10 | A.91 | Nothing modern boots on it |
| **RUI2** | 11 | **C.16** | The community docs' starting point |
| RUI3 | 12 | (bundled in ROMs) | Modern ROMs such as PixelOS 16 **flash RUI3 firmware themselves** |

---

## 2. Tools (Windows 11)

| Tool | Location / version |
|---|---|
| adb / fastboot | Android SDK Platform-Tools (v36.0.2 used) |
| mtkclient | `tools\mtkclient` (tag v2.1.4.1, github.com/bkerler/mtkclient), venv `tools\mtkclient-venv` (Python 3.14) |
| UsbDk | 1.0.22 (needed by mtkclient on Windows) |
| aria2c | via winget: multi-connection SourceForge downloads (single SF mirror ≈ 100–250 KB/s) |

Run mtkclient:
```powershell
& ".\tools\mtkclient-venv\Scripts\python.exe" -I ".\tools\mtkclient\mtk.py" <command>
```
Shell gotcha: the `!` prefix in Claude Code runs **Git Bash**, so use `/c/...` paths and no PowerShell `&`.

---

## 3. Entering each mode

| Mode | How | Notes |
|---|---|---|
| **BROM** (mtkclient) | Phone OFF → hold **Vol Up + Vol Down** → plug USB → release when mtkclient connects | Force off first: Power + Vol Up ~10 s. "Handshake failed" → unplug, retry. After a session the phone stays in DA mode: **unplug** before the next run |
| lk fastboot | Only with **patched lk**: `adb reboot bootloader` (or hold all buttons) | `fastboot getvar is-userspace` → `no` |
| fastbootd | `adb reboot fastboot` (from Android or stock recovery) | `is-userspace: yes`; works even with stock lk |
| Recovery | Phone off → **Vol Down + Power**, **release both at the first vibration**. With patched lk, **Power + Vol Up** also worked | Holding Power too long forces a restart. `adb reboot recovery` also works |
| Normal boot | Power | |

Quirks:
- Booting realme UI Android **restores the stock recovery** (only on stock ROM). After flashing a custom recovery, go straight into it.
- Stock-recovery fastbootd's `fastboot reboot recovery` doesn't really reboot; power off from the menu, then use buttons.
- realme sometimes turns **USB debugging off** after reboots: re-enable it and accept the RSA popup.
- The orange "device unlocked… cannot be trusted" screen is normal, not fastboot.
- A flaky USB cable caused constant reconnects; replacing the cable fixed it.

---

## 4. Files (relative to the project folder; `downloads\` and `backups\` are not in git)

| File | Size (bytes) | SHA-256 | Notes |
|---|---|---|---|
| `downloads\pixelos\PixelOS_salaa-16.2-20260619-2136.zip` | 2,438,250,446 | `9AEAE34F…EB85A86C` | Final build (device discontinued) |
| `downloads\pixelos\recovery-salaa_20260619_2136.img` | 102,760,448 | `5946ED58…2BE86621` | PixelOS recovery (RUI3) |
| `downloads\pixelos\boot-salaa_20260619_2136.img` | 33,554,432 | `5BD6760F…2DFE15BB` | Stock PixelOS boot (= `boot.img` in the zip) |
| `downloads\pixelos\extracted\` | | | `vbmeta*.img` (flags=3), `updater-script` from the zip |
| `downloads\firmware\extracted\C.16_DECRYPTED_RMX2151\` | | | Decrypted RUI2 C.16 firmware (63 files, scatter matches GPT) |
| `downloads\firmware\extracted\vbmeta_c16_flags3.img` | | | C.16 vbmeta patched to flags=3 |
| `downloads\lk\lk-rui2.img` | 1,289,104 | `BDC1F0AC…E8D30D850465` | **Patched RUI2 lk** (from `t.me/rm6785dumppAss/1096`) |
| `downloads\recoveries\twrp_rui2_new_a12_r7.img` | 102,760,448 | `1D1CE0C4…E91E71B249` | TWRP 3.7.0_12-4, RUI2 ("R7 New", `/903`) |
| `downloads\recoveries\pbrp\recovery.img` | 102,760,448 | | PBRP 4.0 (2023), **RUI3**: does not boot on RUI1/RUI2. Extracted from `PBRP-RMX2151-4.0-20230903-0927-OFFICIAL.zip` (sourceforge.net/projects/pbrp/files/RMX2151/) |
| `downloads\magisk\Magisk-v31.1.apk` | 10,679,283 | `89CEFAC0…D7C26AC6E7` | |
| `downloads\magisk\magisk_patched-31100_<random>.img` | 33,554,432 | (per device) | Generated by the Magisk app; currently flashed boot |
| `downloads\magisk\modules\pif-v19\PlayIntegrityFork-v19.zip` | 341,951 | `83B4D5F3…EA837B58F` | osm0sis |
| `backups\<date>_pre-rui2\` | | `SHA256SUMS.txt` | **Device-unique partitions: keep forever** (§9) |
| `tools\backup-script.txt`, `tools\flash-c16-script.txt` | | | mtkclient script-mode files |

Full hashes for the truncated entries: PixelOS zip `9AEAE34FA8E5E4E98AB32E5AE19080734D0ADB8E857F30D9D4B8D821EB85A86C`,
recovery `5946ED5843B32EFE0F53FCB62B373EC3E6D66A01EF838F1E54655FAD2BE86621`,
boot `5BD6760F18C1640B9118869D1C5A33A0E0DB7E44334197C0353743A72DFE15BB`,
lk `BDC1F0AC44F7963C63C17A1CF8371C036FF95C62AEE771C8B805E8D30D850465`,
TWRP `1D1CE0C47257CDDE3448205846B3EB1982DED30EDAF6FD2D19604CE91E71B249`,
Magisk `89CEFAC0A318AFA39FB3880C45C87B036C05BC1EBF02A7A715B7F8D7C26AC6E7`,
PlayIntegrityFork `83B4D5F32743805C5B5A69361D73B8AB9C095325E24F20711AFA1ABEA837B58F`.

---

## 5. The working procedure (from stock RUI1, mtkclient-unlocked)

### Step 1: Back up device-unique partitions (BROM, mtkclient)
`nvram, nvdata, nvcfg, persist, proinfo, protect1, protect2, seccfg, md_udc, otp, lk, lk2, boot, recovery, vbmeta*, dtbo,
frp, para, misc, oppo_custom, opporeserve1-3, my_custom` → `backups\<date>\` (+ SHA256SUMS).
These hold the IMEI and calibration data. Lose them and the phone loses network service.

### Step 2: Get to RUI2 firmware (C.16) with mtkclient
OTA to RUI2 wasn't offered (A.91 said "up to date", and the dialer codes `*#3954391#` / `*#391#` did nothing).
Used the community **decrypted C.16 OFP** (`t.me/rm6785dumppAss/1084`), flashed in BROM with script mode
(`tools\flash-c16-script.txt`, run from inside the C.16 folder because script mode splits on spaces):
- Writes lk, lk2, tee1/2, gz1/2, scp1/2, sspm_1/2, spmfw, md1img, audio_dsp, cam_vpu1-3, dtbo, boot, recovery, logo,
  vbmeta (**flags=3 patched**), vbmeta_system, vbmeta_vendor, opporeserve2, cdt_engineering, cache, super;
  then `e userdata,metadata`.
- **Not written:** preloader, nvram/nvdata/nvcfg/persist/proinfo/protect*/seccfg.
- Exit code 5 on the trailing `reset` line is harmless.
- First boot sat on the realme logo for a long time. Meanwhile `adb devices` showed `unauthorized`, which proves
  Android userspace was up, so just wait. Result: `RMX2151_11.C.16`, Android 11.

### Step 3: Flash the patched lk ← the step that was missed at first
- RUI2 patched lk for realme 7 = "same as realme 6": `t.me/rm6785dumppAss/1096` (RUI3: `/1098`;
  GUI variants `t.me/zzzstuff/195` RUI2 / `/194` RUI3).
- Verify before flashing: same section layout as the stock lk (`lk`, `cert1`, `cert2`, `lk_main_dtb`),
  identical `lk_main_dtb`, contains the patch marker string `Aah Shit here we go again`.
- Flash **lk only, never lk2**: `mtk.py w lk downloads\lk\lk-rui2.img` (BROM).
- Rollback: stock `C.16_DECRYPTED_RMX2151\lk.img`.
- Docs also say to erase **md_udc** after an mtkclient unlock. It wasn't needed here.

### Step 4: Flash and boot a recovery that matches the current firmware (RUI2)
- TWRP R7 New (RUI2) via fastbootd: `adb reboot fastboot` → `fastboot flash recovery twrp_rui2_new_a12_r7.img`.
- Power off → Power + Vol Up (or Vol Down + Power) → **TWRP 3.7.0_12-4 booted**.

### Step 5: Install PixelOS (in TWRP; NO boot into Android between steps)
1. Wipe → Advanced: Dalvik/ART + Data (+ Cache). "Failed to mount '/persist' (Device or resource busy)" is a harmless TWRP quirk.
2. Advanced → ADB Sideload → `adb sideload PixelOS_salaa-16.2-20260619-2136.zip`.
   The client stopping at ~46% is normal. Check the log for `script succeeded` / `RC=0` (took 353 s).
   The zip writes system/vendor/product/odm/system_ext, boot, dtbo, vbmeta*, **RUI3 firmware incl. preloader (sda/sdb)**
   and **its own patched RUI3 lk to lk + lk2** (it contains the same patch marker), so the patched lk survives.
3. Write the PixelOS (RUI3) recovery, since the RUI2 TWRP won't boot on RUI3 firmware any more:
   `adb push recovery-salaa_….img /tmp/` → `dd if=/tmp/… of=/dev/block/by-name/recovery bs=1M` → verify sha256.
4. TWRP Reboot → **Recovery** → PixelOS recovery → **Factory reset → Format data** (f2fs, required for Android 16).
5. Reboot system. Setup → enable USB debugging.

### Step 6: Root with Magisk
1. `adb install Magisk-v31.1.apk`; `adb push boot-salaa_….img /sdcard/Download/`.
2. Magisk → Install → *Select and Patch a File* → `magisk_patched-31100_*.img`; `adb pull` it.
3. `adb reboot bootloader` (real lk fastboot now) → `fastboot flash boot magisk_patched-….img` → `fastboot reboot`.
   Note: the patched lk **spoofs locked** (`getvar unlocked: no`, `flash.locked=1`, `green`), but flashing still works.
4. Verify: `adb shell su -c id` → `uid=0(root) … context=u:r:magisk:s0`.
   If you get `Permission denied` with logcat `Magisk: su: request rejected (2000)`: Magisk → Superuser tab → **+** → add
   **Shell** → Allow. (No "Apps and ADB" setting exists in 31.1.)

### Step 7 (optional): Play Integrity
- Enable Zygisk (`magisk --sqlite "replace into settings (key,value) values('zygisk',1)"` or the app toggle).
- Install PlayIntegrityFork (`magisk --install-module …zip`) → reboot → run its Action (`autopif4.sh`).
  It disables PixelOS's built-in `net.pixelos.certifiedprops.overlay` to avoid conflicts.
- Result: **Basic integrity only** (expected, see §8).

---

## 6. Problems hit and their fixes

| # | Problem / symptom | Cause | Fix |
|---|---|---|---|
| 1 | `adb reboot bootloader` just reboots; no fastboot via buttons | mtkclient unlock + stock lk = no lk fastboot | Use `adb reboot fastboot` (fastbootd); permanent fix is the **patched lk** |
| 2 | `fastboot --disable-verity --disable-verification flash vbmeta` → `Failed to find AVB_MAGIC at offset: 0` | fastboot quirk with that vbmeta | Flash a vbmeta already at flags=3 (flags = big-endian u32 at offset 0x78 → set byte 0x7B to 3, or use the ROM's) |
| 3 | PixelOS recovery on RUI1 → freeze → Android (`bootreason=Watchdog`) | Initially blamed on RUI1 vs RUI3 firmware; **really the stock lk** | Patched lk (+ matching firmware) |
| 4 | Couldn't get an RUI2 OTA (up to date, dialer codes dead, realme.com JS-only, `realme-ota` DMCA'd) | | Decrypted C.16 OFP via mtkclient |
| 5 | mtkclient: `VID_0E8D&PID_20FF` / "Handshake failed" | Not in BROM (that's off-charging HID) | Force off, then hold Vol Up + Vol Down **before** plugging |
| 6 | mtkclient: "Please disconnect, start mtkclient and reconnect" | Phone still in DA mode from the previous run | Unplug, re-enter BROM |
| 7 | mtkclient read backups are all 64 MiB | read-length quirk | Restore with `mtk w` (writes min(file, partition)) or truncate to the real size |
| 8 | First boot on C.16 "stuck" on the realme logo | Long first boot | Wait; `adb devices` showed `unauthorized` = booting fine |
| 9 | **PBRP, PixelOS recovery and TWRP-RUI2 all fail on C.16**: orange screen → 2nd vibration → off; next boot `bootreason=wdt` | **Stock lk refuses unsigned images** after an mtkclient unlock | **Flash patched lk** → TWRP booted first try |
| 10 | Button combo "vibrates, flashes, turns off" repeatedly | Holding Power forces restarts | Release both buttons at the first vibration |
| 11 | `! & "…fastboot.exe" …` → bash syntax error | `!` runs Git Bash | Bash syntax, `/c/…` paths |
| 12 | TWRP "Failed to mount /persist (busy)" | TWRP quirk | Ignore (wipe status=0) |
| 13 | TWRP disappeared after the ROM install | Intentional: RUI2 TWRP won't boot on the RUI3 firmware the ROM installs | Use the PixelOS recovery or an RUI3 TWRP (`/930`) |
| 14 | `su` from adb: Permission denied, no popup | Shell not allowed in Magisk | Superuser → **+** → Shell → Allow |
| 15 | Play Integrity: only Basic | A13+ Device verdict needs locked-bootloader attestation | See §8 |

**Lesson:** follow the RM6785 docs' unlock guide **literally**. "Patched lk is needed to make fastboot work" also means
"needed to boot anything unsigned". Matching the RUI generation was necessary but not sufficient.

---

## 7. Maintenance

- **PixelOS update / reflash** replaces boot and you lose root: re-patch the new `boot.img` in Magisk →
  `adb reboot bootloader` → `fastboot flash boot <patched>` (PixelOS salaa is discontinued; 16.2 is final).
- **Magisk update**: in-app (Direct install).
- **TWRP again** (optional): RUI3 builds only: TWRP R7 New `t.me/rm6785dumppAss/930`, OrangeFox `/906` `/916` `/924`.
  Flash with `fastboot flash recovery` from lk fastboot.
- **PIF fingerprint** expires about every 6 weeks (current: husky_beta, est. expiry 2026-12-16): Magisk → Modules →
  Play Integrity Fork → Action.
- **Going back to stock firmware** reinstates a stock lk, so you need the patched lk again before any custom image will boot.

## 8. Play Integrity: what's possible
- PlayIntegrityFork fixes the **<A13** verdict (used internally by Wallet/RCS). On Android 13+, **Device** needs a
  locked-bootloader hardware attestation, which spoofing can't produce. Pixel Canary fingerprints (autopif4)
  can no longer pass Device by themselves.
- Getting more needs Tricky Store / TEESimulator plus an unrevoked hardware keybox (leaked OEM keys, revoked
  quickly: not pursued) or a rare private fingerprint.
- Practical: hide root from specific apps with Magisk **DenyList**.

## 9. Safety
- Battery **≥ 50 %** before any firmware/ROM flash (the ROM writes the preloader). Use a good cable.
- Never flash `recovery_a`, `sda`/`sdb` (preloader) or `lk2` by hand; never write nvram/nvdata/nvcfg/persist/proinfo/protect*/seccfg.
- Unbrick of last resort: mtkclient BROM can read/write any partition regardless of bootloader state.
- Keep `backups\<date>_pre-rui2\`, since it is the only copy of the IMEI/calibration partitions.

## 10. References
- RM6785 community docs (the guide for this phone family): https://github.com/realme-mt6785-devs/RM6785-docs
  (site: https://realme-mt6785-devs.github.io/RM6785-docs/): `guides/10_bootloader_unlock.mdx`, `appendix/lk.mdx`,
  `appendix/recoveries.mdx`, `guides/27_installing_roms.mdx`, `guides/30_switching_rom_diff_rui.mdx`, `troubleshooting/rui2.mdx`.
  Telegram: `t.me/rm6785`, `t.me/rm6785Official`, `t.me/RM6785_Chat`; files: `t.me/rm6785dumppAss`.
- PixelOS salaa: https://pixelos.net/download/salaa · files: https://sourceforge.net/projects/pixelos-releases/files/sixteen/salaa/
- Magisk: https://github.com/topjohnwu/Magisk/releases · mtkclient: https://github.com/bkerler/mtkclient
- PlayIntegrityFork: https://github.com/osm0sis/PlayIntegrityFork
- PBRP RMX2151: https://pitchblackrecoverydevices.github.io/RMX2151

## 11. Handy commands
```bash
adb devices -l
adb shell getprop ro.boot.bootreason        # after unexpected reboots (wdt/Watchdog = crash)
adb reboot fastboot                         # fastbootd
adb reboot bootloader                       # lk fastboot (patched lk only)
fastboot getvar is-userspace                # yes = fastbootd, no = lk
fastboot flash recovery <img>
fastboot flash boot <magisk_patched.img>
adb sideload <rom.zip>                      # TWRP: Advanced → ADB Sideload
adb shell su -c id
python -I tools/mtkclient/mtk.py printgpt   # BROM
python -I tools/mtkclient/mtk.py r <part> <file>   /   w <part> <file>
```
