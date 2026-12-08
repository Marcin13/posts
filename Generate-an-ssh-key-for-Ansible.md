---
author: "Marcin M"
title: "Generate an SSH Key for Ansible"
date: 2022-07-14T13:36:08+01:00
lastmod: 2026-12-08T10:00:00+01:00
description: "Ansible drives servers over plain SSH, so key-based login is step one. Generate a dedicated ed25519 key, push it to your managed nodes with ssh-copy-id, and cache the passphrase with ssh-agent."
summary: "Create a dedicated ed25519 SSH key for Ansible, copy it to your managed nodes with ssh-copy-id, and use ssh-agent to cache the passphrase. The first step before installing and running Ansible."
aliases: ["Ansible", "SSH"]
draft: false
categories: ["Ansible", "SSH"]
tags: ["ansible", "ssh", "ed25519", "automation"]
ShowToc: true
TocOpen: false
searchHidden: false
cover:
  image: "https://marcinmitruk.link/img/Generate-an-ssh-key-for-Ansible/cover.png"
  alt: "Generate an SSH key for Ansible"
  relative: false
editPost:
  URL: "https://github.com/Marcin13/posts/blob/master/Generate-an-ssh-key-for-Ansible.md"
---

Ansible has no agent. It manages servers by simply **connecting to them over SSH** and running tasks. So before you install Ansible or write a single playbook, you need **key-based SSH access** from your control node to every machine you want to manage. This is step one of the series â€” next come [installing Ansible](/posts/ansible-setup/) and [your first playbook](/posts/ansible/).

I keep a **dedicated key** just for Ansible rather than reusing my personal one â€” it's easy to rotate or revoke without touching anything else.

## 1. Generate the key

Use **ed25519** (modern, short, fast) and give it a clear comment and filename:

```bash
ssh-keygen -t ed25519 -C "ansible" -f ~/.ssh/ansible
```

- `-t ed25519` â€” the key type to prefer today (over older RSA).
- `-C "ansible"` â€” a comment so you recognise it later.
- `-f ~/.ssh/ansible` â€” the output path, so it doesn't clobber your default `id_ed25519`.

You'll be asked for an optional **passphrase**. Set one â€” `ssh-agent` (below) means you only type it once per session. This produces two files:

```text
~/.ssh/ansible       # private key â€” keep secret, never copy to servers
~/.ssh/ansible.pub   # public key  â€” this is what goes on the servers
```

## 2. Copy the public key to each managed node

`ssh-copy-id` installs the **public** key into the remote user's `~/.ssh/authorized_keys`. You authenticate once with the existing password; after that, the key takes over:

```bash
ssh-copy-id -i ~/.ssh/ansible.pub ubuntu@192.168.1.171
```

Repeat for each host. (On a cloud instance that already has a key but no password login, append the public key to `~/.ssh/authorized_keys` manually instead.)

## 3. Test the key

Confirm you can log in with the new key and nothing else:

```bash
ssh -i ~/.ssh/ansible ubuntu@192.168.1.171
```

Straight in, no password prompt (beyond your key passphrase)? You're ready for Ansible.

## 4. Cache the passphrase with ssh-agent

Typing the key passphrase for every host would defeat the point of automation. **ssh-agent** holds the unlocked key in memory for your session:

```bash
eval "$(ssh-agent)" && ssh-add ~/.ssh/ansible
```

Make it a one-word habit by adding an alias to your `~/.bashrc` (or `~/.zshrc`):

```bash
alias ssha='eval "$(ssh-agent)" && ssh-add ~/.ssh/ansible'
```

> The original version of this had a typo â€” `&&b` â€” which breaks the command. It's `&&`, and quoting `"$(ssh-agent)"` keeps it robust.

With the agent loaded, Ansible connects to every node without a single password prompt.

## Summary

- Ansible is **agentless** â€” it works over SSH, so key access comes first.
- Generate a **dedicated ed25519 key** (`-f ~/.ssh/ansible`) so it's easy to rotate.
- Push the **public** key with `ssh-copy-id`; the private key never leaves your control node.
- Use **ssh-agent** to unlock the key once per session.

Next: [install Ansible on your control node â†’](/posts/ansible-setup/)
