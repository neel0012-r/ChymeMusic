<div align="center">

<br />

<img src="assets/chyme-logo.png" alt="Chyme Music" width="82" />

# Chyme Music

**Pure, fast, and crafted for Windows 11.**  
A lightweight native **WinUI 3 (.NET 8)** music player — no Electron, no ads, zero bloat.

<br />

[![Downloads](https://img.shields.io/github/downloads/neel0012-r/ChymeMusic/total?style=for-the-badge&logo=github&color=1f2937&labelColor=0d1117)](https://github.com/neel0012-r/ChymeMusic/releases/latest)
[![Stars](https://img.shields.io/github/stars/neel0012-r/ChymeMusic?style=for-the-badge&logo=github&color=1f2937&labelColor=0d1117)](https://github.com/neel0012-r/ChymeMusic/stargazers)
[![Release](https://img.shields.io/github/v/release/neel0012-r/ChymeMusic?style=for-the-badge&logo=windows11&color=38bdf8&labelColor=0d1117)](https://github.com/neel0012-r/ChymeMusic/releases/latest)
[![License](https://img.shields.io/badge/License-MIT-a78bfa?style=for-the-badge&labelColor=0d1117)](LICENSE)

[**Download Latest**](https://github.com/neel0012-r/ChymeMusic/releases/latest) &nbsp;·&nbsp; [**Live Website**](https://neel0012-r.github.io/ChymeMusic/) &nbsp;·&nbsp; [**Changelog**](CHANGELOG.md) &nbsp;·&nbsp; [**Roadmap**](docs/ROADMAP.md) &nbsp;·&nbsp; [**Privacy**](PRIVACY.md)

</div>

<br />

> [!NOTE]
> Chyme Music is actively maintained as a native Windows desktop app (`v1.0.0`). Bug reports and feature ideas are always welcome in [Issues](https://github.com/neel0012-r/ChymeMusic/issues).

---

## Quick Look

<p align="center">
  <img src="assets/quicklook-first-launch.jpg" alt="Chyme Music — First Launch Onboarding" width="100%" />
</p>

<p align="center">
  <img src="assets/quicklook-home-library.jpg" alt="Chyme Music — Home & Library" width="100%" />
</p>

<p align="center">
  <img src="assets/quicklook-full-player.jpg" alt="Chyme Music — Full Player & Synced Lyrics" width="100%" />
</p>

<p align="center">
  <img src="assets/quicklook-mini-player.jpg" alt="Chyme Music — Floating Mini Player" width="100%" />
</p>

<p align="center">
  <img src="assets/quicklook-listening-stats.jpg" alt="Chyme Music — Listening Stats" width="100%" />
</p>

<p align="center">
  <img src="assets/quicklook-cloud-sync.jpg" alt="Chyme Music — Private Google Drive Sync" width="100%" />
</p>

---

## How to install

> [!TIP]
> Only download Chyme Music from this official GitHub repository or the [official website](https://neel0012-r.github.io/ChymeMusic/).

1. Go to [**Releases**](https://github.com/neel0012-r/ChymeMusic/releases/latest).
2. Download **`ChymeMusic-Setup-1.0.0.exe`** (per-user installer, no admin prompt) or **`ChymeMusic-1.0.0-win-x64.zip`** (portable).
3. Run **`ChymeMusic.exe`** — the 3-step setup walks you through your name, avatar, language, and optional Google Drive backup.

Requires Windows 10 (2004+) or Windows 11 (`x64`) with the [.NET 8 Desktop Runtime](https://dotnet.microsoft.com/en-us/download/dotnet/8.0).

---

## Highlights

- **Native WinUI 3 + Mica Alt:** Real Windows 11 materials, double-buffered album-art **ambient glow**, and ~15–70 MB RAM footprint.
- **High-bitrate audio:** Up to **320K AAC** online streaming + local **FLAC, WAV, ALAC, OPUS, M4A, MP3, OGG, and WMA** with live codec badges.
- **Zero-blur synced lyrics:** Automatic **LRCLib** cascade with smooth `Opacity + TranslateY` line transitions and click-to-seek.
- **Picked for You:** Compact 3×3 feed that evolves automatically from your likes and listening history — slowed, reverb, lofi, remix, and karaoke junk filtered out.
- **7-Day Weekly Mix:** Every week Chyme offers to save a curated playlist straight to your library (`Chyme Playlist 1`, `2`, ...).
- **Mini-Player & Taskbar status:** Floating pill mini-player + native `ITaskbarList3` progress bar and Play/Pause badges on the taskbar icon.
- **Private Google Drive sync:** Optional silent backup to your own hidden `appDataFolder` (`chyme_sync.json`) — encrypted locally with Windows DPAPI.
- **Built-in auto-updater:** Checks GitHub Releases directly from **Settings → Updates**.

---

## FAQ

<details>
<summary><b>Q: Is it safe to sign in with Google? Do I have to?</b></summary>
<br />
Never required. Google sign-in is 100% optional and only used to back up your liked songs, playlists, and stats to your own hidden Drive folder (`drive.appdata`). Chyme cannot read, edit, or delete any other files in your Drive, and your password is never seen or stored.
</details>

<details>
<summary><b>Q: Why does Google say "Google hasn't verified this app"?</b></summary>
<br />
Because Chyme Music is a new independent desktop app awaiting formal Google OAuth verification. Click <b>Advanced → Go to Chyme Music (unsafe)</b> to proceed safely.
</details>

<details>
<summary><b>Q: How much storage does my backup take?</b></summary>
<br />
Everything is stored as compact JSON — typically <b>50–200 KB</b>. Even with 10,000+ liked songs and playlists, it stays under ~4 MB of your 15 GB Drive.
</details>

<details>
<summary><b>Q: Where is my data saved locally?</b></summary>
<br />
At <code>%APPDATA%\ChymeMusic\data.json</code> (with your encrypted OAuth token in <code>auth.dat</code>).
</details>

<details>
<summary><b>Q: Why is it so much lighter than Electron music players?</b></summary>
<br />
Because it's compiled natively in C# / WinUI 3 (.NET 8) — no embedded Chromium browser consuming 300–800 MB of RAM in the background.
</details>

---

## Contributing & Bug Reports

Found a bug or have an idea? Read [Contributing](docs/CONTRIBUTING.md) or open an issue using our templates:

- [Report a bug](https://github.com/neel0012-r/ChymeMusic/issues/new?template=bug_report.md)
- [Request a feature](https://github.com/neel0012-r/ChymeMusic/issues/new?template=feature_request.md)

## Built with

| Project | Creator | Role |
|---|---|---|
| [Windows App SDK / WinUI 3](https://github.com/microsoft/WindowsAppSDK) | Microsoft | Native Windows 11 UI & Mica Alt |
| [.NET 8](https://dotnet.microsoft.com/) | Microsoft | Fast native runtime |
| [LRCLib](https://github.com/tranxuanthang/lrclib) | tranxuanthang | Time-synced lyrics API |

## Star History

<a href="https://star-history.com/#neel0012-r/ChymeMusic&Date">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/svg?repos=neel0012-r/ChymeMusic&type=Date&theme=dark" />
    <img alt="Star History Chart" src="https://api.star-history.com/svg?repos=neel0012-r/ChymeMusic&type=Date" />
  </picture>
</a>

---

<div align="center">
  <b>Chyme Music</b> · MIT License · Pure, fast, and crafted for Windows 11.
</div>
