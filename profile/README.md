<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../assets/osmund-wordmark-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="../assets/osmund-wordmark-light.svg">
  <img src="../assets/osmund-wordmark-light.svg" alt="OSmund" height="64">
</picture>

### No ads. No telemetry. Local AI.
**Built for you. Approved for work.** — Proudly British OS delta layer for **Ubuntu 26.04 LTS**, **Explorer-free Windows 11**, and **Headless AI nodes**.

<img src="../assets/osmund-og-card.png" alt="OSmund — Built for you. Approved for work. Dark and Light out of the box." width="100%">

**[osmund.uk](https://osmund.uk)** · **[osmund.dev](https://osmund.dev)** · **[@OSmundDev](https://x.com/OSmundDev)** · **[Shared Core](https://github.com/osmund-os/core)** · **[Latest Linux Release](https://github.com/osmund-os/obuntu/releases/latest)** · **[Latest Windows Release](https://github.com/osmund-os/obuntu-windows/releases/latest)**

---

## Repositories

| Repository | What lives here |
|---|---|
| **[osmund-os/core](https://github.com/osmund-os/core)** | Shared delta-layer core: OSmund brand kit & 4K wallpapers, **Admiralty Dark** & **White Cliffs of Dover Light** theme generator, canonical MCP & Computer-Use contract (`takeover_grace_ms: 2500` + human safety gates), Cyber Essentials Plus v3.3.1 controls, and unified `osmund` CLI spec. |
| **[osmund-os/obuntu](https://github.com/osmund-os/obuntu)** | **Ubuntu 26.04.1 LTS** workstation delta: Hyprland + Quickshell, GPG-signed multi-arch APT repo, bootable Btrfs GRUB rollback, zero-RAM CVE scanning, local-first AI + Wayland computer control (`waypilot-core`), `<2 GiB` `amd64`/`arm64` ISOs, and website. |
| **[osmund-os/obuntu-windows](https://github.com/osmund-os/obuntu-windows)** | **Windows 11** workstation delta: Explorer-free native Rust + Quickshell desktop (`0 MB` Explorer RAM), 22+ Windows AI/telemetry policies disabled, full Linux-parity `obuntu-local` & `obuntu-computer` MCP servers, and Inno/WinGet packaging. |
| **[osmund-os/obuntu-ai](https://github.com/osmund-os/obuntu-ai)** | Open-source local AI training pipelines, benchmarks, and hardware-tuned inference tooling. |
| **[osmund-os/obuntu-cloud](https://github.com/osmund-os/obuntu-cloud)** | Optional open-source fleet compliance & signed policy sync. |
| **[osmund-os/homebrew-obuntu](https://github.com/osmund-os/homebrew-obuntu)** | Official macOS Homebrew tap (`brew install --cask osmund-os/obuntu/try-obuntu`) for Apple Silicon Macs. |
| **[osmund-os/.github](https://github.com/osmund-os/.github)** | Organization profile, community health files, and shared branding assets. |

---

## What makes OSmund different

- **Untouched upstream OS underneath, thin delta layer on top.** On Ubuntu 26.04 LTS, `/etc/os-release`, the Canonical kernel, and official security updates stay 100% untouched. On Windows 11, official Windows Update stays intact while `explorer.exe`, Recall, Copilot, and consumer telemetry are stripped out cleanly.
- **Admiralty Dark & White Cliffs of Dover Light out of the box.** Coordinated British dark and light themes synced across Linux, Windows, and Web from a single manifest in [`osmund-os/core`](https://github.com/osmund-os/core).
- **Zero telemetry and Cyber Essentials Plus v3.3.1 ready.** Telemetry daemons removed/pinned out, browsers and CLIs hardened, LUKS2/BitLocker + Secure Boot + host firewall + CVE evidence exports ready for work compliance.
- **Local-first AI & human-first Computer Use.** Local AI that sleeps at 0% idle, 4-tier VRAM/RAM/NVMe GGUF tuning, and semantic AT-SPI2/Win32/OCR desktop automation with a mandatory pre-takeover grace countdown (`takeover_grace_ms: 2500`), instant mouse-yank override, and `Esc Esc` kill switch.

---

## Licensing & Transparency

- **Open Source:** MIT Licensed (£0).
- **Code Signing & Privacy:** Every release binary and ISO ships with verifiable `SHA256SUMS` built exclusively on public GitHub-hosted runners.
