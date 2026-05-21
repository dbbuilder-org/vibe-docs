# Windows Setup Guide

> Part of [vibe-docs](README.md)

## Prerequisites

- Windows 10 (21H2+) or Windows 11
- A Google account
- PowerShell 5.1+ (built-in) or PowerShell 7+
- [winget](https://learn.microsoft.com/en-us/windows/package-manager/winget/) (built-in on Windows 11; available via Microsoft Store on Windows 10)

---

## Option A: Google Drive for Desktop (Recommended)

### 1. Install

```powershell
winget install Google.GoogleDrive
```

Or download directly: https://www.google.com/drive/download/

### 2. Sign In and Configure

1. Open **Google Drive for Desktop** from the Start menu
2. Sign in with your Google account
3. Open **Preferences** (system tray icon → gear → Preferences)
4. Go to the **Google Drive** tab
5. Select **Mirror files**
   - ⚠️ Do NOT use "Stream files" — that creates stubs, not real files your editor can write to

After setup, Drive creates a virtual drive letter (typically `G:\`) plus a real mirrored folder. The mirrored files live at:

```
C:\Users\[YourName]\Google Drive\My Drive\
```

### 3. Add Your Project Folders

Go to **Preferences → My PC tab → Add folder**:

| Local path | Drive destination |
|---|---|
| `C:\dev2\clients\U-Rent\docs` | `My Drive\Projects\U-Rent` |
| `C:\dev2\UpApply\docs` | `My Drive\Projects\UpApply` |
| `C:\dev2\FaithVision\docs` | `My Drive\Projects\FaithVision` |

> Adjust the local paths to match your actual Windows dev directory. If you're using WSL, see the WSL section below.

### 4. Verify Sync

Save a test `.md` file in one of the local folders, then check Google Drive in your browser. It should appear within seconds.

### 5. Add a .gdriveignore

In each synced folder, create a `.gdriveignore` file (no extension). In PowerShell:

```powershell
@"
node_modules/
.git/
dist/
build/
.next/
__pycache__/
*.log
.env
.env.*
"@ | Out-File -FilePath "C:\dev2\clients\U-Rent\docs\.gdriveignore" -Encoding UTF8
```

Drive for Desktop respects `.gdriveignore` on Windows the same as macOS.

---

## Option B: rclone (Scripted / Automated)

Use rclone when you need sync as part of a script or scheduled task.

### Install and Authorize

```powershell
winget install Rclone.Rclone

# Authorize against Google Drive
rclone config
# Choose "Google Drive" as the remote type, name it "gdrive"
```

### Sync Commands

```powershell
# One-way: push local → Drive
rclone sync "C:\dev2\clients\U-Rent\docs" gdrive:Projects/U-Rent --include "*.md"

# Bidirectional
rclone bisync "C:\dev2\clients\U-Rent\docs" gdrive:Projects/U-Rent --include "*.md"

# Dry run first to verify what will change
rclone bisync "C:\dev2\clients\U-Rent\docs" gdrive:Projects/U-Rent --include "*.md" --dry-run
```

### Automate with Task Scheduler

Run this PowerShell script to register a scheduled task that syncs every 5 minutes:

```powershell
$action = New-ScheduledTaskAction `
    -Execute "rclone" `
    -Argument 'bisync "C:\dev2\clients\U-Rent\docs" gdrive:Projects/U-Rent --include "*.md"'

$trigger = New-ScheduledTaskTrigger -RepetitionInterval (New-TimeSpan -Minutes 5) -Once -At (Get-Date)

$settings = New-ScheduledTaskSettingsSet -ExecutionTimeLimit (New-TimeSpan -Minutes 2)

Register-ScheduledTask `
    -TaskName "vibe-docs-sync-urent" `
    -Action $action `
    -Trigger $trigger `
    -Settings $settings `
    -Description "Sync U-Rent docs to Google Drive"
```

Duplicate and adjust for each additional project.

To verify it's registered:

```powershell
Get-ScheduledTask -TaskName "vibe-docs-sync-urent"
```

To remove it:

```powershell
Unregister-ScheduledTask -TaskName "vibe-docs-sync-urent" -Confirm:$false
```

---

## WSL (Windows Subsystem for Linux) Users

If your dev files live inside WSL (e.g., `~/dev2/` in Ubuntu), you have two clean options:

### Option 1: Sync from Windows side via UNC path

rclone on Windows can reach WSL filesystems via `\\wsl$\`:

```powershell
rclone bisync "\\wsl$\Ubuntu\home\[user]\dev2\clients\U-Rent\docs" gdrive:Projects/U-Rent --include "*.md"
```

### Option 2: Run rclone inside WSL

Install rclone inside WSL and run the OAuth flow there. The config file lives at `~/.config/rclone/rclone.conf` inside the WSL environment.

```bash
# Inside WSL
sudo apt install rclone
rclone config
rclone bisync ~/dev2/clients/U-Rent/docs gdrive:Projects/U-Rent --include "*.md"
```

Automate with a WSL cron job:

```bash
crontab -e
# Add:
*/5 * * * * rclone bisync ~/dev2/clients/U-Rent/docs gdrive:Projects/U-Rent --include "*.md" >> /tmp/vibe-docs.log 2>&1
```

> Note: WSL cron only runs while WSL is active. For always-on sync on Windows, use Google Drive for Desktop (Option A) instead.

---

## Getting the Shareable URL

1. Go to [drive.google.com](https://drive.google.com)
2. Navigate to `My Drive → Projects → [ProjectName]`
3. Right-click the folder → **Share**
4. Under "General access" → **Anyone with the link** → **Viewer**
5. Click **Copy link**

The URL format: `https://drive.google.com/drive/folders/[FOLDER-ID]`

The folder ID never changes. Paste this URL into [README.md](README.md) under "Project Drive URLs."

---

## Common Windows Gotchas

| Issue | Fix |
|---|---|
| Drive letter `G:\` conflicts with existing drive | Change it in Drive for Desktop Preferences → Google Drive tab → Drive letter |
| Antivirus blocking rclone OAuth | Add rclone to antivirus exclusions temporarily during `rclone config` |
| Long path errors on sync | Enable long paths: `HKLM\SYSTEM\CurrentControlSet\Control\FileSystem\LongPathsEnabled = 1` |
| `.gdriveignore` not recognized | Ensure the file has no extension (Windows sometimes hides `.txt`). Check in PowerShell: `Get-ChildItem -Force` |
| Task Scheduler task not running | Open Task Scheduler UI, find the task, right-click → Run to test manually |
