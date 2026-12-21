---
title: "让 Android 的 USB tethering 在 macOS 上工作"
description:
    - 小米 10 Pro 开启 USB tethering 后 macOS 无法识别，因此我们可以制作一个 Magisk 模块，将 USB tethering 的协议从 RNDIS 换到 CDC-NCM。
author: "OakChaser"
minutes: 12
date: "2026-12-21"
tags:
    - Technical
    - Android
    - macOS
    - Magisk
    - Networking
---

## 背景知识

要想解释为什么它不能用，首先要知道它是怎样工作的。

USB tethering 功能可以大致理解为：手机在 USB 上虚拟出一张网卡。

当我们在设置中开启 USB tethering 开关并将手机连接到 Mac 后，大致会经历这样的流程：

1. 手机的系统通过 UsbManager / Tethering 选择一组 USB 功能。在我使用的手机上，它默认是 `sys.usb.config = rndis,none,adb`。`init` 收到属性变化后，会去操作 `/config/usb_gadget/g1/` 下的 `configfs`：把 RNDIS 功能和 ffs.adb 链接进配置，然后绑定 UDC。内核的 gadget 驱动会创建 rndis0 网卡，并通过 USB 描述符告诉主机：“我是一个 RNDIS 网络设备”。
2. Mac 通过 USB 枚举看到设备后，会根据接口的 class/subclass/protocol 去找驱动。RNDIS 是微软那套协议（接口 class 通常是 02/06/00），必须由主机驱动负责把 USB 包里的以太网帧还原成一张网卡。

然而到这里问题就出现了：macOS 原生只带 CDC-NCM 驱动，没有 RNDIS 驱动，因此不会出现对应的以太网网卡。

## 检查手机究竟能不能用 NCM

继续翻手机上的配置，注意到 MIUI 的 tethering 框架写死了用 RNDIS，而且只认 `rndis0`：

```bash
adb shell 'dumpsys tethering'
# tetherableNcmRegexs: []
# mUsbTetheringFunction: RNDIS
```

但翻一下高通平台自带的 USB init 脚本，发现手机其实**本身就有 NCM 能力**：

```text
/vendor/etc/init/hw/init.qcom.usb.rc
  mkdir /config/usb_gadget/g1/functions/ncm.0
  on property:sys.usb.config=ncm,adb ...
  on property:sys.usb.config=ncm ...
```

`/config/usb_gadget/g1/functions/ncm.0` 也已经存在，只是当前配置 `configs/b.1/` 里没有把它链接进去。因此在我使用的手机上，并不需要魔改内核，只要绕过 MIUI 的 tethering 框架，手动把 USB composition 切到 `ncm,adb` 就行。

## 尝试切换 USB 组合

首先需要在手机设置里关掉系统自带的「USB tethering」，避免 tethering 服务在后台把 USB 配置改回 RNDIS。

切换本身是通过 init 的属性触发器完成的。

```bash
setprop sys.usb.config none
sleep 2
setprop sys.usb.config ncm,adb
```

这里注意要先切换到 none。init 的配置脚本需要先解绑 UDC、清掉旧链接，再链接 `ncm.0` 和 `ffs.adb`；直接切换容易留下旧配置

由于这会影响 adb，因此上面的命令在 termux 中执行

完成后，手机上会出现名为 `usb0` 的网卡，Mac 上则出现了一个新的以太网服务：

```text
Hardware Port: Mi 10 Pro
Device: en8
Ethernet Address: ...
```

到这里就连接成功了，但由于手机没有 DHCP 服务，Mac 并没有获得 IP。

## 配置手机网络

先给 `usb0` 设置地址：

```bash
ip link set usb0 up
ip addr add 192.168.233.1/24 dev usb0
```

Android 和普通 Linux 发行版不太一样：它默认没有「查 main 表」的兜底规则，最后一条规则是 `32000: from all unreachable`，所以只加 main 表路由是不行的，必须自己加策略路由。

这里使用独立的表 `120` 和三个不会和系统 tethering 冲突的优先级：

```bash
# 120 表：usb0 网段和广播路由
ip route replace 192.168.233.0/24 dev usb0 scope link table 120
ip route replace 255.255.255.255/32 dev usb0 scope link table 120

# 20400：发往 255.255.255.255（DHCP 回复）走 120
ip rule add priority 20400 to 255.255.255.255 lookup 120
# 20500：回给 Mac 地址的包走 120
ip rule add priority 20500 to 192.168.233.0/24 lookup 120
# 21500：从 usb0 进来的转发流量查移动数据上游表
ip rule add priority 21500 iif usb0 lookup rmnet_data3
```

起初使用优先级 `21000` 时，和系统 tethering 分给 `wlan1` 的优先级冲突了，导致关掉热点开关后对应的规则会被系统自动清理掉，因此改成了 `21500`

接着配置转发和 NAT：

```bash
iptables -I FORWARD 1 -i usb0 -j ACCEPT
iptables -I FORWARD 1 -o usb0 -m state --state RELATED,ESTABLISHED -j ACCEPT
iptables -t nat -I POSTROUTING 1 -s 192.168.233.0/24 ! -o usb0 -j MASQUERADE
```

MASQUERADE 不写死上游接口，用 `! -o usb0`，这样上游从 `rmnet_data3` 变成别的 `rmnet_data*` 也不用改规则；上游接口名则通过解析 `ip route show table all` 动态获取。

## DHCP：为什么最后自己写了一个

手机需要在 `usb0` 上应答 Mac 的 DHCP 请求。最自然的想法是用现成的 `dnsmasq`，但马上遇到了第一个问题：

```text
dnsmasq: failed to bind DHCP server socket: Address already in use
```

查了一下：

```bash
netstat -lnup | grep ':67 '
# udp 0 0 0.0.0.0:67 0.0.0.0:* 1698/system_server
```

Android 的 tethering DHCP 服务由 `system_server` 绑在 `0.0.0.0:67` 上，而且 `usb0` 并没有注册进系统 tethering，系统 DHCP 也不会给它发地址。现成的 `dnsmasq` / `udhcpd` 都绑不上 67 端口。

接着注意到 MIUI 自带的 `dnsmasq` 是个定制版本：

```text
/system/bin/dnsmasq --keep-in-foreground --no-resolv ... --listen-mark 0xf0063 --user dns_tether
```

它的 fd 0 是一个 pipe，用来接收控制命令；如果直接拿 `/dev/null` 当 stdin 启动，会陷入 `pselect` → `read(fd0)` 返回 EOF 的死循环。

那么我们干脆直接自己**用 raw socket 直接收发 DHCP 帧**，不碰 67 端口。

用 Go 写了一个很小的 DHCP 应答器，来响应 usb0 发来的请求，并按 MAC 分配地址池 `192.168.233.20-250` 里的地址。

https://github.com/OakChaser/usb-ncm-tether/blob/main/cmd/dhcp-usb0/main.go

使用如下命令交叉编译：

```bash
GOOS=linux GOARCH=arm64 CGO_ENABLED=0 go build -trimpath -ldflags="-s -w" -o dhcp_usb0 ./cmd/dhcp-usb0
```

## 一些奇怪的问题

### 关掉热点后 `ip_forward` 变成 0

一切看起来正常之后，将 Mac 上的所有 Wi-Fi 断开。结果 Mac 右上角显示以太网已连接，但：

```text
ping: cannot resolve bing.com: Unknown host
```

一番排查后发现，`/proc/sys/net/ipv4/ip_forward` 被改成了 0。原因是系统 tethering 在最后一个受管理的共享接口（热点 `wlan1`）停止后，会把全局 IPv4 转发关掉；而我们的 `usb0` 不在它的管理列表里，它并不知道还有人在用转发。

解决办法简单粗暴：不停地检查 `ip_forward`，发现是 0 就写回 1。

### 拔插 USB 后 `usb0` 会重建

有一次拔掉手机再插回来，发现 IP 和路由全没了。原因是 USB 重新枚举后，`usb0` 的 ifindex 从 28 变成了 32，MAC 也变了：

- 原来加在 `usb0` 上的 IP 和路由没了
- 绑定旧 ifindex 的 raw socket 收不到新包了
- `ip rule` 里按接口名写的规则需要重新绑定

那就不停地检查 `/sys/class/net/usb0/ifindex`，发现变化就全部重新配置一遍。

## Magisk 模块

手动配置每次重启都会失效，因此把它做成了 Magisk 模块。现在重启手机后，模块会自动完成上面的配置过程。即使关闭系统设置中的 USB tethering，它仍然可用。

仓库在这里：https://github.com/OakChaser/usb-ncm-tether
