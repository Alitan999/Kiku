## v1.0.2

### Highlights
- **Privacy & Telemetry Removal**:
  - Completely removed all anonymous usage statistics and telemetry endpoints from the desktop app, `kiku-cli`, MCP server, and **Settings › Network & Privacy**.
  - Removed Chinese text from the macOS `NSDocumentsFolderUsageDescription` permission prompt.
- **Cloud Sync & Storage Upgrades**:
  - Updated Cloudflare Worker and client storage quota from **2 GB** to **5 GB** to match Cloudflare D1's Free Tier.
  - Restored **Manage Storage** with a color-coded **Storage by file format** bar (Notes/Docs, PDF, Word/Text, Images & Media, Trash, Version History) and per-folder **Restore** + **Delete Permanently…** controls.
  - Replaced **Sync All Folders** with **Restore** (restores soft-deleted cloud libraries, downloads cloud-only folders, and syncs local folders while skipping matching files) and added a top-right **Refresh** icon button.
  - Fixed cloud folder discovery when a previously linked folder is closed locally, added green **✓** sync indicators on synced folders and cloud files, and displayed local note/asset/Trash counts per folder.
  - Updated **Settings › Sync** and `README.md` with clear instructions for both first-time 1-click deploys and already-deployed Workers.
- **In-App Updater & About Page**:
  - Added a dedicated two-line update download progress bar (`XX% · X.X MB / Y.Y MB`) in **Settings › About**.
  - Enabled silent background update checking and downloading on launch and window focus when connected to the network.
  - Replaced **Getting started** in **Settings › About** with a **Buy Me a Coffee** (`buymeacoffee.com/iad1tya`) link below **Project page**.

## v1.0.1

### Highlights
- **Free Cloudflare D1 Sync & `SYNC_TOKEN` Auth**:
  - Removed the R2 subscription and Google OAuth Client ID requirements from the self-hosted `cloud/` Worker by storing blobs in D1 and authenticating with a simple `SYNC_TOKEN` secret.
  - Added automatic D1 schema migration on Worker startup so 1-click **Deploy to Cloudflare** works with zero manual CLI steps.
  - Added **Sync Token** and scheme-less **Custom Sync Server URL** normalization in **Settings › Sync**.
- **UI & Stability Improvements**:
  - Redesigned **Settings › Trash** to match the centered Settings layout.
  - Styled **Settings › Agent** skill and CLI commands inside bordered code boxes.
  - Fixed repeated macOS Keychain prompts when access is denied, skipped `guides/` fallback on startup, and removed the sidebar changelog card.

## v1.0.0

### Highlights
- **Simplified Settings & Sync**:
  - Defaulted interface language to English and simplified **Settings › General**.
  - Streamlined **Settings › Agent** to focus on the `kiku` skill and `kiku-cli`.
  - Redesigned **Settings › Sync** around **Bring-Your-Own Cloudflare Worker** with a **Custom Sync Server URL** preference and a one-click **Deploy to Cloudflare** guide.
- **Open-Source Documentation**:
  - Added `README.md`, `LICENSE`, `CONTRIBUTING.md`, `CODE_OF_CONDUCT.md`, `SECURITY.md`, `CHANGELOG.md`, and GitHub issue/PR templates.
