# Verification checklist
- Gradle sync and assembleDebug using Android SDK 35/JDK 17.
- Verify every in-app route with test ads and consent; verify offline use.
- Split a five-page PDF into 2/2/1 pages; test range extraction.
- Compress image-heavy and text-only PDFs; verify readability and output size.
- Scan multiple pages, preview, reorder, filter and export; test camera cancellation.
- Open a PDF, navigate and jump to page, pinch zoom, share.
- Import multiple files; test search/sort, rename, remove from library, confirmed deletion and denied provider permissions.
- Verify remaining original tools and release signing.
- Production IDs are configured for release. Publish applicable privacy messages in AdMob Privacy & messaging, configure privacy disclosures, link the Play Store listing and verify app readiness before publication.

## v0.4 verification
- Smart scan: capture a tilted document against a contrasting background; inspect detected boundaries and rectangular output. Adjust crop in scanner UI, import, reorder and export. Test cancel, unsupported devices, first-use download and basic camera fallback.
- Continuous viewer: scroll a 100-page PDF, jump to page, tap to zoom, return to same scroll position; verify portrait and landscape page layout.
- Text search: search mixed-case words and multiword phrases across pages; verify counts and previous/next matching page navigation, no matches, image-only PDF message and encrypted PDF errors.
- Debug uses test banners; release uses production banners on internal routes. External ML Kit camera and zoom modal do not have their own banners.
- Source changes only; no successful Gradle build or device test performed here.

## v0.5 verification
- Inspect merged debug/release manifests and generated BuildConfig to confirm distinct ad IDs.
- Test consent, privacy options, rotation, background/resume and offline behavior. Verify adaptive banner persists across routes without manual refresh. Never click live ads.
- Verify launcher, home, Settings and share branding. New package installs separately from old app.

## v0.6 legal and privacy verification
- Replace draft contact language with actual developer name and privacy contact in both bundled and web policies, review legal texts and remove draft labels before release.
- Host legal-website/privacy.html at a public HTTPS URL, add URL to Play Console and AdMob; check hosting cookies and update policy if needed.
- Fresh install: decline optional ads, verify no ad requests and PDF tools still work; allow, complete UMP where required, check debug banners; reopen settings and disable, confirm banners disappear; restart and confirm choice persists.
- Verify UMP privacy choices and regional consent messages, and test SDK network behavior including after withdrawal. Disabling stops new app-initiated ad requests but cannot undo previous SDK processing.
- Verify legal links, back navigation, small screens and dark mode. No compilation or runtime verification performed here.
