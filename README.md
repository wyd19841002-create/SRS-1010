# 星云 MAX（ZXSLC SR1010 Max）纯交换机固件 · 备料说明

> 状态：**仅备料，未提交仓库、未触发编译**。确认方案后再按文末步骤提交并手动触发 Actions。

## 1. 目标设备

| 项 | 值 |
|---|---|
| 机型 | ZTE ZXSLC SR1010 (Max) |
| SoC | ZX279133，aarch64 Cortex-A53，双核 A53，OPP 最高 1.4 GHz |
| 编译 profile | `zte_zxslc-sr1010-max` |
| 源码基线 | 上游 `fxfall/ZWRT` 的 **`next` 分支**（内核跟随源码，当前 7.3.8） |
| 固件品牌 | `WYD`（VERSION_DIST / VERSION_MANUFACTURER，镜像文件名前缀为 `WYD-...`） |
| 存储 | 16 MiB 内核槽 + 106 MiB 共享动态 UBI（单槽，无原厂双槽回退） |

## 2. 网口拓扑（已由 DTS + 串口启动日志核实）

- **DSA 交换芯片** RTL8372N，CPU 口 `lan-cpu0`（switch port@8，10G 内部链路），由内核自动挂桥，**不写进用户态 bridge ports**。
- **从口**：`lan1` `lan2` `lan3` `lan4`（port 4~7，RTL8224 2.5G PHY）。
- **独立 GE 主口**：`eth0`（NPPT / ZX279051 PHY）。

本固件把 `eth0 lan1 lan2 lan3 lan4` 全部桥进 `br-lan`，做二层透明交换；不做 NAT、不做路由、不发 DHCP。

## 3. 上次“网口全 DOWN”的根因复盘

上次交换版刷入后 `eth0/lan-cpu0/lan1~4` 全 DOWN、无 `br-lan`、无管理 IP。核对下来有四处问题：

1. **桥端口写成了空格字符串**：`uci set ...ports="$P"`，而 bridge 端口必须是 list（`uci add_list`）。netifd 解析失败 → 桥没绑上任何口。
2. **端口枚举正则不准**：`lan[0-9]*` 匹配不到真实的 `lan-cpu0`；且动态枚举依赖开机时各口就绪顺序，不可靠。
3. **上游 WAN 角色脚本后跑覆盖**：`99-zx279133-wan-ports` 会重新启用端口角色服务并向 firewall 写 include，把口角色改回 WAN/LAN。
4. **DHCP 客户端兜底**：上级不给地址时桥无 IP，无法登录。

本次对应修正：

- 端口用 `add_list` 写为 list，端口白名单固定 `eth0 lan1 lan2 lan3 lan4`，排除 `lan-cpu0`。
- 直接在 rootfs 放静态 `network` / `dhcp` / `firewall`，并覆盖 `board.d/02_network`，首次开机即生效，不靠运行时枚举。
- 兜底脚本放到最后执行（`999-switch-mode`），删除 WAN 角色 include、停用 `zx279133-wan-ports` / `odhcpd` / `mwan3`，关闭硬件流表。
- 管理地址改为**静态**，不再依赖上级 DHCP。

## 4. 管理地址（静态，可改）

| 项 | 值 |
|---|---|
| 管理 IP | `192.168.5.2` |
| 掩码 | `255.255.255.0` |
| 网关 | `192.168.5.1`（主路由） |
| DNS | `223.5.5.5` |

若主路由不是 `192.168.5.1` 网段，编译前改这三处文件里的 `ipaddr / netmask / gateway / dns`：

- `provision-switch/files/etc/config/network`
- `provision-switch/files/etc/board.d/02_network`
- `provision-switch/files/etc/uci-defaults/999-switch-mode`

## 5. 固件内容取舍

**保留**：基础系统、netifd、LuCI（Design 主题）、uhttpd、dropbear / SFTP、DSA 与 RTL8372N/RTL8224 驱动、NPU 二层转发基础（`zte-core`、`zte-client-limits`、`kmod-zte-npu`、`kmod-npu-tun`、`kmod-zte-fnoffload`、`kmod-nf-flow`、`kmod-nft-offload`）、CPU 频率调节（`autocore`、`cpufreq`、`luci-app-cpufreq`）、USB 存储、诊断工具 ethtool、MTD/UBI/NAND 工具、SEC/TRNG 基础加密。

### CPU 性能优化设置

- **调速器**：`performance`，锁满频 **1.4 GHz**（OPP 最高档 1400000 kHz，881000µV；档位 500/688/900/1000/1100/1200/1300/1400 MHz），避免调频延迟与转发抖动；需要省电降温时在 LuCI「CPU 频率调节」切回 `schedutil`。
- **频率范围**：min=max=1400000 kHz；配置文件 `/etc/config/cpufreq`，`global.set=1` 阻止上游默认 `schedutil(500/1000)` 覆盖。
- **软件包 steering**：保持上游关闭（`packet_steering=0`）。NPU 双硬件 RX 队列已由驱动各绑一个 CPU，再开软件 steering 反而增加调度开销。
- **CPU idle**：维持内核默认（ladder/menu），不强制禁止睡眠。

**裁掉（.config 显式置 n）**：

- SQM/QoS：`npu-qos`、`sqm-npu-policy`、`luci-app-zte-sqm`
- IPTV / PON / 槽位：`luci-app-zte-iptv`、`zte-iptv-msd`、`zte-iptv-omcproxy`、`luci-app-zte-pon`、`zte-pon-tools`、`luci-app-zte-fwslot`、`zte-fwslot`
- 路由/拨号：`ppp`、`ppp-mod-pppoe`、`odhcp6c`、`odhcpd-ipv6only`、`luci-proto-ppp/ipv6`
- VPN/隧道：WireGuard、IPsec/XFRM、GRE、IPIP、SIT、6in4/6rd/DS-Lite、VXLAN、MACsec
- 插件：homeproxy、sing-box、flowproxy、ZeroTier、lucky、DDNS、mwan3、UPnP、ttyd、ARP 绑定、iperf3、luci-app-firewall、cpufreq LuCI
- 附加文件系统工具：automount、e2fsprogs、f2fsck、mkf2fs、losetup

> 说明：`zte-wan-ports` 服务本体包随 target 默认带入，固件里保留该包但在开机兜底脚本中 **disable 其自启**，避免运行时改端口角色。

## 6. 文件清单（相对本目录）

```
.github/workflows/build-switch.yml                     # Actions 工作流（仅手动触发）
provision-switch/files/etc/config/network              # 静态桥接 + 管理 IP
provision-switch/files/etc/config/dhcp                 # 关闭 DHCPv4/v6/RA
provision-switch/files/etc/config/firewall             # 全 ACCEPT、关 NAT/流表
provision-switch/files/etc/config/cpufreq               # CPU 性能策略（performance 满频）
provision-switch/files/etc/board.d/02_network          # 覆盖上游板级网络初始化
provision-switch/files/etc/uci-defaults/999-switch-mode # 开机兜底（最后执行）
```

## 7. 仓库转公开（免费编译）

- GitHub Actions 标准 Linux runner 对**公开仓库免费**；私有仓库受每月免费分钟数限额。
- 转公开步骤：仓库 → **Settings → General → Danger Zone → Change visibility → Public**。
- **转公开前必查**：仓库内不得有明文宽带账号/密码、`gho_/ghp_` 令牌、私钥证书（`uhttpd.key` 等）、DDNS 密钥；历史提交也要一并排查（参考既往仓库体检脚本 `scan_secrets.py`）。
- 工作流只挂 `workflow_dispatch`，提交文件本身不会触发编译。

## 8. 当前部署状态

- 独立仓库：`wyd19841002-create/SRS-1010`（公开，默认分支 `main`）。
- 已入脱敏 overlay：`provision-switch/files/**`（network/dhcp/firewall/cpufreq/board.d/uci-defaults），已扫描无明文密钥、无私钥、无 DDNS/代理配置。
- **待补**：工作流文件当前以副本存于 `workflow/build-switch.yml`；GitHub Actions 只识别 `.github/workflows/` 下的文件。当前所用 token 仅有 `repo` scope、缺 `workflow` scope，无法直接创建正式工作流。两种补齐方式：
  1. 提供带 `workflow` scope 的 PAT（勾选 `repo` + `workflow`），把副本移入 `.github/workflows/build-switch.yml` 并删除副本；
  2. 在仓库网页手动新建 `.github/workflows/build-switch.yml`，粘贴本备料包内同名文件内容。
- **SG350H 不受影响**：其构建配置与旧 provision 仍留在原私有仓库 `ZWRT`，本次未改动。
- 补齐后在 Actions 页手动触发 `Build ZWRT Switch (ZTE ZXSLC SR1010 Max)`；产物为 `WYD-zte-zx279133-zte_zxslc-sr1010-max-squashfs-sysupgrade.bin` 与 `-initramfs.itb`，另附 `config-switch.txt`。

## 9. 刷机后验证项

- 串口/网口登录后：`ip addr show br-lan` 应有 `192.168.5.2/24`；`br-lan` 端口含 `eth0 lan1 lan2 lan3 lan4`。
- `bridge link` 看各口状态；接两个终端应能二层互通。
- `pgrep -a odhcpd`、`pgrep -a mwan3` 应无进程；`/etc/init.d/zx279133-wan-ports` 应为停用状态。
- CPU 频率：`cat /sys/devices/system/cpu/cpufreq/policy0/scaling_governor` 应为 `performance`；`scaling_cur_freq` 应为 1400000。
- 若 `eth0` 并入桥后不通（少数 NPPT 硬件场景），回退方案：把桥端口改为只 `lan1 lan2 lan3 lan4`，用任一 LAN 口直连管理。

## 10. 注意事项

- 单槽 UBI、无原厂双槽回退：建议**先刷 initramfs.itb 内存验证**网口与管理 IP 正常，再写 sysupgrade。
- 基线为上游 `next` 分支；若 next 后续改包名/拆包，需重新核对 `zte-core` 系列与端口名。
