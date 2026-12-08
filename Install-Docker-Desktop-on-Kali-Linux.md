---
author: "Marcin M"
title: "Install Docker Engine and Docker Desktop on Kali Linux"
date: 2023-11-06T18:32:45+01:00
lastmod: 2026-12-07T10:00:00+01:00
description: "Install Docker on Kali Linux the right way: the Docker Engine from Docker's official Debian repo with a modern signed keyring, then optionally Docker Desktop. Includes the Kali-specific codename gotcha."
summary: "Install Docker Engine on Kali Linux using Docker's official Debian repo with a modern signed-by keyring (not the deprecated trusted.gpg.d), handle the Kali-rolling codename gotcha, then optionally add Docker Desktop."
aliases: ["debian", "docker", "kali"]
draft: false
categories: ["Kali Linux", "Docker"]
tags: ["kali", "docker", "linux"]
ShowToc: true
TocOpen: false
searchHidden: false
cover:
  image: "https://marcinmitruk.link/img/Install-Docker-Desktop-on-Kali-Linux/cover.png"
  alt: "Docker Engine and Docker Desktop on Kali Linux"
  relative: false
editPost:
  URL: "https://github.com/Marcin13/posts/blob/master/Install-Docker-Desktop-on-Kali-Linux.md"
---

Kali is Debian-based, so Docker installs cleanly â€” but there are two traps worth knowing before you start, and most guides walk straight into both.

**Trap 1: Engine vs Desktop.** They're different things. **Docker Engine** is the daemon and CLI you actually use to run containers. **Docker Desktop** is a GUI that runs the engine inside its own Linux VM. You almost certainly want the **Engine**; install Desktop only if you specifically want the GUI. This guide does Engine first (the important part), then Desktop as an optional extra.

**Trap 2: the codename.** Kali reports its release as `kali-rolling`, but Docker's repo has no `kali-rolling` suite â€” it's built for Debian codenames like `bookworm`. So we pin the Debian codename Kali currently tracks rather than letting the repo auto-detect. More on that below.

## Prerequisites

Check Docker's [system requirements](https://docs.docker.com/desktop/install/linux-install/#system-requirements) first â€” Docker Desktop in particular needs KVM virtualization support.

## Part 1 â€” Install Docker Engine

### 1. Add Docker's signing key (modern keyring)

Older guides pipe the key into `/etc/apt/trusted.gpg.d/`, which trusts it for your *whole* system â€” bad practice and now discouraged. The correct way is a dedicated keyring referenced with `signed-by`:

```bash
sudo apt update
sudo apt install -y ca-certificates curl
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/debian/gpg \
  -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc
```

### 2. Add the repository (with the right codename)

This is the Kali-specific bit. Set `CODENAME` to the Debian release Kali is based on â€” **`bookworm`** at the time of writing. Check [Docker's Debian install page](https://docs.docker.com/engine/install/debian/) for the current supported codenames if `bookworm` has moved on:

```bash
CODENAME=bookworm
echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] \
https://download.docker.com/linux/debian $CODENAME stable" \
  | sudo tee /etc/apt/sources.list.d/docker.list
```

### 3. Install the Engine and plugins

```bash
sudo apt update
sudo apt install -y docker-ce docker-ce-cli containerd.io \
  docker-buildx-plugin docker-compose-plugin
```

### 4. Start Docker and run it without sudo

```bash
sudo systemctl enable --now docker
sudo usermod -aG docker "$USER"
```

Log out and back in (or run `newgrp docker`) so the group change takes effect, then verify:

```bash
docker run --rm hello-world
```

`Hello from Docker!` means the Engine is working. For most people, **you're done here** â€” you have Docker.

## Part 2 â€” Docker Desktop (optional)

Only continue if you want the GUI. Docker Desktop for Linux is a `.deb` you install on top of the engine.

> **Version note:** Docker Desktop releases move quickly and some builds have had rough edges on Kali specifically. Grab the current `.deb` from the [official download page](https://docs.docker.com/desktop/setup/install/linux/debian/) rather than hardcoding an old version â€” Docker's own page always links the latest supported build.

Download the current package from that page, then install it (replace the filename with what you downloaded):

```bash
sudo apt install -y ./docker-desktop-amd64.deb
```

Start and enable it at the **user** level (Desktop runs as your user, not as a system service):

```bash
systemctl --user start docker-desktop
systemctl --user enable docker-desktop   # launch on login
```

To stop it:

```bash
systemctl --user stop docker-desktop
```

Docker Desktop also installs its own context. Switch between the Desktop VM and the system engine with:

```bash
docker context ls
docker context use default          # the system Engine
docker context use desktop-linux    # the Desktop VM
```

## Summary

- Install the **Engine** with Docker's official Debian repo and a **`signed-by` keyring** â€” not `trusted.gpg.d`.
- On Kali, pin the Debian **codename** (`bookworm`) because `kali-rolling` isn't a Docker suite.
- Add yourself to the `docker` group so you don't need `sudo`.
- **Docker Desktop is optional** â€” a GUI layer on top. Most workflows only need the Engine.
