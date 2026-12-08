---
author: "Marcin M"
title: "Run Argo CD Locally on a kind Cluster"
date: 2024-10-10T11:39:29+01:00
lastmod: 2026-12-08T10:00:00+01:00
description: "Set up a local GitOps playground: a multi-node Kubernetes cluster with kind, the NGINX Ingress controller, and Argo CD reachable in your browser â€” with the right approach to TLS for a .local hostname (hint: not Let's Encrypt)."
summary: "Build a local GitOps lab with kind (multi-node), NGINX Ingress and Argo CD, reachable at argocd.local. Explains why Let's Encrypt can't issue for a .local host and what to use instead for local TLS."
aliases: []
draft: false
categories: ["Kubernetes", "DevOps"]
tags: ["argocd", "kubernetes", "kind", "gitops", "ingress"]
ShowToc: true
TocOpen: false
searchHidden: false
cover:
  image: "https://marcinmitruk.link/img/Argocd-with-kind/cover.png"
  alt: "Argo CD running on a local kind cluster"
  relative: false
editPost:
  URL: "https://github.com/Marcin13/posts/blob/master/Argocd-with-kind.md"
---

[Argo CD](https://argo-cd.readthedocs.io/en/stable/) is a GitOps continuous-delivery tool for Kubernetes: you describe what should be running in a Git repo, and Argo CD makes the cluster match it. The best way to learn it is locally, and [kind](https://kind.sigs.k8s.io/) (Kubernetes **in** Docker) gives you a throwaway multi-node cluster on your laptop in seconds â€” perfect on Kali or any Linux box with Docker.

Here's the loop you're building towards:

![Diagram: a Git repository holds the desired state; Argo CD watches it and applies changes to a kind cluster, continuously reconciling any drift](https://marcinmitruk.link/img/Argocd-with-kind/gitops-loop.png)

> **One correction up front.** The older version of this guide wired up **cert-manager + Let's Encrypt** for the host `argocd.local`. That can't work: Let's Encrypt only issues certificates for **real, publicly-resolvable domains** it can validate â€” never for `.local` or `localhost`. For a local cluster you either run Argo CD in **insecure mode behind the ingress** (simplest) or use a **self-signed / mkcert** certificate. This guide does the clean local thing and notes where real TLS would go.

## Step 1 â€” Create the kind cluster

kind can map host ports into the cluster so you can reach the ingress in your browser. Create `kind-config.yaml`:

```yaml
# kind-config.yaml â€” 1 control-plane + 3 workers, ports 80/443 mapped to the host
kind: Cluster
apiVersion: kind.x-k8s.io/v1alpha4
name: my-cluster
nodes:
  - role: control-plane
    kubeadmConfigPatches:
      - |
        kind: InitConfiguration
        nodeRegistration:
          kubeletExtraArgs:
            node-labels: "ingress-ready=true"
    extraPortMappings:
      - containerPort: 80
        hostPort: 80
        protocol: TCP
      - containerPort: 443
        hostPort: 443
        protocol: TCP
  - role: worker
  - role: worker
  - role: worker
```

Create the cluster and confirm it's up:

```bash
kind create cluster --config kind-config.yaml
kubectl cluster-info --context kind-my-cluster
kubectl get nodes
```

## Step 2 â€” Install the NGINX Ingress controller

This routes browser traffic into the cluster. Use the **kind-specific** manifest (it's built to work with the port mappings above):

```bash
kubectl apply -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/main/deploy/static/provider/kind/deploy.yaml

# Wait until the controller is ready
kubectl wait --namespace ingress-nginx \
  --for=condition=ready pod \
  --selector=app.kubernetes.io/component=controller \
  --timeout=120s
```

## Step 3 â€” Install Argo CD

Create the namespace and apply the official manifest:

```bash
kubectl create namespace argocd
kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
kubectl get pods -n argocd   # wait for all pods to be Running
```

## Step 4 â€” Run Argo CD in insecure mode (behind the ingress)

Argo CD serves HTTPS itself by default. Putting it behind an ingress that *also* does TLS causes a double-TLS mess. The standard fix for an ingress setup is to tell the Argo CD server not to terminate TLS itself (`server.insecure: "true"`) â€” the ingress handles the browser-facing TLS:

```yaml
# argocd-cmd-params-cm.yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: argocd-cmd-params-cm
  namespace: argocd
  labels:
    app.kubernetes.io/part-of: argocd
data:
  server.insecure: "true"
```

Apply it and restart the server:

```bash
kubectl apply -f argocd-cmd-params-cm.yaml
kubectl rollout restart deployment argocd-server -n argocd
```

## Step 5 â€” Map the hostname and add an Ingress

Point `argocd.local` at your machine in `/etc/hosts`:

```bash
echo "127.0.0.1 argocd.local" | sudo tee -a /etc/hosts
```

Then an Ingress that routes `argocd.local` to the Argo CD server over plain HTTP (because we set it insecure):

```yaml
# argocd-ingress.yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: argocd-server-ingress
  namespace: argocd
  annotations:
    nginx.ingress.kubernetes.io/backend-protocol: "HTTP"
spec:
  ingressClassName: nginx
  rules:
    - host: argocd.local
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: argocd-server
                port:
                  number: 80
```

```bash
kubectl apply -f argocd-ingress.yaml
kubectl get ingress -n argocd
```

> **Where real TLS would go:** on a *public* cluster with a *real* domain, you'd add cert-manager + a Let's Encrypt `ClusterIssuer` and a `tls:` block here, and drop `server.insecure`. For local `argocd.local`, skip LE â€” if you want the padlock locally, generate a cert with **mkcert** (see my note on [self-signed certificates for localhost](/posts/ssl-certificate-for-use-with-nginx-on-localhost/)) and reference it in the Ingress `tls:` section.

## Step 6 â€” Log in

Open **http://argocd.local** in your browser. The username is `admin`; fetch the auto-generated password from its secret:

```bash
kubectl -n argocd get secret argocd-initial-admin-secret \
  -o jsonpath="{.data.password}" | base64 -d && echo
```

Log in, and you've got a working GitOps control plane. Point an Argo CD *Application* at a Git repo of manifests and watch it deploy and self-heal.

## Tear it down

Because it's kind, cleanup is one command:

```bash
kind delete cluster --name my-cluster
```

## Summary

- **kind** gives you a disposable multi-node cluster with host ports mapped for ingress.
- Install the **kind-specific NGINX Ingress** manifest, then Argo CD.
- Behind an ingress, run Argo CD with **`server.insecure: "true"`** to avoid double TLS.
- **Don't use Let's Encrypt for `.local`** â€” it can't validate it. Use mkcert locally, or real cert-manager + LE only on a public domain.
- Get the admin password from `argocd-initial-admin-secret`, and `kind delete cluster` to clean up.

## Useful links

- [Argo CD documentation](https://argo-cd.readthedocs.io/en/stable/)
- [kind quick start](https://kind.sigs.k8s.io/docs/user/quick-start/)
- [NGINX Ingress controller](https://kubernetes.github.io/ingress-nginx/)
- [cert-manager](https://cert-manager.io/docs/) (for public clusters)
