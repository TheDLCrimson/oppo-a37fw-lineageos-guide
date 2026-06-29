# Bringing an old Oppo A37fw back to life with LineageOS 17.1

This is my write-up of how I put **LineageOS 17.1 (Android 10)** on an **Oppo A37fw**, a little 2016 phone
(MSM8916, 2 GB RAM, 16 GB storage) that had gotten painfully slow and unusable on its stock ColorOS. A clean,
lightweight ROM brings it back to something actually responsive.

I'm writing this down because the process was way messier than any single guide online let on. I hit a lot of
dead-ends, and I want to save you the hours I lost. To make it painless, I bundled every tool and file I used,
already sorted into the phase folders, into a single download (see **[Getting the files](#getting-the-files)**).
Grab that, unzip it, and follow top to bottom.

This worked for me. It is not official, and you are flashing low-level partitions on a cheap old phone, so go
in knowing things can break. With that said, let's go.

> **None of this software is mine.** It's mirrored for convenience only. See
> **[Credits, ownership & takedown](#credits-ownership--takedown)** at the bottom.

---

## ⚠️ Before anything else: this is the A37fw, nothing else

> **This is ONLY for the Oppo A37fw.**
> **Not** the `A37`, **not** the `A37f`, **not** the `A37m`.
>
> The firehose programmer and the partition layout are different across these models. If you flash A37fw
> firmware or edit the bootloader partition on the wrong one, you can **hard-brick** it (dead, EDL-only, or
> worse). Check **Settings → About phone → Model number** first and make sure it literally says `A37fw`.

Says `A37fw`? Good, keep reading.

---

## What you're signing up for

A few honest heads-ups before you commit a few hours to this:

- **It wipes the whole phone.** Stock OS, apps, data, all gone. Back up anything you care about now.
- **There's real brick risk.** It worked for me, but it's an unofficial procedure on old hardware.
- **No Google apps unless you add them.** The LineageOS build I used ships with **no Google Play services**.
  So out of the box: no Play Store, no Google sign-in, no Gmail/YouTube app, nothing that needs Play Services.
  If you want them, you flash GApps in the same TWRP session (Phase 4); bolting them on later means another
  full wipe. If you can live without them, F-Droid, Aurora Store, sideloaded APKs, and a browser cover a lot.
  Either way, decide before your first boot.
- **Banking and DRM apps probably won't run** on a custom ROM either way. Don't make this your banking phone.

### Two things nobody told me up front (and they cost me hours)

1. **The most-linked guide for this phone, the [diamant3 root guide](https://github.com/diamant3/oppo-a37fw-rootguide),
   is a *root* guide, not a LineageOS guide.** It roots with KingRoot and stops. I kept hunting through it for
   the TWRP and ROM steps that simply aren't there. Its line about "the bootloader is already unlocked after
   the QFIL downgrade" is technically true but not enough to actually boot a custom ROM. I still use its QFIL
   stock-flash and vibrate-fix steps here, just not for the unlock.
2. **`fastboot` is dead on this phone.** I rebooted to the bootloader, ran `fastboot devices`, and got nothing,
   over and over. Turns out that's normal for a lot of A37f/A37fw units. So `fastboot oem unlock` is a
   non-starter. The unlock that actually works is the EDL + BLUnlocker hex-edit in Phase 2, and `fastboot`
   only springs to life *after* that.

If you remember just those two things, you'll skip most of my frustration.

---

## What you'll need

| Thing | Notes |
|---|---|
| **A Windows PC** | I used Windows 11. Windows 10 is fine too. You'll need Administrator rights. |
| **Free disk space** | Around **6-8 GB** (the stock ROM is ~1.5 GB, LineageOS ~460 MB, plus extracted copies and tools). |
| **A charged phone** | Get it to **90 %+** first. A flash dying mid-write because the battery quit is the classic way to brick. Mine was around 90% and that was perfect. |
| **Time and patience** | Budget **3-4 hours** realistically. The drivers and the two QFIL flashes are the slow, fiddly parts. |
| **A good USB cable** | A data cable, not a charge-only one. |
| **The fact that the back pops off** | The A37fw has a removable back and battery. You'll need that for the battery-disconnect trick to re-enter EDL. |

### One-time Windows setup (do this or the driver won't install)

Windows 11 refused the unsigned Qualcomm 9008 driver until I did all three of these. They're all reversible
later if you want.

1. **Turn off Secure Boot** in the BIOS. (On my MSI board: tap **Delete** at boot, then Security/Boot →
   Secure Boot → Disabled → F10 to save.)
2. **Disable driver signature enforcement:** Start → hold **Shift** and click **Restart** → Troubleshoot →
   Advanced Options → Startup Settings → Restart → press **F7**.
3. Open an **Administrator** PowerShell and run (this needs Secure Boot already off):
   ```powershell
   bcdedit /set testsigning on
   ```
   Reboot. You'll see "Test Mode" watermarked on the desktop afterward. That's expected, don't worry about it.

### The `./` thing in PowerShell that got me twice

Quick one that tripped me up more than once: in PowerShell, programs in the current folder aren't on the path,
so you have to prefix them with `./`:

```powershell
./adb devices       # ✅ works
adb devices         # ❌ "adb is not recognized..."
```

Every `adb`, `fastboot`, and `emmcdl` command below uses `./`. Run them from inside the folder that holds the
`.exe` (usually the extracted `platform-tools` folder).

---

## Getting the files

Everything is in one bundle, `UNZIPME.zip`. Download it, extract it, and you'll get all the phase folders
below already sorted, the exact versions I used. No hunting across dead XDA links and slow firmware mirrors.

> ### ⬇ **[Download UNZIPME.zip](https://github.com/TheDLCrimson/oppo-a37fw-lineageos-guide/releases/latest/download/UNZIPME.zip)**  (~2 GB)
>
> Unzip it somewhere with a short path and no spaces (e.g. `C:\A37`). You'll end up with the folders in the
> table below. (None of these files are mine, see [Credits, ownership & takedown](#credits-ownership--takedown).)

| Folder in the bundle | File | When you use it |
|---|---|---|
| `tools/` | `platform-tools-latest-windows.zip` | adb & fastboot. Extract once, used throughout. |
| `00-drivers/` | `Qualcomm-HS-USB-QDLoader-9008-Driver.zip` | Phase 0, the EDL driver |
| `01-stock-firmware/` | `A37fEX_11_A.07_160614.zip` | Phase 1, the stock ROM (firehose `.mbn` + XMLs inside) |
| `01-stock-firmware/` | `vibrateonly fix.zip` | Phase 1, the vibrate-only fix |
| `01-stock-firmware/` | `QPST_2.7.496.zip` | Phase 1, **use the QFIL bundled inside this one** |
| `02-bootloader-unlock/` | `BLUnlocker-master.zip` | Phase 2: `emmcdl.exe`, `dump_devinfo.bat`, `unlock.bat` |
| `02-bootloader-unlock/` | `HxDSetup.zip` | Phase 2, the HxD hex editor |
| `03-twrp/` | `twrp-3.7.0_9-0-A37f.img` | Phase 3, the custom recovery |
| `04-lineageos/` | `lineage-17.1-20220319-UNOFFICIAL-A37.zip` | Phase 4, the ROM itself |
| `99-fallback/` | `kingroot...apk` | Appendix A, the root-based TWRP fallback |
| `99-fallback/` | `Qualcomm_Flash_Image_Loader_v2.0.3.5.zip` | ⛔ **Don't use this.** The standalone QFIL that truncates `QSaharaServer.exe` and wasted an hour of my life. There only so you recognize it. |

> Prefer to source the files yourself instead of trusting a random bundle? Totally fair. Every file's original
> home is listed under [Credits, ownership & takedown](#credits-ownership--takedown).

> **One tip that fixed a lot of failures: use short paths with no spaces.** QFIL and emmcdl choke on long or
> spaced paths. Before flashing, I copied the working set to `C:\A37ROM` (the stock ROM + firehose + XMLs) and
> `C:\QFIL` (QPST's QFIL). Short and space-free. More on why in the troubleshooting section.

---

## Phase 0: Drivers and getting into EDL mode

1. Extract `00-drivers/Qualcomm-HS-USB-QDLoader-9008-Driver.zip` and install it. If Windows fights you, finish
   the **One-time Windows setup** above, then in Device Manager right-click the device → Update Driver → Browse →
   point it at the extracted folder.
2. Extract `tools/platform-tools-latest-windows.zip` somewhere easy like `C:\platform-tools`, and open
   PowerShell *inside that folder*.
3. **Get the phone into EDL (Emergency Download / 9008) mode:**
   - Power it **off** completely.
   - Hold **Volume Up + Volume Down together**, and while still holding, **plug in the USB**.
   - The screen stays **totally black**. That's right. EDL has no display, so a black screen means it worked.
   - Or, from a booted phone with USB debugging on: `./adb reboot edl`.
4. Check **Device Manager → Ports (COM & LPT)** for **Qualcomm HS-USB QDLoader 9008 (COMx)**. Note that COM
   number. Mine showed up as **COM7**.

> ⏱️ **EDL drops out after about 30-60 seconds.** So get QFIL or BLUnlocker fully set up *first*, and only put
> the phone into EDL as the very last step, then click Download / run the script right away. I lost a few tries
> learning this.

---

## Phase 1: Flash the stock firmware with QFIL

> Why bother flashing stock first? It puts the phone on the exact firmware
> (`A37fEX_11_A.07_160614`) that the bootloader unlock in Phase 2 expects. Skipping this is asking for trouble.

1. Install **QPST 2.7.496** from `01-stock-firmware/QPST_2.7.496.zip` and use the **QFIL that comes bundled
   inside it** (`...\Qualcomm\QPST\bin\QFIL.exe`). **Do not** use the standalone QFIL in `99-fallback/`. It
   truncates `QSaharaServer.exe` down to `QSaharaServer.ex` and fails every single time. That bug ate a real
   chunk of my evening.
2. Extract `A37fEX_11_A.07_160614.zip` to a short path like `C:\A37ROM`.
3. In QFIL: pick **Flat Build** → set **Programmer** to `C:\A37ROM\prog_emmc_firehose_8936.mbn` →
   **Load XML** `rawprogram0_MSM_15399.xml` (and `patch0.xml` if it asks).
4. Select your COM port. Put the phone into **EDL** (Phase 0), then hit **Download** immediately.
5. **Now the vibrate-only fix.** After that first flash my phone would only buzz, no screen. That's expected.
   Extract `01-stock-firmware/vibrateonly fix.zip` and copy its contents into `C:\A37ROM`, choosing
   **Replace the files in the destination**. (It drops in a second `prog_emmc_firehose_8916.mbn`,
   `rawprogram0.xml`, `patch0.xml`, and `emmc_appsboot.mbn`.)
6. **Second flash.** Get back into EDL. If the phone won't cooperate (mine wouldn't), pop the back cover,
   **unplug the battery**, hold **Vol Up + Vol Down**, plug the battery back in, then connect USB. In QFIL
   switch the **Programmer** to `prog_emmc_firehose_8916.mbn` and **Load XML** `rawprogram0.xml` (+`patch0.xml`),
   then **Download**.
7. Long-press **Power** to boot. It should come up on **stock ColorOS** now (first boot is slow, give it a
   minute). That's the milestone for this phase.

---

## Phase 2: Unlock the bootloader with BLUnlocker  ⭐ this is the real one

This is the step the root guides skip and the step that actually matters. `fastboot oem unlock` does nothing
here. The genuine unlock flips two bytes in the `devinfo` partition: you dump that partition over EDL, edit it
in a hex editor, and write it back.

1. Extract `02-bootloader-unlock/BLUnlocker-master.zip`. Inside you'll find `emmcdl.exe`, `dump_devinfo.bat`,
   and `unlock.bat`.
2. Install the HxD hex editor from `02-bootloader-unlock/HxDSetup.zip`.
3. Copy `prog_emmc_firehose_8936.mbn` (from your `C:\A37ROM`) into the BLUnlocker folder so it sits next to the
   `.bat` files. (If the handshake fails, try the `prog_emmc_firehose_8916.mbn` one instead; either can work.)
4. Put the phone into **EDL** (Vol Up + Vol Down + USB) and note the **COM** number in Device Manager.
5. **Dump devinfo:** double-click **`dump_devinfo.bat`**.
   - Type the COM number, just the digits, like `7`.
   - Type the full path to the firehose, e.g. `C:\A37ROM\prog_emmc_firehose_8936.mbn`.
   - It runs `emmcdl -p COM<n> -f <firehose> -d devinfo -o devinfo.img` and saves **`devinfo.img`** right there.
6. **Edit `devinfo.img` in HxD:**
   - Set the byte at **offset `0x10`** to **`FF`**.
   - Set the byte at **offset `0x18`** to **`FF`**.
   - **Save.**

   > ⚠️ **Double-check these bytes against the video.** The BLUnlocker README points to the author's video for
   > the exact edit: **https://www.youtube.com/watch?v=-J5TRcar9js**. Offsets `0x10` and `0x18` set to `FF` are
   > the widely documented A37 edit, but I'd still compare against what your own dump currently shows and what
   > the video does before you write it back. This is the one step where a wrong byte is worst.
7. **Write it back:** double-click **`unlock.bat`**, same COM and same firehose. It runs
   `emmcdl -p COM<n> -f <firehose> -b devinfo devinfo.img`. When it says *"Bootloader Unlocked"*, long-press
   **Power + Volume Down** to boot.
8. **Now check it actually worked.** This is the satisfying part, because fastboot finally wakes up:
   ```powershell
   ./adb reboot bootloader
   ./fastboot devices          # this should LIST your device now, when before it showed nothing
   ```
   - You see the device → it worked. On to Phase 3.
   - Still nothing → fastboot didn't come up on your unit. Jump to **Appendix A** (KingRoot + Flashify) instead.

---

## Phase 3: Flash TWRP recovery

With fastboot alive at last:

```powershell
./fastboot flash recovery ../03-twrp/twrp-3.7.0_9-0-A37f.img
```
(Fix the path to wherever the `.img` actually is relative to your platform-tools folder.)

> 🚨 **Do not let it boot back into ColorOS now.** Stock Oppo quietly restores the stock recovery on the next
> normal boot and undoes your TWRP. Go **straight into recovery** instead:
> - From **off**, hold **Volume Up + Power** until TWRP shows up. (If that combo doesn't catch, try
>   **Volume Down + Power**.)
> - Or test it first without flashing: `./fastboot boot ../03-twrp/twrp-3.7.0_9-0-A37f.img`.

If TWRP asks to allow modifications, **Swipe to Allow Modifications**.

---

## Phase 4: Flash LineageOS 17.1

Now you're in TWRP, the home stretch:

1. **Wipe → Format Data** → type **`yes`**. This clears ColorOS encryption, and skipping it tends to leave
   LineageOS unable to boot cleanly. Then **Wipe → Advanced Wipe** and tick **Dalvik/ART Cache, Cache, System,
   Data**, then swipe to wipe.
2. **Install the ROM.** Either way works:
   - **ADB sideload:** in TWRP go **Advanced → ADB Sideload** (swipe to start), then on the PC run:
     ```powershell
     ./adb sideload ../04-lineageos/lineage-17.1-20220319-UNOFFICIAL-A37.zip
     ```
   - **Or from storage:** copy the zip onto the phone or an SD card and use **Install** → pick the zip.
3. **GApps, your call, and the time to make it is right now.** The ROM has no Google apps. If you want the Play
   Store, download **MindTheGapps for ARM / Android 10** (I didn't include it here) and **Install** it in the
   **same TWRP session, right after the ROM, before the first boot**. Skip it if you don't need Google stuff.
   - Where to get it: the official MindTheGapps host linked from the LineageOS wiki, or the `androidacy` mirror.
     Match **arm + 10.0**.
4. **Wipe → Dalvik/ART Cache** one more time, then **Reboot → System**.
5. **The first boot takes several minutes.** The LineageOS logo will spin for a while. That's normal, don't pull
   the cable in a panic like I almost did.

---

## Phase 5: First boot and basic setup

You're in LineageOS now. A couple of things worth doing right away:

- **Run through the setup wizard.** Without GApps it's quick: language, Wi-Fi, done. No Google account step.
- **Install F-Droid (and Aurora Store if you want Play apps without GApps).** Easiest way to get apps on a
  Google-less build. Just download the F-Droid APK from f-droid.org and install it.
- **Re-enable developer options if you need ADB:** Settings → About phone → tap **Build number** 7 times →
  Settings → System → Developer options → enable **USB debugging** (and **Wireless debugging** if it's there).

That's it. From laggy paperweight to a clean, responsive phone again.

---

## Appendix A: If fastboot never wakes up (KingRoot + Flashify)

If Phase 2 finished but `./fastboot devices` still showed nothing, you can install TWRP from *inside Android*
instead, no fastboot required:

1. On stock ColorOS, install `99-fallback/kingroot...apk` and run **One-Click Root**.
2. Install **Flashify** or **Rashr** (from the Play Store, or sideload the APK).
3. In the app, choose **Recovery image** → select `03-twrp/twrp-3.7.0_9-0-A37f.img` → flash → reboot to
   recovery.
4. Pick up from **Phase 4**.

> Heads-up: this gets TWRP on without a true bootloader unlock, so the custom ROM booting afterward is **less
> of a sure thing** than the BLUnlocker route. I'd only fall back to this if Phase 2 genuinely won't cooperate.

---

## Appendix B: Every error I actually hit, and what fixed it

These are the real ones, not hypotheticals. If you're stuck, your problem is probably in here.

| What I saw | What fixed it |
|---|---|
| **QFIL: "Sahara Fail"** | Run QFIL **as Administrator**, and enter EDL **last** then click **Download immediately**. EDL times out in ~30-60 s, so dawdling causes this. |
| **QFIL: "FHLoader Fail" or the log shows `QSaharaServer.ex`** (the `.exe` is cut off) | You're on the broken standalone QFIL. Switch to **QPST 2.7.496**'s bundled QFIL (`01-stock-firmware/`) and keep everything on **short, space-free paths** (`C:\QFIL`, `C:\A37ROM`). This was my single biggest time-sink. |
| **Driver won't install, yellow ⚠️, or "already updated"** | Do the full **One-time Windows setup**: Secure Boot off → disable driver signature enforcement (F7) → `bcdedit /set testsigning on` → reboot → reinstall. |
| **`bcdedit /set testsigning on` → "protected by Secure Boot policy"** | Secure Boot is still on. Go back into BIOS and disable it first. |
| **EDL device disappears or never shows** | Unplug, power off, **disconnect the battery**, hold Vol Up + Vol Down, reconnect the battery, then plug in USB. Re-check Device Manager. |
| **`adb` or `fastboot` "not recognized"** | PowerShell needs the `./` prefix: `./adb`, `./fastboot`, run from inside the platform-tools folder. |
| **`fastboot devices` is empty even after the unlock** | Fastboot just won't come up on some units. Use **Appendix A** (KingRoot + Flashify). |
| **Phone only vibrates / black screen after the first QFIL flash** | Totally expected. Apply the **vibrate-only fix** and do the second flash (Phase 1, steps 5-6). |

---

## Where I pulled this together from

I stitched this from a few places plus a lot of trial and error. Credit where it's due:

- **diamant3, Oppo A37fw root guide:** https://github.com/diamant3/oppo-a37fw-rootguide
  Where the QFIL stock-flash and vibrate-only-fix steps come from. (It's a root guide, so no TWRP/ROM in it.)
- **XDA, How to flash a custom ROM on the OPPO A37F:** https://xdaforums.com/t/guide-how-to-flash-custom-rom-on-oppo-a37f.4691882/
  The community thread for the TWRP + custom-ROM side of things.
- **YouTube, the BLUnlocker walkthrough:** https://www.youtube.com/watch?v=-J5TRcar9js
  The bootloader-unlock video the BLUnlocker README itself points to for the exact `devinfo.img` hex edit.

---

## Credits, ownership & takedown

**I did not create, and I claim no ownership of, any of the software in `UNZIPME.zip`.** I'm just a phone owner
who mirrored the exact files that worked for me, because the original download links are so often slow,
region-locked, or already dead. This bundle is **non-commercial**, shared **as-is with no warranty**, purely to
help people repair and reuse hardware they already own. All rights, copyrights, and trademarks belong to the
respective owners below. Please support and download from the official sources when you can.

| File / tool | Belongs to | Official / original source |
|---|---|---|
| `platform-tools` (adb, fastboot) | Google LLC | https://developer.android.com/tools/releases/platform-tools |
| Qualcomm HS-USB QDLoader 9008 driver | Qualcomm Technologies, Inc. | Qualcomm (vendor driver) |
| QPST 2.7.496 / QFIL / firehose `.mbn` | Qualcomm Technologies, Inc. | Qualcomm flashing tools |
| `A37fEX_11_A.07_160614` stock firmware (ColorOS) | OPPO (Guangdong OPPO Mobile Telecommunications) | Official OPPO firmware |
| `vibrateonly fix` | OPPO A37 community / [diamant3](https://github.com/diamant3/oppo-a37fw-rootguide) | Forum/community fix |
| BLUnlocker (devinfo unlock tool) | Original authors (Naveen Singh / Tony); see also [shinandri/A37-BLUnlocker](https://github.com/shinandri/A37-BLUnlocker) (GPL-3.0) | Linked in the README inside the zip |
| HxD hex editor | Maël Hörz | https://mh-nexus.de/en/hxd/ |
| `twrp-3.7.0_9-0-A37f.img` | TeamWin (TWRP) and the device porter | https://twrp.me |
| `lineage-17.1-...-UNOFFICIAL-A37` | The LineageOS Project and the unofficial build maintainer | https://lineageos.org |
| KingRoot APK | KingRoot | https://kingroot.net |

OPPO, ColorOS, Qualcomm, QFIL, LineageOS, TWRP, KingRoot, Android, and all other names are trademarks of their
respective owners. They're used here **only to describe what the files are** (nominative use). This is an
independent, unofficial guide and is **not affiliated with, sponsored by, or endorsed by** any of them.

**Rights holders:** if you own any of the above and want it removed, please **open an issue on this repository**
and I'll take it down promptly, no argument. Nothing here is meant to infringe anyone's rights.

---

*My setup: Oppo A37fw (MSM8916, 2 GB RAM, 16 GB storage), flashed to LineageOS 17.1 (Android 10), the
unofficial build `lineage-17.1-20220319-UNOFFICIAL-A37`. This is an unofficial process I'm sharing from my own
attempt, so try it at your own risk. Good luck, and enjoy the revived phone.*
