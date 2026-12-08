---
author: "Marcin M"
title: "SSH into an EC2 Instance in a Private Subnet"
date: 2022-04-29T10:34:52+01:00
lastmod: 2026-12-07T10:00:00+01:00
description: "An instance in a private subnet has no public IP, so you can't SSH to it directly. Here are three clean ways in: ProxyJump through a bastion, SSH agent forwarding, and the no-bastion option, SSM Session Manager."
summary: "Three ways to reach an EC2 instance that has no public IP: ProxyJump through a bastion host (recommended), SSH agent forwarding, and AWS SSM Session Manager (no bastion at all)."
aliases: ["SSH to Private Subnet from public subnets"]
draft: false
categories: ["AWS", "Networking"]
tags: ["aws", "SSH", "private subnets", "bastion", "ec2"]
ShowToc: true
TocOpen: false
searchHidden: false
cover:
  image: "https://marcinmitruk.link/img/SSH-into-EC2-in-Private-Subnet/cover.png"
  alt: "SSH into a private EC2 instance through a bastion host"
  relative: false
editPost:
  URL: "https://github.com/Marcin13/posts/blob/master/SSH-into-EC2-in-Private-Subnet.md"
---

A good VPC keeps your real workloads in **private subnets**: databases, app servers, anything that shouldn't be reachable from the internet. Those instances have **no public IP**, so you can't just `ssh` to them from your laptop. You need a way in that doesn't involve giving every box a public address.

This guide shows three, from the one I reach for most to the one that needs no bastion at all:

1. **[ProxyJump](#1-proxyjump-the-clean-modern-way)** â€” one `ssh -J` command through a bastion. The simplest safe option.
2. **[SSH agent forwarding](#2-ssh-agent-forwarding-the-classic-way)** â€” the classic method, with a caveat worth knowing.
3. **[SSM Session Manager](#3-no-bastion-at-all-ssm-session-manager)** â€” no bastion, no open SSH port, no key on the instance.

![Diagram: your laptop connects by SSH to a bastion host in the public subnet, which forwards the connection to an app instance in the private subnet; the private key stays only on the laptop](https://marcinmitruk.link/img/SSH-into-EC2-in-Private-Subnet/bastion-diagram.png)

## The setup

The classic pattern is a **bastion host** (also called a jump host): a small, hardened instance in a **public subnet** whose only job is to be the single door into your VPC. From it you reach the private instances over the internal network.

You need:

- A **bastion** in a public subnet, with a public IP and an Elastic IP if you want it to survive a stop/start.
- One or more **private instances** in a private subnet, launched with the **same key pair** (or a key you can reach â€” more on that below).
- Security groups wired like this:

| Security group | Inbound rule |
| --- | --- |
| **Bastion** | SSH (22) from **your IP only** (`1.2.3.4/32`), not `0.0.0.0/0` |
| **Private instance** | SSH (22) from the **bastion's security group**, not from the internet |

> **Lock the bastion down.** It's exposed to the internet, so restrict SSH to your own IP, keep it patched, and ideally turn it off when you're not using it. A wide-open bastion is just a slower way to get breached.

## 1. ProxyJump: the clean, modern way

Modern OpenSSH (7.3+) has `-J`, which tells SSH to transparently tunnel through a jump host. Your laptop authenticates to the bastion **and** to the private instance; the bastion only forwards packets. Your private key never touches the bastion, and nothing is left behind on it.

One command:

```bash
ssh -J ec2-user@<bastion-public-ip> ec2-user@<private-instance-ip>
```

- `ec2-user` is the default login for **Amazon Linux**. Use `ubuntu` for Ubuntu AMIs, `admin` for Debian.
- The private instance IP is its **private** address (for example `10.0.2.31`), reachable from the bastion.

### Make it permanent in ~/.ssh/config

Typing that every time gets old. Put it in `~/.ssh/config` once:

```sshconfig
Host bastion
    HostName 203.0.113.10          # bastion public IP / Elastic IP
    User ec2-user
    IdentityFile ~/.ssh/my-key.pem

Host app
    HostName 10.0.2.31             # private instance IP
    User ec2-user
    IdentityFile ~/.ssh/my-key.pem
    ProxyJump bastion
```

Now this is all you type:

```bash
ssh app
```

`scp` and `rsync` go through the jump host too, so you can copy files straight to the private box:

```bash
scp ./build.tar.gz app:/tmp/
```

## 2. SSH agent forwarding: the classic way

Agent forwarding was the standard approach for years. Your local **ssh-agent** holds the key, and the `-A` flag lets the bastion "reach back" through your connection to authenticate onward â€” so, like ProxyJump, the key file itself never lands on the bastion.

Add the key to your agent:

```bash
# macOS (stores the passphrase in the keychain)
ssh-add --apple-use-keychain ~/.ssh/my-key.pem

# Linux
ssh-add ~/.ssh/my-key.pem

# check it's loaded
ssh-add -L
```

Connect to the bastion **with forwarding on**, then hop to the private instance:

```bash
ssh -A ec2-user@<bastion-public-ip>
# now on the bastion:
ssh ec2-user@10.0.2.31
```

> **The caveat:** while you're connected with `-A`, anyone with **root on the bastion** can use your forwarded agent to authenticate as you to other machines. On a bastion only you control that's a small risk; on a shared one it isn't. This is exactly why **ProxyJump is now preferred** â€” it gives you the same "no key on the bastion" benefit without exposing your agent. Reach for `-A` only when you specifically need the agent on the far side.

### Windows: PuTTY and Pageant

On Windows you have two easy options:

- **Just use OpenSSH.** Windows 10/11 ship with it, so the `ssh -J` and `~/.ssh/config` approach above works in PowerShell exactly as on Linux. This is the simplest path.
- **PuTTY.** If you prefer PuTTY, convert your `.pem` to `.ppk` with **PuTTYgen** (*Conversions â†’ Import key*, then *Save private key*), load the `.ppk` into **Pageant**, and in the PuTTY session tick **Connection â†’ SSH â†’ Auth â†’ Allow agent forwarding**, leaving the key field empty. Then connect to the bastion and `ssh` onward.

## 3. No bastion at all: SSM Session Manager

The newest and arguably best option removes the bastion entirely. **AWS Systems Manager Session Manager** opens a shell to an instance through the AWS API â€” no public IP, no inbound SSH port, no key pair to manage, and every session is logged in CloudTrail.

It works on a private instance if:

- The **SSM Agent** is running (preinstalled on current Amazon Linux and Ubuntu AMIs).
- The instance has an **IAM role** with the `AmazonSSMManagedInstanceCore` policy.
- SSM can be reached, either through a **NAT gateway** or via **VPC endpoints** for `ssm`, `ssmmessages` and `ec2messages`.

Then, from your laptop with the AWS CLI and the Session Manager plugin installed:

```bash
aws ssm start-session --target i-0abc123def4567890
```

You can even run normal `ssh` over SSM (no bastion, still key-based) by adding this to `~/.ssh/config`:

```sshconfig
Host i-* mi-*
    ProxyCommand sh -c "aws ssm start-session --target %h --document-name AWS-StartSSHSession --parameters portNumber=%p"
```

```bash
ssh ec2-user@i-0abc123def4567890
```

> **When to pick which:** SSM is the cleanest for human access and audits, since there's no internet-facing door at all. A **bastion with ProxyJump** is still handy when you need plain SSH, port forwarding, or tooling that expects a real SSH host. Agent forwarding is the legacy fallback.

## Quick comparison

| Method | Key on bastion? | Needs a bastion? | Inbound SSH port open? |
| --- | --- | --- | --- |
| **ProxyJump (`-J`)** | No | Yes | Yes (bastion only) |
| **Agent forwarding (`-A`)** | No | Yes | Yes (bastion only) |
| **SSM Session Manager** | No key at all | No | No |

## Troubleshooting

| Symptom | Likely cause |
| --- | --- |
| `Permission denied (publickey)` on the private host | Wrong user for the AMI, or the instance uses a different key than the bastion |
| Connection to the bastion times out | Security group doesn't allow SSH from your current IP, or the bastion has no public IP |
| Bastion works, private host times out | Private instance's security group doesn't allow SSH **from the bastion's security group** |
| `aws ssm start-session` hangs | No IAM role on the instance, or SSM can't be reached (no NAT and no VPC endpoints) |

## Summary

- Keep real workloads in **private subnets** with no public IP.
- For plain SSH, put a **hardened bastion** in a public subnet and reach past it with **`ssh -J`** â€” your key stays on your laptop.
- **Agent forwarding** does the same job but can expose your agent on the bastion; prefer ProxyJump.
- For the cleanest setup with no exposed port, use **SSM Session Manager** and skip the bastion altogether.
