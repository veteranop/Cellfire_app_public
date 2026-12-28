# Changelog — Cellfire Android App

All notable changes to the Cellfire app are listed here, newest first.

---

## v1.0.1.43 — 2026-12-27
- Occasional CellFire news can now appear on the home screen. Dismiss a message and it will not come back.


## v1.0.1.42 — 2026-12-27
- Home screen invites you to help test CellFire on Google Play. Join the test for 14 days in a row and get full access to all CellFire software for life. Tap No thanks and it will not come back.


## v1.0.1.41 — 2026-12-27
- Fixed: the scan notification now shows in the notification shade on Android 13 and newer. The app asks for notification permission the next time you open the scan screen; scanning works either way.
- Fixed: the notification no longer comes back after a scan is stopped.


## v1.0.1.40 — 2026-12-23
- What's New in the app now lists 1.0.1.35 through 1.0.1.39: the Start Scan crash fix, Android 15 target, Export All reading the database, the full recorded trace export (real signal columns, registered flag, blank instead of zero), and timing advance (TA + Distance_m on first hearing of a cell).


## v1.0.1.39 — 2026-12-23
- Timing Advance is now logged the first time a cell is heard (or when the reported TA itself changes) and exported as TA + Distance_m (metres to the tower) on that reading's CSV row. A cell heard again on a later drive logs its own TA at that drive's position, so the same cell accumulates (position, distance) pairs across drives for triangulation. LTE only — Android does not expose 5G NR timing advance.


## v1.0.1.38 — 2026-12-23
- Export All now carries the full data: the recorded drive-test readings (one row per poll — timestamp, position, carrier, band, PCI, channel, RSRP, SNR, RSRQ, TAC, registered flag) when a recording exists, or the discovered-PCI summary with persisted signal values when none does. Signal columns no longer come out blank after the app restarts, Registered reports the real serving cell, unknown readings stay blank instead of 0, and readings with no GPS fix no longer write 0,0 coordinates.


## v1.0.1.37 — 2026-12-17
- Fix: Export All and per-carrier CSV now export every discovered PCI from the on-device database instead of the live scan buffer, which produced a header-only file whenever scanning was idle.


## v1.0.1.36 — 2026-11-24
- targetSdk/compileSdk 36 + AGP 8.9.1 (Google Play API-36 requirement). No functional changes. Verified on Android 16 emulator: launch, rotate, tablet resize — no crashes; layout identical to 1.0.1.35.


## v1.0.1.35 — 2026-11-01
- Fix (crash): Start Scan no longer kills the app. The scan screen's cell list was a LazyColumn nested inside a vertically scrolling Column, which threw IllegalStateException the moment the screen opened in 1.0.1.34. Header, controls and the cell grid now live in one LazyColumn, so the screen still scrolls on short and landscape viewports.


## v1.0.1.24 — 2026-10-31
- **New:** Early Access — every feature is free. No subscription, no credit card, no trial timer
- **New:** Account screen shows Early Access status instead of an upgrade prompt
- **Fix:** Removed the "Upgrade Plan" button

## v1.0.1.23 — 2026-06-22
- Fix: CSV export now reads from the persistent PCI database instead of the live scan buffer. Exports work correctly whether or not scanning is currently active.


## v1.0.1.22 — 2026-05-18
- **Fix:** Account screen now shows real subscription expiry date instead of JWT token expiry
- **Fix:** Email verification no longer resets expiry to trial date for paid/enterprise accounts

## v1.0.1.21 — 2026-05-18
- **New:** Email verification for new signups — verification link sent on registration; login rejects unverified accounts with a clear message and resend option
- **New:** Enterprise multi-device support — up to 5 registered devices per enterprise account

## v1.0.1.20 — 2026-05-18
- **Fix:** Subscription status now cached locally — no longer shows "Inactive" due to network hiccups or token expiry between refreshes
- **Fix:** App no longer logs users out after OS updates that reset the Android keystore

## v1.0.1.19 — 2026-05-18
- **New:** PCI+RSRP inference — unknown neighbor cells automatically inherit the carrier of a registered serving cell when they share the same PCI and signal strength matches within 5 dB; resolves same-tower multi-band unknowns without any database lookup
- Inferred cells display with a yellow dot and contribute to the crowd-source database

## v1.0.1.18 — 2026-05-12
- 5G NR cell detail now includes a Timing Advance field (ready and waiting — Android does not yet expose NR TA in the public API)

## v1.0.1.17 — 2026-05-12
- **New:** Manual carrier edits now carry the highest confidence score and submit directly to the crowd-source database
- Frequency calculator fully rewritten against 3GPP TS 36.101 — corrects Band 4 uplink; adds B17, B25, B26, B29, B30, B48
- Carrier EARFCN map updated from current FCC license data
- **Fix:** Battery drain when app is closed — GPS and service now halt completely on swipe-away

## v1.0.1.16 — 2026-05-12
- **Fix:** Foreground service now reliably stops when the app is closed — GPS no longer runs silently in the background after a swipe-away

## v1.0.1.15 — 2026-05-11
- **Fix:** 5G NR registered cell now shows "N/A — not reported by modem" in the TA field instead of hiding it entirely

## v1.0.1.14 — 2026-05-11
- **Fix:** Exclusive-band cells (n71, B13, B14, etc.) now display the correct green confidence dot
- TA row always visible on the serving cell detail card — shows modem availability status when value is unavailable

## v1.0.1.13 — 2026-05-11
- **New:** Timing Advance capture — estimated distance to tower displayed on the serving cell detail card
- TA values included in crowd-sourced observations for future tower trilateration
- **New:** "What's New" changelog screen added to Settings

## v1.0.1.12 — 2026-05-11
- **Fix:** Registered serving cell always displays the dark-green verified confidence dot

## v1.0.1.11 — 2026-05-11
- App name graphic updated to transparent PNG (removed white background artifact)

## v1.0.1.10 — 2026-05-11
- New launcher icon, splash background, and app name graphic — updated branding

## v1.0.1.8 / v1.0.1.9 — 2026-04-05
- **New:** Persistent login — session survives app restarts without re-entering credentials
- Consolidated "Upgrade Cell DB" into a single button; fixed button clipping on smaller screens

## v1.0.1.4 — 2026-03-26
- **Security:** Crowd-source writes to Firebase now require a valid anonymous auth token — locks down the Realtime Database against unauthorized writes

## v1.0.1.3 — 2026-03-26
- Scan rate tuning and background stability improvements
- Signal collection reliability fixes

## v1.0.1.6 — 2026-03-22 *(Initial stable release)*
- Real-time LTE and 5G NR cell scanning — all visible towers, not just the serving cell
- All-carrier neighbor cell display with accurate band, RSRP, RSRQ, SINR, PCI, TAC
- Exclusive band resolution (B13 → Verizon, B71/B41 → T-Mobile, B14 → FirstNet) — instant, no lookup
- Crowd-sourced tile database downloaded and cached on-device for offline carrier identification
- Confidence scoring per tower (0–100) based on source quality and observation count
- Drive test mode with GPS tagging and CSV export
- PCI discovery tracker
- Signal rules fetched live from cellfire.io
- About screen with signal reference guide
