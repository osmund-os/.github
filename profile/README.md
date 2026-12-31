<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../assets/osmund-wordmark-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="../assets/osmund-wordmark-light.svg">
  <img src="../assets/osmund-wordmark-light.svg" alt="OSmund" height="64">
</picture>

### No ads. No telemetry. Local AI.
**Built for you. Approved for work.** — Proudly British shared-core OS layer for **Ubuntu 26.04 LTS**, **Explorer-free Windows 11**, **Headless AI nodes**, and **zero-Wine native macOS/Windows app runtimes**.

<img src="../assets/osmund-og-card.png" alt="OSmund — Built for you. Approved for work. Dark and Light out of the box." width="100%">

**[osmund.uk](https://osmund.uk)** · **[Main Monorepo](https://github.com/osmund-os/osmund)** · **[Trust & Zero-Backdoor Charter](https://github.com/osmund-os/osmund/blob/main/TRUST.md)** · **[@OSmundDev on X](https://x.com/OSmundDev)** · **[hello@osmund.uk](mailto:hello@osmund.uk)**

---

## Core Repositories

| Repository | What lives here |
|---|---|
| **[osmund-os/osmund](https://github.com/osmund-os/osmund)** | **Flagship monorepo:** `#![forbid(unsafe_code)]` Rust shared traits (`osmund-core`, `osmund-mcp`, `osmund-doctor-core`), 72-component shared Quickshell UI, **Admiralty Dark** & **White Cliffs of Dover Light** palettes, Linux/Windows/Headless deltas, zero-Wine `mac-aot` & `win-aot` native runtimes, local AI hub, and [`osmund.uk`](https://osmund.uk). |
| **[osmund-os/osmund-wm](https://github.com/osmund-os/osmund-wm)** | **Alpha.** Wayland tiling compositor in Bloodlang with Hyprland config/IPC compatibility and built-in MCP control. Not ready as a real login session yet. |
| **[osmund-os/osmund-shell](https://github.com/osmund-os/osmund-shell)** | **Alpha.** Desktop shell in pure Bloodlang that runs OSmund's own Quickshell QML. Not yet a general Quickshell replacement. |
| **[osmund-os/flea](https://github.com/osmund-os/flea)** | Ultra-fast GPU-accelerated file manager & launcher for Linux and Windows. |
| **[osmund-os/.github](https://github.com/osmund-os/.github)** | Organization profile, community health files, and canonical brand assets. |

*(Legacy transitional repositories `obuntu`, `obuntu-windows`, `obuntu-ai`, `obuntu-cloud`, and `homebrew-obuntu` remain online to preserve zero-breakage upgrades for existing machines while consolidating into `osmund-os/osmund`.)*

---

## What makes OSmund different

- **Untouched upstream OS underneath, lean delta layer on top.** On Ubuntu 26.04 LTS (`1.2 GB` idle RAM), `/etc/os-release`, the Canonical kernel, and official security updates stay untouched. On Windows 11 (`0 MB` Explorer RAM), Windows Update, Defender, and BitLocker stay intact while `explorer.exe`, Recall, Copilot, and 22+ telemetry policies are stripped cleanly (100% reversible).
- **Headless AI nodes under `400 MB` RAM.** Tailscale-only zero-public-ports, non-root Bubblewrap sandboxes, LUKS2 + optional TPM2 unlock, and deferred restarts for spare PCs and cloud VPSs.
- **Admiralty Dark & White Cliffs of Dover Light out of the box.** Coordinated British dark and light themes synced across Linux, Windows, and [`osmund.uk`](https://osmund.uk) from a single manifest.
- **Local-first AI & human-first Computer Use.** Local AI sleeps at `0%` idle, tunes across 4 hardware tiers (VRAM/RAM/NVMe/RPC), and guards every MCP desktop action with a `2.5s` pre-takeover grace countdown, instant mouse-yank override, and `Esc Esc` kill switch.
- **Privacy, security, and zero backdoors.** 100% open-source, local-first, zero telemetry, and no central user server. Every line is auditable on GitHub, and we will reject any request to weaken security or insert backdoors — see [`TRUST.md`](https://github.com/osmund-os/osmund/blob/main/TRUST.md).

---

## Licensing & Transparency

- **Open Source:** MIT Licensed (£0 forever).
- **Code Signing & Privacy:** Signed APT metadata, verifiable `SHA256SUMS` built on public GitHub-hosted runners, and direct security contact at `security@osmund.uk`.
