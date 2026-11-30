# Netcore N30 Pro — ImmortalWrt 25.12.2 满血纯净版云编译仓库

基于官方 `immortalwrt/immortalwrt` 稳定版 **`v25.12.2`**，适配 **磊科 Netcore N30 Pro（MT7981B / 512MB RAM / 128MB SPI-NAND）** 完整硬件特性。

## 硬件与功能清单
- **完整硬件支持**（基于上游 PR #24316 适配至 `v25.12.2`）：
  - 全部 5 个千兆网口：`LAN1`~`LAN4` + `WAN (eth1)`
  - `USB 3.0`（GPIO 23 5V VBUS 供电开启）+ USB 状态灯（GPIO 13）
  - 2.4G / 5G Wi-Fi 6（`kmod-mt7915e` + `kmod-mt7981-firmware` + `mt7981-wo-firmware` + `wpad-openssl`，支持 WPA2/WPA3）
- **预装软件（精简纯净）**：
  - 基础中文：`luci`、`luci-ssl`、`luci-i18n-base-zh-cn`、`default-settings-chn`
  - 代理：`luci-app-homeproxy`、`luci-i18n-homeproxy-zh-cn`、`sing-box` 及全部必需内核模块（`kmod-tun`、`kmod-nft-tproxy`、`kmod-nft-socket`、`kmod-inet-diag`、`kmod-netlink-diag`）
  - USB 存储与共享：`kmod-usb3`、`kmod-usb-storage`、`kmod-usb-storage-uas`、`kmod-fs-ext4`、`kmod-fs-exfat`、`kmod-fs-ntfs3`、`block-mount`、`usbutils`、`e2fsprogs`、`luci-app-samba4`（含中文）
  - 网页终端：`ttyd`、`luci-app-ttyd`（含中文）

## 触发云编译
1. 将本目录文件推送至你的 GitHub 仓库（如 `netcore-n30pro-immortalwrt`）。
2. 在 GitHub 仓库页面点击 **Actions** -> **Build ImmortalWrt 25.12.2 for Netcore N30 Pro** -> **Run workflow**。
3. 等待约 40~55 分钟，编译产物将自动发布在仓库的 **Releases** 与 Actions **Artifacts** 中：
   - `*-netcore_n30-pro-squashfs-sysupgrade.itb`
   - `sha256sums`
   - `effective.config`
   - `*-netcore_n30-pro.manifest`

## 刷机前校验说明
- 仅使用支持 FIT-in-UBI 的 Yuzhii U-Boot（`mtd_layout` 保持 `default`）在 Web 界面刷入 `squashfs-sysupgrade.itb`。
- 刷机前请核对下载文件的 `SHA256` 与 `sha256sums` 完全一致，且绝对不要刷写 `BL2` 和 `Factory` 分区。
