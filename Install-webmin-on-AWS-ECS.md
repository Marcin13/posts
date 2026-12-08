---
author: "Marcin M"
title: "Install Webmin on Amazon Linux, RHEL or CentOS"
date: 2022-05-29T10:34:52+01:00
lastmod: 2026-12-08T10:00:00+01:00
description: "Install Webmin â€” the web-based admin panel â€” on an Amazon Linux / RHEL / CentOS EC2 instance, reach it safely over HTTPS, and lock down port 10000 instead of disabling TLS like the old guides tell you to."
summary: "Install Webmin on an Amazon Linux / RHEL / CentOS server, keep HTTPS on (don't disable it), set a login password, and restrict port 10000 to your own IP or reach it over an SSH tunnel."
aliases: ["Webmin"]
draft: false
categories: ["AWS", "Linux"]
tags: ["aws", "ec2", "webmin", "linux", "rhel"]
ShowToc: true
TocOpen: false
searchHidden: false
cover:
  image: "https://marcinmitruk.link/img/Install-webmin-on-AWS-ECS/cover.png"
  alt: "Install Webmin on a Linux server"
  relative: false
editPost:
  URL: "https://github.com/Marcin13/posts/blob/master/Install-webmin-on-AWS-ECS.md"
---

**Webmin** is a web-based control panel for administering a Linux server: manage users, services, the firewall, cron jobs, packages, DNS and more from your browser, without editing config files by hand. It's genuinely handy on a headless EC2 box. This guide installs it on **Amazon Linux / RHEL / CentOS** and â€” unlike a lot of older tutorials â€” keeps it **secure** instead of switching TLS off.

> **One thing up front:** some guides tell you to set `ssl=0` to "fix" the HTTPS warning. **Don't.** That sends your admin password over the network in plain text. Webmin's self-signed certificate is fine; the right fix is to *trust the warning* and, more importantly, to **not expose port 10000 to the whole internet**. We'll do that at the end.

## Step 1 â€” Add the Webmin repository

Webmin provides an official repo. The modern one-liner sets it up with a signed key automatically:

```bash
curl -o setup-repos.sh https://raw.githubusercontent.com/webmin/webmin/master/setup-repos.sh
sudo sh setup-repos.sh
```

Prefer to do it by hand? Create `/etc/yum.repos.d/webmin.repo`:

```ini
[Webmin]
name=Webmin Distribution Neutral
baseurl=https://download.webmin.com/download/newkey/yum
enabled=1
gpgcheck=1
gpgkey=https://download.webmin.com/jcameron-key.asc
```

(Note the **`newkey`** path â€” Webmin rotated its signing key; the old key path fails GPG checks on current systems.)

## Step 2 â€” Update and install

Amazon Linux 2023 and current RHEL use **`dnf`** (older Amazon Linux 2 uses `yum` â€” the commands are otherwise identical):

```bash
sudo dnf update -y
sudo dnf install -y webmin
```

> The old guide wrote `yum update -y & yum upgrade -y` with a single `&` â€” that backgrounds the update and runs the upgrade against a stale list. Use separate commands (or `&&`), never a lone `&`.

Dependencies are resolved automatically. Start Webmin and have it start on boot:

```bash
sudo systemctl enable --now webmin
```

## Step 3 â€” Set a login password

On a cloud image there's no root password, so you can't log in with "the root password" as some guides assume. Set the Webmin **root** password explicitly:

```bash
sudo /usr/libexec/webmin/changepass.pl /etc/webmin root YOUR_STRONG_PASSWORD
sudo systemctl restart webmin
```

(On some distributions the path is `/usr/share/webmin/changepass.pl`.)

## Step 4 â€” Open port 10000 â€” but only to yourself

Webmin listens on **TCP 10000**. You need to allow it in the EC2 **security group**, but scope it tightly â€” this is an admin panel, so **never** open it to `0.0.0.0/0`.

In the EC2 console â†’ your instance â†’ **Security** â†’ security group â†’ **Edit inbound rules**:

| Type | Protocol | Port | Source |
| --- | --- | --- | --- |
| Custom TCP | TCP | 10000 | **My IP** (`1.2.3.4/32`) |

## Step 5 â€” Log in over HTTPS

Browse to:

```text
https://<your-ec2-public-ip>:10000
```

Your browser will warn about the **self-signed certificate** â€” that's expected (Webmin generated it itself). Click through (**Advanced â†’ Proceed**); the connection is still encrypted. Log in as `root` with the password you set in Step 3.

> **Keep HTTPS on.** The warning is cosmetic; disabling SSL to remove it would expose your credentials. If you want a trusted certificate with no warning, point a domain at the box and use a Let's Encrypt cert (Webmin can manage this for you under *Webmin â†’ Webmin Configuration â†’ SSL Encryption*).

## Even safer: don't open 10000 at all â€” use an SSH tunnel

The most secure option is to leave port 10000 **closed** in the security group entirely and reach Webmin over SSH. From your machine:

```bash
ssh -L 10000:localhost:10000 ec2-user@<your-ec2-public-ip>
```

Then browse to **`https://localhost:10000`**. Webmin is reachable only through your authenticated SSH session â€” nothing is exposed to the internet.

## Summary

- Add the **official Webmin repo** (with the `newkey` path) and install with `dnf`/`yum`.
- Set the Webmin **root password** with `changepass.pl` â€” cloud images have none by default.
- **Keep TLS on.** Accept the self-signed warning, or use Let's Encrypt â€” never set `ssl=0`.
- **Restrict port 10000** to your own IP, or better, reach it over an **SSH tunnel** with the port closed.
