<div align="center">

<br />

<img src="assets/chyme-logo.png" alt="Chyme Music" width="88" />

<h1>Chyme Music</h1>

<p>
  <strong>A native Windows 11 music streaming platform.</strong><br />
  Built in <strong>WinUI 3 (.NET 8)</strong> — direct native streaming, 100% ad-free, and lightweight by design.
</p>

<br />

[![Release](https://img.shields.io/github/v/release/neel0012-r/ChymeMusic?style=for-the-badge&logo=windows11&color=38bdf8&labelColor=0d1117)](https://github.com/neel0012-r/ChymeMusic/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/neel0012-r/ChymeMusic/total?style=for-the-badge&logo=github&color=1f2937&labelColor=0d1117)](https://github.com/neel0012-r/ChymeMusic/releases/latest)
[![Stars](https://img.shields.io/github/stars/neel0012-r/ChymeMusic?style=for-the-badge&logo=github&color=1f2937&labelColor=0d1117)](https://github.com/neel0012-r/ChymeMusic/stargazers)
[![Platform](https://img.shields.io/badge/Windows-10%20%7C%2011%20x64-0078D4?style=for-the-badge&logo=windows&labelColor=0d1117)](https://github.com/neel0012-r/ChymeMusic/releases/latest)
[![License](https://img.shields.io/badge/License-MIT-a78bfa?style=for-the-badge&labelColor=0d1117)](LICENSE)

<br />

[**Download v1.0.0**](https://github.com/neel0012-r/ChymeMusic/releases/latest) &nbsp;·&nbsp; [**Official Website**](https://neel0012-r.github.io/ChymeMusic/) &nbsp;·&nbsp; [**Changelog**](CHANGELOG.md) &nbsp;·&nbsp; [**Roadmap**](docs/ROADMAP.md) &nbsp;·&nbsp; [**Privacy**](PRIVACY.md)

<br />

</div>

<p align="center">
  <img src="assets/quicklook-home-library.jpg" alt="Chyme Music — Home & Library" width="100%" />
</p>

> [!NOTE]
> Chyme Music is actively maintained as a native Windows desktop app (`v1.0.0`). Bug reports and feature ideas are always welcome in [Issues](https://github.com/neel0012-r/ChymeMusic/issues).

---

## Why Chyme Music

Most desktop music players wrap a full Chromium browser inside Electron or WebView2, using hundreds of megabytes of RAM just to play audio. **Chyme Music** is compiled natively in C# and **WinUI 3 (.NET 8)** with direct streaming — no `yt-dlp`, no ads, and instant startup.

| | **Chyme Music (`v1.0.0`)** | **Spotify / YouTube Desktop Clients** |
|---|---|---|
| **Runtime** | Native **WinUI 3 · .NET 8** (`x64`) | Electron / heavy WebView engine |
| **Memory Footprint** | **`<50 MB` background · `~70 MB` active** | `300+ MB` RAM in active/background use |
| **Streaming Engine** | Direct native streaming (no `yt-dlp`) | Web wrapper overhead |
| **Streaming Quality** | **`320K AAC` · `160K AAC` · `96K AAC`** | Tier-restricted or ad-gated |
| **Ads & Telemetry** | **100% Ad-Free · Zero Telemetry** | Ads / tracking on free tiers |
| **Cloud Backup** | Optional private **Google Drive `appDataFolder`** | Proprietary lock-in |

---

## Quick Look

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

<p align="center">
  <img src="assets/quicklook-first-launch.jpg" alt="Chyme Music — First Launch Onboarding" width="100%" />
</p>

---

## Key Capabilities

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>Native WinUI 3 + Mica Alt</h3>
      <p>Built specifically for Windows 11 with native Mica Alt translucency, double-buffered GPU-composited album-art ambient lighting, and crisp hover blooms across your library.</p>
    </td>
    <td width="50%" valign="top">
      <h3>Direct Native Streaming</h3>
      <p>Streams directly in <strong>320K AAC</strong>, <strong>160K AAC</strong>, and <strong>96K AAC</strong> without <code>yt-dlp</code> — playing noticeably faster than web wrappers. Also supports local <strong>FLAC, WAV, ALAC, OPUS, M4A, MP3, OGG, and WMA</strong>.</p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>Fluid, Time-Synced Lyrics</h3>
      <p>Automatic <strong>LRCLib</strong> lookup with smooth <code>Opacity + TranslateY</code> line transitions, multi-script rendering, and instant click-to-seek.</p>
    </td>
    <td width="50%" valign="top">
      <h3>Mini-Player &amp; Taskbar Controls</h3>
      <p>Switch cleanly into a compact floating pill mini-player paired with native Windows <code>ITaskbarList3</code> progress bars and Play/Pause taskbar badges.</p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>Picked for You &amp; Weekly Mix</h3>
      <p>A compact 3×3 feed that adapts to your likes and listening history — automatically filtering out slowed, reverb, lofi, remix, and karaoke clutter — plus a curated 7-day <strong>Weekly Mix</strong> (<code>Chyme Playlist 1, 2, ...</code>).</p>
    </td>
    <td width="50%" valign="top">
      <h3>Private Google Drive Sync</h3>
      <p>Optional silent backup of your liked songs, playlists, and listening history to your own hidden Google Drive <code>appDataFolder</code> (<code>chyme_sync.json</code>, typically 50–200 KB), with OAuth tokens encrypted locally via Windows DPAPI.</p>
    </td>
  </tr>
</table>

Additional touches included out of the box:

- **3-Step Guided Onboarding:** Animated Chopin Script calligraphy welcome, profile setup with a 360° chromatic prism halo, and optional Drive sync.
- **Full Listening Analytics:** Streaks, hours streamed, unique tracks/artists, and daily listening charts stored locally on-device.
- **Built-in Auto-Updater:** Checks GitHub Releases directly from **Settings → Updates**.

---

## Installation

> [!TIP]
> Download Chyme Music exclusively from [GitHub Releases](https://github.com/neel0012-r/ChymeMusic/releases/latest) or the [official website](https://neel0012-r.github.io/ChymeMusic/).

### Option 1 — Per-User Installer (Recommended)

1. Open the [Latest Release](https://github.com/neel0012-r/ChymeMusic/releases/latest).
2. Download and run **`ChymeMusic-Setup-1.0.0.exe`** (installs per-user — no administrator prompt required).
3. Launch **Chyme Music** and complete the quick 3-step setup.

### Option 2 — Portable Archive

1. Download **`ChymeMusic-1.0.0-win-x64.zip`** from [Releases](https://github.com/neel0012-r/ChymeMusic/releases/latest).
2. Extract anywhere and run **`ChymeMusic.exe`**.

### System Requirements

- **OS:** Windows 11 (`x64`, recommended for Mica Alt) or Windows 10 (`2004+`, `x64`)
- **Runtime:** [.NET 8 Desktop Runtime (x64)](https://dotnet.microsoft.com/en-us/download/dotnet/8.0)

---

## Privacy & Local Storage

- **100% Local-First:** Your library, likes, playlists, and listening history live locally at `%APPDATA%\ChymeMusic\data.json`.
- **Encrypted Credentials:** If you enable optional Google Drive sync, your OAuth token is protected at rest in `%APPDATA%\ChymeMusic\auth.dat` using **Windows DPAPI**.
- **Scoped Access Only:** Chyme requests only the hidden `drive.appdata` scope — it cannot view, modify, or delete any personal files in your Google Drive. See [PRIVACY.md](PRIVACY.md) for full details.

---

## Frequently Asked Questions

<details>
<summary><b>Is signing in with Google required? Is it safe?</b></summary>
<br />
Never required. Google sign-in is 100% optional and used solely to back up your liked songs, playlists, and listening stats to your own hidden Google Drive app folder (<code>drive.appdata</code>). Chyme cannot read, edit, or delete any other files in your Drive, and your password is never seen or stored.
</details>

<details>
<summary><b>Why does Google show "Google hasn't verified this app"?</b></summary>
<br />
Chyme Music is a new independent desktop app awaiting formal Google OAuth verification. Click <b>Advanced → Go to Chyme Music (unsafe)</b> to continue safely.
</details>

<details>
<summary><b>How much Google Drive storage does the backup use?</b></summary>
<br />
Backups are stored as compact JSON — typically <b>50–200 KB</b>. Even with 10,000+ liked songs and playlists, the file stays under ~4 MB of your 15 GB Drive quota.
</details>

<details>
<summary><b>Where is my data stored on Windows?</b></summary>
<br />
Local app state is stored in <code>%APPDATA%\ChymeMusic\data.json</code>, and your DPAPI-encrypted OAuth token (if signed in) is stored in <code>%APPDATA%\ChymeMusic\auth.dat</code>.
</details>

<details>
<summary><b>Why does Chyme Music use so much less RAM than Spotify or YouTube clients?</b></summary>
<br />
Chyme Music is compiled natively in C# and WinUI 3 (.NET 8) instead of bundling Chromium/Electron, keeping memory around <code>&lt;50 MB</code> in the background and <code>~70 MB</code> during active playback rather than <code>300+ MB</code> on heavy WebViews.
</details>

---

## Contributing & Support

Contributions, bug reports, and ideas are always welcome. Check out [docs/CONTRIBUTING.md](docs/CONTRIBUTING.md) before opening a pull request, or use the issue templates below:

- [Report a Bug](https://github.com/neel0012-r/ChymeMusic/issues/new?template=bug_report.md)
- [Request a Feature](https://github.com/neel0012-r/ChymeMusic/issues/new?template=feature_request.md)

## Built With

| Technology | Maintainer | Purpose |
|---|---|---|
| [Windows App SDK / WinUI 3](https://github.com/microsoft/WindowsAppSDK) | Microsoft | Native Windows 11 UI, Mica Alt & GPU compositing |
| [.NET 8](https://dotnet.microsoft.com/) | Microsoft | High-performance native desktop runtime |
| [LRCLib](https://github.com/tranxuanthang/lrclib) | tranxuanthang | Time-synced lyrics lookup |

## Star History

<div align="center">
  <a href="https://star-history.com/#neel0012-r/ChymeMusic&Date">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/svg?repos=neel0012-r/ChymeMusic&type=Date&theme=dark" />
      <img alt="Star History Chart" src="https://api.star-history.com/svg?repos=neel0012-r/ChymeMusic&type=Date" />
    </picture>
  </a>
</div>

<div align="center">
  <br />
  <strong>Chyme Music v1.0.0</strong> &nbsp;·&nbsp; MIT License &nbsp;·&nbsp; Pure, fast, and crafted for Windows 11.
  <br />
</div>
