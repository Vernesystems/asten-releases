<div align="center">

# Asten — Public Releases

**Long-form writing studio with a live world bible, relationship graph, and continuity timeline.**

[![Desktop Release](https://img.shields.io/badge/Asten%20Desktop-v0.1.0--alpha.2-1d56a8)](https://github.com/Vernesystems/asten-releases/releases/tag/v0.1.0-alpha.2)
[![TUI Release](https://img.shields.io/badge/Asten%20TUI-tui--v0.1.0--alpha.1-106938)](https://github.com/Vernesystems/asten-releases/releases/tag/tui-v0.1.0-alpha.1)
[![Platforms](https://img.shields.io/badge/platforms-Windows%20x64%20%C2%B7%20Linux%20x64%2Farm64-5a636e)](#download)

[Website](https://asten-writing.vercel.app) · [All Releases](https://github.com/Vernesystems/asten-releases/releases)

<br />

<img alt="Asten manuscript editor and world bible workspace" src="docs/screenshots/world.png" width="900" />

<table>
  <tr>
    <td width="50%">
      <img alt="Asten entity and character relationship graph" src="docs/screenshots/graph.png" />
      <p align="center"><sub><b>Relationship Graph</b> — characters, factions, places, and linked mentions across chapters</sub></p>
    </td>
    <td width="50%">
      <img alt="Asten multi-track story and continuity timeline" src="docs/screenshots/timeline.png" />
      <p align="center"><sub><b>Continuity Timeline</b> — track chronological arcs, scene dependencies, and canon conflicts</sub></p>
    </td>
  </tr>
</table>

</div>

---

This repository hosts public Windows and Linux binaries, signed Tauri updater metadata (`latest.json`), checksums, and release notes for **Asten Desktop**, the local **Asten API**, and **Asten TUI**. The application source is private.

## Download

> **Alpha notice:** Windows binaries are currently unsigned (SmartScreen may prompt on first launch). Signed updater payloads (`*.sig` + `latest.json`) verify in-app updates.

### Asten Desktop & Local API (`v0.1.0-alpha.2`)

| Component | Platform | File | Size |
| --- | --- | --- | --- |
| **Asten Desktop (Installer)** | Windows x64 | [`Asten_0.1.0-alpha.2_x64-setup.exe`](https://github.com/Vernesystems/asten-releases/releases/download/v0.1.0-alpha.2/Asten_0.1.0-alpha.2_x64-setup.exe) | 8.85 MB |
| **Asten Desktop (Portable)** | Windows x64 | [`Asten_0.1.0-alpha.2_windows_x64_portable.zip`](https://github.com/Vernesystems/asten-releases/releases/download/v0.1.0-alpha.2/Asten_0.1.0-alpha.2_windows_x64_portable.zip) | 12.16 MB |
| **Asten Desktop (AppImage)** | Linux x64 | [`Asten_0.1.0-alpha.2_amd64.AppImage`](https://github.com/Vernesystems/asten-releases/releases/download/v0.1.0-alpha.2/Asten_0.1.0-alpha.2_amd64.AppImage) | 86.28 MB |
| **Asten Desktop (Debian/Ubuntu)** | Linux x64 | [`Asten_0.1.0-alpha.2_amd64.deb`](https://github.com/Vernesystems/asten-releases/releases/download/v0.1.0-alpha.2/Asten_0.1.0-alpha.2_amd64.deb) | 12.79 MB |
| **Asten API (Standalone)** | Windows x64 | [`asten-api_0.1.0-alpha.2_windows_x64.zip`](https://github.com/Vernesystems/asten-releases/releases/download/v0.1.0-alpha.2/asten-api_0.1.0-alpha.2_windows_x64.zip) | 7.27 MB |
| **Asten API (Standalone)** | Linux x64 | [`asten-api_0.1.0-alpha.2_linux_x64.tar.gz`](https://github.com/Vernesystems/asten-releases/releases/download/v0.1.0-alpha.2/asten-api_0.1.0-alpha.2_linux_x64.tar.gz) | 6.95 MB |
| **Checksums** | All | [`SHA256SUMS.txt`](https://github.com/Vernesystems/asten-releases/releases/download/v0.1.0-alpha.2/SHA256SUMS.txt) | — |

### Asten TUI (`tui-v0.1.0-alpha.1`)

| Platform | File | Size |
| --- | --- | --- |
| Windows x64 | [`asten-tui_0.1.0-alpha.1_windows-x64.exe`](https://github.com/Vernesystems/asten-releases/releases/download/tui-v0.1.0-alpha.1/asten-tui_0.1.0-alpha.1_windows-x64.exe) | 7.82 MB |
| Linux x64 | [`asten-tui_0.1.0-alpha.1_linux-x64`](https://github.com/Vernesystems/asten-releases/releases/download/tui-v0.1.0-alpha.1/asten-tui_0.1.0-alpha.1_linux-x64) | 7.63 MB |
| Linux arm64 | [`asten-tui_0.1.0-alpha.1_linux-arm64`](https://github.com/Vernesystems/asten-releases/releases/download/tui-v0.1.0-alpha.1/asten-tui_0.1.0-alpha.1_linux-arm64) | 7.25 MB |
| Checksums | [`SHA256SUMS.txt`](https://github.com/Vernesystems/asten-releases/releases/download/tui-v0.1.0-alpha.1/SHA256SUMS.txt) | — |

---

## Verify Downloads

```powershell
# Windows (PowerShell)
Get-FileHash .\Asten_0.1.0-alpha.2_x64-setup.exe -Algorithm SHA256
# Compare with SHA256SUMS.txt from the release
```

```sh
# Linux
sha256sum -c SHA256SUMS.txt --ignore-missing
```

---

Designed and built by [Verne Ltd.](https://vernesystems.com)
