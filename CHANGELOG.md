# Changelog

All notable changes to the Windows Profile Cleaner project will be documented in this file.

## [2.1.0] - 2026-12-30
### Added
- Junk Files tab covering temporary files, Recycle Bin, Windows update downloads, Delivery Optimization cache, and error reports.
- Arabic and English interface with a saved language setting.
- Built-in illustrated help window for each tab.
- Progress percentage and estimated time remaining, weighted by profile size.

### Changed
- Confirmation dialog now lists the account names, total size, and active filter, with "No" as the default.
- Completion summary now reports deleted and failed profile counts.

### Security
- Local and Administrators group accounts are excluded from the scan by SID.
- Junk cleanup skips links, files in use, and files from the last 24 hours (except the Delivery Optimization cache).

## [2.0.0] - 2026-09-7
### Added
- Graceful task cancellation using `threading.Event()` inside recursive file sweeps.
- Dynamic profile prefix discovery with "Batch & Older" automated grouping.
- Post-execution synchronization to refresh profile status automatically.

## [1.5.0] - 2026-09-5
### Added
- Real-time keystroke input validation (`validate="key"`) for integer and float fields.
- Multi-tier color-coded console logs (Green, Orange, Red) based on profile capacity.
- Pre- and post-operation storage audits via `shutil.disk_usage`.

## [1.0.0] - 2026-09-03
### Added
- Initial Tkinter desktop graphical user interface.
- Asynchronous worker threading to decouple storage I/O from the GUI main loop.
- Target quota cleanup automation.

## [0.1.0] - 2026-09-01
### Added
- Initial PowerShell CLI implementation using `Get-CimInstance Win32_UserProfile`.
- Clean deletion targeting account SIDs to prevent registry desynchronization.
