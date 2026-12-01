# Notchora â€” Official Production Releases

[![Release](https://img.shields.io/badge/Release-v2.0.0-blue.svg)](https://github.com/killiansarsah/Notchora-releases)
[![Platform](https://img.shields.io/badge/Platform-Windows%2010%20%7C%2011%20(x64)-black.svg)](https://github.com/killiansarsah/Notchora-releases)
[![Status](https://img.shields.io/badge/Status-Production%20Ready-green.svg)](https://github.com/killiansarsah/Notchora-releases)

This repository contains official production distribution binaries, installers, and release checksums for **Notchora** â€” the Apple Dynamic Island experience for Windows.

---

## Downloads

| Package | Format | File Size | Description |
| :--- | :--- | :--- | :--- |
| **[NotchoraSetup.exe](NotchoraSetup.exe)** | 1-Click Installer | ~57.9 MB | Recommended. Automatically installs Notchora to `%LocalAppData%\Programs\Notchora`, registers Start Menu & Desktop shortcuts, and provisions background helpers. |
| **[Notchora-v2.0.0-win-x64.zip](Notchora-v2.0.0-win-x64.zip)** | Portable Archive | ~57.7 MB | Standalone portable bundle. Extract to any folder and run `Notchora.exe` directly without administrative elevation. |

---

## Release Verification & SHA-256 Checksums

Verify your downloaded binary using PowerShell:

```powershell
Get-FileHash -Algorithm SHA256 .\NotchoraSetup.exe
```

| File Name | SHA-256 Checksum |
| :--- | :--- |
| `NotchoraSetup.exe` | `7b1dd4fbc2fd2480bc2f103c957be17228343dee3ddcbf600ecf3e3aa179cc9c` |
| `Notchora-v2.0.0-win-x64.zip` | `12942d5db46297ed6ccc984339768e391c0c80e07a5690dd1c6c417baac03b30` |

Official checksum file: [`SHA256SUMS.txt`](SHA256SUMS.txt)

---

## What's New in v2.0.0

### Dynamic Island Engine & Spring Physics
* **High-Fidelity Differential Spring Solver** ($k=360, c=27.5, \zeta=0.725$): Zero oscillation, instant interruption momentum preservation, and convergence in $\le 200\text{ ms}$.
* **Multi-Dock Orientations**: Top horizontal dock ($189 \times 27\text{ px}$), Left & Right side docks ($42 \times 124\text{ px}$) with automatic rotation and layout reflow.
* **Apple Concentric Geometry**: Mathematical inner/outer corner radius matching ($R_{\text{inner}} = 16\text{ px}$, $R_{\text{outer}} = 28\text{ px}$) across all expanded cards.

### Notchora Drop (AirDrop Companion)
* **Intelligent Tri-Zone SmartDrop**: Drag files over the notch to instantly route to **Send to Phone** (Wi-Fi Drop), **File Shelf** (temporary holding), or **Convert Format** (instant document/image transcoding).
* **Self-Contained DropHost**: Bundled single-file win-x64 .NET 10 web server for lightning-fast file streaming to any iOS or Android phone on your local network.
* **Interactive Send Pill**: Real-time link/note input box with high-contrast icon rendering and resting/active opacity states.

### Power, Battery & Hardware Intelligence
* **Instant Detection** ($\le 80\text{ ms}$): Dynamic Island charging bolt alerts, debounced AC cable flapping protection, and high-visibility 10% critical battery warnings.
* **Focus Immunity**: Power events smoothly badge inside the header without shrinking or collapsing active tools.

### Production Hardening
* **Zero Resource Leaks**: GDI and User object leak audit passed with strictly $\Delta = 0$ over 50+ continuous morphing cycles.
* **100% Automated QA Verification**: Passed all 14 phases (195/195 tests) under the UASET G6 Quality Gate.

---

## System Requirements
* **OS:** Windows 10 (Version 1903+) or Windows 11 (x64)
* **Architecture:** 64-bit (x64)
* **Dependencies:** None (All runtimes and WebView2 bootstrapper are self-contained)

---

## License & Support
Notchora is proprietary software. All rights reserved.  
Source code repository: [killiansarsah/Notchora](https://github.com/killiansarsah/Notchora)
