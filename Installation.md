# Installation

## Release Build (Recommended)
1. Download the latest DMG from GitHub Releases.
2. Drag Atlas to Applications.
3. Launch Atlas.

## Build From Source
### Prerequisites
- Rust (latest stable)
- Node.js 18+
- pnpm
- Xcode Command Line Tools (xcode-select --install)

### Steps
1. Install dependencies:
   - pnpm install
2. Run in development:
   - pnpm tauri dev
3. Build a production DMG:
   - pnpm tauri build

The production build is output to:
- src-tauri/target/release/bundle/

Notes:
- Use pnpm (not npm or yarn).
- Atlas is macOS-only.
