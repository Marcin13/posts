---
author: "Marcin M"
title: "How to Open Ports 80 and 443 on an Oracle Cloud Instance"
date: 2025-07-08T12:33:47+01:00
lastmod: 2026-12-06T11:00:00+01:00
description: "Your web server runs, but the site times out from the internet. Oracle Cloud blocks traffic in two places: the VCN Security List and the instance firewall. Here is how to open HTTP and HTTPS in both, and how to check that it worked."
summary: "Oracle Cloud blocks web traffic in two places. Open ports 80 and 443 in the VCN Security List and in iptables, then test it from outside."
aliases: []
draft: true
categories: ['Networking', 'Linux', 'Oracle Cloud']
tags: ['Oracle', 'Cloud', 'Networking', 'Linux', 'Security', 'iptables']
ShowToc: true
TocOpen: false
searchHidden: false
cover:
  image: "https://marcinmitruk.link/img/How-to-open-ports-80-and-443-on-an-Oracle-Cloud-instance/cover.png"
  alt: "Open ports 80 and 443 on an Oracle Cloud instance: VCN Security List plus iptables"
  relative: false
editPost:
  URL: "https://github.com/Marcin13/posts/blob/master/How-to-open-ports-80-and-443-on-an-Oracle-Cloud-instance.md"
---

You installed Nginx or Apache on your Oracle Cloud instance, `curl localhost` returns your page, but from your laptop the browser just spins and then times out. That's expected: **Oracle Cloud blocks incoming traffic in two separate places**, and you have to open the port in both of them.

> **TL;DR**
>
> 1. Add an ingress rule for TCP `80` and `443` from `0.0.0.0/0` to the subnet's **Security List** in the OCI Console.
> 2. On the instance, insert `ACCEPT` rules for `80` and `443` **before** the `REJECT` rule in iptables, then save them.
> 3. Test from a machine outside Oracle Cloud.

## Why two firewalls?

![Diagram: a request goes from the internet through the Oracle Cloud Security List, then through iptables on the instance, and only then reaches Nginx or Apache](https://marcinmitruk.link/img/How-to-open-ports-80-and-443-on-an-Oracle-Cloud-instance/two-firewalls.png)

| Layer | Where it lives | What blocks you by default |
| --- | --- | --- |
| **1. Security List / NSG** | Oracle Cloud network (VCN) | Only SSH (`22`) is allowed in |
| **2. iptables** | Inside the instance OS | The `INPUT` chain ends with `REJECT` |
| **3. Your web server** | Nginx / Apache | Has to listen on `0.0.0.0`, not only `127.0.0.1` |

If any one of these says no, the connection fails. Most guides stop after step 1, which is why so many people think "I opened the port and it still doesn't work".

## Before you start

- An Oracle Cloud instance with a **public IP** (this guide uses an Ubuntu image; Oracle Linux is covered [below](#oracle-linux-firewalld)).
- SSH access to the instance.
- A web server installed. If you don't have one yet: `sudo apt install -y nginx`.

## Step 1: Open the ports in the VCN Security List

This is the cloud-level firewall. It applies to every instance in the subnet.

1. Sign in to the [Oracle Cloud Console](https://cloud.oracle.com/).
2. Open the menu â˜° â†’ **Networking** â†’ **Virtual cloud networks**.
3. Make sure the correct **compartment** is selected, then click the VCN your instance uses.
4. Go to **Security Lists** (in the newer console it is under the **Security** tab) and open the list attached to your instance's subnet, usually **Default Security List for vcn-â€¦**.
5. Click **Add Ingress Rules** and fill in:

| Field | Value |
| --- | --- |
| Stateless | â˜ leave **unchecked** |
| Source Type | `CIDR` |
| Source CIDR | `0.0.0.0/0` |
| IP Protocol | `TCP` |
| Source Port Range | leave empty (All) |
| Destination Port Range | `80` |
| Description | `HTTP` |

6. Click **+ Another Ingress Rule** and add the same rule with Destination Port Range `443` and Description `HTTPS`.
7. Click **Add Ingress Rules** to save.

> **Not sure which subnet?** Open **Compute â†’ Instances â†’ your instance**. The **Primary VNIC** section shows the subnet. Click it to see its Security Lists.

> **Using Network Security Groups (NSG)?** If your instance's VNIC is attached to an NSG, you can add the same two rules there instead. Traffic is allowed if **either** the Security List **or** the NSG allows it.

## Step 2: Connect to the instance

```bash
ssh -i ~/.ssh/your-key ubuntu@<your-instance-public-ip>
```

On Oracle Linux the user is `opc` instead of `ubuntu`.

## Step 3: Check that the web server is listening

```bash
sudo ss -tlnp | grep -E ':(80|443)\s'
```

Example output:

```text
LISTEN 0  511  0.0.0.0:80   0.0.0.0:*  users:(("nginx",pid=1287,fd=6))
LISTEN 0  511     [::]:80      [::]:*  users:(("nginx",pid=1287,fd=7))
```

What to look for:

- `0.0.0.0:80`, `*:80` or `[::]:80`: good, it accepts connections from outside.
- `127.0.0.1:80`: it only listens locally. Fix the `listen` directive in your Nginx/Apache config.
- **No output**: the service isn't running. Try `sudo systemctl status nginx` (or `apache2`).
- `443` is missing: normal until you set up a TLS certificate, for example with Certbot.

## Step 4: Open the ports in iptables

Oracle's Ubuntu images come with strict iptables rules. List them with line numbers:

```bash
sudo iptables -L INPUT -n --line-numbers
```

```text
num  target  prot opt source     destination
1    ACCEPT  all  --  0.0.0.0/0  0.0.0.0/0    state RELATED,ESTABLISHED
2    ACCEPT  icmp --  0.0.0.0/0  0.0.0.0/0
3    ACCEPT  all  --  0.0.0.0/0  0.0.0.0/0
4    ACCEPT  udp  --  0.0.0.0/0  0.0.0.0/0    udp spt:123
5    ACCEPT  tcp  --  0.0.0.0/0  0.0.0.0/0    state NEW tcp dpt:22
6    REJECT  all  --  0.0.0.0/0  0.0.0.0/0    reject-with icmp-host-prohibited
```

Rules are checked from top to bottom, and rule **6 rejects everything** that hasn't been accepted yet. So the new rules have to go **above** the `REJECT` line. Appending them with `-A` puts them below it, where they never match.

Insert both rules at position 6 (use the number your `REJECT` line has):

```bash
sudo iptables -I INPUT 6 -m state --state NEW -p tcp --dport 443 -j ACCEPT
sudo iptables -I INPUT 6 -m state --state NEW -p tcp --dport 80  -j ACCEPT
```

These take effect right away. Make them survive a reboot:

```bash
sudo netfilter-persistent save
```

This writes the current rules to `/etc/iptables/rules.v4`.

### Alternative: edit the rules file directly

If you prefer editing the file, open `/etc/iptables/rules.v4` and add the two lines **directly after the SSH rule** (and therefore before the `REJECT` line):

```bash
sudo nano /etc/iptables/rules.v4
```

```text
-A INPUT -p tcp -m state --state NEW -m tcp --dport 22 -j ACCEPT
-A INPUT -p tcp -m state --state NEW -m tcp --dport 80 -j ACCEPT
-A INPUT -p tcp -m state --state NEW -m tcp --dport 443 -j ACCEPT
-A INPUT -j REJECT --reject-with icmp-host-prohibited
```

Then load the file:

```bash
sudo iptables-restore < /etc/iptables/rules.v4
```

> **Don't use `ufw` on Oracle Cloud instances.** Oracle's images rely on their own iptables rules, including rules the boot volume needs. Enabling `ufw` on top of them can lock you out or prevent the instance from booting.

### Oracle Linux (firewalld)

Oracle Linux uses `firewalld` instead of raw iptables:

```bash
sudo firewall-cmd --permanent --add-service=http --add-service=https
sudo firewall-cmd --reload
sudo firewall-cmd --list-services
```

## Step 5: Test from outside

Run these from **your own computer**, not from the instance. Testing from the instance only proves the server works locally.

**Linux / macOS:**

```bash
nc -zv <your-instance-public-ip> 80
nc -zv <your-instance-public-ip> 443
curl -I http://<your-instance-public-ip>
```

**Windows (PowerShell):**

```powershell
Test-NetConnection <your-instance-public-ip> -Port 80
Test-NetConnection <your-instance-public-ip> -Port 443
```

Success looks like `Connection to â€¦ 80 port [tcp/http] succeeded!`, `TcpTestSucceeded : True`, or an `HTTP/1.1 200 OK` header.

## Troubleshooting

| Symptom | Most likely cause |
| --- | --- |
| **Timeout** (no answer at all) | The Security List rule is missing, or it was added to a subnet the instance doesn't use |
| **Connection refused** or `No route to host` | iptables is still rejecting: the `ACCEPT` rules are below the `REJECT` line |
| Works right away, broken after a reboot | You didn't run `netfilter-persistent save` |
| Port 80 works, 443 doesn't | Nothing listens on 443 yet. Install a certificate (for example `sudo certbot --nginx`) |
| `curl localhost` fails too | The web server isn't running or listens on a different port |

## Summary

On Oracle Cloud a port is reachable only when **both** firewalls allow it:

1. **Cloud:** an ingress rule in the VCN Security List (or NSG) for TCP `80` and `443` from `0.0.0.0/0`.
2. **Instance:** iptables `ACCEPT` rules inserted **above** the `REJECT` line, saved with `netfilter-persistent save` (or `firewall-cmd` on Oracle Linux).

Once both are in place, your web server is reachable from the internet, and you can set up HTTPS with Let's Encrypt.
