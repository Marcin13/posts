---
author: "Marcin M"
title: "Install OpenVPN on Any Ubuntu VPS (the Fast Way)"
date: 2024-06-07T21:26:00+01:00
lastmod: 2026-12-08T10:00:00+01:00
description: "The quickest way to stand up a personal OpenVPN server on any Ubuntu 22.04 VPS using Nyr's road-warrior installer â€” a few prompts and you're done. Works on any provider, not just AWS."
summary: "Stand up a personal OpenVPN server on any Ubuntu 22.04 VPS with Nyr's road-warrior installer â€” one script, a few prompts, a ready .ovpn file. Provider-agnostic; see the AWS-specific guide if you're on EC2."
aliases: ["openvpn-ubuntu-22.04-generic"]
draft: false
categories: ["Networking", "VPN"]
tags: ["openvpn", "ubuntu", "vpn", "vps"]
ShowToc: true
TocOpen: false
searchHidden: false
cover:
  image: "https://marcinmitruk.link/img/How-to-Install-OpenVPN-on-Ubuntu-22.04/cover.png"
  alt: "Install OpenVPN on any Ubuntu VPS"
  relative: false
editPost:
  URL: "https://github.com/Marcin13/posts/blob/master/How-to-Install-OpenVPN-on-Ubuntu-22.04.md"
---

Sometimes you just want a personal VPN on whatever Ubuntu box you have â€” a cheap VPS, a home server, a droplet â€” without any provider-specific steps. This is the fastest route: **[Nyr's road-warrior installer](https://github.com/Nyr/openvpn-install)**, a single script that asks a few questions and hands you a ready-to-use client file.

> **On AWS EC2?** Use my dedicated guide instead â€” it covers the Elastic IP and the **security-group** rule that EC2 needs: [Install OpenVPN on Ubuntu 22.04 on AWS EC2](/posts/how-to-install-openvpn-on-ubuntu-22.04-aws_cloud/). This page is the provider-agnostic version using a different (equally good) installer.

## Prerequisites

- An **Ubuntu 22.04** server with a **public IP** (or a hostname that resolves to it).
- Root or a sudo user.
- If your provider has an **external firewall** (security group, cloud firewall), be ready to open the VPN port there too â€” the script handles the *host* firewall, but not your provider's.

## Step 1 â€” Connect and update

```bash
ssh user@your-server-ip
sudo apt update && sudo apt upgrade -y && sudo apt autoremove -y
```

> Use `&&`, not a single `&`. A lone `&` backgrounds `apt update` and runs the upgrade against a stale package list â€” a classic copy-paste bug from older guides.

## Step 2 â€” Download and run the installer

```bash
cd /opt
wget https://raw.githubusercontent.com/Nyr/openvpn-install/master/openvpn-install.sh -O openvpn-install.sh
chmod +x openvpn-install.sh
sudo ./openvpn-install.sh
```

The script detects your setup and asks a short series of questions. Sensible answers:

| Prompt | Answer | Why |
| --- | --- | --- |
| Public IPv4 address / hostname | your server's **public IP** | It's auto-detected; confirm it. Behind NAT, enter the public one |
| Protocol | **UDP** | Faster; use TCP only if UDP is blocked |
| Port | `1194` (default) | Remember it â€” you may need to open it in a cloud firewall |
| DNS server | **Cloudflare** or **Quad9** | A reliable resolver instead of leaking to the host's |
| First client name | e.g. `laptop` | One profile per device |

Then it installs OpenVPN, builds the certificates, configures the host firewall, and finishes:

```text
Finished!
The client configuration is available in: /root/laptop.ovpn
New clients can be added by running this script again.
```

## Step 3 â€” Open the port in any external firewall

The script opens the port on the **server's own** firewall, but a cloud VPS often has a **separate** firewall in the provider's console (AWS security group, Oracle security list, DigitalOcean cloud firewall, etc.). If so, add an inbound rule for your protocol/port â€” **UDP 1194** by default â€” or the VPN silently won't connect. (New to this? See [opening ports on Oracle Cloud](/posts/cant-access-oracle-cloud-always-free-compute-http-port-80/) for the same idea.)

## Step 4 â€” Check the service

```bash
sudo systemctl status openvpn-server@server
```

You want `active (running)`. Useful commands:

```bash
sudo systemctl restart openvpn-server@server
sudo journalctl -u openvpn-server@server -f
```

## Step 5 â€” Connect from your device

Copy the generated `.ovpn` to your machine and import it into an OpenVPN client:

```bash
scp user@your-server-ip:/root/laptop.ovpn .
```

- **Windows / macOS:** [OpenVPN Connect](https://openvpn.net/client/) â†’ *Import Profile â†’ File*.
- **Linux:** `sudo openvpn --config laptop.ovpn`, or import into NetworkManager.
- **iOS / Android:** the OpenVPN Connect app.

Confirm your traffic is tunnelled â€” your public IP should now be the server's:

```bash
curl -s https://ifconfig.me
```

## Adding and removing clients

Re-run the script any time; it detects the existing install and offers a menu to **add a client**, **revoke** one (do this the moment a device is lost), or **uninstall** OpenVPN entirely:

```bash
sudo ./openvpn-install.sh
```

Generate one profile per device so you can revoke them independently.

## Nyr vs angristan â€” which installer?

Both are excellent; they just trade off differently:

- **Nyr** (this guide) â€” minimal and fast, fewest prompts. Great for a quick personal VPN.
- **angristan** (used in the [AWS guide](/posts/how-to-install-openvpn-on-ubuntu-22.04-aws_cloud/)) â€” more configurable (cipher choices, compression, extra DNS options).

Pick Nyr when you want *done in a minute*; pick angristan when you want to fine-tune.

## Summary

- **Nyr's script** is the fastest way to a personal OpenVPN server on any Ubuntu VPS.
- Use `&&` when updating; answer **UDP / 1194 / a good DNS resolver**.
- Open the port in any **external/cloud firewall** too â€” the script only does the host firewall.
- One `.ovpn` **per device**; re-run the script to add or revoke clients.
- On EC2 specifically, follow the [AWS-tailored guide](/posts/how-to-install-openvpn-on-ubuntu-22.04-aws_cloud/).
