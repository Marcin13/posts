---
author: "Marcin M"
title: "Install Ansible with Python 3 and pipx"
date: 2022-09-24T07:04:49+01:00
lastmod: 2026-12-08T10:00:00+01:00
description: "Install Ansible cleanly on your control node using Python 3 and pipx â€” an isolated install that won't fight your system packages. With the older pip method and how to verify the install."
summary: "Install Ansible on your control node the clean way with pipx (isolated from system Python), verify it, and know when the older pip --user method still applies. Step two of the Ansible series."
aliases: ["Ansible", "setup"]
draft: false
categories: ["Ansible", "Setup"]
tags: ["ansible", "python", "pipx", "setup"]
ShowToc: true
TocOpen: false
searchHidden: false
cover:
  image: "https://marcinmitruk.link/img/Ansible-setup/cover.png"
  alt: "Install Ansible with Python 3 and pipx"
  relative: false
editPost:
  URL: "https://github.com/Marcin13/posts/blob/master/Ansible-setup.md"
---

Ansible only needs to be installed in **one place**: the **control node** â€” your laptop or a jump box. The managed servers need nothing but SSH and Python, which they already have. (If you haven't set up SSH access yet, start with [generating an SSH key for Ansible](/posts/generate-an-ssh-key-for-ansible/).)

Ansible is a Python package, and the cleanest way to install a Python *application* today is **pipx**, which puts it in its own isolated virtual environment so it never collides with system packages.

## Check what you have

Confirm Python 3 is present (it is, on any modern Linux/macOS):

```bash
python3 --version
```

And check whether Ansible is already installed:

```bash
ansible --version
```

If that prints a version, you're done. If not, install it.

## Install Ansible with pipx (recommended)

Install pipx if you don't have it, then install Ansible with it:

```bash
# Debian/Ubuntu
sudo apt install -y pipx
pipx ensurepath

# Then install Ansible (isolated environment)
pipx install --include-deps ansible
```

`--include-deps` pulls in the full Ansible package (the `ansible` community collection bundle, not just `ansible-core`), which is what most people want. Restart your shell (so `ensurepath` takes effect) and verify:

```bash
ansible --version
```

```text
ansible [core 2.17.x]
  python version = 3.12.x
```

> **Why pipx and not `sudo pip install`?** Modern distributions ship an "externally managed" Python and will refuse (or warn about) `pip install` into the system environment â€” it can break OS tools that depend on specific Python packages. pipx sidesteps all of that with a dedicated venv per app.

## The older pip method

You'll still see the `pip --user` approach in older guides. It works where pipx isn't available:

```bash
python3 -m pip install --upgrade --user pip
python3 -m pip install --user ansible
```

On a current Debian/Ubuntu this may need `--break-system-packages`, which is exactly the mess pipx avoids â€” so prefer pipx.

## Upgrading and removing

With pipx it's tidy:

```bash
pipx upgrade ansible
pipx uninstall ansible
```

## Summary

- Install Ansible only on the **control node**; managed hosts need nothing.
- Prefer **pipx** â€” an isolated install that won't fight system Python.
- Verify with `ansible --version`.

Next: [inventory, ad-hoc commands and your first playbook â†’](/posts/ansible/)
