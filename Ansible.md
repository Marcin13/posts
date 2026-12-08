---
author: "Marcin M"
title: "Ansible: Inventory, Ad-hoc Commands and Your First Playbook"
date: 2022-07-14T17:14:30+01:00
lastmod: 2026-12-08T10:00:00+01:00
description: "Get productive with Ansible: build an inventory, wire up ansible.cfg, run ad-hoc commands against all your hosts, and write your first idempotent playbook to install software â€” agentless, over SSH."
summary: "The practical starting point for Ansible: inventory, ansible.cfg, ad-hoc commands (ping, gather_facts), and a first idempotent playbook that installs Apache + PHP. Agentless, over SSH, with --check for dry runs."
aliases: ["Ansible"]
draft: false
categories: ["Ansible", "Automation"]
tags: ["ansible", "automation", "devops", "playbook"]
ShowToc: true
TocOpen: false
searchHidden: false
cover:
  image: "https://marcinmitruk.link/img/Ansible/cover.png"
  alt: "Ansible inventory, ad-hoc commands and playbooks"
  relative: false
editPost:
  URL: "https://github.com/Marcin13/posts/blob/master/Ansible.md"
---

Ansible is the tool I reach for whenever I need to do the *same thing* to more than one server. Its best feature is what it *doesn't* need: **no agent** on the managed machines. It connects over SSH, runs the task, and disconnects. That's the whole model.

![Diagram: an Ansible control node pushes tasks over SSH to several managed nodes, none of which run an agent](https://marcinmitruk.link/img/Ansible/architecture.png)

This is the third part of the series â€” it assumes you've [set up an SSH key](/posts/generate-an-ssh-key-for-ansible/) and [installed Ansible](/posts/ansible-setup/).

## 1. The inventory â€” list your hosts

The **inventory** tells Ansible which machines exist. The simplest form is an INI file, one host per line. Group them so you can target a subset:

```ini
# inventory
[web]
192.168.1.171
192.168.1.172

[db]
192.168.1.173
```

Now `web`, `db` or `all` are valid targets.

## 2. ansible.cfg â€” stop repeating yourself

Without config, every command needs `-i inventory`, `--private-key`, `--user`â€¦ Put those defaults in an `ansible.cfg` in your project directory:

```ini
# ansible.cfg
[defaults]
inventory            = inventory
remote_user          = ubuntu
private_key_file     = ~/.ssh/ansible
host_key_checking    = True
```

> Keep `host_key_checking = True` in any real environment â€” it's what protects you from connecting to an impersonated host. You can set it to `False` only for throwaway labs where host keys churn constantly.

## 3. Ad-hoc commands â€” one-offs across every host

Ad-hoc commands run a single module without a playbook. Start with `ping` (not an ICMP ping â€” it checks SSH + Python are working):

```bash
ansible all -m ping
```

```text
192.168.1.171 | SUCCESS => { "ping": "pong" }
192.168.1.172 | SUCCESS => { "ping": "pong" }
192.168.1.173 | SUCCESS => { "ping": "pong" }
```

Other everyday ad-hoc commands:

```bash
# List which hosts a pattern matches
ansible all --list-hosts

# Gather all facts about the hosts (OS, IPs, memory, â€¦)
ansible all -m gather_facts

# ...limited to one host
ansible all -m gather_facts --limit 192.168.1.171

# Run an arbitrary shell command everywhere
ansible web -m command -a "uptime"
```

Because `ansible.cfg` sets the inventory, user and key, these stay short â€” no `-i`/`--key-file` needed.

## 4. Your first playbook â€” idempotent and repeatable

A **playbook** is a YAML file describing the desired state. This one installs Apache and PHP on Ubuntu hosts. **Watch the indentation** â€” YAML is strict, and the version of this that circulates online has the `become`/`tasks` keys mis-indented, which won't run:

```yaml
# install_apache.yml
---
- hosts: all
  become: true
  tasks:
    - name: Install Apache and PHP on Ubuntu servers
      ansible.builtin.apt:
        name:
          - apache2
          - libapache2-mod-php
        state: latest
        update_cache: true
      when: ansible_distribution == "Ubuntu"
```

Key ideas:

- `become: true` runs tasks with `sudo`.
- `state: latest` is **declarative** â€” Ansible installs the packages only if they're missing or outdated. Run it twice and the second run changes nothing. That's **idempotency**, the whole point of Ansible.
- `when:` makes the task conditional on a gathered fact.

Run it:

```bash
ansible-playbook install_apache.yml
```

### Dry run first with --check

Before any playbook touches a server, preview what it *would* do without making changes:

```bash
ansible-playbook --check install_apache.yml
```

This is the habit that saves you from surprises on real infrastructure.

## 5. The reverse playbook

Because playbooks describe state, "undo" is just another desired state â€” `absent`:

```yaml
# remove_apache.yml
---
- hosts: all
  become: true
  tasks:
    - name: Remove Apache and its PHP module
      ansible.builtin.apt:
        name:
          - apache2
          - libapache2-mod-php
        state: absent
```

```bash
ansible-playbook --check remove_apache.yml   # preview
ansible-playbook remove_apache.yml           # apply
```

## Finding modules and options

Ansible has a module for almost everything. Look one up from the command line:

```bash
ansible-doc apt
ansible-doc ansible.builtin.service
```

## Summary

- The **inventory** lists hosts (grouped); **ansible.cfg** stores your defaults.
- **Ad-hoc commands** (`ansible all -m ping`) are great for one-offs.
- **Playbooks** describe desired state and are **idempotent** â€” safe to re-run.
- Preview with **`--check`**, mind your **YAML indentation**, and look up modules with **`ansible-doc`**.

That completes the series: [SSH key](/posts/generate-an-ssh-key-for-ansible/) â†’ [install](/posts/ansible-setup/) â†’ playbooks.
