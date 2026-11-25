<div align="center">

# 📄 PDF OmniKit

### Every PDF tool. One app.

A free, ad-supported Android toolkit to scan, convert, organize, optimize, protect and read PDF documents — all from a single application.

![Version](https://img.shields.io/badge/version-0.6.0-0F766E?style=flat-square)
![Android](https://img.shields.io/badge/Android-8.0%2B-3DDC84?style=flat-square&logo=android&logoColor=white)
![Kotlin](https://img.shields.io/badge/Kotlin-7F52FF?style=flat-square&logo=kotlin&logoColor=white)
![Compose](https://img.shields.io/badge/Jetpack_Compose-4285F4?style=flat-square&logo=jetpackcompose&logoColor=white)
![Status](https://img.shields.io/badge/status-in_development-orange?style=flat-square)

[Features](#features) · [Screenshots](#screenshots) · [Getting started](#getting-started) · [Privacy](#privacy--legal) · [Roadmap](#roadmap)

</div>

---

## Overview

PDF OmniKit brings everyday document tasks together in a native Android experience. From scanning a paper document to splitting a lengthy PDF or compressing a file for sharing, its tools are available without a subscription.

- **All tools are free:** no premium tiers or in-app purchases.
- **Local PDF processing:** core document operations run on the device.
- **Modern interface:** Material 3 with light, dark and system themes.
- **Ad-supported:** adaptive banners with user-controlled advertising preferences.

## Features

| Category | Tool | Capabilities |
| :--- | :--- | :--- |
| Convert | Image to PDF | Combine images into a PDF, adjust image quality and page orientation. |
| Convert | PDF to Images | Export PDF pages as images. |
| Organize | Merge PDF | Combine multiple documents and reorder inputs. |
| Organize | Split PDF | Extract selected pages or split a document into separate files. |
| Organize | Rotate PDF | Rotate selected pages left or right. |
| Organize | Remove Pages | Select unwanted pages using visual previews or ranges. |
| Optimize | Compress PDF | Choose compression presets or custom quality and compare file sizes. |
| Security | Protect PDF | Add password protection to a document. |
| Scan | Document Scanner | Smart edge detection, crop and perspective correction, multipage scanning and PDF export. |
| Read | PDF Viewer | Continuous scrolling, zoom, page navigation and embedded-text search. |
| Manage | File Library | Import, search, sort, preview, share, rename and delete documents where permitted. |

> Smart scanning requires compatible Google Play services and may need a first-use download. Text search works on PDFs containing embedded text; OCR for image-only PDFs is not yet included.

## Screenshots

<!-- Replace each placeholder image with a real screenshot captured from PDF OmniKit. -->

<div align="center">

| Home | All Tools | Document Scanner |
| :---: | :---: | :---: |
| <img src="docs/screenshots/home.png" width="225" alt="Home screenshot pending"> | <img src="docs/screenshots/tools.png" width="225" alt="Tools screenshot pending"> | <img src="docs/screenshots/scanner.png" width="225" alt="Scanner screenshot pending"> |
| Quick actions | Complete PDF toolkit | Smart document capture |
| **PDF Viewer** | **File Library** | **Settings** |
| <img src="docs/screenshots/viewer.png" width="225" alt="Viewer screenshot pending"> | <img src="docs/screenshots/files.png" width="225" alt="Files screenshot pending"> | <img src="docs/screenshots/settings.png" width="225" alt="Settings screenshot pending"> |
| Read and search | Organize documents | Themes and privacy |

</div>

*Screenshot placeholders — replace with actual device captures before publication.*

## Tech stack

| Technology | Purpose |
| :--- | :--- |
| Kotlin | Android application logic |
| Jetpack Compose & Material 3 | Native declarative interface |
| Navigation Compose | Screen navigation |
| PDFBox Android | PDF manipulation and text extraction |
| Android PdfRenderer | PDF page rendering |
| Google ML Kit Document Scanner | Smart document scanning |
| Android Storage Access Framework | User-selected document access |
| Google AdMob | Adaptive banner advertising |
| Google User Messaging Platform (UMP) | Advertising consent management |
| Gradle | Build and dependency management |

## Getting started

### Requirements

- Android Studio with support for Android SDK 35
- JDK 17
- Android SDK 35 installed
- Android 8.0 (API 26) or newer device or emulator

### Run locally

1. Download or clone this repository using GitHub Desktop.
2. Open the project root in Android Studio (the folder containing `settings.gradle.kts`).
3. Select JDK 17 as the Gradle JDK and sync Gradle.
4. Connect an Android device or start an emulator.
5. Select the `app` configuration and click **Run**.

### Build configuration

| Setting | Value |
| :--- | :--- |
| Application ID | `com.pdfomnikit.app` |
| Version | `0.6.0` |
| Minimum SDK | 26 |
| Compile / target SDK | 35 |
| Debug | Google sample ad IDs |
| Release | Configured production AdMob IDs |

To generate a signed APK or AAB, use **Build → Generate Signed Bundle / APK** in Android Studio. Keep signing keys and credentials outside version control.

## Project structure

```text
PDF-OmniKit/
├── app/
│   ├── build.gradle.kts
│   └── src/main/
│       ├── java/com/pdfomnikit/app/
│       │   ├── MainActivity.kt       # App UI and navigation
│       │   ├── PdfEngine.kt          # PDF operations
│       │   ├── PageSelector.kt       # Visual page selection
│       │   ├── ContinuousViewer.kt   # PDF viewer and search
│       │   ├── ExtraScreens.kt       # Scanner and additional tools
│       │   ├── Monetization.kt       # Ads and consent
│       │   └── Legal.kt              # Legal screens
│       ├── assets/legal/            # In-app policy texts
│       ├── res/
│       └── AndroidManifest.xml
├── docs/screenshots/                # README screenshots
├── legal-website/                   # Public policy templates
├── gradle/
├── NEXT_STEPS.md
├── SPEC.md
└── README.md
```

## Advertising

PDF OmniKit uses a shared adaptive banner placement on internal application screens. Debug builds use Google test ads; release builds use production configuration. Ad display depends on consent, connectivity, availability and AdMob readiness. Android system screens and the external scanner interface are excluded.

Advertising is optional in the app's privacy preferences. Never click your own production ads during testing.

## Privacy & legal

Core PDF processing is local. Optional advertising services may process device identifiers and related data under their applicable policies. Users can manage their advertising preferences in Settings.

| Document | Link |
| :--- | :--- |
| Privacy Policy | [Draft policy](legal-website/privacy.html) |
| Terms of Service | [Draft terms](legal-website/terms.html) |
| Cookies Policy | [Draft cookies policy](legal-website/cookies.html) |

The app includes native legal screens and a persistent advertising consent choice, alongside Google UMP. Public policy templates require developer contact details, review and hosting before release. These drafts do not establish legal compliance by themselves.

## Roadmap

- [x] Core PDF conversion and organization tools
- [x] Smart scanning and continuous PDF viewer
- [x] File management and embedded-text search
- [x] AdMob configuration and consent controls
- [x] Native legal pages and public policy templates
- [ ] Complete device and performance testing
- [ ] Finalize app icon, splash branding and store assets
- [ ] Finalize and publish legal policies
- [ ] Verify release ads and AdMob readiness
- [ ] Generate signed Android App Bundle and publish
- [ ] OCR support for scanned documents (future enhancement)

**Release status:** Features listed above are implemented in source. Full build and device verification are pending; see [NEXT_STEPS.md](NEXT_STEPS.md) for testing and release preparation.

## Feedback & contributions

Use the repository's **Issues** tab to report bugs or suggest improvements. Include the Android version, app version, steps to reproduce, expected behavior and screenshots if relevant. Do not include confidential PDFs or personal information in reports.

No open-source license is currently specified. Contact the repository owner before redistributing or reusing the source code.

---

<div align="center">

**PDF OmniKit** · Every PDF tool. One app.

Built with Kotlin & Jetpack Compose.

</div>
