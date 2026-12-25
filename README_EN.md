<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Rabbit-Spec/Portal-High-Bitrate-iStoreOS/main/docs/readme-icon-dark.png" />
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Rabbit-Spec/Portal-High-Bitrate-iStoreOS/main/docs/readme-icon-light.png" />
    <img src="https://raw.githubusercontent.com/Rabbit-Spec/Portal-High-Bitrate-iStoreOS/main/docs/readme-icon-light.png" width="110" height="110" alt="Portal High Bitrate Icon" />
  </picture>
  <h1>Portal High Bitrate for iStoreOS</h1>
  <p><strong>Unlock the PS Portal local streaming bitrate limit (OpenWrt / iStoreOS native plugin)</strong></p>

  <p><img src="https://img.shields.io/badge/Version-0.1.1-00B4D8?style=flat-square" alt="Version" /> <img src="https://img.shields.io/badge/Platform-x86__64%20%7C%20ARM-7209B7?style=flat-square" alt="Platform" /> <img src="https://img.shields.io/badge/Format-ipk%20%7C%20apk-2496ED?style=flat-square" alt="Format" /> <img src="https://img.shields.io/badge/License-GPL--3.0-2EC4B6?style=flat-square" alt="License: GPL-3.0" /> <a href="https://space.bilibili.com/7135720"><img src="https://img.shields.io/badge/Bilibili-汤圆__Lyric-FB7299?style=flat-square" alt="Bilibili" /></a></p>
  <p><a href="./README.md">简体中文</a> | <strong>English</strong></p>
</div>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Rabbit-Spec/Portal-High-Bitrate-iStoreOS/main/docs/banner-dark.jpg" />
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Rabbit-Spec/Portal-High-Bitrate-iStoreOS/main/docs/banner-light.jpg" />
    <img src="https://raw.githubusercontent.com/Rabbit-Spec/Portal-High-Bitrate-iStoreOS/main/docs/banner-light.jpg" width="860" alt="Portal High Bitrate Banner" />
  </picture>
</p>

---

This project packages an independently implemented pure C forwarding engine as a native OpenWrt / iStoreOS plugin, supporting `fw4` (`nftables`) and both `.ipk` and `.apk` package formats. The source builds for `x86_64` and `ARM` (`aarch64` / `armv7`, etc.) without adding hard `kmod-*` kernel-version dependencies in `Makefile`. It is listed in the official iStoreOS App Center (iStore), where `x86_64` and `aarch64` devices can install it directly by searching **PS Portal 码率增强** / **Portal High Bitrate**.

Unlike container deployments, a native router plugin runs directly on the physical forwarding path alongside the wireless AP, switch silicon, and Linux bridge, making it more sensitive to NIC receive offloads on newer kernels and firewall rule reloads. While running, the service installs temporary anti-bypass firewall rules on the bridge/router path and adjusts GRO offload features only when needed; stopping the service cleans up those rules and restores the original offload state. Key design choices include:

- **Three bitrate profiles at handshake**: Intercepts and rewrites `LaunchSpec` during session setup between the PS5 and PS Portal with `65 Mbps`, `100 Mbps`, or `200 Mbps` targets, without modifying console or handheld firmware.
- **Dual modes and stream-tracking toggle**: Supports **Direct** and **Compat** modes. In Direct mode, **Stream Tracking** (`--no-stream-track`) controls post-handshake behavior: when disabled, the engine releases ARP steering and temporary anti-bypass guards roughly 2.2 seconds after injection so all subsequent media and control traffic flows directly between devices. In Compat mode, the `nat_flow.h` flow table uses TCP `FIN`/`RST` state-aware expiry.
- **Pure C forwarding path and topology guards**: Uses `recvmmsg` batched reads, `PACKET_QDISC_BYPASS`, and non-fatal fallback on `SO_SNDBUFFORCE` for older kernels. Includes Direct-mode inbound fallback forwarding with a handoff drain window, throttled roaming ARP replies, and neighbor protection for bypass-gateway / AP topologies.
- **Tiered GRO mitigation on Linux 6.12+**: Intervenes only when `rx-gro-list`, `rx-gro-hw`, or `large-receive-offload` (`lro`) is enabled on the target bridge, its member ports, or 1-level VLAN parent devices, preventing consecutive `1226B` handshake packets from coalescing into `2452B` and triggering `EMSGSIZE` drops or input lag. Prefers disabling only those three flags while keeping `generic-receive-offload=on` (TCP GRO), falling back to disabling `gro` only when individual disables fail or report `on [fixed]`. Re-checks automatically on `ifup`/wireless reloads and restores in `gro`-first order on stop (configurable via UCI `portalbitrate.main.disable_gro`: `auto`, `0`, or `force`).
- **Automatic MAC learning and DHCP drift reconciliation**: Requires only the `PS5` and `PS Portal` IPv4 addresses. Target MACs are resolved at startup and refreshed at runtime, clearing stale entries when an IP changes; before launching, `portalbitrate.init` checks saved MACs against `/proc/net/arp` and `/tmp/dhcp.leases` and updates UCI if an IP uniquely drifted.
- **Connection Diagnostics**: The LuCI modal provides 6 read-only environment checks (route/subnet topology, guard and flow offload, zero-dependency `--probe-ps5` check, Portal/MAC check, NIC GRO/LRO and MTU, IPv6 dual-stack warning) plus a 6-step handshake trace (60s window extended on activity, L2 short-circuit decision tree, L3 NFQUEUE mapping, and quick switch to Compat mode) with one-click redacted diagnostic copy (public IPv4/IPv6 and access tokens stripped).
- **System integration and diagnostics**: Integrates with `procd` for boot startup and `iface`/`firewall` hotplug events, sending `SIGUSR1` to restore temporary anti-bypass rules after network or firewall reloads. The LuCI UI defaults to Simplified Chinese with one-click English switching and updates its header icon live to match light/dark themes on Argon, MaoFan, and Bootstrap. With debug mode enabled (`debug=1`), low-level `[DEBUG]` lines are persisted to `engine.log`, accompanied by one-click diagnostic export (offload flags, flowtables, interface state, and recent logs) and log clearing.

## Repository Layout

- `portalbitrate/`: Core C engine sources (`src/` with `portal_engine.c`, `portal_config.h`, `nat_flow.h`, `platform_linux.h`, `nfqueue_linux.h`, and `router_daemon.h`, compiled with `-DPORTAL_ROLE_GATEWAY -DPORTAL_ENABLE_NFQUEUE` in `Makefile`) plus OpenWrt integration scripts (`procd` init, `hotplug` guard refresh, UCI defaults, `ethtool` GRO helper, and status reporting). `src/nfqueue_linux.h` supports both native `nft` and `iptables` backends based on runtime probing.
- `luci-app-portalbitrate/`: LuCI JS view, `rpcd` `ubus` backend (kept `0755` executable with a `chmod 0755` safeguard in `postinst`), iStore desktop entry manifest (`/usr/share/portalbitrate/portalbitrate-plugin.json`), and Simplified Chinese translations (`po/zh_Hans/portalbitrate.po`).
- `app-meta-portalbitrate/`: App Center metadata (`Makefile` and `256×256` `logo.png`) submitted to `istoreos/openwrt-app-meta`.
- `docs/`: Light and dark icons and banner assets used by the READMEs.

## Publishing Workflow

Submit a single PR to `apps/portalbitrate/` in [`istoreos/istoreos-app-hub`](https://github.com/istoreos/istoreos-app-hub/tree/main/apps/portalbitrate) containing updated `portalbitrate/`, `luci-app-portalbitrate/`, and `app-meta-portalbitrate/` directories (with mappings in `syncapps.yaml`). Once merged, upstream handles syncing, `.ipk` / `.apk` builds, and App Center metadata automatically.

## Author & License

- **Author**: [Rabbit-Spec](https://github.com/Rabbit-Spec)
- **Bilibili**: [汤圆_Lyric](https://space.bilibili.com/7135720)
- **Other Platforms**:
  - ASUSWRT Router: https://github.com/Rabbit-Spec/Portal-High-Bitrate-ASUSGO
  - Docker / NAS: https://github.com/Rabbit-Spec/Portal-High-Bitrate-Docker
  - macOS Standalone: https://github.com/Rabbit-Spec/Portal-High-Bitrate-macOS
- **License**: Open-sourced under the GPL-3.0 license.
- **Attribution**: The PS Portal handshake bitrate field concept was inspired by [atameric/ps5-portal-high-bitrate](https://github.com/atameric/ps5-portal-high-bitrate). The C forwarding engine and iStoreOS / OpenWrt native plugin in this project are independent implementations with no code reused from upstream.
