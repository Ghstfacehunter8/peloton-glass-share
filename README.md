Share 1.0.7: live workout and Cinema heart-rate zones, Apple Watch HR relay (via phone broadcast app), workout recaps, route progress, personal ghosts/checkpoints and scenery — on Bike and Tread, with Adventure Walk + Road Ride. Settings is searchable with nine categories.

Top-right pill + greeting show first name only or a per-profile nickname from Settings → Profile (blank = first name; Guest greets with no name).

# Peloton Glass (share build) — install instructions for your agent

Peloton Glass is an alternative home screen ("Glass Home") for Peloton Bike
and Tread tablets: a glassy dashboard over a neutral wallpaper, a dock of
streaming apps (Netflix, Max, YouTube TV, NBA, Hulu, Disney+, Prime Video,
Apple TV, Spotify, Peloton — whichever are already installed), plus
**Adventure Walk** game on Tread and **Road Ride** game on Bike,
per-person profiles with their own stats/layout/pins, and a draggable
workout-metrics overlay pill (speed, incline/resistance, elevation gain,
calorie estimate, heart rate) that stays on top of video apps and
auto-starts when the belt/pedals move.

This is the **share build**: package `com.example.pelotonglass.share`,
generic profiles (**User 1** + **Guest**, add your own), no bundled
personal photos, and its own update channel (see "Updates" below) so it
never receives any personal build's updates.

> **Read this first**
> - Not affiliated with Peloton. Sideloading and disabling stock packages
>   may affect warranty/support and may break if Peloton changes firmware.
>   Do this at your own risk, on your own machine.
> - Everything below is **reversible** without a factory reset. The exact
>   rollback commands are in "Rollback / uninstall" — keep them handy.
> - **Only two stock packages are ever disabled** (Step 7), and only after
>   Glass Home is installed and verified working. If any step fails, stop
>   and roll back rather than improvising extra package disables.
> - Streaming apps are **not** included in this APK. The dock launches
>   apps already installed on the tablet; you sign in with your own
>   accounts. Apps that are not installed show as unavailable in the dock.
> - Real sensor data only: with the belt/pedals stopped the overlay shows
>   dashes/zeros, not demo numbers (a clearly-labelled developer demo
>   toggle exists in Settings → Diagnostics; leave it off).

---

## What you need

- A Peloton Bike or Tread tablet with USB debugging available (Step 2).
- A computer (Windows, macOS, or Linux) and a **data** USB cable that
  fits the tablet (Bike: typically USB-C→Micro-USB; Tread: typically
  USB-C→USB-C — check your tablet's port; charge-only cables will not
  work).
- The APK: `peloton-glass-share.apk`, or `peloton-glass-share.apk.b64`
  from the update repo (decode + verify it in Step 3).
- ~15 minutes. The tablet stays plugged in / awake during install.

Commands below are written as `adb …`. In Windows PowerShell, run them
from the platform-tools folder as `.\adb …`. On macOS/Linux use `./adb …`
from that folder, or plain `adb` if platform-tools is on your PATH.

---

## Step 1 — Install Android platform-tools (ADB) on the computer

1. Download **SDK Platform Tools** for your OS from Google:
   <https://developer.android.com/tools/releases/platform-tools>
   (official source only — do not use random mirrors).
2. Unzip it somewhere stable, e.g. `C:\platform-tools` (Windows) or
   `~/platform-tools` (macOS/Linux).
3. Open a terminal in that folder and verify:

   ```text
   adb version
   ```

   You should see an "Android Debug Bridge version …" line. If the
   command is not found, you are not in the platform-tools folder (or it
   is not on PATH) — fix that before continuing.

## Step 2 — Enable Developer options + USB debugging on the tablet

Menu names vary by model/firmware; the shape is standard Android:

1. On the tablet, open **Settings** and find **About** (may be under
   Device Settings). Tap **Build number** 7 times until it says you are
   a developer. (If there is no Build number entry, look for a version
   entry and tap that; if nothing unlocks, stop — see the note below.)
2. Open **Developer options** and turn **USB debugging ON**.
3. If present, turn **"Verify apps over USB" OFF** (it can block
   sideload installs).
4. Connect the tablet to the computer with the data cable. On the tablet,
   tap **Allow** on the "Allow USB debugging?" prompt (tick "Always allow
   from this computer" if offered).
5. Verify from the computer:

   ```text
   adb devices
   ```

   Expected: one line ending in `device`. If it says `unauthorized`,
   re-check the tablet for the Allow prompt. If the list is empty, try
   another cable/port and confirm USB debugging is still on.

> **Stop condition:** USB debugging is reportedly missing on some
> Android 11 Peloton units. If there is no USB debugging toggle, do not
> try to force it — this install method cannot proceed on that unit.

Optional but useful — record what you are installing onto:

```text
adb shell "getprop ro.product.model; getprop ro.build.version.release; getprop ro.peloton.os.version"
adb shell pm list packages -d
```

The second command lists already-disabled packages. On a stock machine
it should be empty or contain none of the packages named in Step 7.
**Save this output** — rollback should restore exactly this state.

## Step 3 — Get and verify the APK

If you were handed `peloton-glass-share.apk` directly, skip to the hash
check. If you downloaded `peloton-glass-share.apk.b64` from
<https://github.com/Ghstfacehunter8/peloton-glass-share>, decode it first:

- Windows PowerShell: `certutil -decode peloton-glass-share.apk.b64 peloton-glass-share.apk`
- macOS/Linux: `base64 -d peloton-glass-share.apk.b64 > peloton-glass-share.apk`
  (macOS: `base64 -D -i peloton-glass-share.apk.b64 -o peloton-glass-share.apk`)

Verify the SHA-256 against `manifest.json` in the same repo
(`https://raw.githubusercontent.com/Ghstfacehunter8/peloton-glass-share/main/manifest.json`):

- Windows PowerShell: `Get-FileHash peloton-glass-share.apk -Algorithm SHA256`
- macOS: `shasum -a 256 peloton-glass-share.apk`
- Linux: `sha256sum peloton-glass-share.apk`

The hash **must** match the manifest's `sha256` exactly. If it does not,
delete the file and re-download; do not install a mismatched APK.

## Step 4 — Install Glass Home

```text
adb install -r peloton-glass-share.apk
```

Expected: `Success`. (`-r` reinstalls/updates in place and preserves
app data on later updates; it is harmless on first install.)

Verify the package is present:

```text
adb shell pm list packages | grep pelotonglass
```

Expected: `package:com.example.pelotonglass.share`
(Windows PowerShell: `adb shell pm list packages | Select-String pelotonglass`.)

Launch it once before changing anything else:

```text
adb shell am start -n com.example.pelotonglass.share/.MainActivity
```

You should see the Glass Home dashboard with **User 1** and **Guest**
profiles and a neutral landscape wallpaper. If it crashes or shows a
blank screen, uninstall (Rollback) and stop — do not proceed to Step 7.

## Step 5 — Grant the overlay ("draw over other apps") permission

The metrics pill needs this to float over Netflix etc. Either tap
**Grant** on the in-app prompt ("Show workout overlay?") and turn on
Glass Home, or run:

```text
adb shell appops set com.example.pelotonglass.share SYSTEM_ALERT_WINDOW allow
adb shell appops get com.example.pelotonglass.share SYSTEM_ALERT_WINDOW
```

Expected from the second command: `SYSTEM_ALERT_WINDOW: allow`.

## Step 6 — Enable the accessibility Back button (optional but recommended)

An overlay cannot press Back by itself; the "Glass Back Button"
accessibility service does that for the pill's Back button. It reads
nothing on screen. Enable it in **Settings → Accessibility → Glass Back
Button**, or via ADB. **Check the current value first** so you do not
clobber other accessibility services:

```text
adb shell settings get secure enabled_accessibility_services
```

- If it returns `null` or empty, set ours:

  ```text
  adb shell settings put secure enabled_accessibility_services com.example.pelotonglass.share/com.example.pelotonglass.share.GlassAccessibilityService
  adb shell settings put secure accessibility_enabled 1
  ```

- If it returns existing services (colon-separated), **append** ours with
  a colon instead of replacing, e.g.
  `… put secure enabled_accessibility_services <existing>:com.example.pelotonglass.share/com.example.pelotonglass.share.GlassAccessibilityService`
  then the same `accessibility_enabled 1` line.

Verify:

```text
adb shell settings get secure enabled_accessibility_services
```

Expected: the value contains
`com.example.pelotonglass.share/com.example.pelotonglass.share.GlassAccessibilityService`.

Without this step everything still works except the pill's Back button
(the Home button on the pill always works).

## Step 7 — Set Glass Home as the Home app, then disable the two stock packages

**Order matters:** set Home first, confirm it, and only then disable.
Do these one at a time and check each result.

1. Set the default Home activity:

   ```text
   adb shell cmd package set-home-activity com.example.pelotonglass.share/.MainActivity
   ```

   If that errors on your firmware, use the tablet UI instead:
   **Settings → Apps → Default apps → Home app → Glass Home**
   (wording varies). Then press the Home button / swipe home and confirm
   Glass Home appears.

2. Disable **only these two** stock packages (this stops the stock
   Peloton app/launcher layer from taking the screen back):

   ```text
   adb shell pm disable-user --user 0 com.peloton.activity
   adb shell pm disable-user --user 0 com.onepeloton.systempluginui
   ```

   Each should print `Package … new state: disabled-user`.

   > ⚠️ **Warnings — do not disable anything else.**
   > - **KEEP `com.onepeloton.sensorstateindicator` ENABLED.** Disabling
   >   it kills Tread belt/incline controls. The tradeoff of keeping it
   >   is the Tread Lock PIN prompt once per boot — accept the PIN.
   > - **KEEP `com.onepeloton.affernetservice` ENABLED.** It is the
   >   sensor service Glass Home reads speed/incline/cadence/power from.
   >   Disabling it means no live metrics.
   > - Do not disable OTA/updater or any other package as part of this
   >   install. Two packages, exactly as above, nothing more.
   > - While `com.peloton.activity` is disabled, the dock's **Peloton**
   >   tile cannot launch stock classes; tapping it offers to re-enable
   >   the stock app. Re-enabling is safe and reversible (see Rollback),
   >   but the stock layer may then reclaim the Home screen until you
   >   disable it again.

3. Verify the disabled set:

   ```text
   adb shell pm list packages -d
   ```

   Expected: `com.peloton.activity` and `com.onepeloton.systempluginui`
   are listed, and **neither** `com.onepeloton.sensorstateindicator`
   **nor** `com.onepeloton.affernetservice` is listed. (Plus whatever
   was already disabled in your Step 2 baseline, if anything.) If
   sensorstateindicator or affernetservice appears here, re-enable it
   immediately:

   ```text
   adb shell pm enable com.onepeloton.sensorstateindicator
   adb shell pm enable com.onepeloton.affernetservice
   ```

4. Reboot the tablet and confirm it boots to Glass Home (Tread: enter
   the Lock PIN once when prompted; belt controls must work after that).

## Step 8 — Make it yours (profiles, photos, sensors)

- **Rename User 1 / add people:** tap the profile pill (top-right) →
  tap a profile to switch, long-press/Settings to rename, or
  **＋ Add user** / **＋ Add user with QR photo** for more profiles.
  Each profile keeps its own stats, layout, dock pins, and settings.
  Guest is a neutral profile with its own stats.
- **Your own wallpaper/avatar via QR:** in Settings, start the QR photo
  upload, scan the code with your phone (same Wi-Fi), and upload a
  photo. The link is tokenised, LAN-only, and expires in 5 minutes.
  Until you add one, the neutral bundled wallpaper and initials avatars
  are used. No photos are bundled with this build.
- **WHOOP / heart-rate strap:** WHOOP app → Device Settings →
  **HR Broadcast ON**, then Glass Home Settings → WHOOP → **Scan for
  WHOOP** and tap your device. It is remembered per profile. If Android
  asks for Bluetooth permission, grant it (or
  `adb shell pm grant com.example.pelotonglass.share android.permission.BLUETOOTH_CONNECT`
  on Android 12+; ignore errors on older versions).
- **Oura (optional):** Settings → Oura → sign in with your own Evolve
  account if you have one with Oura connected there; scores then show
  on the home screen. No account is pre-filled, and the Oura card stays
  hidden until linked. Skip this entirely if you do not use Evolve/Oura.
- **Calories:** set your body weight in Settings (per profile) so the
  calorie estimate in the overlay pill / Performance view is scaled to
  you. It is an estimate, labelled as such.
- **Weather:** set your ZIP/location in Settings; nothing is pre-set.

## Verification checklist

Do not call the install done until every box passes:

- [ ] `adb devices` showed the tablet as `device` during install.
- [ ] APK SHA-256 matched `manifest.json` before installing.
- [ ] `adb install -r` printed `Success`; package
      `com.example.pelotonglass.share` is listed.
- [ ] Glass Home launches; profiles are **User 1** + **Guest** (no one
      else's names/photos); neutral wallpaper.
- [ ] Overlay permission granted (`appops get … SYSTEM_ALERT_WINDOW`
      → `allow`); pill appears over a video app, is draggable, and its
      Home button returns to Glass Home.
- [ ] Accessibility Back enabled (Step 6) and the pill's Back button
      works in a video app — or consciously skipped.
- [ ] Home button / reboot lands on Glass Home.
- [ ] `adb shell pm list packages -d` shows **only**
      `com.peloton.activity` + `com.onepeloton.systempluginui` newly
      disabled; `com.onepeloton.sensorstateindicator` and
      `com.onepeloton.affernetservice` are **not** disabled.
- [ ] Tread: Lock PIN entered once after boot, belt speed/incline
      controls work. Bike: resistance/cadence respond.
- [ ] Moving the belt/pedals auto-starts a workout; overlay shows real
      speed (and incline/resistance, elevation gain ▲ ft, calories);
      stopped shows dashes/zeros, not fake numbers.
- [ ] Ending the workout shows the summary and saves it to that
      profile's history/leaderboard.
- [ ] Dock launches an installed streaming app and you can sign in with
      your own account; uninstalled apps are clearly unavailable.
- [ ] Settings → Updates shows the share manifest URL (below) and
      "Up to date" (or a newer share version, if one exists).

## Updates

This build checks **only** the share channel:

- Manifest: `https://raw.githubusercontent.com/Ghstfacehunter8/peloton-glass-share/main/manifest.json`
- APK (base64): `https://raw.githubusercontent.com/Ghstfacehunter8/peloton-glass-share/main/peloton-glass-share.apk.b64`

When a newer share version is published, a banner pill appears on the
home screen (checked at most every 6 hours; "Later" snoozes it for a
day). Tapping update downloads the `.b64`, decodes it, verifies its
SHA-256 against the manifest, and hands it to the Android installer for
your explicit confirmation — never a silent install. You can also check
manually in Settings → Updates. The manifest URL is editable there;
leave it on the share URL above unless you know why you are changing it.
Manual update = download the new APK and repeat Step 4
(`adb install -r …` preserves profiles/history).

## Rollback / uninstall

Full rollback to stock, in order:

```text
adb shell pm enable com.peloton.activity
adb shell pm enable com.onepeloton.systempluginui
adb shell pm list packages -d
```

The disabled list should now match your Step 2 baseline (normally
empty). Then set Home back to the stock launcher — either
**Settings → Apps → Default apps → Home app** and pick the Peloton
launcher, or clear Glass Home's defaults and press Home to choose:

```text
adb shell pm clear com.example.pelotonglass.share
```

(warning: `pm clear` wipes Glass Home profiles/history; skip it if you
only want to re-enable stock temporarily). Finally, to remove the app
entirely (this deletes its profiles/history):

```text
adb uninstall com.example.pelotonglass.share
```

Reboot and confirm the stock Peloton home screen, Tread PIN, and belt
controls behave as before. To use Glass Home again later, reinstall
(Step 4) and redo Steps 5–7; nothing in rollback is destructive to the
tablet itself.

## Troubleshooting

- **`adb devices` empty / `unauthorized`** — data cable, USB debugging
  on, tap Allow on the tablet; try another port/cable.
- **Install fails `INSTALL_FAILED_…`** — check free storage on the
  tablet (Treads run tight; remove sideloaded apps you do not use),
  confirm "Verify apps over USB" is off, and re-verify the APK hash.
- **No live metrics / overlay stuck on dashes** — confirm
  `com.onepeloton.affernetservice` is not disabled
  (`adb shell pm list packages -d`), the belt/pedals are actually
  moving, and check Settings → Diagnostics for the sensor source.
- **Belt controls dead on Tread** — `com.onepeloton.sensorstateindicator`
  was disabled; re-enable it (Step 7) and reboot.
- **Stock Peloton screen keeps coming back** — Home app not set to Glass
  Home, or `com.peloton.activity` was re-enabled (e.g. via the dock
  Peloton tile). Redo Step 7.
- **Back button on pill does nothing** — accessibility service not
  enabled; redo Step 6.
- **Dock app says not installed** — that streaming app is not on the
  tablet; Glass Home cannot install it for you. Long-press dock icons
  to pin/unpin what you actually have.

## Building from source (optional)

If you received the source tree (`peloton-glass-share-src`), with an
Android SDK + Kotlin toolchain:
`./build-apk.sh` (manual kotlinc/aapt2/d8/apksigner pipeline) or
`./gradlew assembleDebug`. Package id `com.example.pelotonglass.share`,
versionCode 1, versionName 1.0.0 for the first share release; bump both
in `app/src/main/AndroidManifest.xml` (and `app/build.gradle`) for each
share update, then publish the new `.b64` + `manifest.json` (versionCode,
versionName, apkUrl, sha256, notes) to the share repo's `main` branch.

## Hide the Peloton bottom nav bar (overscan)

Glass hides its own home nav bar, but other apps (e.g. Max) still show
Android SystemUI's 72px NavigationBar at the bottom. Verified on the
regular Tread (PLTN-TTR01) 2027-01-01: push it off-screen with overscan
over ADB (machine stopped):

    adb shell wm overscan 0,0,0,-72

Revert anytime:

    adb shell wm overscan reset

Notes: overscan may reset on reboot (re-run the command if the bar
returns). After applying, verify belt speed/incline controls and the
Tread Lock PIN still work before a workout — keep
`com.onepeloton.sensorstateindicator` enabled (disabling it kills belt
controls). The overlay pill now shows a simple clock (h:mm a) plus
metrics, and ⌂ Home + ‹ Back sit top-left over other apps, so nothing
from the hidden bar is lost.

**Order matters — grant install permission BEFORE overscan.** Overscan
clips the bottom ~72px of every screen, including Android's own
install-permission ("Allow") and installer confirmation buttons, which
Glass cannot pad. So: first run one in-app update (Settings → Updates →
Check → Download & install) and tap **Allow** for "install apps from
this source" plus the installer confirmation, *then* apply overscan.
If a button is already off-screen: `adb shell wm overscan reset`,
grant/confirm, then reapply `adb shell wm overscan 0,0,0,-72`.
Glass's own Settings/Updates screens carry extra bottom padding
(120dp) so their content scrolls clear of the clipped strip.

## Portuguese word of the day (1.0.8)

Home shows a transparent Portuguese panel on the right, under the
profile/streak stats (Touring/Daylight; right column on Classic,
draggable in edit mode): word, pronunciation, meaning, and an
example sentence in Portuguese and English. 128 curated European
Portuguese words rotate deterministically by local date, so Bike
and Tread show the same word each day, offline. Toggle per profile
in Settings → Home panels → "Portuguese word of the day".
