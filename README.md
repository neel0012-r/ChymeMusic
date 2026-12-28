<div align="center">

<br />

<img src="assets/chyme-logo.png" alt="Chyme Music" width="84" />

# Chyme Music

**A fast, clean, native Windows 11 music player.**  
Built in **WinUI 3** and **.NET 8** — no Electron, no ads, no bloat.

<br />

[![Downloads](https://img.shields.io/github/downloads/neel0012-r/ChymeMusic/total?style=for-the-badge&logo=github&color=1f2937&labelColor=0d1117)](https://github.com/neel0012-r/ChymeMusic/releases/latest)
[![Stars](https://img.shields.io/github/stars/neel0012-r/ChymeMusic?style=for-the-badge&logo=github&color=1f2937&labelColor=0d1117)](https://github.com/neel0012-r/ChymeMusic/stargazers)
[![Release](https://img.shields.io/github/v/release/neel0012-r/ChymeMusic?style=for-the-badge&logo=windows11&color=38bdf8&labelColor=0d1117)](https://github.com/neel0012-r/ChymeMusic/releases/latest)
[![Platform](https://img.shields.io/badge/Windows-10%20%7C%2011%20x64-0078D4?style=for-the-badge&logo=windows&labelColor=0d1117)](https://github.com/neel0012-r/ChymeMusic/releases/latest)

[**Download Latest**](https://github.com/neel0012-r/ChymeMusic/releases/latest) &nbsp;·&nbsp; [**Live Website**](https://neel0012-r.github.io/ChymeMusic/) &nbsp;·&nbsp; [**Report a Bug**](https://github.com/neel0012-r/ChymeMusic/issues) &nbsp;·&nbsp; [**Privacy**](PRIVACY.md)

</div>

<br />

> [!NOTE]
> Chyme Music is actively developed as a native Windows desktop app (`v1.0.0`). Your feedback and bug reports genuinely help shape every update.

## Screenshots

<p align="center">
  <img src="assets/home.jpg" alt="Chyme Music Home" width="100%" />
</p>

<table width="100%">
  <tr>
    <td width="50%"><img src="assets/stats.jpg" alt="Now Playing & Output Signal" width="100%" /></td>
    <td width="50%"><img src="assets/recommendations.jpg" alt="Smart Picks" width="100%" /></td>
  </tr>
</table>

## What makes it feel different

- **Truly native Windows 11:** Crafted with WinUI 3, native **Mica Alt**, smooth double-buffered album-art **ambient glow**, and a ~15 MB idle RAM footprint.
- **High-quality playback:** Up to **320K AAC** online streaming plus local **FLAC, WAV, ALAC, OPUS, M4A, MP3, OGG, and WMA** with live bitrate badges.
- **Zero-blur synced lyrics:** Automatic multi-step **LRCLib** lookup with smooth `Opacity + TranslateY` line transitions and click-to-seek.
- **Picked for You:** Evolves automatically from your likes and listening history — remix, slowed, reverb, lofi, and karaoke junk are filtered out by default.
- **Weekly Taste Mix:** Every 7 days, Chyme offers to save a fresh curated playlist straight to your library (`Chyme Playlist 1`, `2`, ...).
- **Mini-Player & Taskbar live status:** Instant mini-player switching + real-time progress bar and Play/Pause badges right on the Windows taskbar icon.
- **Private Google Drive sync:** Optional silent backup to your own hidden `appDataFolder` (`chyme_sync.json`) — encrypted locally with Windows DPAPI.
- **Built-in updater:** Checks GitHub Releases directly inside **Settings → Updates**.

## How to install

> [!TIP]
> Only download Chyme Music from this official GitHub repository or the [official website](https://neel0012-r.github.io/ChymeMusic/).

1. Open the [**Releases**](https://github.com/neel0012-r/ChymeMusic/releases/latest) page.
2. Download **`ChymeMusic-Setup-1.0.0.exe`** (installer — no admin required) or **`ChymeMusic-1.0.0-win-x64.zip`** (portable).
3. Launch **`ChymeMusic.exe`** and the full-page setup will walk you through your name, avatar, and language.

Requires Windows 10 (2004+) or Windows 11 (`x64`) with the [.NET 8 Desktop Runtime](https://dotnet.microsoft.com/en-us/download/dotnet/8.0).

## FAQ

<details>
<summary><b>Q: Is it safe to sign in with Google? Do I have to?</b></summary>
<br />
Never required. Google sign-in is completely optional and only used to back up your liked songs, playlists, and stats to your own hidden Drive folder (`drive.appdata`). Chyme cannot read or touch any other files in your Drive, and your password is never seen or stored.
</details>

<details>
<summary><b>Q: Why does Google show "Google hasn't verified this app"?</b></summary>
<br />
Because Chyme Music is a new independent desktop app awaiting formal Google OAuth review. Click <b>Advanced → Go to Chyme Music (unsafe)</b> to continue safely.
</details>

<details>
<summary><b>Q: Where is my data stored?</b></summary>
<br />
Locally on your PC at <code>%APPDATA%\ChymeMusic\data.json</code>. Typical library size is <b>50–200 KB</b> — even 10,000+ songs take less than ~4 MB.
</details>

<details>
<summary><b>Q: Why is it so much lighter than Spotify / Electron apps?</b></summary>
<br />
Because it's a real compiled Windows app written in C# / WinUI 3 (.NET 8) — no embedded Chromium browser eating 800 MB of RAM in the background.
</details>

<details>
<summary><b>Q: Found a bug or want a feature?</b></summary>
<br />
Open an <a href="https://github.com/neel0012-r/ChymeMusic/issues">issue</a> with your Chyme version, Windows version, and a screenshot or short description of what happened.
</details>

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
  Made for people who just want fast, beautiful music on Windows 11.
</div>
