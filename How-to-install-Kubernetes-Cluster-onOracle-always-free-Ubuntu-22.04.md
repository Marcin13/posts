---
author: "Marcin M"
title: "Kubernetes on Oracle Cloud's Always Free Tier"
date: 2024-07-28T18:33:14+01:00
lastmod: 2026-12-08T10:00:00+01:00
description: "Run a genuine kubeadm Kubernetes cluster on Oracle Cloud's Always Free Ampere instances â€” permanently free. The full setup, plus the two-firewall gotcha that breaks most people's clusters on Oracle."
summary: "Build a real kubeadm cluster on Oracle Cloud's Always Free ARM instances (up to 4 OCPU / 24 GB, free forever). Covers containerd, the current pkgs.k8s.io repo, Flannel â€” and the two-firewall gotcha unique to Oracle."
aliases: []
draft: false
categories: ["Kubernetes", "Oracle Cloud"]
tags: ["kubernetes", "kubeadm", "oracle-cloud", "ubuntu", "free-tier"]
ShowToc: true
TocOpen: false
searchHidden: false
cover:
  image: "https://marcinmitruk.link/img/How-to-install-Kubernetes-Cluster-onOracle-always-free-Ubuntu-22.04/cover.png"
  alt: "Kubernetes cluster on Oracle Cloud Always Free tier"
  relative: false
editPost:
  URL: "https://github.com/Marcin13/posts/blob/master/How-to-install-Kubernetes-Cluster-onOracle-always-free-Ubuntu-22.04.md"
---

Oracle Cloud's **Always Free** tier is the best-kept secret in self-hosted Kubernetes. It gives you up to **4 Ampere (ARM) OCPUs and 24 GB of RAM**, free *forever* â€” enough to run a genuine multi-node `kubeadm` cluster that would cost real money anywhere else. If you've already seen my [cluster on Proxmox](/posts/build-an-awesome-kubernetes-cluster-using-proxmox-ve/), this is the cloud equivalent, and the core setup is the same.

The twist that trips everyone up is networking: on Oracle, there are **two** firewalls between you and your cluster. Get that wrong and `kubeadm` hangs forever. We'll cover it head-on.

![Diagram: traffic to the Kubernetes API on port 6443 must pass two firewalls on Oracle Cloud â€” the cloud Security List/NSG and the host's own iptables rules](https://marcinmitruk.link/img/How-to-install-Kubernetes-Cluster-onOracle-always-free-Ubuntu-22.04/two-firewalls.png)

## What you'll provision on Oracle

- One or two **VM.Standard.A1.Flex** (Ampere ARM) instances running **Ubuntu 22.04**. Split your free 4 OCPU / 24 GB how you like â€” e.g. a 2-core control plane + a 2-core worker, or one beefy single node.
- Give each at least **2 OCPU and 2 GB RAM** (the control plane especially).
- Note each instance's **private IP** (what the nodes use to talk) and the control plane's **public IP** (what you use from your laptop).

> **ARM note:** A1 instances are ARM64. Kubernetes and most mainstream images are multi-arch, so this works fine â€” just be aware if you later deploy an image that's `amd64`-only.

## The two-firewall gotcha (read this first)

On Oracle, a port is only reachable if it's open in **both** layers:

1. **The cloud firewall** â€” the VCN's **Security List** (or an **NSG** on the instance). Open it in the OCI console: *Networking â†’ your VCN â†’ Security List â†’ Add Ingress Rule*.
2. **The host firewall** â€” Oracle's Ubuntu image ships with **strict `iptables` rules** already in place (unlike a stock Ubuntu). You must open ports here too, and persist them.

People open the Security List, see it still not working, and give up. You need both. We'll open the required ports on the host in Step 6.

**Ports to open** (in the Security List *and* on the host): `6443/tcp` (API server), `10250/tcp` (kubelet), and for Flannel `8472/udp` (VXLAN). Between nodes you can allow all traffic on the private subnet to keep it simple.

## Step 1 â€” Prepare each node (control plane and workers)

Run this on **every** node. It installs containerd with the systemd cgroup driver, disables swap, and loads the kernel modules Kubernetes networking needs:

```bash
#!/bin/bash
set -euo pipefail

# Update â€” note the && (never a single &, which backgrounds the update)
sudo apt update && sudo apt upgrade -y && sudo apt autoremove -y

# Container runtime
sudo apt install -y containerd
sudo mkdir -p /etc/containerd
containerd config default | sudo tee /etc/containerd/config.toml >/dev/null
sudo sed -i 's/\(SystemdCgroup = \)false/\1true/' /etc/containerd/config.toml
sudo systemctl restart containerd

# Kernel modules + sysctls (the original guide forgot the 'overlay' module)
cat <<EOF | sudo tee /etc/modules-load.d/k8s.conf
overlay
br_netfilter
EOF
sudo modprobe overlay && sudo modprobe br_netfilter

cat <<EOF | sudo tee /etc/sysctl.d/k8s.conf
net.bridge.bridge-nf-call-iptables  = 1
net.bridge.bridge-nf-call-ip6tables = 1
net.ipv4.ip_forward                 = 1
EOF
sudo sysctl --system

# Disable swap
sudo swapoff -a
sudo sed -i '/\sswap\s/s/^/#/' /etc/fstab
```

## Step 2 â€” Install the Kubernetes packages

Still on every node. This uses the **current** `pkgs.k8s.io` repo with a signed keyring â€” not the dead `apt.kubernetes.io` repo the old guides reference:

```bash
sudo apt-get install -y apt-transport-https ca-certificates curl gpg
sudo mkdir -p -m 755 /etc/apt/keyrings

curl -fsSL https://pkgs.k8s.io/core:/stable:/v1.30/deb/Release.key \
  | sudo gpg --dearmor -o /etc/apt/keyrings/kubernetes-apt-keyring.gpg

echo 'deb [signed-by=/etc/apt/keyrings/kubernetes-apt-keyring.gpg] https://pkgs.k8s.io/core:/stable:/v1.30/deb/ /' \
  | sudo tee /etc/apt/sources.list.d/kubernetes.list

sudo apt-get update
sudo apt-get install -y kubelet kubeadm kubectl
sudo apt-mark hold kubelet kubeadm kubectl
```

> Need a different version? Swap `v1.30` in both the key URL and the repo line â€” the repos are per-minor-version. Check the [kubeadm install docs](https://kubernetes.io/docs/setup/production-environment/tools/kubeadm/install-kubeadm/) for the current stable.

## Step 3 â€” Open the host firewall (Oracle-specific)

**On every node**, open the cluster ports in the host's `iptables` and persist them. This is the step missing from generic guides:

```bash
sudo apt install -y netfilter-persistent iptables-persistent

# API server, kubelet, Flannel VXLAN
sudo iptables -I INPUT 6 -m state --state NEW -p tcp --dport 6443 -j ACCEPT
sudo iptables -I INPUT 6 -m state --state NEW -p tcp --dport 10250 -j ACCEPT
sudo iptables -I INPUT 6 -m state --state NEW -p udp --dport 8472 -j ACCEPT

sudo netfilter-persistent save
```

Don't forget the matching **ingress rules in the OCI Security List / NSG** for the same ports.

## Step 4 â€” Initialize the control plane

Run this **only on the control-plane node**. Oracle instances sit behind NAT, so you advertise the **private IP** but set the API endpoint to the node's reachable address. Replace the IPs with your own:

```bash
sudo kubeadm init \
  --apiserver-advertise-address=10.0.0.89 \
  --control-plane-endpoint=10.0.0.89 \
  --node-name=k8s-master \
  --pod-network-cidr=10.244.0.0/16
```

When it succeeds, set up `kubectl` for your user:

```bash
mkdir -p $HOME/.kube
sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config
sudo chown $(id -u):$(id -g) $HOME/.kube/config
```

Copy the **`kubeadm join â€¦`** command it prints â€” you'll need it for the workers.

## Step 5 â€” Install the pod network (Flannel)

Nodes stay `NotReady` until a CNI is installed. Use the current Flannel manifest (the old `coreos/flannel` URL is dead):

```bash
kubectl apply -f https://github.com/flannel-io/flannel/releases/latest/download/kube-flannel.yml
```

## Step 6 â€” Join the workers

On **each worker node**, run the join command from Step 4:

```bash
sudo kubeadm join 10.0.0.89:6443 --token <token> \
  --discovery-token-ca-cert-hash sha256:<hash>
```

Lost it, or the token expired (24h)? Generate a fresh one on the control plane:

```bash
kubeadm token create --print-join-command
```

## Step 7 â€” Verify

On the control plane:

```bash
kubectl get nodes -o wide
```

```text
NAME         STATUS   ROLES           AGE   VERSION
k8s-master   Ready    control-plane   10m   v1.30.x
k8s-worker   Ready    <none>          3m    v1.30.x
```

Both `Ready`? You have a cluster â€” running entirely on Oracle's free tier. Prove it:

```bash
kubectl create deployment hello --image=nginx --replicas=2
kubectl get pods -o wide
```

## Troubleshooting

| Symptom | Cause |
| --- | --- |
| `kubeadm init` hangs or times out | Port **6443 not open on the host** `iptables` (Oracle's rules), the Security List, or both |
| Nodes stuck `NotReady` | No CNI installed, or **8472/udp** blocked so Flannel can't form the overlay |
| Worker join times out | Port blocked between nodes on the private subnet |
| `kubelet` not starting | swap still on, or containerd not using the systemd cgroup driver |

## Why this is worth doing

- **Permanently free**, real cloud infrastructure â€” not a trial that expires.
- You learn the *same* `kubeadm` workflow used in production.
- The Oracle firewall quirk teaches a genuinely useful lesson: cloud security groups and host firewalls are **separate layers**, and both matter.

## Useful links

- [kubeadm install docs](https://kubernetes.io/docs/setup/production-environment/tools/kubeadm/install-kubeadm/)
- [The pkgs.k8s.io repositories](https://kubernetes.io/blog/2023/08/15/pkgs-k8s-io-introduction/)
- [Flannel](https://github.com/flannel-io/flannel)
- [Oracle Cloud Always Free resources](https://www.oracle.com/cloud/free/)
