---
author: "Marcin M"
title: "Install NGINX on Debian and Ubuntu"
date: 2022-06-25T11:13:13+01:00
lastmod: 2026-12-07T10:00:00+01:00
description: "Two clean ways to install NGINX on Debian or Ubuntu: the quick distro package, or the official nginx.org repo with a modern signed keyring for the newest stable release. Plus the commands you actually use day to day."
summary: "Install NGINX on Debian/Ubuntu two ways: the quick distro package, or the official nginx.org repo with a modern signed keyring. Plus the day-to-day nginx commands."
aliases: []
draft: false
categories: ["NGINX", "Server"]
tags: ["nginx", "server", "debian", "ubuntu", "linux"]
ShowToc: true
TocOpen: false
searchHidden: false
cover:
  image: "https://marcinmitruk.link/img/Install-NGINX-on-Debian-Ubuntu/cover.png"
  alt: "Install NGINX on Debian and Ubuntu"
  relative: false
editPost:
  URL: "https://github.com/Marcin13/posts/blob/master/Install-NGINX-on-Debian-Ubuntu.md"
---

NGINX is the web server and reverse proxy I reach for most: fast, light, and happy to sit in front of anything. On Debian and Ubuntu there are two sensible ways to install it, and it's worth knowing which one you want **before** you start.

- **[The distro package](#option-a-the-distro-package-quickest)** â€” `apt install nginx`. One line, well integrated, slightly older version. Perfect for most setups.
- **[The official nginx.org repo](#option-b-the-official-nginx-repo-newest-stable)** â€” a few more steps, but you get the newest stable release straight from NGINX, with a proper signed keyring.

Pick one. You don't need both.

## Option A: the distro package (quickest)

For most servers this is all you need:

```bash
sudo apt update && sudo apt upgrade -y
sudo apt install -y nginx
```

> **A small but important detail:** run `apt update && apt upgrade`, with **`&&`**, not a single `&`. A single `&` sends `apt update` to the background and starts `apt upgrade` immediately against a stale package list, which is a classic copy-paste trap. `&&` runs the second command only after the first one succeeds.

That's it, [jump to verifying the install](#verify-the-install). The version you get is whatever your release ships, which is stable and patched but a little behind. If you specifically need the latest features, use the official repo instead.

## Option B: the official NGINX repo (newest stable)

This pulls NGINX straight from `nginx.org`. The old guides you'll find online use `apt-key add`, which is **deprecated and removed** in current Debian/Ubuntu. The modern, correct way is a dedicated keyring referenced with `signed-by`.

### 1. Install the prerequisites

```bash
sudo apt update
sudo apt install -y curl gnupg2 ca-certificates lsb-release debian-archive-keyring
```

### 2. Import the NGINX signing key into its own keyring

```bash
curl -fsSL https://nginx.org/keys/nginx_signing.key \
  | sudo gpg --dearmor -o /usr/share/keyrings/nginx-archive-keyring.gpg
```

Verify the key fingerprint matches NGINX's published one (`573B FD6B 3D8F BC64 1079 A6AB ABF5 BD82 7BD9 BF62`):

```bash
gpg --dry-run --quiet --no-keyring --import --import-options import-show \
  /usr/share/keyrings/nginx-archive-keyring.gpg
```

### 3. Add the repository

The repo URL includes your **distribution** (`ubuntu` or `debian`) and your **codename**. Find the codename with:

```bash
. /etc/os-release && echo "$ID $VERSION_CODENAME"
# e.g. "ubuntu jammy"  or  "debian bookworm"
```

Then add the repo (this example is the **stable** branch; swap `stable` for `mainline` if you want the newest features):

```bash
echo "deb [signed-by=/usr/share/keyrings/nginx-archive-keyring.gpg] \
http://nginx.org/packages/$(. /etc/os-release && echo $ID)/ \
$(. /etc/os-release && echo $VERSION_CODENAME) nginx" \
  | sudo tee /etc/apt/sources.list.d/nginx.list
```

Pin the official repo so it wins over the distro package:

```bash
echo -e "Package: *\nPin: origin nginx.org\nPin-Priority: 900" \
  | sudo tee /etc/apt/preferences.d/99nginx
```

### 4. Install

```bash
sudo apt update
sudo apt install -y nginx
```

## Start and enable NGINX

Both options install a systemd service. Start it now and have it start on boot:

```bash
sudo systemctl enable --now nginx
```

(`enable --now` does both at once. On very old init systems you'd use `sudo service nginx start`, but systemd is standard on current Debian and Ubuntu.)

## Verify the install

Check the version and that the service is up:

```bash
nginx -v
systemctl status nginx
```

Then confirm it actually answers requests:

```bash
curl -I http://localhost
```

You want to see `HTTP/1.1 200 OK` and a `Server: nginx` header. From another machine, browse to the server's IP and you should get the NGINX welcome page.

> **Nothing on port 80?** If the server is on a cloud provider, the web port is almost certainly blocked at the firewall. On AWS open HTTP/HTTPS in the security group; on Oracle Cloud see my note on [opening ports 80 and 443](/posts/how-to-open-ports-80-and-443-on-an-oracle-cloud-instance/).

## The NGINX commands you'll actually use

`nginx` takes a handful of flags that are worth committing to memory:

| Command | What it does |
| --- | --- |
| `nginx -t` | **Test the config** for syntax errors. Run this before every reload |
| `nginx -T` | Test **and** print the full resolved config â€” great for support and debugging |
| `nginx -v` / `nginx -V` | Version; `-V` also shows build options and compiled-in modules |
| `nginx -s reload` | Reload config with **zero downtime** (finishes in-flight requests) |
| `nginx -s quit` | Graceful stop (lets current requests finish) |
| `nginx -s stop` | Immediate stop |
| `nginx -s reopen` | Reopen log files (use this after log rotation) |

In practice the golden two-step for any config change is:

```bash
sudo nginx -t && sudo systemctl reload nginx
```

Test first, reload only if the test passes. That one habit will save you from taking a site down with a stray semicolon.

## Where things live

| Path | What it is |
| --- | --- |
| `/etc/nginx/nginx.conf` | Main config file |
| `/etc/nginx/conf.d/` | Drop-in configs (nginx.org package) |
| `/etc/nginx/sites-available/` + `sites-enabled/` | Per-site configs (distro package) |
| `/var/log/nginx/` | `access.log` and `error.log` |
| `/usr/share/nginx/html/` or `/var/www/html/` | Default web root |

## Summary

- For most setups, **`apt install nginx`** is all you need.
- For the newest stable release, add the **official nginx.org repo with a `signed-by` keyring** â€” never the deprecated `apt-key`.
- Always use **`&&`** between `apt update` and `apt upgrade`.
- Make `sudo nginx -t && sudo systemctl reload nginx` your reflex for every change.
