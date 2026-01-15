# Quick Capture

Quick Capture lets you save content from any app with a global shortcut.

## Shortcut
- Cmd+Shift+S

## Requirements
- The vault must be unlocked.
- Accessibility permission is required to read selected text.

Grant permission in Settings > Access or via System Settings > Privacy & Security > Accessibility.

## What Gets Captured
Atlas attempts to capture:
- Frontmost app name
- Current page URL (for supported browsers)
- Page title (for supported browsers)
- Selected text
- HTML for selected text when available

If selected text is captured from a browser, Atlas uses Cmd+C to read HTML from the clipboard. This can update your clipboard content.

## Save Behavior
- URL only: saves a link.
- Text only: saves a note.
- URL + text: saves both a link and a note. The note includes the source URL.

Quick Capture runs silently in the background. The menu bar tray icon shows a Saving/Saved/Failed status.

## Supported Browsers
- Safari
- Google Chrome
- Arc
- Brave Browser
- Microsoft Edge
- Chromium
- Opera
- Vivaldi
- Dia / Dia Browser

## Troubleshooting
- If nothing is saved, make sure you have selected text or a page URL is available.
- If text is missing, grant Accessibility permission and try again.
- If the vault is locked, Quick Capture will fail.
