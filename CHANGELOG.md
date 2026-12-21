# PUNCH Changelog

All notable releases and improvements to **PUNCH** (Direct Google Drive Folder Downloader for Windows) are documented here.

Download the latest signed installer on [GitHub Releases](https://github.com/alvinmorteunoffcoder/punch/releases/latest) or [thepunch.in/download](https://thepunch.in/download).

---

## v1.0.13 (2026-12-21)
- **Workspace Locking**: Locks URL, destination folder, scan, and filter inputs cleanly while scanning, downloading, or paused so active queues stay consistent.
- **Pause/Resume & Concurrency Reliability**: Unified download engine strictly capped at maximum parallel worker slots across both batch and row-level actions, synchronized between top controls, bottom selection controls, and network-drop auto-pause.
- **Accurate Progress & Active Size**: Pre-allocated chunk tracking and live active-download totals across running and paused transfers.
- **Network Disconnect Protection**: Faster 15s scan stall detection, fresh scan reset on failures, and immediate Windows notifications for network loss or queue completion.
- **Refreshed Plans & Pricing UI**: Live startup pricing sync and automatic transition once a product key is activated.
- **Hardening**: Enforced single-instance launch, removed idle interval polling, and added Authenticode runtime integrity checks alongside Level 1 IL obfuscation.

---

## v1.0.12 (2026-12-18)
- Added one-time startup onboarding flow.
- Added **Inbox & Announcements** notification bell with live unread counts, clickable `https://` links, and read status tracking.
- Stability and startup performance refinements.

---

## v1.0.11 (2026-12-17)
- Cryptographically signed update policy verification (`ECDSA P-256` + `SHA-256` installer verification).
- Improved installer reliability, clean uninstall flow, and Windows shortcuts.
