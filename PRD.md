# Spot Cleaner - Product Requirements Document

> A retro-styled TUI PC maintenance tool for non-technical users
> *Made with love by Phillip*

---

## Overview

**Product Name:** Spot Cleaner
**Tagline:** A dalmatian-themed PC cleaning companion
**Target User:** Non-technical Windows user (specifically designed for Phillip's wife)
**Platform:** Windows (native `.exe`)
**Technology:** Rust with TUI framework

### The Vision

Spot Cleaner is a friendly, approachable PC maintenance tool wrapped in a nostalgic DOS-style interface with a Dracula color theme. It empowers users who aren't tech-savvy to keep their computer clean, updated, and running smoothly—without fear of breaking anything.

---

## User Experience Principles

1. **Simplicity First** - One dashboard, minimal options, no overwhelm
2. **Safety Always** - Confirmation prompts on every action, no access to sensitive directories
3. **Friendly Errors** - Users see encouragement, developers see details in logs
4. **Delightful Details** - Retro sounds, animated dalmatian mascot, personal touches

---

## Visual Design

### Theme: Dracula Color Palette

| Element           | Color                          |
|-------------------|--------------------------------|
| Background        | #282a36 (dark purple-grey)     |
| Foreground        | #f8f8f2 (soft white)           |
| Selection/Highlight | #44475a (muted purple)       |
| Accent - Cyan     | #8be9fd                        |
| Accent - Green    | #50fa7b                        |
| Accent - Orange   | #ffb86c                        |
| Accent - Pink     | #ff79c6                        |
| Accent - Purple   | #bd93f9                        |
| Accent - Red      | #ff5555                        |
| Accent - Yellow   | #f1fa8c                        |

### Typography

- Mixed case for readability
- Monospace font (terminal default)
- Clear hierarchy with size/color differentiation

### Mascot

- ASCII art dalmatian positioned in **top-right corner**
- Present on **all screens**
- **Animated wagging tail** that triggers periodically (every 3-5 seconds)

### UI Elements

- DOS-style popup dialogs for:
  - Confirmation prompts ("Are you sure?")
  - One-line command descriptions
  - Success/failure messages
  - File explorer prompts
- Box-drawing characters for borders and panels
- Loading bar for startup scan

---

## Application Flow

### Startup Sequence

1. Launch `spot_cleaner.exe`
2. Dashboard appears immediately
3. "Scanning computer..." message with animated loading bar
4. System information populates as data is gathered
5. Ready for user interaction

### Exit Behavior

- Immediate close, no confirmation prompt or goodbye message

---

## Dashboard Layout

Single-screen dashboard containing:

### System Information Panel

| Metric | Description |
|--------|-------------|
| Storage | Disk space used/free for all drives (C:, D:, etc.) |
| Memory | RAM usage (used/total) |
| CPU | Current CPU usage percentage |
| Uptime | Time since last system restart |
| Updates | Count of pending Windows/app updates |
| Recycle Bin | Current size of recycle bin |
| Temps | CPU and GPU temperatures |
| Network | Connection status and speed |
| Last Cleaned | Timestamp of last Spot Cleaner session |

### Command Menu

Navigable list of maintenance actions (see Commands section)

### Branding

- "Made with love by Phillip" in corner
- ASCII dalmatian mascot (top-right)

---

## Navigation

### Input Method

- **Arrow keys** (Up/Down) to highlight options
- **Enter** to select/execute
- No keyboard shortcuts or numbered menus (simplicity)

### Interaction Pattern

1. User highlights a command with arrow keys
2. One-line description popup appears explaining the command
3. User presses Enter
4. Confirmation popup: "Are you sure?" (Yes/No)
5. Action executes with loading indicator if needed
6. Success or failure popup displayed
7. Return to dashboard

---

## Commands

All commands require confirmation prompt before execution.

### Cleanup

| Command | Description |
|---------|-------------|
| Empty Recycle Bin | Permanently delete all items in the recycle bin |
| Clear Windows Temp Files | Remove temporary files from Windows temp folder |
| Clear Browser Cache | Clear cached data from Chrome, Firefox, and Edge |
| Clear Windows Update Cache | Remove old Windows Update files |
| Run Disk Cleanup | Launch Windows built-in Disk Cleanup utility |

### Updates

| Command | Description |
|---------|-------------|
| Update All Apps | Run `winget upgrade --all` to update installed applications |
| Check Windows Updates | Open Windows Update to check for system updates |

### Diagnostics

| Command | Description |
|---------|-------------|
| Check Disk Health | Run `chkdsk` to scan for disk errors |
| System File Check | Run `sfc /scannow` to verify system file integrity |
| DISM Health Check | Run DISM to check Windows image health |

### File Discovery

| Command | Description |
|---------|-------------|
| Find Large Files | Locate files over 250MB in size |
| Find Old Files | Locate files not opened in the last 3 months |
| Open Downloads | Open Downloads folder in File Explorer |
| Open Documents | Open Documents folder in File Explorer |
| Open Desktop | Open Desktop folder in File Explorer |

### System

| Command | Description |
|---------|-------------|
| Restart PC | Restart the computer |
| Shutdown PC | Shut down the computer |
| Open Task Manager | Launch Windows Task Manager |
| Flush DNS Cache | Clear the DNS resolver cache |

---

## File Discovery Specifications

### Scan Scope

- `C:\Users\` directory and subdirectories
- All additional drives (D:, E:, etc.)

### Excluded Directories (Safety)

Never scan or display:
- `C:\Windows\`
- `C:\Program Files\`
- `C:\Program Files (x86)\`
- `C:\ProgramData\`
- `C:\$Recycle.Bin\`
- Any `System32` directory
- Any hidden system directories
- `AppData\Local\Microsoft\`
- Other Windows system paths

### Thresholds

- **Large files:** > 250 MB
- **Old files:** Not opened in > 3 months (90 days)

### Action on Found Files

- **Open containing folder only** - user decides what to do
- No direct deletion from Spot Cleaner
- No moving files automatically

---

## Logging System

### What Gets Logged

- Every action taken (command name)
- Result of each action (success/failure)
- Detailed error messages (for developer troubleshooting)
- Timestamps for all entries

### What Does NOT Get Logged

- System stats at time of run

### Log File Location

```
[app_directory]/logs/
```

### Log File Naming

New log file per session:
```
spot_cleaner_YYYY-MM-DD_HH-MM-SS.txt
```

### Log Retention

- Automatically delete log files older than **7 days**
- Cleanup check runs on application startup

### Log Format Example

```
[2024-01-15 14:32:01] ACTION: Empty Recycle Bin
[2024-01-15 14:32:01] RESULT: Success - Freed 2.3 GB
[2024-01-15 14:32:15] ACTION: Clear Windows Temp Files
[2024-01-15 14:32:18] RESULT: Success - Removed 847 files
[2024-01-15 14:33:01] ACTION: Check Disk Health
[2024-01-15 14:33:01] RESULT: Failed - Access denied to volume
[2024-01-15 14:33:01] ERROR: [Detailed error for developer...]
```

---

## Error Handling

### User-Facing Messages

- Friendly, non-technical language
- "Oops, something went wrong!" style messaging
- No error codes or technical jargon displayed

### Developer Information

- Full error details written to log file
- Stack traces where applicable
- System state information for debugging

### Example User vs Log Message

**User sees:**
> "Oops! That didn't work. Don't worry, nothing was changed."

**Log contains:**
```
[ERROR] Failed to empty recycle bin
[ERROR] Code: 0x80070005
[ERROR] Message: Access is denied
[ERROR] User: StandardUser
[ERROR] Attempting elevated operation without admin rights
```

---

## Audio

### Sound Effects

- Retro beeps and boops (8-bit style)
- Sounds for:
  - Navigation (subtle click/beep when moving between options)
  - Selection (confirmation beep on Enter)
  - Success (pleasant chime)
  - Failure (gentle error tone)
  - Startup (boot sound)

### Implementation Note

- Sounds should be subtle and not startling
- Consider using system beep or embedded small audio files

---

## Technical Requirements

### Platform

- Windows 10/11
- Native `.exe` executable
- No installation required (portable)

### Rust Crates (Recommended)

| Crate | Purpose |
|-------|---------|
| `ratatui` | TUI framework |
| `crossterm` | Terminal manipulation |
| `sysinfo` | System information gathering |
| `tokio` | Async runtime |
| `chrono` | Date/time handling |
| `rodio` or `kira` | Audio playback |
| `windows` or `winapi` | Windows API access |
| `dirs` | User directory paths |

### Permissions

- Standard user permissions for most operations
- Some commands may require elevation (chkdsk, sfc)
- Handle elevation gracefully with clear messaging

---

## Distribution

### Delivery Method

- Single `.exe` file
- Place on desktop
- Double-click to run

### Updates

- Manual updates by developer (Phillip)
- No auto-update mechanism required

---

## Future Considerations

Space for future enhancements (not in initial scope):

- [ ] Easter eggs and hidden features
- [ ] Rotating dalmatian facts
- [ ] Seasonal themes (holiday dalmatian?)
- [ ] Scheduled cleaning reminders
- [ ] Statistics/history dashboard (total space freed over time)
- [ ] Custom sound pack options
- [ ] More ASCII art animations
- [ ] Gamification (cleaning streaks, achievements)
- [ ] Dark/light theme toggle
- [ ] Multiple language support

---

## Success Metrics

The project is successful when:

1. Wife can launch and use Spot Cleaner without asking for help
2. Common PC maintenance tasks are completed regularly
3. No accidental deletions or system damage occur
4. She actually enjoys using it (the dalmatian helps!)

---

## Appendix A: ASCII Dalmatian Concept

```
    / \__
   (    @\___
   /         O
  /   (_____/
 /_____/   U
```

*Tail wag animation: alternate between tail positions*

---

## Appendix B: Sample Dashboard Mockup

```
+------------------------------------------------------------------+
|  SPOT CLEANER                                    [Dalmatian]     |
|  ~~~~~~~~~~~~~~                                   / \__          |
|                                                  (    @\___      |
|  +-- SYSTEM INFO ------+  +-- COMMANDS --------+ /         O    |
|  | CPU:      23%       |  | > Empty Recycle Bin| /   (_____/    |
|  | Memory:   8.2/16 GB |  |   Clear Temp Files |/_____/   U     |
|  | Disk C:   234/500GB |  |   Update All Apps  |                |
|  | Disk D:   1.2/2 TB  |  |   Find Large Files |                |
|  | Temp:     45C / 52C |  |   Check Disk Health|                |
|  | Uptime:   3d 4h 12m |  |   Restart PC       |                |
|  | Network:  Connected |  |   ...              |                |
|  | Recycle:  1.2 GB    |  +--------------------+                |
|  | Updates:  3 pending |                                        |
|  | Last Run: Yesterday |  +-- DESCRIPTION -----+                |
|  +---------------------+  | Permanently delete |                |
|                           | all recycle bin    |                |
|                           | items              |                |
|                           +--------------------+                |
|                                                                  |
|  [Arrow Keys] Navigate  [Enter] Select    Made with love by Phillip |
+------------------------------------------------------------------+
```

---

*Document Version: 1.0*
*Created: For the best wife and her dalmatian-loving heart*
