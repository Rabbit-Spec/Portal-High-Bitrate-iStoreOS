<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Rabbit-Spec/Portal-High-Bitrate-iStoreOS/main/docs/readme-icon-dark.png" />
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Rabbit-Spec/Portal-High-Bitrate-iStoreOS/main/docs/readme-icon-light.png" />
    <img src="https://raw.githubusercontent.com/Rabbit-Spec/Portal-High-Bitrate-iStoreOS/main/docs/readme-icon-light.png" width="110" height="110" alt="Portal High Bitrate Icon" />
  </picture>
  <h1>Portal High Bitrate for iStoreOS</h1>
  <p><strong>解锁 PS Portal 局域网串流码率上限（OpenWrt / iStoreOS 原生插件）</strong></p>

  <p><img src="https://img.shields.io/badge/Version-0.0.2-00B4D8?style=flat-square" alt="Version" /> <img src="https://img.shields.io/badge/Platform-x86__64%20%7C%20ARM-7209B7?style=flat-square" alt="Platform" /> <img src="https://img.shields.io/badge/Format-ipk%20%7C%20apk-2496ED?style=flat-square" alt="Format" /> <img src="https://img.shields.io/badge/License-GPL--3.0-2EC4B6?style=flat-square" alt="License: GPL-3.0" /> <a href="https://space.bilibili.com/7135720"><img src="https://img.shields.io/badge/Bilibili-汤圆__Lyric-FB7299?style=flat-square" alt="Bilibili" /></a></p>
</div>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Rabbit-Spec/Portal-High-Bitrate-iStoreOS/main/docs/banner-dark.jpg" />
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Rabbit-Spec/Portal-High-Bitrate-iStoreOS/main/docs/banner-light.jpg" />
    <img src="https://raw.githubusercontent.com/Rabbit-Spec/Portal-High-Bitrate-iStoreOS/main/docs/banner-light.jpg" width="860" alt="Portal High Bitrate Banner" />
  </picture>
</p>

---

本项目基于 [Rabbit-Spec/Portal-High-Bitrate-ASUSGO](https://github.com/Rabbit-Spec/Portal-High-Bitrate-ASUSGO) 适配为原生 OpenWrt / iStoreOS 软件包，兼容 `fw4`（`nftables`）、`ipk` 与 `apk` 双包格式，以及 `x86_64` 与 `ARM`（`aarch64` / `armv7` 等）全架构路由器，且不在 `Makefile` 中引入 `kmod-*` 内核版本强依赖。

与容器方案不同，路由器宿主机直跑在无线接入点、交换芯片和桥接层所处的物理转发路径上，更容易受到高版本内核网卡卸载特性与防火墙规则重建的影响。为此，iStoreOS 原生版围绕以下机制做了针对性工程处理：

- **三档握手码率改写**：在 PS5 与 PS Portal 建立会话的瞬间识别并改写 `LaunchSpec` 握手包，提供 `65 Mbps`、`100 Mbps` 与 `200 Mbps` 三档目标码率，不修改主机或掌机固件。
- **双模式与串流状态追踪开关**：提供**直连模式**与**兼容模式**，直连模式下支持通过**串流状态追踪**（`--no-stream-track`）控制握手完成后的行为——关闭追踪时，引擎在注入完成约 2.2 秒后即释放 ARP 引导与 `nftables` 防护，让后续音视频与手柄控制流量完全绕过引擎直连转发。
- **Linux 6.12+ 分级 GRO 自动治理**：仅在目标网桥、成员口或 VLAN 底层物理口检测到 `rx-gro-list`、`rx-gro-hw` 或 `large-receive-offload`（`lro`）开启时介入，避免连续 `1226B` 握手包合并为 `2452B` 引发 `EMSGSIZE` 丢包与操控延迟；优先单独关闭上述三项并保留 `generic-receive-offload=on`（TCP GRO），仅在单独关闭失败或存在 `on [fixed]` 时才回退关闭 `gro`。`ifup`/无线重载热插拔时自动补检，服务停止时按 `gro` 优先顺序恢复原状（可通过 UCI `portalbitrate.main.disable_gro` 设为 `0` 关闭或 `force` 强制全关）。
- **MAC 自动学习与脏缓存失效**：仅需配置 `PS5` 与 `PS Portal` IP，引擎启动时及运行期自动解析目标 MAC，并在设备 IP 变更时自动清理旧网段遗留的 MAC 缓存。
- **系统集成与排错**：接入 `procd` 开机自启与 `iface`/`firewall` 热插拔事件，网络或防火墙重载时自动发送 `SIGUSR1` 恢复防绕行规则；LuCI 界面默认使用简体中文（支持一键切换英文），内置一键导出诊断报告（含内核卸载参数、流表、接口状态及最近日志）与清空日志功能。

## 目录结构

- `portalbitrate/`：核心 C 引擎源码（`src/portal_engine.c` 等）及 OpenWrt 集成脚本（`procd` 服务、`hotplug` 防护重建、UCI 默认配置、`ethtool` GRO 管理与状态查询脚本）；`src/nfqueue_linux.h` 已补充原生 `nft` 队列规则分支，按运行期能力探测启用。
- `luci-app-portalbitrate/`：LuCI JS 前端视图、`rpcd` `ubus` 后端接口、iStore 桌面入口清单（`/usr/share/portalbitrate/portalbitrate-plugin.json`）及简体中文翻译（`po/zh_Hans/portalbitrate.po`）。
- `app-meta-portalbitrate/`：提交至 `istoreos/openwrt-app-meta` 的软件中心元数据（`Makefile` 与 `256×256` `logo.png`）。
- `docs/`：README 使用的深浅色图标与宣传图资源。

## 上架提交流程

1. **源码编译（`linkease/openwrt-app-actions`）**  
   将 `portalbitrate/` 与 `luci-app-portalbitrate/` 复制到 `openwrt-app-actions` 仓库的 `applications/` 目录下提交 PR，通过 `Build IPKs` 工作流即可同时编出 `x86_64` 与 `ARM` 架构的 `.ipk` 和 `.apk` 产物。
2. **包仓库分发（`istoreos/istore-repo`）**  
   从编译产物中提取带版本号的 `portalbitrate`、`luci-app-portalbitrate` 与 `luci-i18n-portalbitrate-zh-cn`：`.ipk` 放入 `bin/packages/` 对应架构目录（`aarch64_cortex-a53`、`x86_64`、`all`），`.apk` 放入 `bin/apks/` 对应架构目录（`aarch64_generic`、`x86_64`、`all`），向 `pending` 分支提 PR 并附上本开源仓库地址。
3. **软件中心元数据（`istoreos/openwrt-app-meta`）**  
   将 `app-meta-portalbitrate/` 复制到 `openwrt-app-meta/applications/` 下提交 PR。
