<p align="center">
  <img src="./.github/media/icon.svg" width="128" alt="PS5 Nexus Files" />
</p>
<h1 align="center">PS5 Nexus Files</h1>
<p align="center">
  PS5 web file manager, NTFS &amp; network share browser, archive extractor, and PKG installer.<br>
  Powered by <b><a href="https://github.com/owendswang/ps5-web-file-manager">ps5-web-file-manager</a></b> &bull; Branded &amp; themed by <b><a href="https://github.com/Edigax">Edigax</a></b>.
</p>

> [!WARNING]
> **Testing Disclaimer:** Please test carefully before relying on new builds on your console. Jailbreak payloads interact directly with low-level PS5 kernel and system services and may cause **system instability, unexpected reboots, or kernel panics**.

<p align="center">
  <a href="https://github.com/Edigax/PS5-Nexus-Files/releases/latest"><img src="https://img.shields.io/github/v/release/Edigax/PS5-Nexus-Files?style=flat-square&color=F59E0B" alt="Latest Release" /></a>
  <a href="https://github.com/Edigax/PS5-Nexus-Files/actions"><img src="https://img.shields.io/github/actions/workflow/status/Edigax/PS5-Nexus-Files/verify.yml?style=flat-square" alt="Build Status" /></a>
</p>

## Why PS5 Nexus Files?

**PS5 Nexus Files** runs an HTTP web file manager directly on your console (`http://<ps5-ip>:5905/`) based on **owendswang/ps5-web-file-manager**, styled for the PS5 Nexus ecosystem:

- **Dedicated Home Screen tile (`NEXF00001`).** Automatically registers **PS5 Nexus Files** under **Media** on startup without colliding with other file managers.
- **Built for fast game dump & USB transfers.** Copy, move, rename, delete, edit text files, change Unix permissions, and calculate folder sizes across internal storage, M.2, USB, and read/write USB **NTFS** partitions.
- **Remote & archive tools.** Browse **SMB**, **FTP**, and **WebDAV** shares; upload or download `.tar` bundles from another browser on your network; preview images; install `.pkg` files; launch `.elf` payloads via `localhost:9021`; and extract `.7z`, `.zip`, `.rar`, `.tar`, `.gz`, `.xz`, `.zst`, and more using **`wfm-7zip-helper.elf`**.
- **PS5 Browser Fullscreen support.** Toggle fullscreen mode directly from the topbar inside the PS5 browser.

---

## Setup Instructions

1. Download **`ps5-nexus-files-v2.0.0.elf`** (and **`wfm-7zip-helper.elf`** if you want archive extraction) from [Releases](https://github.com/Edigax/PS5-Nexus-Files/releases/latest).
2. *(Optional for `.7z`/`.zip`/`.rar` extraction)* Copy **`wfm-7zip-helper.elf`** to `/data/wfm/wfm-7zip-helper.elf` on your PS5.
3. Send **`ps5-nexus-files-v2.0.0.elf`** to your jailbroken PS5 via `elfldr` (port `9021`) or add it to your **PS5 Nexus Loader** / **PS5 Nexus Manager** autoload sequence.
4. Open **PS5 Nexus Files** under **Media** on your PS5, or visit `http://<ps5-ip>:5905/` in a browser on the same local network.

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

Requires the [ps5-payload-dev/sdk](https://github.com/ps5-payload-dev/sdk) toolchain (`PS5_PAYLOAD_SDK`), CMake, GNU Make, Autoconf, Automake, Libtool, pkg-config, and Python 3:

```bash
git submodule update --init --recursive
export PS5_PAYLOAD_SDK=/opt/ps5-payload-sdk
make
```

---

## Credits

- **[owendswang](https://github.com/owendswang)** &mdash; [ps5-web-file-manager](https://github.com/owendswang/ps5-web-file-manager) &amp; [wfm-7zip-helper](https://github.com/owendswang/wfm-7zip-helper)
- **[john-tornblom](https://github.com/john-tornblom)** &mdash; [ps5-payload-sdk](https://github.com/ps5-payload-dev/sdk) toolchain &amp; `websrv`/`ftpsrv` references
- **[Edigax](https://github.com/Edigax)** &mdash; **PS5 Nexus Files** branding (`NEXF00001`), port `5905` configuration, theme palette &amp; icon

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

Licensed under the **GNU General Public License v3.0 or later** &mdash; see [LICENSE](./LICENSE).
