# SB Care Book Release Notes

## v0.2.7-beta (Build 9) — 2026-12-20

### What's New
- Redesigned all 3 Surface Styles (Liquid Glass 3D frosted depth with specular highlight rim, opaque Material 3 tonal elevation, and flat architectural Minimal) across Light, Dark, Midnight, and Pure OLED.
- Overhauled App Updates with a single unified version card, always-visible full structured changelog (What's New, What's Fixed, Improvements), Diagnostic Log export, and sleek lower update emblem.
- Upgraded About Doctor CME Accreditation card explicitly clarifying continuing medical education (not a PG degree) with Medvarsity, GAPIO, AHERF, and Apollo Hospitals badges.
- Redesigned Home Core Care Areas (full-width balanced card with specialty icons) and Verified Telemedicine Assurance credential card.
- Added Baseline Profile (androidx.profileinstaller), previous ANR/crash exit-info stacktrace capture, [TOUCH] interaction logs, and debug-only StrictMode checks.

### What's Fixed
- Fixed critical ANR, black screen, and 4 GB native memory runaway caused by passing wavelength = 0.dp to LinearWavyProgressIndicator when decorative motion paused during overlays, Power Saver, or Reduce Motion (switched to flat progress indicators when paused).
- Fixed lock/unlock black screen and RenderThread deadlock by releasing Backdrop capture on ON_STOP, gating sampling on non-zero bounds, and clamping directional reveal scale above 0.16f.
- Eliminated duplicate getHealthFeed requests on cold start/resume via AtomicBoolean in-flight and 30-second freshness guards.
- Reduced thread count by converting SoundHapticsEngine to a lazy Application singleton on Dispatchers.Default, reusing one shared OkHttpClient, and replacing raw DiagnosticLogger threads with a shared IO scope.
- Fixed Splash screen tracking so DiagnosticLogger never stays stuck on Splash, decoupled Home pull-to-refresh from Menu open state, and hardened 1-shot OTA install with USER_ACTION_NOT_REQUIRED and ACTION_VIEW fallback.
- Fixed top-left About Doctor directional close (removed top-right X button; collapses cleanly into top-left logo corner) and removed duplicate Security link from Appearance & Reading.
- Removed boxed wavy progress bar under pixelated pull-to-refresh characters and extended smooth visibility hold (~820ms).

### Improvements
- Overall stability and performance improvements; smoother 60Hz/120Hz frame pacing and reduced battery heat.

## v0.2.6-beta (Build 8) — 2026-12-20

### What's New
- Hardened Android 14/15 one-shot OTA installer handshake with explicit BroadcastReceiver, clean stream fsync/close before commit, FileProvider install fallback, and lifecycle diagnostic logging.
- Added 15-minute periodic background OTA polling with cached manifest warm-up, monochrome SB notification icon, and one-time Update Available notification opening directly into the updater.
- Added 10-category procedural PCM tactile sound engine (glass marimba chimes, crystalline micro-ticks, soft pops, swoops, card flick, sync chime, celebratory booking chime, and soft error thud) synced to phone Ringer Mode with Appearance toggles.
- Added dedicated Security screen in Menu with biometric vault lock, Auto-Lock Timeout (Immediate / 1 min / 5 min), Privacy Screen (FLAG_SECURE), AES-256 vault status badge, and cache clear action.
- Added 1-tap Add to Calendar, Set Alarm (15 min prior via Android Clock), automatic 1-hour and 15-minute WorkManager reminders, and digital receipt sharing on receipts and upcoming booking cards.
- Added Upcoming Consultation live countdown & readiness card, 7-Day Follow-up Eligibility Tracker, encrypted Saved Family Profiles with 1-tap Book auto-fill, private Questions for Doctor prep pad, Reschedule policy cards, Core Care Areas, and Verified Telemedicine Assurance on Home.
- Added 6-stop smooth Reading Font slider (85%, 92%, 100%, 115%, 130%, 145%), directional top-left/top-right corner reveals, 3D EN/HI language pill flip, and animated bottom emblems across all 9 Menu sub-pages.

### What's Fixed
- Eliminated bottom Liquid Glass pill over-magnification and background text bleed-through across Light, Dark, Midnight, and Pure OLED themes using a tamed lens curve and frosted diffusion veil.
- Eliminated transparent bleed-through behind Full-Screen Updater, Menu, and all sub-pages with high-opacity theme-aware frosted backdrops.
- Fixed double-loading-screen feel with a single seamless 480ms GPU orbital intro matching the emerald launch window background.
- Fixed Book tab entry spikes by keeping visited Book tab state alive across switches and debounced DataStore font slider commits off the main thread.
- Replaced Video Call red recording dot with optical lens focus gleam, differentiated Audio Call sound arcs and Referral Gift sparkle glint, and added blinking eye and ringing bell micro-animations.

### Improvements
- Overall stability and performance improvements; reduced frame spikes, GPU load, and battery draw on 60Hz and 120Hz displays.

## v0.2.5-beta (Build 7) — 2026-12-20

### What's New
- Swipeable and draggable Kyant Backdrop 2.0.2 Liquid Glass bottom pill with rainbow edge refraction, haptic tab crossing ticks, and unique GPU tap animations.
- Top-right corner spring reveal animation for Menu expanding directly from the menu button anchor.
- Full Pixelated Characters collection (10 animated medical pixel buddies plus 4 expressive shapes) with live picker inside Appearance & Reading and wavy pull-to-refresh indicator.
- Bespoke lightweight GPU animated clinic icons across Home, Book, Guide, and Menu (ticking clock hands, ringing handset, recording-dot video camera, Google Meet pulse, rewind loop, gift-box bounce, clinic beacon, tilting palette, and dotted download ring).

### What's Fixed
- Eliminated 94% Menu jank and thermal spikes by removing rotating polygon corner blobs, removing continuous full-screen blur/haze stacking, and pausing background animations while overlays are open.
- Fixed cold-start ANR and double splash screen by removing the redundant blocking splash overlay and moving DataStore, Keystore vault, bundled JSON, and diagnostic disk I/O off the main thread.
- Fixed Guide and Sana divider overlap inside the bottom glass pill with dedicated horizontal clearance.
- Fixed Menu bottom footer clipping with proper navigation bar inset and scroll bottom padding.
- Eliminated Book and About Doctor entry frame spikes with bulk-pixel cached asynchronous QR bitmap generation on a background dispatcher.

### Improvements
- Overall stability and performance improvements; reduced GPU load and battery temperature on 60Hz and 120Hz displays.

## v0.2.4-beta (Build 6) — 2026-12-20

### What's New
- Added flexible OTA changelog deserialization supporting both string and array manifest formats plus changelogText.
- Added explicit concise diagnostics on manual Check for Updates (HTTP status, parse/timeout errors, and Local vs Remote version comparison).

### What's Fixed
- Resolved cross-version version.json changelog schema conflict (String vs Array) that prevented v0.2.1-beta clients from parsing newer OTA manifests.
- Hardened GitHub Actions publish workflow with strict fail-fast validation, canonical SB-CareBook-releases repo path, stale APK cleanup, and removal of silent ignore guards.

### Improvements
- Overall stability and performance improvements.

## v0.2.3-beta (Build 5) — 2026-12-20

### What's New
- Unified 5-tab Liquid Glass bottom pill integrating Ask Sana with hairline divider, rainbow refraction, and gesture-safe lift.
- Live WHO, MoHFW / PIB, and ICMR / AIIMS health advisories wired in Guide with Android Custom Tabs reading and offline caching.
- Material 3 Expressive wavy progress indicators across OTA downloads, slot sync, and Ask Sana responses.
- Always-on privacy-safe diagnostic ring-buffer logger with .txt export inside Menu → App Updates and version footer long-press.
- Dynamic 60/120Hz refresh rate handshake and battery/power-save-aware decorative animation pausing.
- Compact "How It Works & Timings" strip on Home and drifting organic corner accents on Bento Menu tiles.

### What's Fixed
- Fixed Menu overlay touch deadlock using strict z-index layering so Bento tiles remain responsive.
- Added contextual Back navigation (Menu → Records returns to Menu; bottom-tab switches return to previous tab).
- Fixed Font Size Slider drag stutter by committing density/DataStore updates only on release.
- Removed Seasonal Care alert banner and redundant Profile button from Home Hero and removed developer copy from Guide.
- Equalized Surface Style cards and fixed full-width Book Consultation CTA alignment.

### Improvements
- Overall stability and performance improvements.

## v0.2.2-beta (Build 4) — 2026-12-20

### What's New
- Dual-layer automatic OTA updater with instant DataStore manifest caching and non-blocking live checks using CDN cache-busting.
- Lock-aware full-screen update prompt displaying structured What's New, What's Fixed, and Stability & Performance cards with live download progress, speed readout, and SHA-256 verification.
- Periodic WorkManager background update warm-up (6-hour flex) and throttled 20-minute app-resume checks.
- Automated GitHub Actions release pipeline parsing structured `CHANGELOG.md` entries into validated `version.json` metadata.
- Permanent repository release standards documented in `AGENTS.md` and `RELEASE_RULES.md`.

### What's Fixed
- Suppressed noisy offline update error popups during automatic startup checks while keeping manual error feedback inside Menu → App Updates.
- Ensured `Later` dismisses the update prompt only for the active session without hiding it permanently.

### Improvements
- Overall stability and performance improvements.

## v0.2.1-beta (Build 3) — 2026-12-20

### What's New
- 3D flippable Doctor Profile card — tap to flip between Dr. Sadhana Biswas's credentials and a native scannable clinic portal QR code with OPD timings.
- Pixelated clinic pull-to-refresh character added across Home, Book, Records, and Guide screens.
- Subtle animated icons on consultation fee cards and a shimmering "Designed by Abhijeet Biswas" credit footer.
- Full Health Advisory sheet opens when tapping the Seasonal Care banner on Home so alerts are never cut off.

### What's Fixed
- Fixed release startup crash related to background sync initialization (WorkManager / Room R8 keep rules).
- Fixed live Next Open Slot loading for the server's morning/evening slot format and replaced raw error tokens with friendly messages.
- Fixed inaccurate 7-Day Follow-up fee display on Home (now accurately shows ₹100–₹150; Audio ₹100 / Video ₹150, Save ₹50).
- Fixed Google Meet Video booking sync so the clinic server always records the accurate ₹200 Video Call fee with the Google Meet preference attached.
- Made top Bento Menu cards and Book Visit Type cards equal height and added proper bottom dock clearance so the Date strip never hides behind the floating pill.
- Fixed truncated "Appearance & Reading" label in the Bento Menu and removed redundant "Tap for profile" text from the top bar.
- Fixed About Doctor timeline top clipping while scrolling and replaced developer preview copy inside the Appearance font slider.
- Balanced the Theme Mode and Accent Palette grids into clean symmetric layouts and improved Biometric lock row alignment.

### Improvements
- Overall stability and performance improvements.
