<p align="center">
  <img src="docs/punch-logo.png" alt="PUNCH Logo" width="96" />
</p>

<h1 align="center">PUNCH — Direct Google Drive Folder Downloader for Windows</h1>

<p align="center">
  <strong>Download entire public Google Drive folders straight into your chosen Windows folder — 100% lossless quality, zero 2 GB ZIP splitting, full connection speed, and persistent pause/resume.</strong><br/>
  <em>a CharsWare build • Windows 10 / 11 (64-bit) • <a href="https://thepunch.in">thepunch.in</a></em>
</p>

<p align="center">
  <a href="https://github.com/alvinmorteunoffcoder/punch/releases/latest/download/PUNCH-Setup.exe">
    <img src="https://img.shields.io/badge/Free%20Download-PUNCH%20v1.0.13%20(.exe)-007BFF?style=for-the-badge&logo=windows" alt="Free Download PUNCH v1.0.13" />
  </a>
  <a href="https://github.com/alvinmorteunoffcoder/punch/releases/latest">
    <img src="https://img.shields.io/github/v/release/alvinmorteunoffcoder/punch?style=for-the-badge&color=10D98A&label=Latest%20Release" alt="Latest Release" />
  </a>
  <a href="https://thepunch.in">
    <img src="https://img.shields.io/badge/Website-thepunch.in-0D121E?style=for-the-badge" alt="thepunch.in" />
  </a>
</p>

---

## Why PUNCH?

Google Drive's web interface compresses large shared folders into multiple **2 GB `.zip` parts** that frequently fail mid-download (`zipping failed` / broken archive errors) and require twice the free disk space just to extract.

**PUNCH** scans any public (*"Anyone with the link"*) Google Drive folder directly on Windows 10 & Windows 11 and downloads every original file straight into your chosen folder at full Wi-Fi or wired LAN speed — no browser zipping, no Google sign-in, and no CLI tools required.

<p align="center">
  <img src="docs/punch-scan.jpg" alt="PUNCH scanning a 6.59 GB Google Drive folder of 109 MP4 files" width="840" />
</p>

---

## Browser ZIP vs. PUNCH

| Problem in Google Drive Web | How PUNCH Solves It |
| :--- | :--- |
| Splits folders into 2 GB `.zip` parts | Downloads original files directly into **one folder** (zero ZIP splitting) |
| Broken mid-download restarts from 0% | Chunk-level **Pause & Resume** per file, per selection, or full queue |
| Needs extra disk space to extract archives | Writes clean original files straight to disk — **100% lossless quality** |
| Slow single-browser download stream | Parallel multi-stream engine at full connection speed |
| Redownloads duplicates & existing files | Built-in **Duplicate Detector** + **Local Folder Compare** filter |
| No browser link management | Filter by file type (`MP4`, `JPG`, `PDF`, etc.) & export directly to **Free Download Manager (FDM)** |

---

## Key Features

- **Zero ZIP Splitting**: Saves every photo, RAW shoot, 4K/8K video, document, and dataset straight into your chosen local folder.
- **100% Original Quality**: Untouched source bytes with zero re-encoding or compression.
- **Persistent Pause & Resume**: Pause anytime — even close the app or lose Wi-Fi — and resume cleanly without losing completed chunks.
- **Smart Deduplication & Local Skip**: Automatically detects Drive duplicates (`IMG (1).jpg`, `Copy of ...`) and compares against files already present on disk.
- **Workspace & Disconnect Protection**: Automatic 15s stall detection and Windows notifications on network drops or completion.
- **Free Download Manager (FDM) Bridge**: One-click **Copy Links** or **Save (.txt)** for filtered files into FDM.
- **Signed & Verifiable**: Every release ships with DigiCert SHA-256 timestamping, Authenticode integrity checks, and published [`SHA256SUMS.txt`](https://github.com/alvinmorteunoffcoder/punch/releases/latest/download/SHA256SUMS.txt).

<p align="center">
  <img src="docs/punch-ready.png" alt="PUNCH clean dark desktop workspace on Windows 11" width="840" />
</p>

---

## Quick Start

1. Download **[PUNCH-Setup.exe (v1.0.13)](https://github.com/alvinmorteunoffcoder/punch/releases/latest/download/PUNCH-Setup.exe)** (or visit **[thepunch.in/download](https://thepunch.in/download)**).
2. Run setup on **Windows 10 or Windows 11 (64-bit)**.
3. Paste any public Google Drive folder URL (*"Anyone with the link"*) and click **Scan Drive**.
4. Pick your local **Save Folder** via **Browse...** (and optionally run **Filter** to skip duplicates or files already on disk).
5. Click **Download Here** (or **Copy Links** for FDM).

### Verify Checksum (PowerShell)
```powershell
Get-FileHash PUNCH-Setup.exe -Algorithm SHA256
```
Compare the output against [`SHA256SUMS.txt`](https://github.com/alvinmorteunoffcoder/punch/releases/latest/download/SHA256SUMS.txt) on the [Latest Release](https://github.com/alvinmorteunoffcoder/punch/releases/latest).

---

## Changelog & Feedback

- **Full Release Notes**: See [CHANGELOG.md](CHANGELOG.md) or [GitHub Releases](https://github.com/alvinmorteunoffcoder/punch/releases).
- **Bug Reports & Feature Requests**: Open an [Issue](https://github.com/alvinmorteunoffcoder/punch/issues/new/choose) on GitHub or contact [support@thepunch.in](mailto:support@thepunch.in).

---

## Licensing & Support

- **7-Day Free Trial**: Full Pro features unlocked automatically from first launch (no credit card or Google login needed).
- **Pro Plans**: Flexible Monthly, Yearly, and multi-PC Batch licenses available at **[thepunch.in/pricing](https://thepunch.in/pricing)**.
- **Official Website**: [thepunch.in](https://thepunch.in) • **Guide & FAQ**: [thepunch.in/docs](https://thepunch.in/docs)
