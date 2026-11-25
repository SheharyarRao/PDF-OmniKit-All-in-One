# MASTER DEVELOPMENT PROMPT — PDF MASTER

## Project Overview

Act as a senior Android developer, UI/UX designer, and software architect.

Build a complete, production-quality Android application named **PDF OmniKit**.

**Tagline:** All Your PDF Tools. One Simple App.

PDF OmniKit is an all-in-one PDF utility application designed for a global audience. It should allow users to scan, create, convert, merge, split, compress, organize, and manage PDF documents directly from their Android devices.

The primary objective is to create a fast, lightweight, modern, reliable, and easy-to-use application that provides essential PDF functionality without requiring users to create accounts or depend on cloud servers.

This must be a real, functional application, not just a visual prototype.

---

# 1. Technology Stack

Use the following technologies:

- Language: Kotlin
- IDE: Android Studio
- UI Framework: Jetpack Compose
- Architecture: MVVM
- Navigation: Navigation Compose
- Database: Room
- Preferences: DataStore
- Asynchronous operations: Kotlin Coroutines and Flow
- PDF rendering: Android PdfRenderer
- PDF processing: A compatible Android PDF library, such as PDFBox Android, after verifying its compatibility and licensing.
- File management: Android Storage Access Framework
- Camera scanning: CameraX
- Image processing: Android Bitmap APIs
- Minimum Android version: Android 8.0 (API 26), where compatible with dependencies.
- Target SDK: Latest stable Android SDK available at development time.

Use modular, maintainable, reusable code.

Do not introduce a backend unless a future feature genuinely requires one.

---

# 2. App Design and Branding — Hallmark app-screen direction

Hallmark 2.0 adaptation: scope: app screen; material: document paper and precise teal controls; signature: the document/page stack that changes as the user works. Critique: avoid a generic dashboard of equally weighted colorful cards. Preserve Android Material 3 conventions and the existing PDF OmniKit identity.

Design for people who need to finish a PDF task quickly, often offline. Tone: calm, utilitarian, precise, approachable. No marketing hero, stock photography, fake files, usage metrics, decorative badges, gradients, glass effects, nested cards, or repeated icon tiles. The actual document is the visual focal point. Use the supplied tagline only where appropriate (first launch/About), not as recurring dashboard copy.

## Design tokens (Compose)

Define all colors in Color.kt and expose them through MaterialTheme.colorScheme; define typography in Type.kt, shapes in Shape.kt and spacing through shared tokens. Do not hardcode colors or sizes in individual screens. Use a single Android system sans family (Roboto) with sentence-case labels and weights 400, 500, 600/700. Use tabular numerals where supported for file sizes and page counts.

| Role | Light | Dark |
| --- | --- | --- |
| Background | #F7F9FC | #101820 |
| Surface | #FFFFFF | #192630 |
| Secondary surface | #EAF0F2 | #22323D |
| Main text | #17212B | #EDF4F5 |
| Secondary text | #52616D | #AAB9C3 |
| Primary action | #0F766E | #53D5C5 |
| On primary | #FFFFFF | #102820 |
| Selected surface | #D9F3EF | #203E3C |
| On selected | #0B5B54 | #B1F4EA |
| Subtle divider | #D9E1E5 | #344650 |
| Control outline | #75838D | #81939E |
| Error | #B3261E | #FFB4AB |

Retain #16B8A6 as the brand accent for the logo and nonessential decorative marks, not as white-text button fill. Validate every actual text/background pairing at 4.5:1 for normal text, 3:1 for large text and meaningful control boundaries/focus. Dark mode is separately designed: lighter elevated surfaces, no glow or heavy shadows. Follow system theme unless explicitly overridden.

Typography: screen title 28sp/34sp semibold; section heading 20sp/26sp semibold; item title 16sp/22sp medium; body 14sp/20sp; labels and metadata 12sp/16sp. Respect system font scaling and allow wrapping. Use 4, 8, 12, 16, 24 and 32dp spacing; default screen gutter 20dp (16dp on compact screens); 12dp control radius and 16dp surface radius. Minimum interactive target 48dp. Use one consistent outlined icon family, typically 24dp, with filled/selected variants only where meaningful. Use thin dividers and restrained tonal surfaces rather than elevated cards everywhere.

## Screen shell and interaction

Use Scaffold, WindowInsets and Navigation Compose. Keep four labeled bottom destinations (Home, Tools, Files, Settings) on compact screens; use NavigationRail on wider screens when appropriate. Avoid duplicate settings shortcuts unless genuinely useful; the existing header shortcut may be retained for discoverability. Tool flows use a compact back/title bar and a bottom primary action above system insets and the keyboard. Support Android back, restore navigation and input state, and confirm abandoning unsaved work. No ads in editing, scanning, viewer, or processing flows; avoid layout jumps when optional ads load.

Every data region has loading, empty, error and populated states. Every relevant control has default, pressed, focus, disabled, loading, error and success treatment. Show immediate visible keyboard focus, TalkBack labels/roles/state, logical reading order, explicit field labels, actionable inline errors, and text or icons in addition to color. Use native ripples and short state transitions (roughly 120–200ms); honor reduced-motion/system animator settings. Never animate layout merely for decoration. Progress is determinate only when measured; no fake success or fake progress percentages. Keep the result visible after completion. Confirm deletion and other irreversible actions.

## Screen composition and behavior

### Home — task-first workspace
- Top bar: small PDF OmniKit wordmark and settings shortcut. No oversized greeting. Search documents via a labeled search field or compact search action.
- Lead with one prominent Scan document action, using a simple document/crop-corner vector mark; this opens the actual scanner. Under it, show Image to PDF, Merge PDF and Compress PDF as equally weighted compact quick actions in a responsive grid or list. The scanner is the chosen default primary action, not a claim about usage.
- Show Recent files directly below quick actions, with a View all action leading to Files. Use flat rows: PDF thumbnail (actual first page if available), filename, size and modified date, overflow menu. Empty: “No recent files” and “Open a PDF” connected to the Android document picker.
- Keep additional tools accessible via a compact All tools section/link and optionally recent tools derived from actual history. Do not duplicate the entire Tools screen on Home.

### Tools — organized catalogue
- Title and search/filter only if functional. Group tools under Convert, Organize, Optimize, Security and Scan (preserve the tool inventory in section 6).
- Use flat grouped rows or a restrained two-column grid on wide layouts; each item has an icon, short action name, and useful one-line explanation. No rainbow backgrounds for each tool. Tap opens the corresponding real workflow.

### Files — document library
- Search, filters (All, Recent, Created), sort and list/grid toggle, with selected state explicit. Default to list for long filenames and metadata. Grid view uses actual page previews, not fabricated document contents.
- Use a compact toolbar and consistent file rows; preserve open, rename, share and delete actions. Show unavailable files honestly with a recovery option. Empty search results offer Clear search; empty library offers Open a PDF. For multi-selection, use a contextual action bar and keep selected count accurate.

### Settings — native preference groups
- Appearance, General, Storage, About and Premium grouped by subtle separators, not nested cards. Use radio choices for theme, native switches only for genuine boolean settings, and clear current values on preference rows. No fake pricing, product IDs or subscription benefits. Restore purchases and upgrade use actual billing state.

### Tool workflows — document-first workbench
- Use a consistent sequence: select input, inspect/reorder or configure, execute, review result. Do not impose a wizard for a simple one-step task. Keep output naming and save location explicit where applicable.
- Image to PDF / Merge: selected-file list with thumbnails, accessible move up/down controls in addition to drag reorder, remove actions and Add more; show page size/orientation/margins only when applicable. Keep primary Create PDF or Merge PDFs action clear.
- Split / Rotate / Remove pages: page thumbnails with actual page numbers, explicit selection state, accessible range inputs and selection count; a larger preview when needed. Rotation updates the preview. Confirm page removal before export and preserve the source.
- Compress: actual input size, three mutually exclusive compression choices with plain-language trade-offs, then real output size and space saved after completion; never promise a reduction in advance.
- Scanner: live camera preview dominates; capture, flash (when supported) and page count are accessible. Provide review/edit for crop, rotation and filters with a visible Save PDF action. Explain camera permission at point of use.
- PDF to Images: page selection, format and quality controls; show output files after conversion. Password Protect: labeled password/confirmation, reveal controls and inline mismatch handling; never persist passwords.
- Viewer: real rendered document, neutral canvas, page counter, zoom/scroll and accessible page navigation. Keep chrome minimal and provide share, rename and delete in an overflow menu; text search only where supported.
- Result state: actual filename, size, location when available, Open and Share actions; failures preserve selections and offer Retry when meaningful. Long operations offer Cancel where supported and clean up partial files.

## Hallmark quality gates adapted to native Android

Hallmark's HTML/CSS hero and browser-linter rules are not applicable to Compose; apply their intent using native UI tests, screenshots and accessibility checks. Test compact widths (320/360/411dp), tablet widths (600/840dp), portrait/landscape, light/dark, large font scales up to 200%, TalkBack, keyboard/D-pad focus, system insets and offline operation. Use adaptive grids and scrolling so no label, focused control, preview or bottom action is clipped. Test populated and empty views with controlled test fixtures only. Capture actual emulator/device screenshots, perform a separate visual review of hierarchy, consistency, specificity, restraint and every state, and fix failures before declaring the UI complete. Record any unverified checks and justified deviations. Preserve all functional, architectural, privacy and monetization requirements in the remainder of this specification.

---

# 3. Application Navigation

Create a bottom navigation bar with four main sections:

1. Home
2. Tools
3. Files
4. Settings

Each section must have its own screen and functional navigation.

---

# 4. Home Screen

Create the task-first workspace specified in section 2.

### Header

- PDF OmniKit logo.
- Greeting or welcome text.
- Settings shortcut.
- Optional premium upgrade icon.

### Quick Actions

Display the compact quick actions specified in section 2:

- Image to PDF
- Merge PDF
- Compress PDF
- PDF Scanner

### All Tools Section

Provide compact access to additional PDF utilities; avoid duplicating the full Tools catalogue.

### Recent Files

Show recently created or modified PDF documents.

Each file item should display:

- File name.
- File type.
- File size.
- Last modified date.
- PDF thumbnail where possible.
- More options menu.

### Additional Elements

- Search documents.
- Empty state when no documents exist.
- Quick access to recently used tools.
- Attractive first-launch experience.

All actions must work.

---

# 5. PDF Tools

Implement the following tools with real functionality.

## A. Image to PDF

Allow users to:

- Select multiple images.
- Import images from the gallery.
- Preview selected images.
- Reorder images.
- Remove unwanted images.
- Select page size.
- Choose portrait or landscape orientation.
- Adjust image margins.
- Generate a PDF.
- Choose output file name.
- Save the generated PDF.
- Share the resulting document.

## B. Merge PDF

Allow users to:

- Select multiple PDF files.
- Preview selected documents.
- Reorder documents.
- Remove documents from the selection.
- Merge them into a single PDF.
- Choose output file name.
- Save and share the final document.

Preserve page content and document orientation wherever possible.

## C. Split PDF

Allow users to:

- Select a PDF document.
- View its page count.
- Select individual pages.
- Select a page range.
- Extract multiple ranges.
- Save extracted pages as separate PDFs.
- Preview the selected pages.

## D. Compress PDF

Implement genuine PDF compression.

Allow users to:

- Select a PDF.
- View its original file size.
- Select compression levels: Low, Medium, High.
- Preview compression settings.
- Compress the document.
- View the final file size.
- See the amount of space saved.
- Save the compressed document.

Important: Do not simply rename or repackage the file and call it compression.

Use actual optimization techniques such as image downsampling and recompression when appropriate.

Preserve document readability.

## E. PDF Scanner

Create a document scanner using CameraX.

Features:

- Capture documents using the camera.
- Detect document boundaries where possible.
- Crop scanned documents.
- Adjust perspective.
- Rotate images.
- Apply grayscale and black-and-white filters.
- Improve contrast.
- Preview scanned pages.
- Scan multiple pages.
- Reorder scanned pages.
- Export scanned pages as PDF.

Request camera permission only when the scanner is used.

## F. PDF to Images

Allow users to:

- Select a PDF.
- Preview pages.
- Select individual pages or all pages.
- Convert pages into JPG or PNG.
- Choose image quality.
- Save images to the device.
- Share converted images.

## G. Rotate PDF

Allow users to:

- Preview PDF pages.
- Select individual pages.
- Rotate left or right.
- Rotate multiple pages.
- Save the modified PDF.

## H. Remove PDF Pages

Allow users to:

- View page thumbnails.
- Select unwanted pages.
- Delete selected pages.
- Preview the resulting document.
- Save the new PDF.

## I. Password Protect PDF

Allow users to:

- Set a password for a PDF.
- Confirm the password.
- Apply PDF encryption using a compatible library.
- Save the protected PDF.

Never store passwords in plain text.

## J. PDF File Viewer

Implement a built-in PDF viewer.

Features:

- Open PDF documents.
- Display pages smoothly.
- Zoom in and out.
- Scroll through pages.
- Navigate to specific pages.
- Search text when supported.
- Share documents.
- Rename documents.
- Delete documents with confirmation.

---

# 6. Tools Screen

Create a dedicated Tools page.

Organize tools into categories.

### Convert

- Image to PDF
- PDF to Images

### Organize

- Merge PDF
- Split PDF
- Rotate PDF
- Remove Pages

### Optimize

- Compress PDF

### Security

- Password Protect PDF

### Scan

- PDF Scanner

Use grouped rows or a responsive grid as specified in section 2, with individual icons, names, and short descriptions.

Each tool should open its own dedicated screen.

---

# 7. Files Screen

Create a document management interface.

Features:

- All PDF documents.
- Recently opened documents.
- Created documents.
- Search functionality.
- Sort by name.
- Sort by date.
- Sort by file size.
- Grid and list view.
- Open PDF.
- Rename.
- Share.
- Delete.

Use Android's Storage Access Framework and appropriate storage permissions.

Do not request unnecessary broad storage permissions.

Handle files that have been moved, renamed, deleted, or become inaccessible.

---

# 8. Settings Screen

Create a professional settings interface.

Include:

### Appearance
- Light theme.
- Dark theme.
- Follow system theme.

### General
- Language selection.
- Default file naming preferences.
- Default PDF page size.
- Default image quality.

### Storage
- Storage information.
- Clear temporary files.
- Manage generated documents.

### About
- App version.
- Privacy Policy.
- Terms of Use.
- Contact and support section.
- Rate the application.
- Share the application.

### Premium
- Premium subscription information.
- Restore purchases.
- Upgrade options.

---

# 9. Monetization System

Use Google AdMob for advertising.

The application should have a free version supported by ads and an optional Premium version.

### Free Version

- Access to essential PDF tools.
- Banner ads in appropriate non-disruptive areas.
- Interstitial ads only at suitable natural transition points.
- No advertisements while users are editing documents or performing sensitive operations.

### Premium Version

- Ad-free experience.
- Additional convenience features.
- Access to premium customization options.
- Priority access to future premium features.

Use Google Play Billing for digital purchases and subscriptions.

Important:
- Do not invent product IDs.
- Use configurable placeholders for AdMob IDs.
- Keep test advertising IDs during development.
- Do not display fake purchase success screens.
- Implement actual purchase verification and restoration.
- Clearly disclose any subscription terms and pricing before purchase.

Premium must never be required for basic PDF operations.

---

# 10. Offline Functionality and Privacy

PDF OmniKit must be offline-first.

The following should work without an internet connection:

- Image to PDF.
- Merge PDF.
- Split PDF.
- Compress PDF.
- Rotate PDF.
- Remove PDF pages.
- PDF to Images.
- PDF Scanner.
- PDF Viewer.
- File Management.

Internet should only be required for optional services such as:

- Advertising.
- Play Store billing.
- Privacy policy access.
- Optional updates or future online features.

### Privacy Requirements

- Process documents locally whenever possible.
- Never upload documents to an external server without explicit user consent.
- Do not collect document contents.
- Do not log sensitive document information.
- Avoid unnecessary permissions.
- Provide a clear privacy policy.
- Keep temporary processing files under app-controlled storage.
- Clean up temporary files after processing.

---

# 11. User Experience and Error Handling

Every operation must have proper user feedback.

Implement:

- Loading indicators.
- Processing progress where measurable.
- Success messages.
- Error messages.
- Empty states.
- Confirmation dialogs.
- Permission explanations.
- File access error handling.
- Invalid PDF handling.
- Insufficient storage handling.
- Cancellation of long-running operations where possible.

Do not freeze the UI during PDF processing.

Use background coroutines for intensive operations.

Avoid application crashes when processing large documents.

Preserve original documents unless the user explicitly chooses to overwrite them.

---

# 12. Application Architecture

Organize the Android Studio project using a clean package structure.

Suggested structure:

com.pdfomnikit.app

- data
  - database
  - preferences
  - repository
- domain
  - models
  - usecases
- ui
  - theme
  - components
  - navigation
  - screens
- pdf
  - merge
  - split
  - compress
  - rotate
  - convert
  - security
  - viewer
- scanner
- ads
- billing
- utils

Use reusable components.

Separate business logic from UI logic.

Use ViewModels for screen state management.

Use dependency injection where appropriate.

Implement proper error handling and resource cleanup.

---

# 13. Performance Requirements

The application should:

- Launch quickly.
- Have smooth scrolling.
- Handle large PDFs responsibly.
- Avoid unnecessary memory consumption.
- Generate document thumbnails efficiently.
- Avoid duplicate file processing.
- Perform intensive operations outside the main thread.
- Handle Android lifecycle changes.
- Work on different Android screen sizes.

Do not load entire large documents into memory unnecessarily.

---

# 14. Testing Requirements

Test all major functions.

### PDF Operations

- Image to PDF.
- Merge multiple PDFs.
- Split PDF.
- Compression.
- Rotate pages.
- Remove pages.
- PDF to image conversion.
- Password protection.
- PDF viewing.

### Device Testing

Test:

- Android 8 and newer supported versions.
- Small screens.
- Large screens.
- Dark mode.
- Light mode.
- Offline mode.
- Restricted storage permissions.
- Large documents.
- Invalid or corrupted PDF files.

Ensure generated documents can be reopened using the built-in viewer and other compatible PDF readers.

---

# 15. Final Deliverables

Provide a complete Android Studio project.

The final project must include:

1. Complete Kotlin source code.
2. Jetpack Compose UI.
3. All required Gradle configuration files.
4. AndroidManifest.xml.
5. Resource files.
6. App icon and branding assets.
7. Database implementation.
8. Functional PDF processing modules.
9. Camera scanner implementation.
10. AdMob integration structure.
11. Google Play Billing integration structure.
12. Privacy and settings screens.
13. Proper permission handling.
14. Error handling.
15. README with setup instructions.

The project must compile successfully.

Generate a signed-release-ready Android App Bundle configuration, with signing credentials supplied separately by the developer.

Also provide a debug APK for device testing when the build environment supports it.

---

# 16. Strict Development Instructions

Follow these rules throughout development:

1. Do not create a static UI-only prototype.
2. Do not use dummy buttons.
3. Do not simulate PDF operations.
4. Do not leave core features as TODO comments.
5. Do not claim a feature works unless it has been implemented.
6. Do not invent API credentials or advertising IDs.
7. Do not require a backend for local PDF processing.
8. Do not use fake sample documents as real user files.
9. Do not introduce unnecessary third-party dependencies.
10. Ensure all dependencies are compatible with the selected Android Gradle Plugin and Kotlin versions.
11. Verify third-party library licenses before including them.
12. Test each major module before moving to the next one.
13. Fix compilation errors instead of working around them.
14. Keep the code modular and maintainable.
15. Prioritize stability, privacy, and functionality over unnecessary visual effects.

If a feature cannot be implemented reliably with the selected libraries, explain the limitation and provide a practical alternative rather than creating a fake implementation.

## Final Objective

Deliver PDF OmniKit as a complete, polished, production-quality Android application that can be opened, built, tested, and prepared for publication using Android Studio.

The final result should feel like a premium PDF utility product available on the Google Play Store, with a clean interface, reliable tools, offline processing, and a strong user experience.

**Build the actual application, not just its design.**

## v0.4 additions
Smart scan via ML Kit (edge detection, crop, perspective correction); continuous lazy PDF scrolling; embedded-text search with case-insensitive page matches, snippets and navigation. OCR and device verification remain pending.

## v0.5 configuration override
Debug uses Google test IDs. Release uses App ID ca-app-pub-1804982365460578~5246209270 and banner ID ca-app-pub-1804982365460578/1111076033. Shared adaptive banners and UMP privacy options are implemented. All tools remain free.
