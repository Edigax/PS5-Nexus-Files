<p align="center">
  <img src="./assets/icon.svg" width="128" alt="PS5 Nexus Files" />
</p>
<h1 align="center">PS5 Nexus Files</h1>
<p align="center">
  Lightweight, full-featured PS5 web file manager, archive extractor, network browser, and PKG installer.<br>
  Created by <b><a href="https://github.com/Edigax">Edigax</a></b>.
</p>

> [!WARNING]
> **Testing Disclaimer:** Please test carefully before relying on new builds on your console. Jailbreak payloads interact directly with low-level PS5 kernel and system services and may cause **system instability, unexpected reboots, or kernel panics**.

<p align="center">
  <a href="https://github.com/Edigax/PS5-Nexus-Files/releases/latest"><img src="https://img.shields.io/github/v/release/Edigax/PS5-Nexus-Files?style=flat-square&color=F59E0B" alt="Latest Release" /></a>
  <a href="https://github.com/Edigax/PS5-Nexus-Files/actions"><img src="https://img.shields.io/github/actions/workflow/status/Edigax/PS5-Nexus-Files/verify.yml?style=flat-square" alt="Build Status" /></a>
</p>

<p align="center">
  <b>Web UI/UX Preview</b><br>
  <img src="./.github/media/preview.png" width="760" alt="PS5 Nexus Files UI Preview" />
</p>

## Why PS5 Nexus Files?

**PS5 Nexus Files** runs an HTTP web dashboard directly on your console (`http://<ps5-ip>:5905`) for browsing drives, managing archives, and installing packages from your TV, phone, or computer:

- **Lightweight footprint.** Designed to stay under **9 MB of RAM at idle**, freeing its search index and archive worker automatically after jobs finish.
- **Standalone Media tile.** Registers a dedicated Media tile (`NEXF00001`, **PS5 Nexus Files**) on your PS5 home screen so you can reopen it directly without colliding with other file managers.
- **Complete file & archive toolkit.** Browse internal, M.2, and USB/NTFS storage; upload or download TAR bundles; edit text files; view images; and extract ZIP, RAR, 7z, and split/encrypted archives directly on the console.
- **Network shares & payload tools.** Connect over SMB, FTP, or WebDAV; launch `.elf` / `.bin` / `.js` payloads; install `.pkg` files with internal/M.2 target switching; and optionally monitor storage, temperatures, and fan speed.

---

## Setup Instructions

1. Download `ps5-nexus-files-v1.0.0.elf` from [Releases](https://github.com/Edigax/PS5-Nexus-Files/releases/latest).
2. Send `ps5-nexus-files-v1.0.0.elf` to your jailbroken PS5 via `elfldr` (port `9021`) or add it to your **PS5 Nexus Loader** / **PS5 Nexus Manager** autoload sequence.
3. Open **PS5 Nexus Files** under **Media** on your PS5, or visit `http://<ps5-ip>:5905/` in a browser on the same local network.

---

## How to Use

- **Files & Shortcuts:** Browse `/`, `/data`, `/data/homebrew`, `/mnt` USB drives, and network mounts; copy, move, rename, delete, search indexed paths, or change permissions (`chmod`).
- **Controller Navigation:** Use **D-Pad** to highlight items, **R1** to open/press, **Square** to select, and **L2 / R2** to switch tabs.
- **Settings & Optional Features:** Under **Settings**, switch languages (`English`, `Deutsch`, `Français`, `Italiano`, `العربية`), copy modes (`Clipboard` / `Destination` / `Both`), text scaling, and toggle **Packages**, **Payloads**, **Storage**, or **Temperature & Fan**.

---

## PS5 Nexus Ecosystem

| Project | Role | Supported FW | Latest Release |
| :--- | :--- | :--- | :--- |
| **[PS5-Nexus](https://github.com/Edigax/PS5-Nexus)** | Central hub &amp; 100% offline setup guides | `3.00 – 13.60` | [Releases](https://github.com/Edigax/PS5-Nexus/releases/latest) |
| **[PS5-Nexus-WebKit](https://github.com/Edigax/PS5-Nexus-WebKit)** | Offline WebKit tile installer &amp; PC setup host | `3.00 – 13.60` | [Releases](https://github.com/Edigax/PS5-Nexus-WebKit/releases/latest) |
| **[PS5-Nexus-Y2JB](https://github.com/Edigax/PS5-Nexus-Y2JB)** | Offline YouTube (`download0.dat` &amp; `y2jb_update.zip`) entrypoint | `4.03 – 13.60` | [Releases](https://github.com/Edigax/PS5-Nexus-Y2JB/releases/latest) |
| **[PS5-Nexus-Manager](https://github.com/Edigax/PS5-Nexus-Manager)** | 100% offline payload manager &amp; autoload dashboard | `3.00 – 13.60` | [Releases](https://github.com/Edigax/PS5-Nexus-Manager/releases/latest) |
| **[PS5-Nexus-Loader](https://github.com/Edigax/PS5-Nexus-Loader)** | Unified native ELF autoloader + embedded Manager fallback | `All` | [Releases](https://github.com/Edigax/PS5-Nexus-Loader/releases/latest) |
| **[PS5-Nexus-Mirrors](https://github.com/Edigax/PS5-Nexus-Mirrors)** | Curated offline payload catalog &amp; cumulative pack zips | `All` | [Releases](https://github.com/Edigax/PS5-Nexus-Mirrors/releases/latest) |

---

## For Developers

Requires the `ps5-payload-dev/sdk` toolchain (`PS5_PAYLOAD_SDK`), GNU Make, LLVM/Clang, and Python 3 (see [docs/BUILDING.md](./docs/BUILDING.md) for full release options with `libcurl`, `mbedTLS`, and `NTFS`):

```bash
export PS5_PAYLOAD_SDK=/path/to/ps5-payload-sdk
./build.sh
```

---

## Credits

Code references and foundational tooling used by this project:

- **[ItsBlurf](https://github.com/ItsBlurf)** &mdash; [BFpilot](https://github.com/ItsBlurf/BFpilot) upstream PS5 file manager, archive worker, and web UI architecture
- **[john-tornblom](https://github.com/john-tornblom)** &mdash; [ps5-payload-sdk](https://github.com/ps5-payload-dev/sdk) toolchain
- **[Edigax](https://github.com/Edigax)** &mdash; **PS5 Nexus Files** standalone title packaging, theme adaptation &amp; custom icon

---

## Support My Work

If this project helped you or saved you time, you can support ongoing development and hardware testing:

| 🇮🇳 India | 🌍 International |
| :---: | :---: |
| <a href="https://buymeachai.ezee.li/Edigax"><img src="https://buymeachai.ezee.li/assets/images/buymeachai-button.png" height="44" alt="Buy Me A Chai (India)" /></a> | <a href="https://buymeacoffee.com/amithedigax"><img src="https://cdn.buymeacoffee.com/buttons/v2/default-yellow.png" height="44" alt="Buy Me A Coffee (International)" /></a> |
| **[Buy Me A Chai](https://buymeachai.ezee.li/Edigax)** &mdash; For Indian users | **[Buy Me A Coffee](https://buymeacoffee.com/amithedigax)** &mdash; For International users |

---

## Disclaimer

This tool is provided as-is for research and educational use only. Use at your own risk.

## License

Licensed under the **MIT License** / third-party open-source licenses &mdash; see [LICENSE](./LICENSE) and [NOTICE.md](./NOTICE.md).
