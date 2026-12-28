# Privacy Policy — Chyme Music

**Last updated:** December 28, 2026

Chyme Music is a desktop music player built for Windows 11. Your privacy is important to us.

## 1. Data Stored Locally
All your preferences, liked songs, playlists, local folder paths, search history, and listening stats are stored locally on your device at:

`%APPDATA%\ChymeMusic\data.json`

## 2. Optional Google Drive Sync
If you choose to sign in with Google, Chyme Music requests only the following scopes:
- `https://www.googleapis.com/auth/drive.appdata` — access solely to Chyme Music's hidden private app folder (`appDataFolder`) in **your own Google Drive** to store and restore `chyme_sync.json`. Chyme Music **cannot** read, edit, or delete any other files in your Drive.
- `email` / `openid` — used only to display which Google account is currently connected inside the app.

Your refresh token is encrypted locally on your PC using Windows DPAPI (`%APPDATA%\ChymeMusic\auth.dat`). You can sign out and disconnect Google Sync at any time from **Account & Stats → Synced → Sign Out**.

## 3. Data Collection & Sharing
Chyme Music:
- Does **not** collect telemetry, analytics, or advertising identifiers.
- Does **not** operate any central server storing your personal data or playlists.
- Does **not** sell or share your information with any third party.

## 4. Contact
For privacy questions or support, please reach out at **mayurhedaoo65@gmail.com** or open an issue on [GitHub](https://github.com/neel0012-r/ChymeMusic).
