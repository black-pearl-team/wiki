---
title: AutoSSH
description: Reverse proxying, and a fix for SSH connections that time out and drop
published: true
date: 2026-09-28T11:19:16.000Z
tags: network, autossh
editor: markdown
dateCreated: 2026-09-28T11:19:16.000Z
---

**English** · [中文](/zh/technology/network/autossh.md)

# Scenarios

Suppose you need to reach an approved CI service from outside the office, or check a service on a Raspberry Pi at home. In both cases, the machine running the service can open an outbound SSH connection to a server you administer. A reverse port forward lets a connection accepted by that SSH server reach the service through the existing tunnel.

In the example below a Minecraft server listens on port 25565 of the machine that runs AutoSSH. The SSH server accepts the forwarding connection on its own port 3000. This is a TCP port forward, so SSH carries the application's bytes without interpreting them.

# Why not just use SSH

OpenSSH establishes the forward. With `-L` the listening socket is on the SSH client; with `-R` it is on the SSH server. A network outage can leave a long-running forward unreachable. AutoSSH runs on the originating machine, watches its SSH child process, and can start a new one when that process fails. Existing application connections still have to reconnect. [OpenSSH manual](https://man.openbsd.org/ssh.1) · [AutoSSH documentation][^1]

AutoSSH can probe through a separate monitoring forward or an echo service. The example instead uses `-M 0` to disable that dedicated probe, with OpenSSH's `ServerAliveInterval` and `ServerAliveCountMax` causing the client to exit if its server stops responding. This checks the SSH transport. The forwarded application needs its own check. [AutoSSH documentation][^1] · [OpenSSH client settings](https://man.openbsd.org/ssh_config.5#ServerAliveInterval)

# Installation

## APT

On Ubuntu, use the system package.

```bash
sudo apt install autossh
```

## Manual installation

The [upstream download page](https://www.harding.motd.ca/autossh/) lists the source tarball, its checksums and the build instructions.

# Usage

Run this from the machine hosting Minecraft once key-based SSH access is working for the account on your SSH server. Replace `tunnel@example.net` with that account and hostname.

```bash
autossh -M 0 -N \
  -o BatchMode=yes -o ExitOnForwardFailure=yes \
  -o ServerAliveInterval=30 -o ServerAliveCountMax=3 \
  -R 127.0.0.1:3000:127.0.0.1:25565 tunnel@example.net
```

`-N` leaves the SSH connection dedicated to forwarding. The first `127.0.0.1` tells the SSH server where to listen. The second tells the originating SSH client where to open the application connection. With the default server setting `GatewayPorts no`, port 3000 is reachable from the SSH server itself. Keep that access boundary when testing the example. [OpenSSH server settings](https://man.openbsd.org/sshd_config.5#GatewayPorts)

Check in this order. On the originating host, confirm the game service answers on port 25565. On the SSH server, confirm the listener on port 3000 is on loopback and use a client for the application protocol through that listener. If the listener cannot be established, `ExitOnForwardFailure` makes SSH exit. If the listener exists but the application is down, the application check still fails and AutoSSH can remain running. [OpenSSH client settings](https://man.openbsd.org/ssh_config.5#ExitOnForwardFailure)

# Running as a daemon

Use the same command in the foreground under the host's service manager. Run it as the user whose SSH identity and expected server host key you verified. The service manager can then track AutoSSH's PID and logs, while AutoSSH handles broken SSH connections. A shell loop around `autossh -f` loses track of the background process and can start competing tunnels. Check the service log and an application request after the first start or a reconnect.

[^1]: [AutoSSH upstream README](https://www.harding.motd.ca/autossh/README.txt)
