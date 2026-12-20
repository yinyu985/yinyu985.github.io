---
title: iPad 远程开发：连接会断，活不能停
slug: ipad-remote-dev-connection-drops-work-goes-on
tags: [Mac, SSH, Tailscale]
date: 2026-12-01T00:05:00+08:00
---

我要的不是"能在 iPad 上连一下 Mac mini"。

我要的是：**不带电脑也能正经干活**。人在外面，掏出 iPad，连上家里那台 Mac mini，agent 该跑的继续跑，网络的破事不许打扰我。

这句话拆开，是四个要求：连得上、不断线、延迟能忍、进程不许死。而每一层现成的默认值，都只做到"够用"：

- 客户端默认值：功能齐全的闭源 App
- 传输层默认值：TCP 上的 SSH
- 网络层默认值：官方的 DERP 中继
- 会话层默认值：连接即会话

这篇记录的是，这四层我分别换成了什么，以及为什么。<!--more-->

## 客户端：七八个试用之后，选了 rootshell

iPad 上的 SSH 客户端我前后试了七八个，Termius、iSH、EZSSH 这些都在里面。最后留下的是 [rootshell](https://github.com/kitknox/rootshell)。

不是因为它名气大，是因为它同时满足四件事，而这四件事恰好是我这条链路的支撑点：

| 我要的 | rootshell 给的 |
|---|---|
| 能看实现 | MIT 开源，Go/Swift 代码都在仓库里，遇到行为不对能去翻源码 |
| 渲染不糊 | libghostty + Metal，120Hz 滚动，不是自己画格子 |
| 换传输层不用换 App | 内置 SSH / Mosh / **tssh** 三种协议 |
| 少一层嵌套 | 内置 tmux Control Mode、内置 Tailscale 客户端 |

前两条决定"好不好用"，后两条决定"能不能改造"。**一个闭源客户端意味着，你永远只能用它给的那条链路。**

顺便说个反例：iSH 本质上是个 x86 模拟器 + 本地 Alpine，它解决的从来不是"连远端"这个问题；Termius 功能是全，但闭源 + 订阅，出问题只能等。七八个试下来，最后能读源码、能换协议、能开 Control Mode 的，就这一个。

## 传输层：SSH 十秒断，于是把 TCP 换成了 UDP

第一版是裸 SSH。问题很快出现：**iPad 切到别的 App，十秒回来就断**。

一开始我以为是 Mac mini 上 `sshd` 的问题，去调 `ClientAliveInterval`。方向错了——iPadOS 会把后台 App 挂起，客户端根本没法发包，服务端调什么都没用。

官方治标方案是 `Location Diary`，用定位服务把 App 保活在后台。能用，但状态栏常驻一个定位图标，低电量还失效。**这是拖延，不是解决。**

真正的解法是把传输层换掉。rootshell 支持 tssh，我先花了点时间读它的实现，它凭什么敢说自己不会断。

### tssh 是怎么做的

tssh 属于 [trzsz](https://github.com/trzsz) 项目，两个二进制：`tssh` 客户端、`tsshd` 服务端（角色相当于 `mosh-server`，但**复用远端 sshd 的配置**，认证和 PAM 一点不变）。

关键是这条握手路径：

1. 先像普通 ssh 一样走 **TCP 22** 登录，正常认证
2. 认证过了，在远端拉起一个 `tsshd` 进程（每个会话一个）
3. `tsshd` 在 UDP 端口段里挑一个端口，把**端口号 + 会话密钥**通过 SSH 通道回传
4. **SSH 连接被主动关掉**，之后所有流量走 UDP
5. 断线时，客户端在下面悄悄重建 UDP 通道，上层那条"连接"在应用看来从没断过

第 5 步是这套东西的核心：它做了一个 Proxy 层，伪装成 `net.PacketConn`。上层以为自己拿着一条从不失败的长连接，其实每次断线都是底下换了一条路。

安全模型也值得看一眼，因为"能重连"这件事天然容易被做成漏洞：重连必须重新用 AES-256-GCM 做一次认证，认证包的序号**严格单调递增**防重放；服务端同一时刻只接受一个已认证的客户端地址，**换 IP 之后旧地址发来的包直接丢弃**。QUIC 走 TLS 1.3 并支持 key update，KCP 有自研的 rekey 保证前向保密。

### 它比 mosh 多给了什么

mosh 也有 UDP 和漫游，但功能残缺得厉害。这张表是我选 tssh 的根本原因：

| 能力 | mosh | tssh |
|---|---|---|
| 断线恢复 / 切网 | ✅ | ✅ |
| 滚动历史（scrollback） | ❌ | ✅ |
| tmux Control Mode（`-CC`） | ❌ | ✅ |
| OSC52 剪贴板 | ❌ | ✅ |
| agent forwarding | ❌ | ✅ |
| 端口转发 | ❌ | ✅ |
| 本地预测回显 | ✅ | 明确不做 |

前六行是"能不能当终端用"，最后一行是取舍：tssh 作者刻意放弃了 mosh 的本地回显预测，避开那一堆预测错字和花屏的 issue。对跑 agent 的场景这几乎纯赚——我要的是输出完整、能接回原生 tab，不是每个字符立刻出现。

**mosh 只换了传输，tssh 换了传输还保住了 SSH 的语义。** 差别就在这里。

### 装完之后的样子

```console
$ ps -Ao pid,ppid,command | grep [t]sshd
88999     1 /opt/homebrew/bin/tsshd --attachable --port 61000-61999 --kcp
89082     1 /opt/homebrew/bin/tsshd --attachable --port 61000-61999 --kcp
```

两个进程对应两个 tab，每条会话占一个 UDP 端口。父进程是 1，说明它们已经脱离 SSH 连接独立存在。

`--kcp` 是 rootshell 选的默认传输（上游默认 QUIC）。KCP 更激进，弱网下的表现我更信它；想换在 Roam 设置里改一行就行。

一个必踩的坑记在这：macOS 的 SSH 非交互式会话 PATH 只有 `/usr/bin:/bin:/usr/sbin:/sbin`，不含 `/opt/homebrew/bin`，所以远端会直接报 `command not found: tsshd`。rootshell 会自己注入 PATH，换成别的客户端就得显式给绝对路径。

## 网络层：官方 DERP 太慢，自己拉起一个 relay

传输层换了 UDP 之后，新的瓶颈立刻冒出来：**UDP 直连不是每次都能打通**，打不通就走中继。而官方的 DERP，慢得没法用。

实测（`tailscale netcheck`，我家这条宽带）：

```text
Nearest DERP: Singapore
	- sin: 274.8ms (Singapore)
	- hkg: 300.7ms (Hong Kong)
	- tok: 328.8ms (Tokyo)
	- sfo: 422.2ms (San Francisco)
	- nue: 458ms   (Nuremberg)
```

也就是说，**离我最近的官方中继，往返 275 毫秒**；而我自己的设备之间，居然被安排去绕东京、旧金山、纽伦堡：

```text
100.x.x.17   mac-mini-2   relay: tok
100.x.x.05   macbook-air  relay: tok
100.x.x.71   mac-mini     relay: nue
```

275ms 到 460ms 是什么概念：终端里敲一个字符，回显要等半秒。这种链路谈"远程开发"是自欺欺人。

### 自建 peer relay

思路很简单：我有一台 ECS 是常年在线的 Linux，那它就应该承担中继。

Tailscale 现在支持 peer relay——不用另跑 `derper`、不用证书、不用 443，同一条 tailnet 里让一台设备给别人转流量就行。我把它配在 ECS 上（`tailscale set --relay-server-port=<PORT>`），然后验证控制面确实认了它：

```console
$ tailscale debug peer-relay-servers
[
  "100.x.x.86"
]
```

就一台，ECS 自己。

再看 iPad 现在的实际连接方式：

```text
100.x.x.62   ipad   active; peer-relay 120.x.x.17:40000:vni:7543, tx 62654080 rx 2602141
100.x.x.86   ecs    active; direct 120.x.x.17:41641, tx 668 rx 572
```

两个信息量很大的细节：

1. iPad 走的是 `peer-relay`，中继点是 ECS 的公网地址 `120.x.x.17:40000`。也就是说我从 iPad 到 Mac mini 的流量，**在自己的一台机器上转，不进官方 DERP**。
2. `vni:7543` —— peer relay 用 VXLAN 封装，每个 relay 会话一个 VNI。也就是说它不是在应用层做代理，是在网络层转发，透明到上层协议：tssh 的 UDP 一样能走过去。

效果对比是硬的：

| 路径 | 往返 |
|---|---|
| 官方 DERP（新加坡，最近的） | 274.8 ms |
| 官方 DERP（东京，实际被分配的） | 328.8 ms |
| 自建 peer relay（ECS） | **8 ms**（10 个包，丢包 0） |

从 275ms 到 8ms，这一层换不换默认值，是"能忍"和"不能忍"的区别。

代价也说清楚：relay 节点必须有公网 IP、开放 UDP 端口；流量会经过它，所以要信任它（这本来就是我自己的机器）；另外它是**候选**而不是强制，能直连的时候仍然直连（我家局域网里 iPad 就是 `direct 192.168.x.63:41641`），只有在打不通时才回落到 relay。这个行为正是我想要的。

## 会话层：进程不许属于连接

前面三层解决的都是"连线"的事。但还有一件更根本的事：**进程归谁**。

连接会断，进程不该跟着断。看进程树最清楚：

```text
PID 82350  ppid 4396   codex --dangerously-bypass-approvals-and-sandbox
PID  4396  ppid    1   tmux new-session -A -s pi pi        ← tmux server，已脱离登录会话
PID 88168  ppid    1   tsshd --attachable --port 61000-61999 --kcp
PID 88210  ppid 88207  tmux -CC attach -t codex            ← iPad 上只是个 client
```

`codex` 的父进程是 tmux server，**不在 tsshd 的进程树下**。所以 tsshd 死了、断线太久、iPad 一周不连，agent 都还在跑。

反过来，如果只有 tssh 没有 tmux：tsshd 一消失，下面整棵树收 SIGHUP，agent 直接退。**tssh 管连接能不能接回来，tmux 管进程归谁——两件事，一样都不能省。**

`.zshrc` 里现在是这么配的：

```zsh
alias aic='tmux new-session -A -s codex codex --dangerously-bypass-approvals-and-sandbox'
alias aip='tmux new-session -A -s pi pi'

# Control Mode
alias aicc='tmux -CC new-session -A -s codex codex --dangerously-bypass-approvals-and-sandbox'
alias aipcc='tmux -CC new-session -A -s pi pi'
```

`-A` 是关键：有就 attach，没有就新建。重连永远回到同一个会话，不会越开越多。

用 `-CC`（Control Mode）之后，tmux 的 window 变成 rootshell 的原生 tab，pane 变成原生 split，App 重启还能自动重连。代价是界面里多一个 `[ rootshell tmux control mode ]` 的 tab——那是控制通道，不是重复建了终端，去 `Settings → Connections → Multiplexers → tmux Control Mode → Auto-Hide the Gateway Tab` 关掉显示就行。

注意 `-CC` 只能跑在 SSH 和 tssh 上，**mosh 不行**。所以"原生 tab + 断线恢复"的唯一组合，就是 tssh + `tmux -CC`。这也是为什么 mosh 那条路走不通——不是它不好，是它接不上 Control Mode。

## 现在这条链路

```
iPad（rootshell，协议 tssh）
   │ TCP 22 握手 → 拉 tsshd → 转 UDP 61000-61999
   ▼
Tailscale（MagicDNS，自建 peer relay 兜底）
   │ 局域网直连 192.168.x.0/24
   │ 外网 → peer-relay 120.x.x.17:40000（VXLAN，8ms）
   ▼
Mac mini（macOS）
   ├─ tsshd × N（每会话一个，各占一个 UDP 端口）
   └─ tmux server（launchd 托管，脱离登录会话）
        ├─ session codex
        └─ session pi
```

四层对应的四个决定，压成一句话：

- **客户端不用默认的闭源 App**，因为改造的前提是能读、能换
- **传输不用 TCP 上的 SSH**，因为 iPadOS 会挂起进程，而连接必须比进程活得久
- **中继不用官方 DERP**，因为 275ms 和 8ms 之间，差的是"能不能干活"
- **会话不用裸进程**，因为进程不该属于连接

这套东西没有任何一步是"装完就好"。每一层都要先想清楚它默认在保证什么，再问自己：那个默认值，是不是我真正要的。

## 最后一个坑：MTU 1400

换成 tssh 之后，两个症状一起出现：

1. rootshell 的文件浏览器浏览 Mac mini 上的文件明显变慢
2. 有时候连接根本起不来，终端顶上弹一条 `Last contact 12 seconds ago`，然后是 `Reconnecting…` 反复循环

第二条才是关键。文件浏览慢只是大包传不动，`Last contact N seconds ago` 说明**连心跳都回不来了**——UDP 出去全被丢，客户端以为服务器失联。这条提示是 MTU 黑洞的经典长相。

顺带记一句：文件浏览器跟终端不是同一条链路，它自己再开一个 tsshd 加一个 `sftp-server`，`ps` 里能直接看到。这解释首屏慢，但解释不了持续慢。

我也绕过一次弯路：拿 `ping -D` 测出 1200 通、1372 全丢，于是判断"隧道 MTU 就是 1280，那是 Tailscale 的设计值，人人如此，1400 的 UDP 顶多走切片，代价一成两成，不背这个锅"。**结论下早了。** tsshd 的默认 1400 压根没考虑外面还套着一层隧道。

改成 1200，两个症状同时消失。

| MTU | 结果 |
|---|---|
| 1400（默认） | 文件浏览持续卡，时不时连不上 |
| 1280 | 还是卡 |
| **1200** | **正常** |

为什么是 1200 而不是 1280：1280 是 Tailscale 内层的天花板，减掉 IP 头 20 字节和 UDP 头 8 字节，剩下 1252 才是载荷上限。1280 这个值本身就顶在边界上，一个包过不去就整条流卡住。1200 是 QUIC 规范给的最小包长，也是这里最安全的数。

## 参考

- [kitknox/rootshell](https://github.com/kitknox/rootshell)
- [trzsz/tsshd](https://github.com/trzsz/tsshd)、[trzsz/trzsz-ssh](https://github.com/trzsz/trzsz-ssh)