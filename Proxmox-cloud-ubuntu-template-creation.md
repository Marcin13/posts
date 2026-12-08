---
author: "Marcin M"
title: "Create a Cloud-Init Ubuntu Template in Proxmox VE"
date: 2022-06-24T13:16:41+01:00
lastmod: 2026-12-07T10:00:00+01:00
description: "Build one reusable cloud-init Ubuntu template in Proxmox VE, then clone fully-configured VMs in seconds. The complete qm workflow, plus virt-sysprep cleanup so every clone gets a unique identity."
summary: "Build a reusable cloud-init Ubuntu template in Proxmox with qm, then clone configured VMs in seconds. Includes the virt-sysprep cleanup that stops clones from sharing a machine-id or SSH host keys."
aliases: ["Proxmox"]
draft: false
categories: ["Proxmox", "Home lab"]
tags: ["proxmox", "cloud-init", "ubuntu", "homelab", "virt-sysprep"]
ShowToc: true
TocOpen: false
searchHidden: false
cover:
  image: "https://marcinmitruk.link/img/Proxmox-cloud-ubuntu-template-creation/cover.png"
  alt: "A golden cloud-init Ubuntu template in Proxmox VE"
  relative: false
editPost:
  URL: "https://github.com/Marcin13/posts/blob/master/Proxmox-cloud-ubuntu-template-creation.md"
---

If you spin up VMs on [Proxmox](https://www.proxmox.com/) by installing Ubuntu from an ISO every time, you're doing far more work than you need to. The better way is to build **one** cloud-init-enabled template and clone it. A new, fully-networked, SSH-ready VM then takes seconds instead of twenty minutes â€” and it's the foundation for bigger things, like my [Kubernetes-on-Proxmox cluster](/posts/build-an-awesome-kubernetes-cluster-using-proxmox-ve/), where every node is a clone of one template.

Here's the whole idea in one picture:

![Diagram: a single Proxmox cloud-init template (VM 9000) is cloned into web, Kubernetes and database VMs, each getting a unique identity on first boot](https://marcinmitruk.link/img/Proxmox-cloud-ubuntu-template-creation/clone-workflow.png)

## What is cloud-init, and why use it?

**Cloud-init** is the tool every cloud provider uses to personalise a generic OS image at first boot: it sets the hostname, creates your user, installs your SSH key, and configures networking from data handed to the VM. Proxmox can feed cloud-init that data through a virtual CD-ROM. So instead of baking settings into the image, you bake them in *per clone* â€” one template, many uniquely-configured VMs.

Ubuntu publishes ready-made cloud images built exactly for this. We'll import one.

## Step 1 â€” Download an Ubuntu cloud image

Run everything here as root on the Proxmox host. Grab a current cloud image (24.04 "noble" below â€” use whatever LTS you want):

```bash
cd /var/lib/vz/template/iso
wget https://cloud-images.ubuntu.com/noble/current/noble-server-cloudimg-amd64.img
```

> These `.img` files are small (a few hundred MB) because they're minimal server images designed to be customised by cloud-init â€” not full installer ISOs.

## Step 2 â€” Create the VM and import the disk

Create an empty VM (ID `9000`), give it a modern SCSI controller and a network bridge:

```bash
qm create 9000 --name ubuntu-2404-template --memory 2048 --cores 2 \
  --net0 virtio,bridge=vmbr0 --scsihw virtio-scsi-pci
```

Import the downloaded image as this VM's disk:

```bash
qm importdisk 9000 noble-server-cloudimg-amd64.img local-lvm
```

Attach the imported disk as `scsi0`:

```bash
qm set 9000 --scsi0 local-lvm:vm-9000-disk-0
```

> **Note:** Ubuntu cloud images need the `virtio-scsi-pci` controller (set above). Also check the imported disk's exact name in the Proxmox UI or with `qm config 9000` â€” it's usually `vm-9000-disk-0`.

## Step 3 â€” Add the cloud-init drive and finish the config

Attach a cloud-init CD-ROM â€” this is how Proxmox passes per-clone settings in:

```bash
qm set 9000 --ide2 local-lvm:cloudinit
```

Boot straight from the imported disk, and add a serial console (many cloud images expect one):

```bash
qm set 9000 --boot c --bootdisk scsi0
qm set 9000 --serial0 socket --vga serial0
```

Optionally enable the QEMU guest agent and resize the small cloud image up to something usable:

```bash
qm set 9000 --agent enabled=1
qm disk resize 9000 scsi0 +18G
```

## Step 4 â€” Set cloud-init defaults (optional but handy)

You can set a default user, SSH key and networking on the template so every clone inherits them (you can still override per clone):

```bash
qm set 9000 --ciuser marcin
qm set 9000 --sshkeys ~/.ssh/authorized_keys
qm set 9000 --ipconfig0 ip=dhcp
```

## Step 5 â€” Convert it to a template

Freeze the VM into a template so you can make fast **linked clones**:

```bash
qm template 9000
```

That's the golden image done. From here:

```bash
# Full clone (independent disk) â€” good for long-lived VMs
qm clone 9000 201 --name k8s-node-1 --full

# Linked clone (shares base, boots instantly) â€” great for throwaway labs
qm clone 9000 202 --name test-box
```

Set the per-clone network/identity if you didn't template defaults, then start it:

```bash
qm set 201 --ipconfig0 ip=10.0.1.21/24,gw=10.0.1.1
qm start 201
```

Cloud-init applies the hostname, user, key and IP on first boot. No installer, no manual steps.

## Cleaning an image before you template it

If you built your template from a VM you'd already booted and used (rather than a fresh cloud image), it carries identity that **must not** be cloned: the machine-id, SSH host keys, logs. Clones that share those will collide on the network and present identical SSH fingerprints.

`virt-sysprep` (from `libguestfs-tools`) wipes all of that. Run it on the Proxmox host against the template's disk. **Mind the line continuations â€” every line except the last needs a trailing `\`**, which the version of this guide floating around online gets wrong:

```bash
apt install -y --no-install-recommends libguestfs-tools

# Find the disk first
ls -l /dev/pve/ | grep vm-9000

# Then sanitize it
virt-sysprep -a /dev/pve/vm-9000-disk-0 \
  --operations defaults,-ssh-userdir \
  --run-command 'truncate -s0 /etc/machine-id' \
  --run-command 'rm -f /var/lib/dbus/machine-id' \
  --run-command 'ln -s /etc/machine-id /var/lib/dbus/machine-id'
```

`--operations defaults` already removes SSH host keys, logs, the package cache, temp files and bash history â€” so you don't need a long `--delete` list. A successful run prints each step:

```text
[   0.0] Examining the guest ...
[   7.7] Performing "abrt-data" ...
[   9.0] Performing "bash-history" ...
[   9.4] Performing "logfiles" ...
[   9.9] Performing "machine-id" ...
[  10.6] Performing "ssh-hostkeys" ...
[  10.9] Performing "customize" ...
[  11.0] Setting a random seed
```

> One caveat with `libguestfs-tools` on Proxmox: installing it is safe, but don't try to *manage* Proxmox guests with `libvirt` â€” Proxmox has its own stack. We're only using `virt-sysprep` as a disk-cleaning tool here.

## Why this is worth the setup

- **Seconds, not minutes.** A clone boots configured; no installer wizard.
- **Consistent.** Every VM starts from the same known-good base.
- **Scriptable.** `qm clone` in a loop gives you a whole cluster. This is exactly how the control plane and workers get built in the [Kubernetes-on-Proxmox guide](/posts/build-an-awesome-kubernetes-cluster-using-proxmox-ve/).

Build the template once, and provisioning stops being a chore.

## Useful links

- [Proxmox Cloud-Init Support (wiki)](https://pve.proxmox.com/wiki/Cloud-Init_Support)
- [Ubuntu cloud images](https://cloud-images.ubuntu.com)
- [virt-sysprep manual](https://manpages.ubuntu.com/manpages/jammy/man1/virt-sysprep.1.html)
