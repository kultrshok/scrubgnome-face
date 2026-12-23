# Scrubgnome-Face: FAQ

Photo application (Android and web).

## General

**Removed data**
GPS location, date, time and time zone, phone make, model and lens, serial numbers, owner names, preview thumbnails, edit history, motion-photo video and captions. Picture data is not re-encoded.

**Uploads**
None. The Android app has no internet permission; the web page's security policy blocks sending data.

**Formats**
JPEG, PNG, WebP, GIF, HEIC/HEIF and AVIF. RAW/DNG and TIFF require desktop Scrubgnome.

**Batches**
Select any number of photos and select **Scrub all**.

**Orientation and colour**
The orientation tag and colour profile are retained.

**Preview thumbnail**
Many photos contain a small preview image. After cropping, it can still show the **uncropped original**. It is removed.

## iPhone and web version

**Installation**
Open `https://kultrshok.github.io/scrubgnome-face/` in Safari and select **Share → Add to Home Screen**. It works offline after the first visit.

**Photo Library or Browse**
**Browse** (Files) supplies the original file. The Photo Library can supply a converted copy.

**Saving clean photos**
Select **Save / share → Save Image**.

**Home-screen icon after an update**
iOS does not refresh home-screen icons. Delete the home-screen application and add it again from Safari.

## Android

**Installation**
Download the APK from **Releases** (or **Actions → latest Build APK → Artifacts**), open it and allow installation once. Requires Android 10 or later. Clean copies are saved to `Pictures/Scrubgnome/`.

**Photo location permission**
Android hides GPS data from applications without this permission. It is needed only to display the coordinates; GPS data is removed either way.

## Limits

**Anonymity**
Only hidden data is removed. Faces, street signs, house numbers and reflections in the picture remain.

**A photo is not saved**
Each clean copy is re-scanned and is not saved if data remains. Use desktop Scrubgnome, and report a reproducible case as described in [Bug Fixes](Bug%20Fixes.md).

---
Author: kultrshok · MIT License · Generated with AI
