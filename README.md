# LibWrt 京东云无线宝亚瑟 RE-SS-01 · Nikki 固件

`nikki` 分支基于 [LibWrt](https://github.com/LiBwrt/LibWrt) 的 `25.12-nss` 分支，为京东云无线宝亚瑟 RE-SS-01 构建内置 [OpenWrt-nikki](https://github.com/nikkinikki-org/OpenWrt-nikki) 的固件。

## 设备信息

| 项目 | 值 |
|---|---|
| 设备 | 京东云无线宝亚瑟 RE-SS-01 |
| SoC | Qualcomm IPQ6000 |
| Target | qualcommax / ipq60xx |
| 内存 / 闪存 | 512MB / 128G eMMC |
| 分区 | 2G 大分区 + Hugo Uboot |

## 内置功能

- **代理**：OpenWrt-nikki `2026.10.10`，内置 Mihomo Meta `v1.19.34`。
- **代理管理**：`luci-app-nikki`，包含订阅、配置、插件混入、cgroupv2 访问控制、日志和定时重启；附带简体中文翻译。
- **透明代理**：支持 Redirect、TPROXY 和 TUN，覆盖 IPv4 / IPv6，基于 firewall4 与 nftables。
- **内核支持**：`kmod-tun`、`kmod-dummy`、`kmod-inet-diag`、`kmod-nft-socket`、`kmod-nft-tproxy`。
- **异地组网**：VNT2。
- **DDNS**：DDNS-GO，使用 LibWrt 默认 ImmortalWrt 软件源。
- **界面**：Liquid 主题。

本分支已移除 Meow、Honk、doona、dae/daed、Run 安装器及其软件源、面板矩阵和专用构建工具链，取消 BTF、cgroup BPF、NFQUEUE 和旧 v2ray geodata 的显式选择。代理组件改为从 `nikkinikki-org/OpenWrt-nikki` feed 构建，并固定到提交 `aaf46bf02a9ab2b5a8ab3fcaa5f84c99e56585bf`。

## 默认登录信息

- 后台地址：`http://192.168.50.1`
- 用户名：`root`
- 密码：`admin@cd`

## 使用 Nikki

1. 进入 LuCI「服务 → Nikki」，在「订阅」中添加机场订阅，或在「配置」中导入/编辑 Mihomo 配置。
2. 在「应用」中启用 Nikki 服务，并按需启用透明代理和访问控制。
3. 使用 LuCI 内置入口打开面板页面，或通过 Nikki 的 API 地址 `http://192.168.50.1:9090` 访问。

默认监听端口为 HTTP `8080`、SOCKS `1080`、混合代理 `7890`、Redirect `7891`、TPROXY `7892`、DNS `1053` 和 API `9090`。Nikki 服务默认关闭，首次使用需要先填写有效订阅或配置后再启动。

配置与状态保存在 `/etc/nikki/`，UCI 设置在 `/etc/config/nikki`，运行配置为 `/etc/nikki/run/config.yaml`，日志位于 `/var/log/nikki/`。升级固件时会保留 `/etc/nikki/` 和 `/etc/config/nikki`。

## 固件产物

每次构建产出一套 Nikki 固件，包含两个镜像：

- **`nikki-*-squashfs-factory.bin`**：Hugo U-Boot 首次刷入。
- **`nikki-*-squashfs-sysupgrade.bin`**：LuCI 在线升级。

RE-SS-01 内核使用 LZMA FIT 压缩，保留设备定义的 `6144k` 内核上限和 factory 根文件系统偏移。构建会检查 Nikki、Mihomo 和中文翻译软件包，检查 nftables、TUN、dummy、inet-diag、cgroup 和 socket cgroup 内核支持，并拒绝旧代理组件进入固件。

Actions Artifact 名称为 `jdcloud_re-ss-01_nikki`，Release 标签为 `nikki-v<构建编号>`。同时附带软件包清单、完整构建配置、版本记录和 `nikki-SHA256SUMS`。构建失败时，`nikki-diagnostics` Artifact 保存编译日志、配置日志及构建配置。

## 触发编译与更新

- 推送到 `nikki` 分支会自动触发构建。
- 手动触发：Actions → `Build LibWrt JDCloud RE-SS-01 Nikki` → `Run workflow`，选择 `nikki` 分支。
- 更新 Nikki 时，同步修改工作流中的 `NIKKI_COMMIT`、`NIKKI_VERSION` 和 `MIHOMO_VERSION`。工作流会检查 feed 提交及软件包版本是否与这些值一致。

## 文件结构

```text
.
├── .github/workflows/build.yml   # Nikki 构建与发布
├── .config                       # 设备、Nikki、Mihomo 和透明代理模块配置
├── diy.sh                        # IP、密码、Liquid 主题和内核压缩
└── README.md
```
