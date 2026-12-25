<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Rabbit-Spec/Portal-High-Bitrate-iStoreOS/main/docs/readme-icon-dark.png" />
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Rabbit-Spec/Portal-High-Bitrate-iStoreOS/main/docs/readme-icon-light.png" />
    <img src="https://raw.githubusercontent.com/Rabbit-Spec/Portal-High-Bitrate-iStoreOS/main/docs/readme-icon-light.png" width="110" height="110" alt="Portal High Bitrate Icon" />
  </picture>
  <h1>Portal High Bitrate for iStoreOS</h1>
  <p><strong>解锁 PS Portal 局域网串流码率上限（OpenWrt / iStoreOS 原生插件）</strong></p>

  <p><img src="https://img.shields.io/badge/Version-0.1.1-00B4D8?style=flat-square" alt="Version" /> <img src="https://img.shields.io/badge/Platform-x86__64%20%7C%20ARM-7209B7?style=flat-square" alt="Platform" /> <img src="https://img.shields.io/badge/Format-ipk%20%7C%20apk-2496ED?style=flat-square" alt="Format" /> <img src="https://img.shields.io/badge/License-GPL--3.0-2EC4B6?style=flat-square" alt="License: GPL-3.0" /> <a href="https://space.bilibili.com/7135720"><img src="https://img.shields.io/badge/Bilibili-汤圆__Lyric-FB7299?style=flat-square" alt="Bilibili" /></a></p>
  <p><strong>简体中文</strong> | <a href="./README_EN.md">English</a></p>
</div>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Rabbit-Spec/Portal-High-Bitrate-iStoreOS/main/docs/banner-dark.jpg" />
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Rabbit-Spec/Portal-High-Bitrate-iStoreOS/main/docs/banner-light.jpg" />
    <img src="https://raw.githubusercontent.com/Rabbit-Spec/Portal-High-Bitrate-iStoreOS/main/docs/banner-light.jpg" width="860" alt="Portal High Bitrate Banner" />
  </picture>
</p>

---

本项目采用独立实现的纯 C 转发引擎，针对 OpenWrt / iStoreOS 适配为原生软件包，兼容 `fw4`（`nftables`）与 `.ipk` / `.apk` 双包格式。源码支持 `x86_64` 与 `ARM`（`aarch64` / `armv7` 等）架构编译，`Makefile` 不引入 `kmod-*` 内核版本强依赖；插件已上架 iStoreOS 软件中心（iStore），`x86_64` 与 `aarch64` 设备可直接搜索 **PS Portal 码率增强** 安装。

与容器方案不同，路由器宿主机直跑在无线接入点、交换芯片和桥接层所处的物理转发路径上，更容易受到高版本内核网卡卸载特性与防火墙规则重建的影响。服务运行期间会在网桥/防火墙层下发临时防绕行规则并按需调整 GRO 卸载项，停止服务时自动清理规则并恢复原状。围绕这些约束，iStoreOS 原生版实现了以下机制：

- **三档握手码率改写**：在 PS5 与 PS Portal 建立会话的瞬间识别并改写 `LaunchSpec` 握手包，提供 `65 Mbps`、`100 Mbps` 与 `200 Mbps` 三档目标码率，不修改主机或掌机固件。
- **双模式与串流状态追踪开关**：提供**直连模式**与**兼容模式**。直连模式下可通过**串流状态追踪**（`--no-stream-track`）控制握手后的行为：关闭追踪时，引擎在注入完成约 2.2 秒后释放 ARP 引导与临时防绕行护栏，后续音视频与手柄控制流量完全绕过引擎直连转发；兼容模式的 `nat_flow.h` 会话表支持 TCP `FIN`/`RST` 状态感知超时回收。
- **纯 C 转发路径与拓扑适配**：Linux 侧启用 `recvmmsg` 批收、`PACKET_QDISC_BYPASS` 与 `SO_SNDBUFFORCE`（旧内核自动非致命降级）；补齐直连模式入向兜底转发与切换排空窗口、漫游 ARP 节流补发，并在旁路网关或 AP 拓扑下避免误伤无关邻居。
- **Linux 6.12+ 分级 GRO 自动治理**：仅在目标网桥、成员口或 VLAN 底层物理口检测到 `rx-gro-list`、`rx-gro-hw` 或 `large-receive-offload`（`lro`）开启时介入，避免连续 `1226B` 握手包合并为 `2452B` 引发 `EMSGSIZE` 丢包与操控延迟；优先单独关闭上述三项并保留 `generic-receive-offload=on`（TCP GRO），仅在单独关闭失败或存在 `on [fixed]` 时才回退关闭 `gro`。`ifup`/无线重载热插拔时自动补检，停止服务时按 `gro` 优先顺序恢复原状（可通过 UCI `portalbitrate.main.disable_gro` 设为 `auto`、`0` 关闭或 `force` 强制全关）。
- **MAC 自动学习与启动前 DHCP 漂移纠偏**：仅需配置 `PS5` 与 `PS Portal` IP，引擎启动时及运行期自动解析目标 MAC，并在设备 IP 变更时自动清理旧网段遗留的 MAC 缓存；`portalbitrate.init` 启动前若已存 MAC 且原 IP 失联或被占用，会按 `/tmp/dhcp.leases` 唯一命中结果自动更新 UCI IP 再拉起引擎。
- **连接诊断**：LuCI 弹窗提供 6 项只读基础环境检查（路由与网段拓扑、护栏与硬件卸载、零依赖 `--probe-ps5` 验活、Portal 与 MAC 校验、网卡 GRO/LRO 与 MTU、IPv6 双栈预警）和 6 步连接过程追踪（60 秒窗口活动顺延、L2 短路决策树与三层 NFQUEUE 专属映射、快捷切换兼容模式），支持一键复制自动脱敏（隐藏公网 IPv4/IPv6 与访问令牌）的诊断信息。
- **系统集成与排错**：接入 `procd` 开机自启与 `iface`/`firewall` 热插拔事件，网络或防火墙重载时自动发送 `SIGUSR1` 恢复临时防绕行规则。LuCI 界面默认使用简体中文（支持一键切换英文），标题图标跟随 Argon / MaoFan / Bootstrap 主题深浅色实时切换。开启调试模式（`debug=1`）时，底层 `[DEBUG]` 明细统一落盘至 `engine.log`；内置一键导出诊断报告（含内核卸载参数、流表、接口状态及最近日志）与清空日志功能。

## 目录结构

- `portalbitrate/`：核心 C 引擎源码（`src/` 含 `portal_engine.c`、`portal_config.h`、`nat_flow.h`、`platform_linux.h`、`nfqueue_linux.h`、`router_daemon.h`，`Makefile` 编译期启用 `-DPORTAL_ROLE_GATEWAY -DPORTAL_ENABLE_NFQUEUE`）及 OpenWrt 集成脚本（`procd` 服务、`hotplug` 防护重建、UCI 默认配置、`ethtool` GRO 管理与状态查询脚本）；`src/nfqueue_linux.h` 提供原生 `nft` 与 `iptables` 双分支，按运行期能力探测启用。
- `luci-app-portalbitrate/`：LuCI JS 前端视图、`rpcd` `ubus` 后端接口（安装时保证 `0755` 可执行权限并在 `postinst` 兜底）、iStore 桌面入口清单（`/usr/share/portalbitrate/portalbitrate-plugin.json`）及简体中文翻译（`po/zh_Hans/portalbitrate.po`）。
- `app-meta-portalbitrate/`：提交至 `istoreos/openwrt-app-meta` 的软件中心元数据（`Makefile` 与 `256×256` `logo.png`）。
- `docs/`：README 使用的深浅色图标与宣传图资源。

## 上架提交流程

统一向 [`istoreos/istoreos-app-hub`](https://github.com/istoreos/istoreos-app-hub/tree/main/apps/portalbitrate) 的 `apps/portalbitrate/` 目录提交 PR，同步更新 `portalbitrate/`、`luci-app-portalbitrate/` 与 `app-meta-portalbitrate/` 三个目录（并在 `syncapps.yaml` 维护映射）。合入后由上游自动同步构建 `.ipk` / `.apk` 产物并更新软件中心元数据，无需再分别向 `openwrt-app-actions` 与 `openwrt-app-meta` 提 PR。

## 作者与开源协议

- **作者**：[Rabbit-Spec](https://github.com/Rabbit-Spec)
- **Bilibili**：[汤圆_Lyric](https://space.bilibili.com/7135720)
- **其他平台版本**：
  - ASUSWRT 路由器：https://github.com/Rabbit-Spec/Portal-High-Bitrate-ASUSGO
  - Docker / NAS：https://github.com/Rabbit-Spec/Portal-High-Bitrate-Docker
  - macOS 独立版：https://github.com/Rabbit-Spec/Portal-High-Bitrate-macOS
- **开源协议**：本项目基于 GPL-3.0 协议开源。
- **协议致谢**：PS Portal 握手阶段码率字段原理受 [atameric/ps5-portal-high-bitrate](https://github.com/atameric/ps5-portal-high-bitrate) 启发；本项目的底层 C 转发引擎与 iStoreOS / OpenWrt 原生插件均为独立实现，未复用上游代码。
