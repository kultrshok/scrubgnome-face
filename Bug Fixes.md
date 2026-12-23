# Scrubgnome-Face: Bug Fixes

Fixed defects and known issues.

## v1.0.1 (2026-12-22)

**Fixed: hidden label in the Twig picture.** The application's picture carried a hidden content label (C2PA metadata). The label is removed; the picture is unchanged.

## v1.0 (2026-11-14)

**New: app icon.** On iPhone, add the app to the home screen again to see it.

**Fixed: release builds** now start for version tags written as `V1.0` as well as `v1.0` (phone keyboards capitalise the first letter).

**Fixed: offline cache** bumped so installed iPhone apps pick up the new files.

## Known issues

- **iPhone home-screen icon doesn't update** after an app update. iOS behaviour; add the app again from Safari.
- **Photo Library picks on iPhone** can supply a converted copy (for example HEIC to JPEG). Use **Browse** for the original.
- **No partial copy on failure:** if something survives the scrub, Face skips that photo rather than saving it. (The video app now keeps a recheck copy; Face may get the same.)
- **RAW/DNG and TIFF** aren't supported on the phone. Use desktop Scrubgnome.

## Reporting a bug

Open a GitHub issue with the phone model, iOS or Android version, the photo format and the exact message shown. **Do not attach the photo**: it contains the data to be removed.

---
Author: kultrshok · MIT License · Generated with AI
