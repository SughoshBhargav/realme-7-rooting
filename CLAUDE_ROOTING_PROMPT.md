# One-shot prompt: root / custom-ROM an RM6785 realme phone with Claude Code

Open Claude Code in this repo's folder (so it can read `REALME7_PIXELOS_NOTES.md`), plug in the phone with
USB debugging on, and paste everything inside the box below. Edit the **GOAL** line first if you want something different.

Works for the realme 7 / 6 / 6i / 6s / Narzo 20 Pro / Narzo 30 4G family (MT6785, "RM6785").
It was written from the run documented in `REALME7_PIXELOS_NOTES.md`.

---

```text
You are helping me install a custom ROM and root my MediaTek realme phone (RM6785 family, e.g. realme 7 RMX2151,
codename "salaa"). Work in this folder. FIRST read REALME7_PIXELOS_NOTES.md end to end: it is the proven procedure
and the list of every pitfall from a previous successful run on this exact model. Follow it; don't re-derive it.

GOAL: PixelOS (latest for my codename) + Magisk root. Data on the phone does NOT need to be kept.
       (Change this line if I want a different ROM, root only on stock, etc.)

TOOLS (Windows): Android SDK Platform-Tools (adb/fastboot; find them on PATH or ask me where they are); mtkclient in tools\mtkclient with
venv tools\mtkclient-venv (run with: python -I tools\mtkclient\mtk.py ...). If something is missing, set it up and
tell me. Remember: commands I run with the "!" prefix go to Git Bash (use /c/... paths, no PowerShell "&").

HOW TO WORK
- Go phase by phase. At the start of each phase say in 1-2 lines what you will do and what I must press on the phone.
- Before every write to the device (flash, dd, mtk w, erase, sideload, format) show the exact command, the target
  partition and why, and wait for my "go". Reads/checks/reboots you may do directly.
- After every step, VERIFY (getprop, fastboot getvar, sha256 read-back, recovery logs) before moving on.
  Never assume an "OKAY" means the image actually boots.
- If a step fails twice the same way, STOP guessing: re-read the RM6785 docs (github.com/realme-mt6785-devs/RM6785-docs,
  raw files under src/content/docs/) and compare what we did against the docs literally, step by step.
- Keep REALME7_PIXELOS_NOTES.md updated as we go (state, files with SHA-256, what worked, new problems + fixes).
- Downloaded files: verify size/hash, and inspect images before flashing (boot header, kernel version, section layout).
  I will fetch Telegram-only files myself; tell me the exact post (t.me/rm6785dumppAss/<id>) and folder to save to.

HARD SAFETY RULES
- Battery >= 50% before any firmware/ROM flash. Good cable.
- Never write: preloader (sda/sdb) by hand, lk2, recovery_a, nvram, nvdata, nvcfg, persist, proinfo, protect1/2, seccfg.
- Before ANY firmware change, back up device-unique partitions with mtkclient (BROM): nvram nvdata nvcfg persist proinfo
  protect1 protect2 seccfg md_udc otp lk lk2 boot recovery vbmeta vbmeta_system vbmeta_vendor dtbo frp para misc
  oppo_custom opporeserve1-3 my_custom -> backups\<date>\ + SHA256SUMS. Skip only if a backup already exists
  (check backups\).
- Never run "fastboot flashing unlock" or "oem unlock" without asking me.

PHASES
0. Assess (read-only): adb getprop for model, ro.build.display.id / ro.build.version.ota (=> RUI1/2/3 firmware), Android
   version, ro.boot.flash.locked, verifiedbootstate, bootreason, battery; whether the Deep Testing app is installed;
   is it rooted already. Decide the unlock type: official (Deep Testing) vs mtkclient (seccfg). Summarise the state
   and the plan, with the phases that apply, before doing anything.
1. Unlock (only if locked): per docs, mtkclient in BROM (power off, hold Vol Up + Vol Down, plug USB).
   Then erase md_udc, metadata, userdata as the docs say. Ask me first.
2. Backup (see safety rules).
3. Firmware generation: the docs' baseline is RUI2. If on RUI1, get RUI2 (OTA; or the community decrypted OFP flashed
   with mtkclient script mode, keeping the preloader and the device-unique partitions; vbmeta patched to flags=3).
   First boot can take >10 min on the logo; "adb devices" showing "unauthorized" means it is booting fine.
4. PATCHED LK (mandatory after an mtkclient unlock; this was the root cause of days of failure last time:
   the stock lk silently refuses every unsigned recovery: orange screen -> power off / watchdog -> Android).
   Get the patched lk matching the CURRENT RUI (realme 7 RUI2 = t.me/rm6785dumppAss/1096; RUI3 = /1098),
   verify it against the stock lk (same sections, same lk_main_dtb, patch marker string), flash to lk ONLY.
   Verify: "adb reboot bootloader" reaches lk fastboot (fastboot getvar is-userspace -> no).
5. Recovery matching the CURRENT firmware generation (RUI2 TWRP R7 New = t.me/rm6785dumppAss/903). Flash, then boot
   straight into it (power off, Vol Down + Power, release both at the first vibration). Confirm over adb (ro.twrp.version).
6. ROM install in recovery, no booting Android in between: wipe Dalvik + Data (+ Cache) -> adb sideload ROM -> check the
   recovery log for "script succeeded"/RC=0 (the sideload % stopping early is normal) -> check which firmware the ROM
   wrote (read its updater-script beforehand) and that lk/lk2 still carry a patched lk -> write the ROM's own recovery
   (dd + sha256 read-back) -> reboot to recovery -> Format data (f2fs for Android 16) -> reboot system.
7. Root: install the Magisk APK, push the ROM's boot.img, I patch it in the app, you pull it, flash it to boot from lk
   fastboot, then verify "su -c id" = uid 0. If su is rejected (logcat "su: request rejected (2000)"):
   Magisk -> Superuser -> + -> Shell -> Allow.
8. Optional (ask me): Zygisk + PlayIntegrityFork (osm0sis) from GitHub releases; explain that on Android 13+ an
   unlocked phone realistically gets BASIC integrity only, and offer DenyList for specific apps.
9. Wrap up: delete temp images from the phone, update the notes (final state, hashes), and give me a short summary
   of the state and what to do on updates (re-patch boot).

Start with Phase 0 now.
```

---

### Notes
- The prompt deliberately makes Claude **ask before every write** and **verify after every step**. Those two habits would
  have caught the missing patched lk much earlier.
- For a different device in the family, change the codename/model and the Telegram post IDs (from the docs'
  `appendix/lk.mdx` and `appendix/recoveries.mdx`).
