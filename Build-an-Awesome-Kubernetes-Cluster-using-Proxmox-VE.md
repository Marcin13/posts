---
author: "Marcin M"
title: "Build a Kubernetes Cluster on Proxmox VE"
date: 2023-06-09T11:49:23+01:00
lastmod: 2026-12-07T10:00:00+01:00
description: "Build a real multi-node Kubernetes cluster on your own hardware using Proxmox VE: a golden Ubuntu template, kubeadm, containerd with systemd cgroups, the current pkgs.k8s.io repo, and Flannel. The full, corrected walkthrough."
summary: "Build a real multi-node Kubernetes cluster on Proxmox VE: a reusable Ubuntu golden template, containerd with systemd cgroups, kubeadm with the current pkgs.k8s.io repo (not the dead Google apt repo), and Flannel networking."
aliases: ["k8s", "kubernetes"]
draft: false
categories: ["Kubernetes", "Home lab"]
tags: ["kubernetes", "proxmox", "kubeadm", "containerd", "homelab"]
ShowToc: true
TocOpen: false
searchHidden: false
cover:
  image: "https://marcinmitruk.link/img/Build-an-Awesome-Kubernetes-Cluster-using-Proxmox-VE/cover.png"
  alt: "Kubernetes cluster running on Proxmox VE"
  relative: false
editPost:
  URL: "https://github.com/Marcin13/posts/blob/master/Build-an-Awesome-Kubernetes-Cluster-using-Proxmox-VE.md"
---

Managed Kubernetes is great for production, but it hides the parts you most want to understand when you're learning: how a node actually joins, what the container runtime is doing, why the pod network matters. Running your own cluster on [Proxmox VE](https://www.proxmox.com/) fixes that. You get real nodes you can break and rebuild, for free, on hardware you already own, like my [Dell PowerEdge T610](/posts/dell-poweredge-t610/).

This is the walkthrough I wish I'd had: a reusable golden template, `kubeadm`, and the **current** Kubernetes package repo (the old guides all point at a repo that has been shut off).

> **Heads up on old tutorials.** Almost every K8s-on-Proxmox guide online still uses `apt-key add` and the `packages.cloud.google.com` / `apt.kubernetes.io` repository. **Both are dead.** `apt-key` is removed from current Debian/Ubuntu, and the old Google-hosted repo was frozen and is being retired in favour of `pkgs.k8s.io`. Follow the commands here, not the ones from 2021.

## What you'll need

- Proxmox VE up and running.
- An **Ubuntu Server 22.04** cloud image or ISO to build one golden VM from.
- Plan for **one control-plane node** (2 vCPU / 2 GB RAM minimum) and **one or more workers** (1 vCPU / 1â€“2 GB each). More is better once you start deploying things.
- Each VM should keep a **stable IP** â€” a DHCP reservation on your router is easiest; a static Netplan config also works.

Here's the shape of what we're building:

![Diagram: a Proxmox VE host runs one Kubernetes control-plane VM and several worker VMs on a shared bridge network, all cloned from a single golden Ubuntu template](https://marcinmitruk.link/img/Build-an-Awesome-Kubernetes-Cluster-using-Proxmox-VE/topology.png)

## The strategy: build one VM, clone the rest

The smart move on Proxmox is to prepare **one** VM with everything Kubernetes needs, turn it into a **template**, and clone your control plane and workers from it. You do the fiddly setup once. The clone-time cleanup (new machine-id, new hostname) is what stops every node from colliding on the network.

## Step 1 â€” Prepare the base VM

Create an Ubuntu Server 22.04 VM and run this **on that single VM**. It installs containerd, points it at the systemd cgroup driver (what `kubelet` expects), disables swap, and loads the kernel modules the pod network needs.

```bash
#!/bin/bash
set -euo pipefail

# Update the system. Note the && â€” never a single & here:
# a single & backgrounds 'apt update' and runs upgrade against a stale list.
sudo apt update && sudo apt upgrade -y && sudo apt autoremove -y

# --- Container runtime: containerd ---
sudo apt install -y containerd
sudo mkdir -p /etc/containerd
containerd config default | sudo tee /etc/containerd/config.toml >/dev/null

# Use the systemd cgroup driver (required to match kubelet)
sudo sed -i 's/\(SystemdCgroup = \)false/\1true/' /etc/containerd/config.toml
sudo systemctl restart containerd

# --- Kernel prerequisites ---
# Load the modules Kubernetes networking needs, now and on every boot
cat <<EOF | sudo tee /etc/modules-load.d/k8s.conf
overlay
br_netfilter
EOF
sudo modprobe overlay
sudo modprobe br_netfilter

# Let iptables see bridged traffic and enable forwarding
cat <<EOF | sudo tee /etc/sysctl.d/k8s.conf
net.bridge.bridge-nf-call-iptables  = 1
net.bridge.bridge-nf-call-ip6tables = 1
net.ipv4.ip_forward                 = 1
EOF
sudo sysctl --system

# --- Disable swap (kubeadm refuses to run with swap on) ---
sudo swapoff -a
sudo sed -i '/\sswap\s/s/^/#/' /etc/fstab
```

The original version of this guide used `overlay` without loading it and relied on editing `/etc/sysctl.conf` by hand â€” the block above is the version that actually works end to end.

## Step 2 â€” Install the Kubernetes packages (the current way)

Still on the base VM. This uses the **`pkgs.k8s.io`** community repo with a proper `signed-by` keyring. Pick the minor version you want (`v1.30` here) â€” the repo is split per minor version now.

```bash
#!/bin/bash
set -euo pipefail

K8S_MINOR="v1.30"

sudo apt install -y apt-transport-https ca-certificates curl gpg

# Signing key into its own keyring (replaces the removed 'apt-key add')
curl -fsSL "https://pkgs.k8s.io/core:/stable:/${K8S_MINOR}/deb/Release.key" \
  | sudo gpg --dearmor -o /etc/apt/keyrings/kubernetes-apt-keyring.gpg

# Repository, referenced to that keyring
echo "deb [signed-by=/etc/apt/keyrings/kubernetes-apt-keyring.gpg] https://pkgs.k8s.io/core:/stable:/${K8S_MINOR}/deb/ /" \
  | sudo tee /etc/apt/sources.list.d/kubernetes.list

sudo apt update
sudo apt install -y kubelet kubeadm kubectl

# Pin them so an unattended upgrade can't move you to an incompatible version
sudo apt-mark hold kubelet kubeadm kubectl
```

> If `/etc/apt/keyrings` doesn't exist on your release, create it first with `sudo mkdir -p -m 755 /etc/apt/keyrings`.

## Step 3 â€” Clean up, then turn the VM into a template

Before cloning, wipe the identity so every clone is unique. **Run this on the base VM**; it shuts the VM down at the end.

```bash
#!/bin/bash
# Pre-clone cleanup â€” run ON the base VM
sudo apt clean
sudo apt -y autoremove

# Reset hostname and machine identity (clones must not share these)
sudo truncate -s0 /etc/hostname
sudo truncate -s0 /etc/machine-id
sudo rm -f /var/lib/dbus/machine-id
sudo ln -s /etc/machine-id /var/lib/dbus/machine-id

# Clear history, then power off
cat /dev/null > ~/.bash_history && history -c
sudo shutdown -h now
```

Then, **on the Proxmox host**, you can optionally sanitize the disk image with `virt-sysprep` (from the `libguestfs-tools` package). Watch the line continuations â€” every line except the last needs a trailing `\`, which the original guide was missing:

```bash
# On the Proxmox host. Replace 9004 with your template VM's ID / disk.
virt-sysprep -a /dev/pve/vm-9004-disk-0 \
  --operations machine-id,ssh-hostkeys,logfiles,tmp-files,bash-history \
  --run-command 'truncate -s0 /etc/hostname' \
  --run-command 'hostnamectl set-hostname localhost'
```

Now in the Proxmox UI: right-click the VM â†’ **Convert to template**. From here, **Clone** (full clone) once for the control plane and once per worker. Give each clone a distinct hostname (`k8s-master`, `k8s-node-1`, â€¦) and confirm each has its own IP before continuing.

## Step 4 â€” Initialize the control plane (control node only)

On the control-plane clone, set `--control-plane-endpoint` to **its own IP** and a pod CIDR that matches your network plugin. `10.244.0.0/16` is Flannel's default â€” keep it.

```bash
sudo kubeadm init \
  --control-plane-endpoint=10.0.1.110 \
  --node-name=k8s-master \
  --pod-network-cidr=10.244.0.0/16
```

When it finishes, set up `kubectl` for your user (copy the exact block `kubeadm` prints):

```bash
mkdir -p $HOME/.kube
sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config
sudo chown $(id -u):$(id -g) $HOME/.kube/config
```

`kubeadm` also prints a **`kubeadm join â€¦` command** containing a token and CA hash. **Copy it** â€” you'll run it on each worker next.

### Install the pod network (control node only)

Nodes stay `NotReady` until a CNI is installed. Flannel is the simplest:

```bash
kubectl apply -f https://github.com/flannel-io/flannel/releases/latest/download/kube-flannel.yml
```

## Step 5 â€” Join the workers

On **each worker clone**, run the join command `kubeadm init` gave you (with `sudo`):

```bash
sudo kubeadm join 10.0.1.110:6443 --token <token> \
  --discovery-token-ca-cert-hash sha256:<hash>
```

Lost the command, or the token expired (they last 24h)? Generate a fresh one on the control plane:

```bash
kubeadm token create --print-join-command
```

## Step 6 â€” Verify

Back on the control plane, watch the nodes come up. It can take a couple of minutes for each to report `Ready`:

```bash
kubectl get nodes -o wide
```

```text
NAME         STATUS   ROLES           AGE   VERSION
k8s-master   Ready    control-plane   16h   v1.30.x
k8s-node-1   Ready    <none>          75m   v1.30.x
k8s-node-2   Ready    <none>          63m   v1.30.x
k8s-node-3   Ready    <none>          38m   v1.30.x
```

All `Ready`? You have a working cluster. Deploy something to prove it:

```bash
kubectl create deployment hello --image=nginx --replicas=3
kubectl expose deployment hello --port=80 --type=NodePort
kubectl get pods -o wide   # pods should land across your workers
```

## Tearing it down / starting over

Made a mess? You don't need to rebuild the VMs â€” reset them. On any node:

```bash
sudo kubeadm reset -f
sudo rm -rf /etc/cni/net.d ~/.kube
sudo iptables -F && sudo iptables -t nat -F   # clear leftover rules
```

Because every node was cloned from the golden template, re-running `kubeadm init` / `join` gets you a fresh cluster in minutes.

## Why this beats the cloud for learning

- **Free to break.** Trash the cluster, `kubeadm reset`, rebuild. No bill.
- **Real nodes.** You see containerd, kubelet, the join handshake and CNI â€” the things managed services hide.
- **Snapshots.** Proxmox lets you snapshot a node before a risky change and roll back instantly.

Once this is solid, the natural next steps are MetalLB for real `LoadBalancer` services, an ingress controller, and persistent storage. But a healthy `kubectl get nodes` is the milestone â€” everything else builds on it.

## Useful links

- [kubeadm install docs](https://kubernetes.io/docs/setup/production-environment/tools/kubeadm/install-kubeadm/)
- [The new pkgs.k8s.io repositories](https://kubernetes.io/blog/2023/08/15/pkgs-k8s-io-introduction/)
- [Flannel](https://github.com/flannel-io/flannel)
- [Proxmox VE](https://www.proxmox.com/)
