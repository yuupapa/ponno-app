# Ponno - Privacy Policy

Last updated: 2026-05-27

## Overview

Ponno is a clipboard history manager that runs entirely on your local machine. Your privacy is our top priority.

## Data Collection

**Ponno does not collect, transmit, or share any personal data.**

- All clipboard history is stored locally on your device
- Clipboard payloads are encrypted using Windows DPAPI (Data Protection API)
- No analytics, telemetry, or crash reporting is sent to any server
- No network connections are made by the application

## Local Data Storage

Ponno stores the following data locally on your device:

| Data | Location | Purpose |
|------|----------|---------|
| Clipboard history | `%LOCALAPPDATA%\Ponno\ponno.db` | SQLite database with encrypted payloads |
| Settings | `%APPDATA%\Ponno\settings.json` | User preferences (hotkeys, retention, etc.) |
| Image thumbnails | `%LOCALAPPDATA%\Ponno\thumbnails\` | Cached previews of copied images |
| Sync snapshots | `%LOCALAPPDATA%\Ponno\sync\` | Optional local-network sync (metadata only) |

## Security

- Clipboard payloads are encrypted at rest using Windows DPAPI, tied to your Windows user account
- Password manager apps (1Password, Bitwarden, KeePass, LastPass, Dashlane, Enpass) are excluded from capture by default
- You can add additional apps to the exclusion list in Settings
- Sync snapshots contain only truncated previews (40 characters max), not full clipboard content
- Sync snapshots are HMAC-signed to prevent tampering

## Data Retention

- History items are automatically cleaned up based on your retention settings (default: 30 days)
- Pinned items are preserved regardless of retention period
- You can delete individual items or clear all history at any time

## Sync Feature

The optional sync feature allows sharing clipboard metadata between your devices on the same local network:

- Only metadata (type, timestamp, truncated preview) is shared — not full clipboard content
- Sync files are stored in a local folder you designate
- No cloud services are involved
- Snapshots are cryptographically signed (HMAC-SHA256)

## Third-Party Services

Ponno does not integrate with any third-party services or APIs.

## Children's Privacy

Ponno does not knowingly collect any information from children under 13.

## Changes to This Policy

We may update this privacy policy from time to time. Changes will be noted in the application's release notes.

## Contact

If you have questions about this privacy policy, please open an issue on our GitHub repository.
