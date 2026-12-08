---
author: "Marcin M"
title: "WireGuard Installation"
date: 2025-06-20T21:02:38+01:00
lastmod: 2026-12-06T11:30:00+01:00
description: "Set up a WireGuard VPN server on Ubuntu or Debian with one command, add devices by QR code, roll it out to several servers at once, and remove it cleanly when you're done. Includes the full manual setup."
summary: "A WireGuard VPN server in one command: install, add devices by QR code, deploy to many servers, and uninstall cleanly. Plus the manual way, step by step."
aliases: []
draft: false
categories: ["Networking", "VPN", "Linux"]
tags: ["WireGuard", "Ubuntu", "Debian", "VPN", "Security", "Networking", "Bash"]
ShowToc: true
TocOpen: false
searchHidden: false
cover:
  image: "https://marcinmitruk.link/img/Wireguard-installation/cover.png"
  alt: "WireGuard in one command: install, add clients by QR code, uninstall"
  relative: false
editPost:
  URL: "https://github.com/Marcin13/posts/blob/master/Wireguard-installation.md"
---

WireGuard is a fast, modern VPN built into the Linux kernel. Setting it up by hand takes about fifteen minutes and a dozen commands. Doing it on five servers, or tearing it down again, gets old fast.

This guide gives you both:

- **[The fast way](#the-fast-way-one-command):** one script that installs the server, creates clients with QR codes, and removes everything again.
- **[The manual way](#the-manual-way-step-by-step):** every step explained, so you know exactly what the script does.

> **TL;DR: three commands, from nothing to nothing**
>
> ```bash
> curl -fsSL https://marcinmitruk.link/scripts/wg-install.sh | sudo bash   # 1. install
> sudo wg-install add phone                                                # 2. add a device
> sudo wg-install uninstall                                                # 3. remove it all
> ```
>
> Then allow **UDP 51820** in your cloud provider's firewall.

## How it fits together

![Diagram: a laptop, a phone and a desktop each connect over UDP 51820 to a WireGuard server at 10.8.0.1, which forwards their traffic to the internet with NAT](https://marcinmitruk.link/img/Wireguard-installation/topology.png)

Every device gets its own key pair and its own address in `10.8.0.0/24`. The server forwards their traffic to the internet and hides it behind its own public IP (NAT). Websites see the server's IP, not yours.

## Requirements

| | Needed |
| --- | --- |
| **OS** | Ubuntu 20.04 / 22.04 / 24.04, or Debian 11 / 12 |
| **Access** | root or `sudo` over SSH |
| **Network** | a public IPv4 address and inbound **UDP 51820** |
| **Clients** | the [WireGuard app](https://www.wireguard.com/install/) for Windows, macOS, Android, iOS or Linux |

> **Cloud firewall first.** Most providers block inbound traffic before it reaches the server. Allow **UDP 51820** in the AWS Security Group, the Hetzner / DigitalOcean firewall, or the Oracle Cloud Security List ([how to do that on Oracle](/posts/how-to-open-ports-80-and-443-on-an-oracle-cloud-instance/), just with UDP 51820 instead of TCP 80/443).

## The fast way: one command

### 1. Install the server

SSH into a fresh server and run:

```bash
curl -fsSL https://marcinmitruk.link/scripts/wg-install.sh | sudo bash
```

About 30 seconds later you'll see a QR code and the config of your first client, `client1`, followed by:

```text
WireGuard is running.
  Server:   203.0.113.10:51820/udp
  Configs:  /etc/wireguard/clients/

  Add a client:   sudo wg-install add laptop
  List clients:   sudo wg-install list
  Remove all:     sudo wg-install uninstall
```

The installer does what the [manual steps](#the-manual-way-step-by-step) below do:

1. installs `wireguard-tools`, `qrencode` and `iptables`
2. detects the public IP and the internet-facing network interface
3. enables IPv4 forwarding
4. generates the server keys, readable by root only
5. writes `/etc/wireguard/wg0.conf` with the NAT and firewall rules
6. starts `wg-quick@wg0` and enables it on boot
7. creates the first client and saves itself as the `wg-install` command

> **Prefer to read before you run?** You should, with any `curl | bash`. Download it, read it, then run it:
>
> ```bash
> curl -fsSLO https://marcinmitruk.link/scripts/wg-install.sh
> less wg-install.sh
> sudo bash wg-install.sh
> ```

#### Options

Everything has a sensible default. To change something, set it before the command:

```bash
curl -fsSL https://marcinmitruk.link/scripts/wg-install.sh \
  | sudo WG_PORT=443 WG_DNS="9.9.9.9" WG_ENDPOINT=vpn.example.com bash
```

| Variable | Default | What it does |
| --- | --- | --- |
| `WG_PORT` | `51820` | UDP port the server listens on |
| `WG_ENDPOINT` | detected public IP | IP or hostname clients connect to |
| `WG_DNS` | `1.1.1.1, 1.0.0.1` | DNS servers the clients use |
| `WG_SUBNET` | `10.8.0` | VPN subnet (`/24`) |
| `WG_CLIENT` | `client1` | name of the first client |

### 2. Add your devices

```bash
sudo wg-install add phone       # new client + QR code
sudo wg-install add laptop
sudo wg-install list            # who exists, who is connected
sudo wg-install show phone      # print the config / QR again
sudo wg-install remove laptop   # revoke a lost or old device
```

```text
CLIENT               VPN IP          LAST HANDSHAKE
client1              10.8.0.2        12s ago
phone                10.8.0.3        3s ago
laptop               10.8.0.4        never
```

Adding or removing a client applies straight away. Devices that are already connected stay connected.

### 3. Connect a client

- **Android / iOS:** open the WireGuard app â†’ **+** â†’ **Scan from QR code**, and scan the code in your terminal.
- **Windows / macOS:** copy the config to your computer and use **Import tunnel(s) from file**:

  ```bash
  ssh you@server 'sudo cat /etc/wireguard/clients/laptop.conf' > laptop.conf
  ```

- **Linux:**

  ```bash
  sudo apt install -y wireguard-tools
  sudo cp laptop.conf /etc/wireguard/wg0.conf
  sudo wg-quick up wg0
  ```

**Check it works:** visit [ipleak.net](https://ipleak.net/). It should show the server's IP and no IPv6 address of yours.

## Roll out to several servers

The installer never asks questions, so you can run it over SSH on as many servers as you like. Each server gets its own keys and its own `client1`.

```bash
#!/usr/bin/env bash
# deploy-wg.sh: install WireGuard on every host and download the client configs
HOSTS="vpn-fra vpn-lon vpn-nyc"          # SSH hosts from ~/.ssh/config, or user@ip

for h in $HOSTS; do
  echo "=== $h ==="
  ssh "$h" 'curl -fsSL https://marcinmitruk.link/scripts/wg-install.sh | sudo bash' >/dev/null
  ssh "$h" 'sudo cat /etc/wireguard/clients/client1.conf' > "wg-$h.conf"
  echo "saved wg-$h.conf"
done
```

```text
=== vpn-fra ===
saved wg-vpn-fra.conf
=== vpn-lon ===
saved wg-vpn-lon.conf
=== vpn-nyc ===
saved wg-vpn-nyc.conf
```

Import the `wg-*.conf` files into the WireGuard app and switch between locations with one click. For a dozen hosts or more, run the same command with Ansible:

```bash
ansible vpn -b -m shell -a 'curl -fsSL https://marcinmitruk.link/scripts/wg-install.sh | bash'
```

## Remove it again

Don't need it anymore? One command takes the server back to how it was:

```bash
sudo wg-install uninstall
```

```text
Remove WireGuard, the server keys and ALL client configs? [y/N] y
==> Stopping wg-quick@wg0
==> Removing configuration and keys
==> Removing packages
==> Done. The server is back to its pre-WireGuard state.
```

It stops the tunnel, deletes `/etc/wireguard` (all keys and client configs), removes the firewall and NAT rules and the IP-forwarding setting, and uninstalls the packages. Forwarding itself stays on until the next reboot, so Docker or anything else that needs it keeps working. Every client config stops working.

On many servers at once, skip the prompt with `WG_YES=1`:

```bash
for h in vpn-fra vpn-lon vpn-nyc; do ssh "$h" 'sudo WG_YES=1 wg-install uninstall'; done
```

If the server only existed for the VPN, delete the VPS in your provider's panel instead. That's the cleanest uninstall of all, and it stops the billing.

![The whole lifecycle in three commands: install with curl, add devices with wg-install add, destroy with wg-install uninstall](https://marcinmitruk.link/img/Wireguard-installation/lifecycle.png)

## The manual way, step by step

This is what the script does, written out for learning, for debugging, or if you'd rather not run a script. The examples use Ubuntu and run as root (`sudo -i`).

### Step 1: Install the packages

```bash
apt update && apt install -y wireguard-tools qrencode iptables
```

The WireGuard kernel module is built into every Ubuntu and Debian kernel since 5.6. Only the userspace tools need to be installed.

### Step 2: Enable IP forwarding

The server has to pass packets between `wg0` and the internet:

```bash
echo 'net.ipv4.ip_forward = 1' > /etc/sysctl.d/99-wireguard.conf
sysctl -p /etc/sysctl.d/99-wireguard.conf
```

```text
net.ipv4.ip_forward = 1
```

### Step 3: Generate the keys

```bash
cd /etc/wireguard
umask 077                                   # new files readable by root only
wg genkey | tee server.key | wg pubkey > server.pub
wg genkey | tee client1.key | wg pubkey > client1.pub
wg genpsk > client1.psk                     # optional extra layer: preshared key
```

Every device needs its **own** key pair. The private key never leaves the device it belongs to. Only public keys are exchanged.

### Step 4: Find your network interface

```bash
ip -4 route get 1.1.1.1 | grep -oP 'dev \K\S+'
```

That's usually `eth0`, `ens3` or `enp1s0`. Use it in place of `eth0` below.

### Step 5: Write the server config

```bash
nano /etc/wireguard/wg0.conf
```

```ini
[Interface]
Address    = 10.8.0.1/24          # the server's address inside the VPN
ListenPort = 51820
PrivateKey = <contents of server.key>

# Firewall + NAT when the tunnel comes up, cleaned up when it goes down.
# -I inserts at the top, so it also works on images with a final REJECT rule (Oracle Cloud).
PostUp   = iptables -I INPUT -p udp --dport 51820 -j ACCEPT; iptables -I FORWARD -i %i -j ACCEPT; iptables -I FORWARD -o %i -m conntrack --ctstate RELATED,ESTABLISHED -j ACCEPT; iptables -t nat -A POSTROUTING -s 10.8.0.0/24 -o eth0 -j MASQUERADE
PostDown = iptables -D INPUT -p udp --dport 51820 -j ACCEPT; iptables -D FORWARD -i %i -j ACCEPT; iptables -D FORWARD -o %i -m conntrack --ctstate RELATED,ESTABLISHED -j ACCEPT; iptables -t nat -D POSTROUTING -s 10.8.0.0/24 -o eth0 -j MASQUERADE

[Peer]
# client1
PublicKey    = <contents of client1.pub>
PresharedKey = <contents of client1.psk>
AllowedIPs   = 10.8.0.2/32        # exactly one address for this client
```

`AllowedIPs = 10.8.0.2/32` on the server means "packets for 10.8.0.2 go to this peer, and this peer may only send from 10.8.0.2". `/32` is a single address, `/24` is 256 addresses, and `/0` is everything.

> **Why no `SaveConfig = true`?** With it enabled, WireGuard overwrites `wg0.conf` when the interface stops, and any edit you made to the file in the meantime is lost. Keep the file as the single source of truth instead.

### Step 6: Start the server

```bash
systemctl enable --now wg-quick@wg0
wg show
```

```text
interface: wg0
  public key: Czww65CpCTwMOmIdAV2+8d90H2IdXV3fr8TtJEvG9Wk=
  listening port: 51820

peer: V/0ucdJqMnziMPbz37tqe4gRi9Oz3z65qeK0ScctY0Q=
  allowed ips: 10.8.0.2/32
```

### Step 7: Write the client config

```ini
[Interface]
PrivateKey = <contents of client1.key>
Address    = 10.8.0.2/32
DNS        = 1.1.1.1, 1.0.0.1

[Peer]
PublicKey           = <contents of server.pub>
PresharedKey        = <contents of client1.psk>
Endpoint            = <server-public-ip>:51820
AllowedIPs          = 0.0.0.0/0, ::/0     # send ALL traffic through the VPN
PersistentKeepalive = 25                  # keeps the tunnel alive behind NAT
```

Save it as `client1.conf` and import it into the WireGuard app, or show it as a QR code for your phone:

```bash
qrencode -t ansiutf8 < client1.conf
```

> **Why `::/0` if the server has no IPv6?** Without it, your device keeps sending IPv6 traffic **outside** the tunnel, and sites like ipleak.net show your real IPv6 address. With `::/0`, IPv6 goes into the tunnel and stops there, so nothing leaks. Your browser falls back to IPv4.

### Step 8: Test

On the client, after connecting:

```bash
ping -c 3 10.8.0.1            # the server through the tunnel
curl -4 https://ifconfig.me   # should print the SERVER's IP
```

On the server:

```bash
wg show wg0 latest-handshakes # a recent timestamp = connected
```

## Troubleshooting

| Symptom | Likely cause and fix |
| --- | --- |
| No handshake at all | UDP 51820 is blocked in the **cloud firewall**, or `Endpoint` has the wrong IP |
| Handshake OK, but no internet | Forwarding is off (`sysctl net.ipv4.ip_forward`), or the wrong interface is in `MASQUERADE` |
| Works until a reboot | The service isn't enabled: `systemctl enable wg-quick@wg0` |
| Websites load, names don't | `DNS =` is missing from the client config |
| Your IPv6 shows on ipleak.net | Add `::/0` to the client's `AllowedIPs` |
| `RTNETLINK answers: Operation not supported` | The VPS uses OpenVZ/LXC without WireGuard support. Use a KVM VPS |

Logs:

```bash
journalctl -u wg-quick@wg0 -e
```

> **About ufw:** you don't need it for WireGuard. The `PostUp` rules open the port themselves. If you already use ufw, they still work, because they're inserted above ufw's rules. On **Oracle Cloud** don't enable ufw at all: it conflicts with Oracle's own iptables rules.

## Security notes

- **Private keys stay private.** `/etc/wireguard` is root-only (`chmod 700`). Never paste a `.key` file or a client config into a chat or a ticket.
- **One key pair per device.** Then you can revoke a lost phone (`wg-install remove phone`) without touching the others.
- **Keep the server patched:** `apt update && apt upgrade`, or turn on `unattended-upgrades`.
- **SSH is still the front door.** Use key-only login and consider `fail2ban`.

## Further reading

- [WireGuard: official site and whitepaper](https://www.wireguard.com/)
- [`wg(8)`](https://man7.org/linux/man-pages/man8/wg.8.html) and [`wg-quick(8)`](https://man7.org/linux/man-pages/man8/wg-quick.8.html) man pages
- [The installer script](/scripts/wg-install.sh): about 300 lines of plain Bash
