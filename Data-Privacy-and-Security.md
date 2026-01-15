# Data, Privacy, And Security

## Encryption
- Atlas uses AES-256-GCM with PBKDF2 key derivation.
- Your password is never stored.
- The encryption key exists only in memory while the vault is unlocked.

## Vault Storage Location
- Production:
  - ~/Library/Application Support/com.antoinepirard.atlas/vault.db
- Development:
  - ~/Library/Application Support/com.antoinepirard.atlas-dev/vault.db

On first run, Atlas may migrate data from a legacy mymind directory if present.

## Keychain Usage
- OpenAI API keys are stored in macOS Keychain.
- Touch ID keys are stored in macOS Keychain.

## Auto-Lock Behavior
- Auto-lock clears the in-memory key after inactivity.
- Auto-lock is paused while the app is hidden so Quick Capture can save in the background.

## AI Data Use
If you enable AI features with an OpenAI API key, Atlas sends:
- Item content (text, images, or URLs) for tagging and summaries.
- Search queries for embeddings used in semantic search.

If AI calls fail, Atlas falls back to keyword search and basic defaults.
