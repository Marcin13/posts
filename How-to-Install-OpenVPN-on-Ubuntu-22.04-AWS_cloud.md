---
author: "Marcin M"
title: "Install OpenVPN on Ubuntu 22.04 on AWS EC2"
date: 2024-06-07T21:26:00+01:00
lastmod: 2026-12-07T10:00:00+01:00
description: "Spin up your own OpenVPN server on an AWS EC2 Ubuntu 22.04 instance in about ten minutes using the well-known angristan install script, then connect from any device. Includes the AWS security-group and client-config steps the script doesn't cover."
summary: "Stand up your own OpenVPN server on an Ubuntu 22.04 EC2 instance in ~10 minutes with the angristan install script, open the right AWS security-group port, generate a client profile, and connect."
aliases: ["openvpn-ubuntu-22.04", "aws-ec2-openvpn"]
draft: false
categories: ["Networking", "AWS"]
tags: ["OpenVPN", "Ubuntu", "AWS", "EC2", "VPN"]
ShowToc: true
TocOpen: false
searchHidden: false
cover:
  image: "https://marcinmitruk.link/img/How-to-Install-OpenVPN-on-Ubuntu-22.04-AWS_cloud/cover.png"
  alt: "OpenVPN server on Ubuntu 22.04 running on AWS EC2"
  relative: false
editPost:
  URL: "https://github.com/Marcin13/posts/blob/master/How-to-Install-OpenVPN-on-Ubuntu-22.04-AWS_cloud.md"
---

Running your own VPN gives you an encrypted tunnel to an endpoint **you** control, with a public IP in whatever AWS region you pick. It's great for reaching a private network, for a trusted exit point on untrusted Wi-Fi, or just for learning how a VPN actually fits together. On an EC2 instance the whole thing takes about ten minutes, mostly thanks to the excellent [angristan/openvpn-install](https://github.com/angristan/openvpn-install) script.

Here's what we're building: your device opens an encrypted tunnel to the EC2 instance, which forwards your traffic out to the internet from its own public IP.

![Diagram: a client device connects over an encrypted OpenVPN tunnel to an OpenVPN server on an AWS EC2 instance, which forwards traffic to the internet from its public IP](https://marcinmitruk.link/img/How-to-Install-OpenVPN-on-Ubuntu-22.04-AWS_cloud/vpn-flow.png)

## Prerequisites

- An **Ubuntu 22.04** EC2 instance running in your chosen region (a `t3.micro` is plenty).
- An **Elastic IP** attached to it â€” you want the address to survive a stop/start, since it's baked into every client profile.
- SSH access as the **`ubuntu`** user with your key pair.
- Access to edit the instance's **security group** (we'll open the VPN port there, not just in the OS firewall â€” a step people routinely forget).

## Step 1 â€” Connect and update

SSH in as `ubuntu` (AWS's default user for Ubuntu AMIs):

```bash
ssh -i ~/.ssh/my-key.pem ubuntu@<elastic-ip>
```

Confirm the release, then update:

```bash
lsb_release -a
```

```bash
sudo apt update && sudo apt upgrade -y && sudo apt autoremove -y
```

> **Use `&&`, not a single `&`.** A single `&` sends `apt update` to the background and immediately starts the upgrade against a stale package list. `&&` runs each command only if the previous one succeeded. This is a classic copy-paste bug in older guides.

## Step 2 â€” Download and run the install script

Fetch the script, make it executable, and run it as root:

```bash
curl -O https://raw.githubusercontent.com/angristan/openvpn-install/master/openvpn-install.sh
chmod +x openvpn-install.sh
sudo ./openvpn-install.sh
```

The script detects your settings and asks a short series of questions. Sensible answers for an EC2 box:

| Prompt | Answer | Why |
| --- | --- | --- |
| IPv4 address | your **Elastic IP** | What clients will connect to |
| IPv6 support | `n` | Unless your VPC/subnet actually has IPv6 |
| Port | `1194` (or a custom one) | Remember whatever you choose â€” you open it in AWS next |
| Protocol | **UDP** | Faster; use TCP only if UDP is blocked |
| DNS resolvers | **Cloudflare** or **Quad9** | A reliable public resolver (avoid leaking to your ISP) |
| Compression | `n` | Leave off â€” compression enables the VORACLE attack |
| Encryption | `n` (keep defaults) | The script's defaults are already strong |

> **Behind NAT?** If the server were behind NAT it would detect a private address and ask for the public one â€” on EC2 with an Elastic IP you just confirm the public IP.

Finally it asks for a **client name** (e.g. `laptop`) and whether to password-protect the config. It then generates the PKI, configures the server, and writes a `.ovpn` client file to `/home/ubuntu/<client-name>.ovpn`.

## Step 3 â€” Open the VPN port in the AWS security group

**This is the step that trips everyone up.** The script configures the server and the OS firewall, but AWS still blocks the port at the security group. Until you open it, the VPN silently won't connect.

In the EC2 console â†’ your instance â†’ **Security** â†’ the attached security group â†’ **Edit inbound rules**, add:

| Type | Protocol | Port | Source |
| --- | --- | --- | --- |
| Custom UDP | UDP | `1194` (your chosen port) | `0.0.0.0/0`, or better, **your own IP** |

Match the **protocol** (UDP) and **port** to what you told the script. Narrow the source to your own IP where you can.

(New to AWS security groups? The same idea applies to web ports in my note on [opening ports 80 and 443](/posts/how-to-open-ports-80-and-443-on-an-oracle-cloud-instance/) for the Oracle equivalent.)

## Step 4 â€” Confirm the server is running

```bash
sudo systemctl status openvpn@server
```

You want `active (running)`. Handy service commands:

```bash
sudo systemctl restart openvpn@server
sudo systemctl enable  openvpn@server   # start on boot
sudo journalctl -u openvpn@server -f    # follow the logs
```

## Step 5 â€” Get the client profile and connect

Copy the generated `.ovpn` to your machine with `scp`:

```bash
scp -i ~/.ssh/my-key.pem ubuntu@<elastic-ip>:/home/ubuntu/laptop.ovpn .
```

Then import it into an OpenVPN client:

- **Windows / macOS:** [OpenVPN Connect](https://openvpn.net/client/) â€” *Import Profile â†’ File*.
- **Linux:** `sudo openvpn --config laptop.ovpn`, or import it into NetworkManager.
- **iOS / Android:** the OpenVPN Connect app â€” AirDrop or email the `.ovpn` to the device.

Once connected, confirm your traffic is actually going through the tunnel by checking your public IP â€” it should now be the EC2 Elastic IP:

```bash
curl -s https://ifconfig.me
```

## Adding and removing clients later

Re-run the script any time; it detects the existing install and offers a menu:

```bash
sudo ./openvpn-install.sh
```

From there you can **add a new client**, **revoke** one (do this the moment a device is lost), or **uninstall** OpenVPN entirely. Generate one profile per device rather than sharing a single file â€” revocation is per-client.

## Don't forget the running cost

An EC2 instance with an Elastic IP bills by the hour whether or not you're connected, and AWS now charges for Elastic IPs. If this is an on-demand personal VPN, **stop the instance when you're done** â€” just keep the Elastic IP attached so the address (and your client profiles) stay valid. For an always-on VPN, a `t3.micro` or a small Lightsail instance is cheap enough to leave running.

## Conclusion

That's a working OpenVPN server on EC2: the angristan script does the heavy PKI and config work, and the two things you have to get right yourself are the **Elastic IP** (so profiles keep working) and the **security-group rule** (so the port is actually reachable). From here you can hand out a profile per device and revoke any of them independently.

## References

- [angristan/openvpn-install](https://github.com/angristan/openvpn-install) â€” the install script
- [OpenVPN Connect clients](https://openvpn.net/client/)
- [AWS EC2 documentation](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/EC2_GetStarted.html)
- [openvpn-terraform-install](https://github.com/dumrauf/openvpn-terraform-install) â€” if you'd rather automate the whole thing with Terraform
