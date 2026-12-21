# Security Policy

## Reporting a Vulnerability or Binary Issue

We take application integrity, user safety, and licensing security seriously.

- **Contact**: Email [support@thepunch.in](mailto:support@thepunch.in) with details and steps to reproduce.
- Please do not publish exploit steps publicly before we have had a chance to investigate and issue an update.

## Verifying Official Releases

All official PUNCH Windows binaries (`PUNCH-Setup.exe` and `PUNCH.exe`) are distributed strictly through:
- https://github.com/alvinmorteunoffcoder/punch/releases
- https://thepunch.in/download

Before running any installer, you can verify its SHA-256 digest against the official `SHA256SUMS.txt` attached to each GitHub Release:

```powershell
Get-FileHash PUNCH-Setup.exe -Algorithm SHA256
```

PUNCH never asks for your Google account password, Google Drive OAuth login, or third-party credentials.
