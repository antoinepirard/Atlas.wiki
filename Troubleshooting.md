# Troubleshooting

## Quick Capture Did Not Save Anything
- Make sure the vault is unlocked.
- Confirm Accessibility permission is granted.
- Ensure there is selected text or a browser URL available.
- Try again in a supported browser.

## Quick Capture Saved Only A Link Or Only A Note
- Atlas saves only what it can capture. If selected text is empty, only the URL is saved.
- If no URL is available, only a note is saved.

## AI Tagging Or Semantic Search Not Working
- Add a valid OpenAI API key in Settings > AI & Usage.
- Check your monthly budget settings. AI is paused if the budget is exceeded.
- If embeddings fail, Atlas will use keyword text search instead.

## Search Results Look Wrong
- Clear filters and try a plain keyword.
- Remove type filters if you want all results.
- Rebuild the search index in Settings > General.

## Images Are Missing Or Slow To Load
- Run Image Storage Optimization in Settings > General.
- For external images, open the preview to load the full image.

## Updates Are Not Appearing
- Use Atlas > Check for Updates... to force a manual check.
- If an update is downloaded, restart Atlas to apply it.

## Touch ID Is Not Available
- Confirm your Mac supports Touch ID.
- Enable Touch ID in Settings > Security.
