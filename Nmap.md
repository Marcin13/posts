---
author: "Marcin M"
title: "Nmap: Host, Port and Service Discovery"
date: 2022-12-01T18:03:31Z
lastmod: 2026-12-08T10:00:00+01:00
description: "A practical introduction to Nmap for authorized security testing: host discovery, port scanning, service/version detection and NSE scripts â€” plus what each finding means for defenders."
summary: "Learn Nmap the right way for authorized testing and CTFs: host discovery, port scanning, -sV version detection and NSE scripts. Each section pairs the scan with the defensive takeaway â€” what to harden once you see the result."
aliases: []
draft: false
categories: ["Security", "Pentesting"]
tags: ["nmap", "recon", "pentest", "security"]
ShowToc: true
TocOpen: false
searchHidden: false
cover:
  image: "https://marcinmitruk.link/img/Nmap/cover.png"
  alt: "Nmap host, port and service discovery"
  relative: false
editPost:
  URL: "https://github.com/Marcin13/posts/blob/master/Nmap.md"
---

[Nmap](https://nmap.org/) ("Network Mapper") is the first tool most people reach for in security work: it tells you what hosts are up, what ports are open, and what's listening on them. It's equally a **blue-team** tool â€” the fastest way to audit your *own* attack surface and catch a service you forgot you exposed.

> **Authorization first.** Only scan systems you **own** or have **explicit written permission** to test. Unsolicited scanning of third-party hosts can be illegal and is against most providers' terms. The examples below use **`scanme.nmap.org`**, a host the Nmap project *explicitly provides* for learning, and private lab addresses. For CTFs and labs, scan only the targets in scope.

## Host discovery â€” what's alive?

Before scanning ports, find live hosts on a network you're authorized to assess:

```bash
nmap -sn 10.0.0.0/24      # ping sweep, no port scan
```

This lists responsive hosts. *Defensive angle:* if you see devices here you didn't know about, that's shadow IT or rogue hardware worth investigating.

## A basic port scan

Point Nmap at a host to see which TCP ports are open:

```bash
nmap scanme.nmap.org
```

```text
PORT   STATE SERVICE
22/tcp open  ssh
80/tcp open  http
```

By default Nmap scans the 1,000 most common ports. Widen it when needed:

```bash
nmap -p-        scanme.nmap.org   # all 65535 TCP ports
nmap -p 22,80,443 scanme.nmap.org # a specific list
nmap --top-ports 20 scanme.nmap.org
```

*Defensive angle:* every open port is attack surface. The best result on your own host is **as few open ports as possible** â€” close or firewall anything that doesn't need to be reachable.

## Service and version detection (-sV)

Knowing a port is open is half the story; you want to know *what* is listening and which version:

```bash
nmap -p 22 -sV scanme.nmap.org
```

```text
PORT   STATE SERVICE VERSION
22/tcp open  ssh     OpenSSH 8.9p1 Ubuntu 3ubuntu0.1 (protocol 2.0)
```

*Defensive angle:* version banners are exactly what an attacker uses to look up known CVEs. If Nmap can read your software versions, so can everyone else â€” keep services patched, and consider suppressing banners where practical.

## OS detection and a fuller scan

```bash
sudo nmap -A scanme.nmap.org    # -A = OS detect + version + default scripts + traceroute
```

`-A` is noisy but thorough â€” great for a lab or an authorized assessment where stealth isn't the goal.

## NSE â€” the Nmap Scripting Engine

Nmap ships with hundreds of scripts (`/usr/share/nmap/scripts/`) for deeper, categorized checks. Two useful **read-only** examples:

```bash
# What authentication methods does this SSH server accept?
nmap -p 22 --script ssh-auth-methods scanme.nmap.org

# Safe, non-intrusive discovery scripts
nmap -sV --script "default,safe" 10.0.0.5
```

```text
| ssh-auth-methods:
|   Supported authentication methods:
|     publickey
|_    password
```

That `password` line is a finding in itself.

> **On intrusive scripts (brute-force, `vuln`, exploitation):** Nmap *can* run credential brute-forcing and vulnerability scripts, and they have a legitimate place in a **scoped, authorized engagement or a CTF**. They are also noisy, can lock out accounts, and can crash fragile services â€” so run them only against systems you're cleared to hit, never opportunistically. This post deliberately focuses on discovery; use the intrusive categories responsibly and with permission.

## Reading the results as a defender

Turn each finding into an action on your own systems:

| Nmap showsâ€¦ | Harden byâ€¦ |
| --- | --- |
| SSH accepts **password** auth | Switch to key-only ([here's how](/posts/generate-an-ssh-key-for-ansible/)); add fail2ban |
| An unexpected **open port** | Close the service or restrict it with a firewall / security group |
| An **old version** in the banner | Patch it; subscribe to the vendor's advisories |
| A **management port** exposed to the internet | Put it behind a VPN or bind it to localhost + SSH tunnel |

## Save and compare scans

Keep output so you can diff your attack surface over time:

```bash
nmap -sV -oA baseline-scan scanme.nmap.org   # .nmap/.gnmap/.xml
ndiff baseline-scan.xml today-scan.xml        # what changed since last time?
```

Running this on a schedule against your own estate is a simple, effective early-warning system.

## Summary

- Scan only what you **own or are authorized to test** â€” use `scanme.nmap.org` and labs to practise.
- `-sn` finds hosts, a plain scan finds ports, **`-sV`** identifies services and versions.
- **NSE** adds depth; keep intrusive scripts for scoped, authorized work.
- Read every finding as a **defender**: fewer open ports, patched versions, key-based auth, management ports off the internet.
- `-oA` + `ndiff` turns Nmap into a recurring attack-surface monitor.
