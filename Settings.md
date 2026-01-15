# Settings

Settings are organized into tabs: General, AI & Usage, Security, Cloud, and Access.

## General
- Storage Location: shows the current vault path. Browse to move the vault to a new folder.
- Image Storage Optimization: migrates legacy images to encrypted external files and generates thumbnails. Safe to run multiple times.
- Search Index: rebuilds embeddings for semantic search. Useful after imports.

## AI & Usage
- OpenAI API Key: stored locally in Keychain. The OPENAI_API_KEY environment variable overrides it.
- Usage Overview: shows 30-day usage, estimated cost, tokens, and request count.
- Monthly Budget: set a hard stop for AI usage and a warning threshold.
- Pricing Reference: shows embedded model pricing and links to OpenAI pricing.

## Security
- Auto-lock: choose a timeout or set to Never.
- Touch ID: available if your Mac supports it. The key is stored in macOS Keychain.

## Cloud (Backups)
- Enable Backup Storage: creates encrypted snapshots on a schedule while Atlas is open.
- Backup Folder: choose the location for snapshots.
- Backup now: run a manual backup immediately.
- Supported Providers: any provider that syncs a local folder (iCloud Drive, Dropbox, Google Drive, OneDrive).

Backups are stored under:
- Atlas Backups/YYYY-MM-DD_HH-MM-SS

## Access
- Accessibility Permission: required for Quick Capture to read selected text.
- Use Grant Access or Open Settings to manage permissions.
- Quick Capture shortcut is listed here for reference.

## Vault Controls (Sidebar)
- Click the vault name to rename it.
- New vault starts a fresh setup flow.
- Open vault lets you switch to an existing vault folder.
