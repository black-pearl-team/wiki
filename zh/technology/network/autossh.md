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

如果我们在公司内网中构建了一些测试用例和持续集成服务验证开发提交的代码，但是在下班回家后却发现有内容需要修改，这个时候如何才能访问到内网，提交本地修改的代码到公司内网的流水线中呢？

又或者你购买了数台树莓派，在家中的局域网中搭建了很多日常实用的服务，当你去公司上班的时候，工作积累的经验让你意识到家中某台服务运行的脚本有误，这个时候如何才能访问到家中的局域网中运行的那台服务器呢？

以上两种场景可以借助 autossh[^1] 完成从公网到本地的端口绑定和反向代理，适用于转发某台线上 VPS 流量到任意本地服务的场景。

# 为什么不使用 SSH

SSH 的 `-R` 在远端主机监听端口并转发到本地，`-L` 则是在本地监听并转发到远端。使用 SSH 访问远程主机时，长时间无操作可能导致会话的超时和连接中断，这对于单次会话场景是没有大碍的，但是作为服务化的端口绑定和反向代理就不稳定了。

而 AutoSSH 解决了这一问题，它可以通过探测转发链路或使用可选的远程回显（remote echo service）监控 SSH 会话，一旦探测失败或 SSH 进程退出，AutoSSH 会在符合重试条件时从本地重启该会话。

> Automatically restart SSH sessions and tunnels.

# 安装

## APT

在 Ubuntu 操作系统下可以直接使用 `apt` 包管理安装。

```bash
apt-get install -y autossh
```

## 手动安装

在某些不支持 `apt` 或 `snap` 包管理的操作系统中，推荐手动安装。

前往 [上游下载页](https://www.harding.motd.ca/autossh/) 完成下载。下面以 1.4e 为例，下载其他版本时对应替换文件名和目录名。

```bash
gunzip -c autossh-1.4e.tgz | tar xvf -
cd autossh-1.4e
./configure
make
# copy binary to where you wish it, or "make install" will install it under /usr/local by default.
# examine autossh.host for example wrapper script and options
```

# 使用

`autossh` 会把转发等参数交给 `ssh`，`-f` 表示后台执行该命令，`-C` 压缩传输数据，`-N` 表示不执行远程命令。`-M 0` 关闭 AutoSSH 自带的监控端口。本例让 SSH 用 `ServerAliveInterval` 和 `ServerAliveCountMax` 检测服务器无响应并退出，再由 AutoSSH 重连。

```bash
autossh -M 0 -N \
  -o BatchMode=yes -o ExitOnForwardFailure=yes \
  -o ServerAliveInterval=30 -o ServerAliveCountMax=3 \
  -R 127.0.0.1:REMOTE_PORT:127.0.0.1:LOCAL_PORT USER@HOST
```

假定你已经拥有一台远端主机 `foobar.com`，使用上面的格式，我们可以把该远程主机的 3000 端口绑定到本地运行着 Minecraft 服务的 25565 端口。

```bash
autossh -M 0 -N \
  -o BatchMode=yes -o ExitOnForwardFailure=yes \
  -o ServerAliveInterval=30 -o ServerAliveCountMax=3 \
  -R 127.0.0.1:3000:127.0.0.1:25565 tunnel@foobar.com
```

这样从 `foobar.com` 本机访问 `127.0.0.1:3000` 的请求就会被转发到内网本地 `127.0.0.1:25565` 的 Minecraft 服务器中。`tunnel` 替换为已获准免交互登录的 SSH 账号。隧道连通和游戏服务是否正常需要分别检查。 [OpenSSH 手册](https://man.openbsd.org/ssh.1#R)

# 守护进程

上一节的服务可以使用进程管理器进行更有效的控制。

## PM2

> 该小节内容需要完善...
{.is-warning}

## init.d

这里我们以端口重定向为例，将某台 VPS 的端口反向代理到本地某个运行中的程序。由 Linux 的进程管理器在前台运行同一条命令。

```bash
#!/bin/sh
exec autossh -M 0 -N \
  -o BatchMode=yes -o ExitOnForwardFailure=yes \
  -o ServerAliveInterval=30 -o ServerAliveCountMax=3 \
  -R 127.0.0.1:3000:127.0.0.1:25565 tunnel@foobar.com
```

> 注：`/etc/init/*.conf` 是 Upstart 的任务目录。由系统管理进程时，不要在循环里把 `autossh -f` 反复放到后台。

[^1]: [autossh](https://www.harding.motd.ca/autossh/README.txt)