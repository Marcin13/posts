---
author: "Marcin M"
title: "Can't Reach Port 80 on Oracle Cloud Free Tier? Fix the Host Firewall"
date: 2022-06-25T17:26:41+01:00
lastmod: 2026-12-08T10:00:00+01:00
description: "Your web server answers curl localhost on an Oracle Cloud Always Free instance but times out from the internet. The usual culprit is the second firewall â€” Ubuntu's own iptables rules. Here's the two-line fix."
summary: "On Oracle Cloud's Always Free Ubuntu images, opening the port in the Security List isn't enough â€” the instance also ships a restrictive local iptables ruleset. Insert an ACCEPT rule for port 80 and persist it."
aliases: ["oracle"]
draft: false
categories: ["Oracle Cloud", "Networking"]
tags: ["oracle", "port", "iptables", "firewall"]
ShowToc: true
TocOpen: false
searchHidden: false
cover:
  image: "https://marcinmitruk.link/img/Cant-access-Oracle-Cloud-Always-Free-Compute-http-port-80/cover.png"
  alt: "Open port 80 on Oracle Cloud"
  relative: false
editPost:
  URL: "https://github.com/Marcin13/posts/blob/master/Cant-access-Oracle-Cloud-Always-Free-Compute-http-port-80.md"
---

You spin up a web server on an **Oracle Cloud Always Free** instance, open port 80 in the cloud console â€” and the site still won't load from the internet. `curl localhost` on the box returns the page, so the server is fine. The problem is almost always the **second firewall**.

## Two firewalls, not one

Oracle's Ubuntu images enforce traffic at **two layers**, and you have to open both:

1. **The VCN Security List (or Network Security Group)** â€” the cloud-side firewall in the OCI console. Add an **ingress rule** allowing TCP 80 from `0.0.0.0/0`.
2. **The instance's local `iptables`** â€” Oracle's Ubuntu image ships with a restrictive ruleset *inside* the VM that drops inbound traffic even after the Security List lets it through. This is the one everyone forgets.

A quick way to confirm you're hitting the local firewall: `curl localhost` works on the instance, but the same request from your laptop times out. That split is the tell.

## The fix: insert an iptables ACCEPT rule

Add a rule for port 80 and make it survive reboots:

```shell
sudo iptables -I INPUT 6 -m state --state NEW -p tcp --dport 80 -j ACCEPT
sudo netfilter-persistent save
```

- `-I INPUT 6` inserts the rule at position **6**, *above* the default REJECT rule in Oracle's chain. Appending with `-A` would put it after the REJECT and do nothing â€” order matters.
- `netfilter-persistent save` writes the rules so they're reloaded on boot.

For HTTPS, repeat with `--dport 443`.

Now test from outside the instance (your laptop, or an online port checker). The page should load.

> Same two-layer idea bites in other places too â€” for example, a listener on a cloud box needs its port open in *both* firewalls. See [reverse shells explained](/posts/reverse_shell/) for the defender's angle on outbound vs. inbound rules.
