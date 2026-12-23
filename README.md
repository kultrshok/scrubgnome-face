# Scrubgnome-Face

Scrubgnome-Face removes hidden metadata from photos before they are shared. It is the photo application of the Scrubgnome family: [Scrubgnome](https://github.com/kultrshok/scrubgnome) (desktop) and [Scrubgnome Away from Home](https://github.com/kultrshok/scrubgnome-afh) (video).

1. **Pick** one or more photos, or share them to "Scrub with Twig" from the gallery.
2. **Review** what each discloses: location, time, device, identity and hidden extras.
3. **Scrub & save** clean copies to `Pictures/Scrubgnome/` with random file names.
4. **Share or upload** the clean copies.

| Edition | Description |
|---|---|
| Android app | Installed APK with no internet permission |
| Web version (`web/`) | iPhone and other browsers; works offline once added to the home screen; its security policy blocks sending data |

All processing is on the device. See also the [FAQ](FAQ.md) and [Bug Fixes](Bug%20Fixes.md).

## Contents

- [Removed data](#removed-data)
- [Android installation](#android-installation)
- [iPhone and web version](#iphone-and-web-version)
- [Building](#building)
- [Project layout](#project-layout)
- [License](#license)

## Removed data

| Data | Location in file | Action |
|---|---|---|
| GPS location | EXIF GPS block, XMP, IPTC city/country | removed |
| Date & time (and your time zone) | EXIF DateTime*, OffsetTime*, GPS date, XMP, PNG tIME | removed |
| Phone make, model, lens, software | EXIF, XMP, MakerNote vendor blob | removed |
| Who you are | Artist, owner name, camera/lens **serial numbers**, copyright, IPTC by-line | removed |
| Hidden preview thumbnail | EXIF IFD1 / JFXX (can show the **uncropped** original!) | removed |
| Edit history | XMP history (every edit, with app + timestamp) | removed |
| Motion-photo video | MP4 appended after the JPEG by Pixel/Samsung "motion photos" | cut off |
| HDR gain maps, extra images, C2PA records | MPF / APP11 / trailing data | removed |
| Comments & captions | JPEG/GIF comments, PNG text, IPTC captions | removed |
| The filename | `PXL_20261107_183522.jpg` *is* a timestamp | clean copy gets `photo_<random>.jpg` |

**Retained:** the orientation tag and the colour profile.

**Lossless in all formats:** JPEG, PNG, WebP and GIF are rebuilt around their untouched compressed
picture data. HEIC/HEIF (iPhone) and AVIF are cleaned **in place**: the metadata items are overwritten
with an empty stand-in of the same size, so every pointer in the file stays valid. No pixel is
re-encoded. Each result is re-scanned and is not saved if any data remains.

Supported: JPEG, PNG, WebP, GIF, HEIC/HEIF, AVIF. Not supported: RAW/DNG, TIFF (use desktop Scrubgnome).

> [!NOTE]
> Only hidden data is removed. Faces, street signs, house numbers and reflections in the picture remain.

## Android installation

Requires Android 10 or later. No app store is needed.

1. Download the APK from **Releases**, or from **Actions** → newest successful **Build APK** run → **ScrubgnomeFace-apk** (a zip containing the APK).
2. Copy it to the phone, open it and allow installation from that application once.
3. Grant **access to photo locations** to display the GPS coordinates found.

> [!NOTE]
> Android hides GPS data from applications without this permission. If refused, the GPS data is still removed but cannot be displayed.

## iPhone and web version

1. Open `https://kultrshok.github.io/scrubgnome-face/` in Safari.
2. Select **Share → Add to Home Screen**.
3. Select **Pick photos**, then **Browse** to choose from Files.
4. Select **Scrub all**, **Save / share**, then **Save Image**.

> [!NOTE]
> **Browse** supplies the original file. The Photo Library option can supply a converted copy.

The JavaScript scrubber produces byte-for-byte the same output as the Android (Java) scrubber. Both match the desktop Photos tab for JPEG, PNG, WebP and GIF.

## Building

GitHub Actions builds the APK on push (`.github/workflows/build-apk.yml`). Release signing uses the repository secrets `SG_KEYSTORE_B64`, `SG_KEYSTORE_PASS`, `SG_KEY_ALIAS` and `SG_KEY_PASS`; without them a debug APK is built. In Android Studio, open the folder, wait for Gradle sync and run with a phone connected (USB debugging enabled).

Self-tests require Java 17+, Node 22+, Python 3 with `pillow` and `pillow-heif`, and `exiftool`. The first scrubs generated photos and verifies them with exiftool and pixel comparison; the second also requires the JavaScript output to match the Java output.

Shell:

```bash
bash tools/selftest.sh
```

Shell:

```bash
bash tools/web-selftest.sh
```

## Project layout

```
app/src/main/java/com/kultrshok/scrubgnome/face/
├── core/ImageScrubber.java   ← the scrubber (pure Java, no Android; reusable module)
└── MainActivity.java         ← the one-screen UI (Twig's voice lives here)
web/
├── index.html                ← the web/iPhone app (one screen)
├── js/face.js                ← JS twin of ImageScrubber.java
├── js/app.js                 ← UI glue, Twig's voice
└── sw.js, manifest.webmanifest  ← offline + Add to Home Screen
tools/
├── make_samples.py           ← generates leaky test photos
├── SelfTest.java, web-selftest.mjs, verify.py, *.sh
```
No third-party libraries in the app. `core/ImageScrubber.java` and `web/js/face.js` drop straight into
other projects.

## License

MIT © kultrshok. See [LICENSE](LICENSE).

<sub>Generated with AI</sub>
