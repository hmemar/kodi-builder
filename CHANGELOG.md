# Husham Play changelog

This file records what changed in each Husham Play version so every build and fix can be tracked.

## 1.7 — skin textures and weather fix (28 December 2026)

- **Fixed missing skin textures in the Android APK.** The 1.7 builds (runs #37 and #38) shipped without `skin.husham.play/media/Textures.xbt` (also `curial.xbt` and `flat.xbt`), so dialog boxes, button backgrounds and focus highlights were transparent and the "Welcome to Husham Play" popup text overlapped the Home screen.
  - Cause: the Phase 3 Gradle repack failed with `path may not be null or empty string. path='null'` because the signing environment variables (`KODI_ANDROID_STORE_FILE` and related) that `make apk` sets were not set when Gradle was re-run directly. The failure was hidden by `|| true`. "Locate built APK" then picked the copy `make apk` made before Phase 3, which on a cold cache had no skin textures.
  - The Phase 3 Gradle repack now sets those signing variables, and the build fails if the repack fails.
  - "Locate built APK" now selects the Gradle output APK, which contains the Phase 3 changes.
  - New step copies Estuary's packed `.xbt` files into `skin.husham.play/media/` inside the APK if any are missing.
  - New hard check after signing fails the build if `assets/addons/skin.husham.play/media/Textures.xbt` is not in the final APK.
- **Fixed the "Open-Meteo error — Check the log for more information." message on startup.** The bundled Open-Meteo weather add-on needs the `pytz`, `dateutil` and `six` Python modules, which were not included, so the weather service crashed on startup. These modules are now bundled (`script.module.pytz`, `script.module.dateutil`, `script.module.six`), and the build fails if any of them is missing from the final APK.

## 1.7 — cold-cache packaging fix (28 December 2026, commit 431d128)

- Fixed the 1.7 Android builds failing on a cold cache, where the Phase 1 skin texture copy ran before `make apk` had installed the skin. The Phase 1 copy is now skipped when the skin is not there yet, and Phase 3 copies and checks the textures instead.
- This stopped the build failure, but the Phase 3 repack was not reaching the final APK (see the fix above).

## 1.7 — IPTV setup fix (28 December 2026, commit de90739)

- Fixed the order of the IPTV setup in the Husham Play setup add-on.
- The setup now checks the Xtream login before saving it.

## 1.6 (15 November 2026)

- Version bump, README and Windows installer updates.
- Build workflows copy the skin textures, patch the add-on manifest, and use the 1.6 names.
- Setup add-on 1.6.0 and a retry for launching the wizard.

## 1.5

- Updated Android, Linux and macOS naming, added the Linux `install.sh`, and added Android TV notes.
