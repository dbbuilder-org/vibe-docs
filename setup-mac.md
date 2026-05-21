# macOS Setup Guide

> Part of [vibe-docs](README.md)

## Prerequisites

- macOS 12 Monterey or later
- A Google account
- [Homebrew](https://brew.sh) (optional, for rclone)

---

## Option A: Google Drive for Desktop (Recommended)

### 1. Install

Download from Google or via Homebrew Cask:

```bash
brew install --cask google-drive
```

Or download directly: https://www.google.com/drive/download/

### 2. Sign In and Configure

1. Open **Google Drive for Desktop** from Applications
2. Sign in with your Google account
3. Open **Preferences** (menu bar icon → gear → Preferences)
4. Go to the **Google Drive** tab
5. Select **Mirror files** — this downloads actual files to disk
   - ⚠️ Do NOT use "Stream files" — that creates stubs, not real files your editor can write to

### 3. Add Your Project Folders

Go to **Preferences → My MacBook tab → Add folder**:

| Local path | Drive destination |
|---|---|
| `/Users/[you]/dev2/clients/U-Rent/docs` | `My Drive/Projects/U-Rent` |
| `/Users/[you]/dev2/UpApply/docs` | `My Drive/Projects/UpApply` |
| `/Users/[you]/dev2/FaithVision/docs` | `My Drive/Projects/FaithVision` |

Click **Save** after each folder.

### 4. Verify Sync

Save a test `.md` file in one of the local folders, then check Google Drive in your browser. It should appear within seconds.

### 5. Add a .gdriveignore

In each synced folder, create a `.gdriveignore` to block noise:

```
node_modules/
.git/
dist/
build/
.next/
__pycache__/
*.log
.env
.env.*
```

---

## Option B: rclone (Scripted / Automated)

Use rclone when you need sync as part of a script, CI job, or scheduled task.

### Install and Authorize

```bash
brew install rclone
rclone config
# Follow the OAuth prompts — choose "Google Drive" as the remote type
# Name your remote "gdrive" (used in commands below)
```

### Sync Commands

```bash
# One-way: push local → Drive
rclone sync ~/dev2/clients/U-Rent/docs gdrive:Projects/U-Rent --include "*.md"

# Bidirectional
rclone bisync ~/dev2/clients/U-Rent/docs gdrive:Projects/U-Rent --include "*.md"

# Dry run first to verify what will change
rclone bisync ~/dev2/clients/U-Rent/docs gdrive:Projects/U-Rent --include "*.md" --dry-run
```

### Automate with launchd

Create a plist to run bisync every 5 minutes:

```bash
cat > ~/Library/LaunchAgents/org.vibe-docs.sync-urent.plist << 'EOF'
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
    <key>Label</key>
    <string>org.vibe-docs.sync-urent</string>
    <key>ProgramArguments</key>
    <array>
        <string>/usr/local/bin/rclone</string>
        <string>bisync</string>
        <string>/Users/admin/dev2/clients/U-Rent/docs</string>
        <string>gdrive:Projects/U-Rent</string>
        <string>--include</string>
        <string>*.md</string>
    </array>
    <key>StartInterval</key>
    <integer>300</integer>
    <key>RunAtLoad</key>
    <true/>
    <key>StandardOutPath</key>
    <string>/tmp/vibe-docs-urent.log</string>
    <key>StandardErrorPath</key>
    <string>/tmp/vibe-docs-urent-err.log</string>
</dict>
</plist>
EOF

launchctl load ~/Library/LaunchAgents/org.vibe-docs.sync-urent.plist
```

Duplicate the plist for each additional project, changing the label, paths, and Drive destination.

---

## Getting the Shareable URL

1. Go to [drive.google.com](https://drive.google.com)
2. Navigate to `My Drive → Projects → [ProjectName]`
3. Right-click the folder → **Share**
4. Under "General access" → **Anyone with the link** → **Viewer**
5. Click **Copy link**

The URL format: `https://drive.google.com/drive/folders/[FOLDER-ID]`

The folder ID never changes. Paste this URL into [README.md](README.md) under "Project Drive URLs."
