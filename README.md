[![Download Demo](https://img.shields.io/badge/Download-v2.1_Evaluation_EXE-blue?style=for-the-badge&logo=windows)](https://github.com/DEV-OMAR2006/Profiles-Cleaner-WIN/releases/latest)
# Windows Profile Cleaner

A lightweight desktop utility designed to manage and clean cached user profiles and junk files on shared computers, freeing drive space without damaging the Windows registry.

---

## Background & Problem

In shared workstation environments, multiple users sign in to the same machine over time. Each sign-in generates a local profile under `C:\Users`. Over time, this leads to:

- Storage exhaustion on the system drive (`C:`).
- Blocked system updates and degraded overall performance.

### Limitations of Manual Deletion
- **Time consuming:** Manually checking and removing each user directory requires significant manual effort.
- **Registry desynchronization:** Deleting profile folders directly from the filesystem leaves orphaned references in `HKLM:\SOFTWARE\Microsoft\Windows NT\CurrentVersion\ProfileList`. This causes Windows to load subsequent sessions with temporary profiles (`TEMP`).

This project began as a PowerShell command-line script to address the registry desynchronization issue, and later evolved into a multi-threaded Python desktop application.

---

## Version History & Devlog

### Phase 1: Command-Line Automation (v0.1)

The initial implementation focused on removing profiles cleanly using Windows Management Instrumentation (WMI/CIM) through PowerShell. By referencing profile Security Identifiers (SIDs), the system removes directory data alongside the corresponding registry subkeys.

```powershell
Get-CimInstance Win32_UserProfile | Where-Object { -not $_.Special } | Remove-CimInstance
```

## Key Takeaways:

- Prevented temporary profile initialization errors.
- Automatically preserved default Windows system accounts using `-not $_.Special.`
- Required administrative command-line execution, which posed operational risks for general team use.

## Phase 2: Graphical Interface & Background Processing (v1.0)

To improve accessibility across the team, the cleanup logic was encapsulated in a Tkinter-based desktop interface.

Architecture & Concurrency:
Executing directory size calculations and `PowerShell` subprocesses on the main application thread caused the interface to become unresponsive. Background worker threads were implemented to preserve UI responsiveness:

```Python
def on_scan_clicked(self):
    threading.Thread(target=self.run_scan_thread, daemon=True).start()
```

A target quota mechanism was introduced to calculate target free space requirements, sort identified profiles by size descending, and remove only the profiles needed to satisfy the quota.

### Phase 3: Input Validation & Activity Logging (v1.5)
This update introduced stricter client-side validation and improved logging functionality.

Key Improvements:
- Keystroke validation: Prevented malformed user inputs on numeric criteria fields prior to execution:

```Python
def validate_float(self, user_input):
    if user_input == "" or user_input.count(".") <= 1:
        return user_input.replace(".", "", 1).isdigit() or user_input == ""
    return False
```
- Severity-tagged logging: Categorized storage impact visually within the log console (standard, moderate, and high capacity profiles).

- Drive audits: Implemented pre- and post-operation storage audits via `shutil.disk_usage`.

### Phase 4: Event-Driven Interruption & Dynamic Batch Filters (v2.0)
Version 2.0 refactored the operational loop to provide runtime control and automated profile discovery.

Key Additions:
- Controlled cancellation: Integrated `threading.Event()` into the recursive filesystem inspection routine to support safe, non-blocking cancellations:

```Python
for root_dir, dirs, files in os.walk(folder):
    if stop_event and stop_event.is_set():
        break
```
- Dynamic identifier grouping: Automatically inspects present user accounts and generates contextual filters (e.g., matching prefixes and older records).

- Post-execution synchronization: Refreshes profile tables automatically after task completion to mirror active disk state.

### Phase 5: Junk Cleanup, Account Protection & Bilingual Interface (v2.1)
Version 2.1 extends the tool beyond profiles to general disk cleanup, and tightens the rules on what can never be deleted.

Key Additions:
- Junk Files tab: Measures and cleans temporary files, the Recycle Bin, downloaded Windows updates, the Delivery Optimization cache, and error reports for all users.

- Account protection: Local accounts and members of the Administrators group are excluded at the scan stage by SID. If the protected accounts cannot be read, the scan stops and nothing is listed:

```powershell
Get-CimInstance Win32_UserProfile |
    Where-Object { -not $_.Special -and $skip -notcontains $_.SID }
```
- Safe file sweeps: Skips files in use and files from the last 24 hours (except the Delivery Optimization cache), and never follows links, so a redirected folder cannot lead the cleanup into a system directory.

- Clear confirmation: Shows the number of profiles, total size, active filter, and account names before any deletion, with "No" as the default answer.

- Live progress: Displays the percentage, current item, and estimated time remaining, weighted by profile size.

- Arabic / English interface: Switches language instantly from Settings and remembers the choice.

- Built-in help: Opens an illustrated guide inside the program with numbered buttons for each tab.

Technical Specifications
- User Interface: Python 3 (Tkinter / TTK)

- System Interface: PowerShell CIM instances `(Win32_UserProfile)`, Windows Registry `(winreg)`

- Concurrency: Python threading `(Thread, Event)`

- Filesystem Operations: `os.walk, os.scandir, shutil.disk_usage, subprocess`

## Features & Demonstrations

### 1. Profile Discovery & Scan
Scans the system using Windows CIM instances to identify user profiles and calculates folder footprints asynchronously without freezing the interface.

![Scan Demo](demo/Scan.gif)

---

### 2. Capacity & Threshold Filtering
Filters detected user profiles based on size limits (e.g., `>= 0.5 GB` or `>= 1.0 GB`) to focus on high-impact accounts.

![Min Size Filter Demo](demo/MinSize.gif)

---

### 3. Target Quota Cleanup
Purges profiles sorted descending by size until the designated free storage target is recovered.

![Target Quota Demo](demo/Target.gif)

---

### 4. Non-Blocking Graceful Stop
Uses thread signaling (`threading.Event`) to safely halt active operations at any point without data or registry corruption.

![Stop Demo](demo/Stop.gif)

---

### 5. Selective Profile Removal
Allows administrators to manually highlight specific accounts from the table and confirm targeted deletion.

![Selected Delete Demo](demo/Selected.gif)

---

### 6. Junk Files Cleanup
Calculates how much space each junk category is using, then cleans only the checked ones.

![Junk Files Demo](demo/Junk.gif)

---

### 7. Arabic & English Interface
Switches the whole interface between English and Arabic from the Settings window without restarting.

![Language Demo](demo/Language.gif)

---

### 8. Built-in Help
Explains each tab with annotated pictures and a numbered legend, in both languages.

![Help Demo](demo/Help.gif)


Author
Omar Alzamel

Technical Support & Systems Automation

*Original idea, design, and development (v0.1 – v2.0) by Omar Alzamel. Version 2.1 was developed with AI assistance (Claude).*
