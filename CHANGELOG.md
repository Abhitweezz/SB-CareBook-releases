# SB CareBook Release Notes

## v1.2.9 (Build 24) — 2026-12-31

### What's Fixed
- **Critical Overnight Sleep Detection Fix:** Resolved a critical issue where automatic sleep logs could be missed when Android's battery management paused background processes overnight. Sleep tracking now uses multi-signal fallback detection to capture sessions reliably even under strict system restrictions.
- **Morning Snooze & Wake-Up Accuracy:** Fixed an edge case where brief early-morning phone checks, charger plug-ins, or morning-only screen activity could delay the sleep confirmation banner or misread wake times.
- **Android 15/16 Background Stability & Storage Sync:** Fixed a background data-write conflict in local health storage and added Android 15/16 foreground service timeout safeguards to prevent unexpected overnight service stops.
- **Post-Update & Device Restart Continuity:** Fixed an issue where overnight wake-detection monitoring did not automatically re-arm after an app update or phone reboot.
- **Ask Sana Midnight Counter & Her Care Edge Cases:** Fixed a midnight rollover bug that could lock Ask Sana's daily limit across day changes, prevented fertile-window date inversion on longer logged periods, and fixed unrounded decimal drift when toggling Vitals temperature between °C and °F.

### Improvements
- **Late-Night & Extended Sleep Schedules:** Expanded overnight detection windows to accurately support late-night bedtimes (up to 5:00 AM), extended morning wake-ups (up to 2:30 PM), and smooth midnight/year-end transitions across sleep and 7-day step charts.
- **Instant Refresh & Live Chart Preview:** Opening Sleep Tracker now reconciles overnight sleep data immediately and displays a subtle preview bar on the 7-day chart while a detected session awaits confirmation.
- **Optimized Sensor Sync & Charger Detection:** Refined background sensor registration cadence to prevent unnecessary API resets and added charger-connection awareness so plugging in your phone isn't mistaken for waking up.

## v1.2.8 (Build 23) — 2026-12-30

### What's New
- Redesigned home-screen widgets with a Frosted Glass × Material 3 Expressive look — Daily Bento (4×2), responsive Compact Pulse (2×2 / 4×2), Her Care (4×2), and Medications (4×2) featuring live progress rings, sleep timeline bars, and wallpaper-adaptive light/dark surfaces.
- Added optional Ovulation / Fertile sign and PMS check-in chips inside the Her Care log sheet for sharper luteal-phase cycle anchoring.
- Added a one-time contextual Background Tracking sheet with a quiet toggle inside Menu → Security.

### What's Fixed
- Fixed morning wake times defaulting to app-open time — rebuilt the offline Sleep Engine with 4-signal fusion (Play Services Sleep API, screen/unlock events, upright pickup check, and 1-min step wake anchor) with exact-minute duration display.
- Fixed false sleep splits and bedtime errors — brief midnight time checks (<3m) and bathroom breaks now coalesce cleanly, screen-on scrolling vetoes false bedtime, and daytime naps no longer overwrite overnight sleep.
- Fixed step loss after swipe-kills/reboots and vehicle inflation — upgraded offline step tracking to hardware-batched LocalRecordingClient with IN_VEHICLE/ON_BICYCLE vibration filtering, clean midnight rollovers, and duplicate-count prevention.
- Fixed in-app OTA updater UX — throttled ON_RESUME update checks now detect new releases when returning from background (with version-scoped "Later" handling), and tapping Download/Install shows instant Connecting/Verifying feedback with faster 64 KB off-main-thread SHA-256 verification.

### Improvements
- Improved Her Care cycle forecasting with outlier-resistant EWMA, personal variability windows, and atomic recalculation on out-of-order edits.
- Stability & performance improvements: zero-data-loss vault v1→v2 & indexed SQLite sensor DB migration from v1.2.7, SQLite timestamp indexing with automatic 14-day retention pruning, bounded widget Binder payloads (<250 KB with zero text in Bitmaps), strict sensor/WakeLock lifecycle cleanup, paused off-screen decorative animations, and R8/ProGuard hardening for near-zero idle CPU and thermal overhead.

## v1.2.7 (Build 22) — 2026-12-26

### What's New
- **Personal Health AI:** Learns your daily sleep, steps, hydration, meditation, and medicine patterns privately on-device to share personalized insights.
- Added 35-day history tracking for hydration and meditation sessions.

### Fixes
- Fixed Hindi duration units in sleep recovery tips and summaries.

### Stability & Performance
- Reduced idle battery usage and sensor wakeups across Daily Care and Sleep Tracker.
- Smoother scrolling, faster frame rendering, and overall stability improvements.

## v1.2.6 (Build 21) — 2026-12-26

### What's Fixed
- Fixed an evening crash where delayed bedtime workers launched `MorningWakeForegroundService` outside the overnight window without calling `startForeground()`.
- Prevented short overnight screen-off stillness and late-evening app opens from surfacing stale or false-positive Sleep Tracker detections.
- Fixed dismissed same-day Sleep API suggestions being overwritten and cleared sticky Recents/notification extras so normal launches always open Home.
- Unified all notification small icons to the monochrome white SB monogram (`ic_stat_sb_logo`) and removed the legacy shield placeholder (`ic_stat_sb_carebook`).
- Completed Hindi localization for Theme Mode, Accent Palette, Surface Style, Reading Font Size preview heading (`डॉ. साधना विश्वास`), Sleep detection summaries, and Sleep Tracker labels.

### Improvements
- Added Android 14–16 `ForegroundServiceStartNotAllowedException` guards, `ContextCompat.RECEIVER_NOT_EXPORTED` receiver registration, and `StateFlow` composition safety fixes.
- Prevented gyroscope and linear-accelerometer listener leaks in `StepTrackerEngine`, throttled ambient light sensor updates, and added explicit R8 keep rules for Sleep and Step background components.

## v1.2.5 (Build 20)

### Fixes & Improvements
- **Offline Medicine Search Fixed:** Restored instant offline medicine search using the verified RX Desk list, with clean Brand Name, Strength, and Form auto-fill.
- **Better Search Suggestions & Keyboard Alignment:** Replaced sideways scrolling suggestions with an easy-to-read vertical list that stays clearly visible above the keyboard.
- **Smoother Add Medicine Sheet:** Fixed vertical drag stutter and jumping when scrolling or dismissing the Add Medicine sheet from the middle of the screen.

## v1.2.4 (Build 19)

### What's New
- **Meditation Studio:** Bespoke visuals for all 7 practices, 18 offline soundscapes, AMOLED mode, Smart PiP, and screen-off playback.
- **Home Screen Widgets:** Redesigned frosted-glass Daily Care, Her Care, Medications, and Meditation widgets with 1-tap quick actions.
- **Offline Medicine Catalog:** Expanded offline search to 5,620+ Allopathic and Ayurvedic medicines.

### Fixes & Improvements
- **Improved Stability & Performance:** Significantly smoother 120 FPS animations across Meditation Studio, faster responsiveness, steadier frame pacing, reduced heat buildup, lower background memory usage, and more reliable overall app stability.
- **Pause & Resume Reliability:** Fixed an issue where resuming a paused meditation session reset the timer; stopping now cleanly closes all background services.
- **Audio & Player Refinement:** Unified the equalizer and progress bar, balanced Ambient Sound and Phase Bell levels across all soundscapes, and simplified Studio Controls.
- **Widget Fixes:** Fixed blank Widget Picker previews, text clipping on larger font scales, and resize alignment with no periodic background battery drain.

## v1.2.3 (Build 18) — 2026-12-25

### What's New
- Smarter PCOD-aware cycle intelligence with extended-gap tracking, medication-regulated mode, and plain-language phase guidance.
- Upgraded Sleep Tracker powered by Android Sleep API, redesigned chronotype guide, clean settings, and interactive trend graphs.
- Expanded Indian medicine catalog (BP, Diabetes, Cardiac, Thyroid & PCOD) with smart auto-dosage and flexible custom time pickers.
- Graded Pranayama programs and warm, ear-friendly meditation soundscapes.

### What's Fixed
- Eliminated bottom navigation pill jitter on single-tap tab switching.
- Fixed historical period end-date labels in PDF exports, clipped hero text, and Sleep Detected button alignment.

### Improvements
- Further stability, accuracy, and background RAM and thermal refinements.

## v1.2.2 (Build 17) — 2026-12-25

### What's New
- Redesigned Her Care with at-a-glance cycle stats, custom cycle lengths (21–60 days), and always-open daily check-in.
- Free Monthly & Yearly Cycle Reports with visual trends and PDF export.
- 24/7 background step tracking using low-power hardware sensors.
- Native phone Alarm Clock integration for medication reminders.
- Smart spotlight tour highlighting newly added features after updates.

### What's Fixed
- Smarter cycle and ovulation predictions with automatic missed-month filtering.

### Improvements
- Improved background memory retention, instant app resume without splash reloads, and overall stability improvements.

## v1.2.1 (Build 16) — 2026-12-24

### Improvements
- Hotfix update: New scrollable sleep time picker with automatic morning wake-up detection, smoother Home shortcut navigation, cleaner appointment slot view, improved startup update flow, and stability improvements.

## v1.2.0 (Build 15) — 2026-12-23

### What's New
- Neural AI Voice Coach (English & Hindi) for Guided Stretches and Her Care routines with routine intro, step-by-step pose procedure, and audio-synced Inhale/Exhale cues.
- Overhauled Meditation Studio with idle start, practice-styled 3-2-1 lead-in, true Pause/Resume, Reset, incoming call auto-pause, and unguided Open Meditation timer.
- Background OTA updater via WorkManager with live progress notification and instant no-cache update detection on launch.
- Rotating daily wellness & doctor tip notifications with visual attachments and deep-link actions (toggleable in Settings).
- Auto-triggered Hero Feature Spotlight Tour on major feature updates without interrupting minor hotfixes.

### What's Fixed
- Fixed Meditation Studio overheating, toggle jitter, Open Meditation 5-second loop, and persistent media notification on close.
- Fixed Daily Care Hold-to-Drag auto-scroll speed, bottom-dock stall, and accidental Pull-to-Refresh triggers.
- Fixed All Health Data back navigation so Vitals, Steps, Sleep, and Improve links return to Overview instead of Daily Care home.
- Fixed Her Care and Doctor Share buttons to launch the native Android Share Sheet instead of silent clipboard copy.
- Fixed duplicate notification alerts and Step Tracker paused-permission status text.

### Improvements
- Moved Step Tracker Goal and Sleep Tracker Times into clean inline card controls.
- Eliminated Guided Stretches entry lag with background pose thumbnail caching.
- Improved audio focus handling, lifecycle cleanup, and release shrinking with zero Location or Microphone permissions.

## v1.1.2 (Build 14) — 2026-12-23

### What's New
- Daily Care Hub with unified Daily Wellness Score, 4 progress rings (Steps, Water, Sleep, Medications), mood check-in, and hold-and-drag card reordering, paired with the All Health Data overview (Today/7D/30D trends and doctor share report).
- Upgraded Sleep Tracker with 0–100 Sleep Score, selectable 3D Sleep Animals with 7-day verification, 7-day trend chart, 90-minute Sleep Cycle Planner, and room light check.
- Redesigned Vitals Hub featuring 6 themed cards with instant °C / °F switching, Smart Hydration with ICMR-NIN targets and ml / L formatting, and Medication Manager with CameraX blister-strip scanner.
- Her Care & Guided Stretches with custom pose illustrations, cycle and pregnancy guidance, and an interactive hold/breath timer, plus Breathing Studio with 7 clinical modes and 15 gapless stereo soundscapes.
- Redesigned flagship "You're Up to Date" status card in App Updates and updated launcher app name to SB CareBook.

### What's Fixed
- Eliminated the brief box-inside-box drop shadow flash across all 7 Daily Care cards when releasing after hold-and-drag by decoupling shadow elevation from glass opacity.
- Hardened Step Tracker wrist-shake rejection with 12-step rhythmic cadence gating, interval variance checks, Gyroscope + Linear Accelerometer guards, and Activity Transition suppression.
- Suppressed Her Care and Medications legal consent modals during Onboarding and App Tour so they only appear when explicitly opened by the user.
- Fixed false medicine OCR detections on non-medicine screenshots using stricter fuzzy similarity (>= 0.86), short-token exact matching, stopword filtering, and pharmaceutical context gating.
- Removed the redundant top-bar Add pill in Medicine Manager so only one clean Add Medicine action appears.
- Restored tactile tap sounds across Onboarding, What's New, and App Spotlight Tour controls.

### Improvements
- Displays intuitive step distances in meters when under 1.0 km (e.g., 100 m) and kilometers for 1.0 km and above across Steps, Daily Care Hub, and All Health Data.
- Deferred non-UI initialization past the first rendered frame in Meditation Studio and Step Tracker for faster screen entry.
- Configured real-device ABI packaging (arm64-v8a and armeabi-v7a) to strip unused emulator binaries, updated compatible AndroidX/Play Services/CameraX/networking libraries, and removed Export Diagnostic Log from the patient-facing App Updates screen.

## v1.1.1 (Build 13) — 2026-12-23

### What's New
- Daily Care Hub with unified Daily Wellness Score, 4 progress rings (Steps, Water, Sleep, Medications), and hold-and-drag card reordering, paired with the All Health Data overview (Today/7D/30D trends, weighted score breakdown, and doctor share report).
- Redesigned Vitals Hub featuring 6 themed cards with custom icons (BP, Sugar, SpO2, Heart Rate, Weight, Temperature) and instant °C / °F unit switching.
- Upgraded Sleep Tracker with 0–100 Sleep Score, user-selectable 3D Sleep Animals with 7-day on-device verification, 7-day trend chart, 90-minute Sleep Cycle Planner, Live Room Light Check, and custom bedtime reminders.
- Steps & Activity tracking with on-device motion filtering, hourly and 7-day charts, and direct system permission prompt.
- Smart Hydration tracker with ICMR-NIN daily targets, ml / L formatting, inline goal control, and daytime reminders.
- Medication Manager with CameraX blister-strip scanner (1x/2x zoom, tap-to-focus, torch, gallery import) and offline fuzzy drug search.
- Her Care & Guided Stretches with custom pose illustrations, cycle and pregnancy guidance, and an interactive hold/breath timer.
- Breathing Studio with 7 clinical modes, calm hold-pause control, 15 gapless stereo soundscapes, and 5 custom vector mood faces.
- Swipe navigation across main tabs and Health sections, full-screen onboarding, "What's New" sheet, and multi-tab App Tour.
- About Doctor CME updated with Gynaecology & Obstetrics specialization and a continuous career timeline, plus an offline bilingual Legal & Privacy Center aligned with the DPDP Act.

### What's Fixed
- Unified Daily Wellness Score calculation across Daily Care Hub and All Health Data to eliminate score mismatches.
- Fixed BMI Height and Weight keyboard overlap with IME-safe padding and automatic bottom dock hiding while typing.
- Preserved selected and detected Sleep Animal data when toggling bedtime reminders across midnight boundaries.
- Replaced placeholder animal drawings with crisp MIT-licensed Microsoft Fluent 3D assets.

### Improvements
- Off-main-thread caching for bundled assets, local databases, and stretch pose illustrations for faster screen entry.
- Smooth directional spring transitions across Daily Care, Her Care, and Essentials with stable layout sizing.
- Strictly lifecycle-scoped ambient light sensor registration and automatic idle motion pause on LTPO displays to reduce battery drain.
- Optimized release shrinking, zero Location/GPS or Microphone permissions, and backward-compatible v1.1.0 AES-256 encrypted vault migration.

## v1.1.0 (Build 12) — 2026-12-21

### What's New
- New Health hub organized into three calm tabs: Daily Care, Cycle, and Essentials.
- Adaptive Women's Cycle & Ovulation tracker with Indian DD/MM/YYYY calendar date pickers, cycle ring, discreet reminders, Pause/Pregnancy mode, Save to Calendar, and Doctor Summary.
- Meditation & Pranayama Studio with Anulom-Vilom, 4-7-8, Box Breathing, and Calm Timer modes, Repeat Session bell chime, Play/Pause and track switching, and 5 studio-recorded gapless ambient soundscapes (Himalayan Singing Bowl, Soft Rain, Flowing Stream, Forest Calm & Birds, Wind Chimes).
- Daily Care suite combining Daily Vitals trends, local Medicine Reminders, Hydration tracking, and a BMI calculator.
- Health Guides (live WHO, MoHFW, and ICMR advisories plus 6 offline bilingual guides) moved into the Menu hub.
- Essentials Coming Soon preview highlighting curated Amazon partner picks with zero clinic markup.
- Upgraded animated wellness icons including a sloshing water glass, blooming lotus, rippled droplet, and soft bloom chime.

### What's Fixed
- Restored missing tap sounds across Booking mode cards, date tiles, time slots, category cards, symptom chips, and action buttons.
- Required explicit selection of Consultation Mode, Date, Time Slot, and Problem Category on Booking Step 1 before advancing to Step 2.
- Standardized dates across Cycle, Health Guides, Records, Doctor Summaries, and App Updates to Indian DD/MM/YYYY format.
- Cleaned up minor typography wraps, cycle header truncation, and duplicate signs on hydration buttons.

### Improvements
- Smoother 120 Hz scrolling across Health tabs by separating Cycle tracking and moving Health Guides to Menu.
- Zero-frame LTPO idle auto-pause after 4 seconds across all new animated wellness icons.
- Gapless, fade-smoothed, low-memory studio audio playback with automatic teardown on pause, close, or backgrounding.

## v1.0.1 (Build 11) — 2026-12-21

### What's New
- Five curated tactile sound packs (Sanctuary Glass, Bubble Pop, Cozy Kalimba, Crisp Pebble, and Pastel Bells) with instant live preview chimes inside Appearance & Reading.
- Consistent gentle tap feedback across buttons, chips, and clickable cards throughout Book, My Records, Health Guide, Ask Sana, and Menu without double-firing.
- Contextual topic icon badges next to every release-note highlight across App Updates and the full-screen updater.
- Branded monochrome SB monogram status-bar icon paired with a circular clinic logo large icon across Update and Appointment Reminder notifications.

### What's Fixed
- Fixed the Ask Sana welcome screen clipping the fourth item (Reschedule & Privacy) by making the onboarding body smoothly scrollable with keyboard-safe padding.
- Switched tactile UI chimes to Media Volume with calibrated gain so hardware volume buttons adjust loudness reliably while still auto-muting in Silent and Vibrate modes, without pausing background music or podcasts.

### Improvements
- Improved background memory retention by capping image cache size and releasing disposable caches when the app moves out of view so it stays warm in RAM longer.

## v1.0.0 (Build 10) — 2026-12-21

### What's New
- First stable public release of SB Care Book for Dr. Sadhana Biswas Clinic, crafted natively for fast, calm Android performance.
- Complete 2-step online consultation booking with live slots, Self and Family options, New and 7-Day Follow-up rates (Audio ₹100 / Video ₹150), Email and City confirmation receipts, structured concern categories with quick symptom templates, UPI payment, and instant receipt sharing.
- Smart medical report uploads supporting JPG, PNG, WEBP images and PDFs (up to 3 MB, kept untouched), with sharp image optimization for cloud uploads while saved local receipts stay full fidelity.
- Refined zero-bleed Liquid Glass navigation dock (Home, Book, Records, Guide, Sana) with rainbow edge sheen, press-and-hold magnifying lens, 3 surface styles, 4 themes (Light, Dark, Midnight, Pure OLED), 6 accent palettes, and a 6-stop reading font slider.
- Push-down pixelated Pull-to-Refresh with 10 animated medical buddies, 4 expressive shapes, and a live character picker across core tabs.
- Ask Sana warm bilingual clinic receptionist with multi-turn replies, quick prompts, capabilities overview, and helpful clinic guidance.
- Encrypted My Records vault with 3-point lookup, upcoming consultation countdown, 7-day follow-up tracker, Family Profiles, private doctor prep notes, and dedicated Security settings (Biometric Lock, Auto-Lock timeout, Privacy Screen).
- Live WHO, MoHFW / PIB, and ICMR / AIIMS Health Guide advisories with in-app reading and 6 offline bilingual guides, plus a 3D flippable Doctor Profile card detailing continuing medical education credentials.
- Structured release notes across App Updates and the full-screen lock-aware updater with section filters and expandable highlights.
- Bespoke animated icons across the app, procedural tactile sound engine, and automatic 15-minute background update checks.

### What's Fixed
- Restored Email Address and City fields during booking for complete confirmation emails and clinic record accuracy.
- Normalized appointment slot times so every booking displays a clean 12-hour AM/PM time across Records, Receipts, Calendar, and Alarm shortcuts.
- Scrolled Step 2 smoothly back to the top when advancing from Step 1, and replaced technical file picker messages with friendly bilingual alerts.
- Eliminated background text bleed-through inside the resting Liquid Glass navigation bar, top header, and frosted sheets across all themes.
- Refined headline wrapping, subtitle length, Step 2 summary alignment, and dark-mode timings contrast across Home, Book, and Records.
- Prevented pull-to-refresh characters from overlapping headings, removed technical labels from Ask Sana chat bubbles, and fixed 7-Day Follow-up fee labels on mode cards.
- Resolved startup freezes, lock/unlock black screens, duplicate startup network requests, and background disk-write stalls.
- Fixed scrolled Menu row taps on high-refresh devices, blocked ghost taps through frosted overlays to the header logo, and shortened the Home assurance badge so it never truncates.

### Improvements
- Overall stability and performance improvements: sharper memory-efficient image decoding, smooth 60 Hz and 120 Hz frame pacing, automatic 4-second idle animation pause for lower battery and heat on LTPO displays, and faster app startup.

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
