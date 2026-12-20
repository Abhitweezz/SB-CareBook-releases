# SB Care Book Release Notes

## v0.2.1-beta (Build 3)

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

Overall stability and performance improvements.

## v0.2.0-beta (Build 2)

### What's New
- Live online appointment booking connected directly to clinic schedule, follow-up verification, and referral validation.
- Real lab report attachments, UPI QR payment flow with screenshot upload, and dedicated Appointment Receipt screen.
- Bundled Playfair Display, Plus Jakarta Sans, and Noto Sans Devanagari fonts with adaptive launcher icon and Dark/OLED logo disc fix.
- Orion-style Bento Menu, Care Privilege flow, empty-first encrypted Records vault, and in-app OTA updater.

### What's Fixed
- Improved Hindi Devanagari line spacing and mandatory Privacy Policy & Terms consent validation.

Overall stability and performance improvements.
