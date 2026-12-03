---
title: AutoSSH
description: 提供反向代理服务并解决 SSH 超时断开连接的问题
published: true
date: 2021-01-14T07:36:26.627Z
tags: network, autossh
editor: markdown
dateCreated: 2020-11-30T15:00:22.007Z
---

[English](/technology/network/autossh.md) · **中文**

# 场景

下班后需要访问公司已授权的内网 CI，或者在外面检查家中树莓派上的服务。这两种场景都可以由运行服务的机器先向一台受你管理的服务器发起 SSH 连接。远端端口转发让这台 SSH 服务器收到的连接沿着已有隧道到达内网服务。

下面继续用 Minecraft 举例。游戏服务在运行 AutoSSH 的机器上监听 25565，SSH 服务器在自己的 3000 端口接收连接。这里做的是 TCP 端口转发，SSH 传递应用数据，由游戏服务解释它。

# 为什么不使用 SSH

端口转发由 OpenSSH 建立。`-L` 把监听端口开在 SSH 客户端一侧，`-R` 把监听端口开在 SSH 服务器一侧。网络中断后，长期运行的转发需要恢复。AutoSSH 在发起连接的机器上监视 SSH 子进程，进程异常退出时可以重启。隧道恢复后，已有的应用连接仍需重新连入。[OpenSSH 手册](https://man.openbsd.org/ssh.1) · [AutoSSH 文档][^1]

AutoSSH 可以另开监控转发或使用回显服务。下例用 `-M 0` 关闭专用探测，改由 OpenSSH 的 `ServerAliveInterval` 和 `ServerAliveCountMax` 检测远端 SSH 无响应并退出。这个检查覆盖 SSH 传输。被转发的应用是否正常，需要另测。[AutoSSH 文档][^1] · [OpenSSH 客户端设置](https://man.openbsd.org/ssh_config.5#ServerAliveInterval)

# 安装

## APT

在 Ubuntu 上可安装系统软件包。

```bash
sudo apt install autossh
```

## 手动安装

[上游下载页](https://www.harding.motd.ca/autossh/) 提供源码包、校验值与编译步骤。

# 使用

确认 SSH 账号已可用密钥登录后，在运行 Minecraft 的机器上执行。将 `tunnel@example.net` 换成 SSH 服务器上实际获准使用的账号和主机名。

```bash
autossh -M 0 -N \
  -o BatchMode=yes -o ExitOnForwardFailure=yes \
  -o ServerAliveInterval=30 -o ServerAliveCountMax=3 \
  -R 127.0.0.1:3000:127.0.0.1:25565 tunnel@example.net
```

`-N` 让这条 SSH 连接专用于转发。第一个 `127.0.0.1` 是 SSH 服务器的监听地址。第二个 `127.0.0.1` 是发起 SSH 的机器要连接的应用地址。SSH 服务器默认配置为 `GatewayPorts no`，此时 3000 只允许 SSH 服务器本机访问。验证示例时保持这个访问边界。[OpenSSH 服务端设置](https://man.openbsd.org/sshd_config.5#GatewayPorts)

先在发起端确认游戏服务在 25565 正常响应。再到 SSH 服务器确认 3000 监听在回环地址，并通过该端口发起一次应用协议请求。监听建立失败时，`ExitOnForwardFailure` 会让 SSH 退出。另一方面，应用已停而监听还在时，应用测试会失败，AutoSSH 仍可能显示正在运行。[OpenSSH 客户端设置](https://man.openbsd.org/ssh_config.5#ExitOnForwardFailure)

# 守护进程

由主机的服务管理器在前台运行同一条命令，并使用已核对 SSH 密钥身份和服务器主机密钥的账号。服务管理器负责跟踪 AutoSSH 的进程和日志，AutoSSH 负责恢复中断的 SSH 连接。在循环里调用 `autossh -f` 会把进程放到后台，循环可能重复启动隧道并争用端口。初次启动或重连后，可以用服务日志和一次应用请求分别核对两层状态。

[^1]: [AutoSSH 上游 README](https://www.harding.motd.ca/autossh/README.txt)
