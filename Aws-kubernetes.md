---
author: "Marcin M"
title: "Deploy PrestaShop on AWS EKS with NGINX Ingress and TLS"
date: 2024-09-26T17:11:56+01:00
lastmod: 2026-12-08T10:00:00+01:00
description: "Deploy PrestaShop on an AWS EKS cluster the production way: Helm, the NGINX Ingress controller behind a single load balancer, and automatic HTTPS from cert-manager and Let's Encrypt â€” with the cost traps called out."
summary: "Deploy PrestaShop on AWS EKS using Helm, NGINX Ingress behind one load balancer, and cert-manager + Let's Encrypt for automatic TLS. Includes the staging-first certificate tip and the per-service LoadBalancer cost trap."
aliases: ["PrestaShop", "/posts/prestashop-with-nginx/"]
draft: false
categories: ["AWS", "Kubernetes"]
tags: ["prestashop", "eks", "nginx", "helm", "cert-manager", "kubernetes"]
ShowToc: true
TocOpen: false
searchHidden: false
cover:
  image: "https://marcinmitruk.link/img/Aws-kubernetes/cover.png"
  alt: "PrestaShop on AWS EKS with NGINX Ingress and TLS"
  relative: false
editPost:
  URL: "https://github.com/Marcin13/posts/blob/master/Aws-kubernetes.md"
---

Running a shop like **PrestaShop** on **AWS EKS** is a great way to learn production Kubernetes: you get a real load balancer, real DNS, and real TLS. The pieces fit together like this â€” one load balancer, the NGINX Ingress controller routing to your apps, and cert-manager issuing certificates automatically:

![Diagram: a visitor hits one AWS load balancer, which forwards to the NGINX Ingress controller on EKS, which routes to the PrestaShop + MySQL pods; cert-manager supplies TLS](https://marcinmitruk.link/img/Aws-kubernetes/architecture.png)

> **Cost warning first.** EKS, a load balancer and the EC2 nodes all bill by the hour. This is a *learning* / production-shaped setup, not a free one â€” tear it down when you're done (last section). And read the per-service load-balancer trap below; it's the classic way to accidentally run up a bill.

## Prerequisites

- An **EKS cluster** already created (via `eksctl`, Terraform or the console) and `kubectl` + `helm` + the `aws` CLI installed and configured.
- A **domain** you control, so cert-manager can validate it for TLS.

## Step 1 â€” Point kubectl at the cluster

```bash
aws eks update-kubeconfig --region eu-central-1 --name my-eks
aws sts get-caller-identity   # confirm you're the expected IAM principal
kubectl get nodes             # confirm the nodes are Ready
```

## Step 2 â€” Install cert-manager (for automatic TLS)

cert-manager watches your Ingress resources and obtains/renews certificates automatically. Install it with Helm:

```bash
helm repo add jetstack https://charts.jetstack.io && helm repo update

helm install cert-manager jetstack/cert-manager \
  --namespace cert-manager --create-namespace \
  --set crds.enabled=true
```

> Note: `--set crds.enabled=true` is the current flag. Older guides use `--set installCRDs=true`, which Helm now warns is **deprecated**.

Verify the three pods come up:

```bash
kubectl get pods --namespace cert-manager
```

```text
NAME                                       READY   STATUS
cert-manager-...                           1/1     Running
cert-manager-cainjector-...                1/1     Running
cert-manager-webhook-...                   1/1     Running
```

Something wrong? You can cleanly remove and retry:

```bash
helm uninstall cert-manager --namespace cert-manager
```

## Step 3 â€” Create ClusterIssuers (staging + production)

Create **two** issuers â€” always test against **staging** first, because Let's Encrypt **production has strict rate limits** and you'll get locked out if a misconfigured setup hammers it. `cluster-issuers.yaml`:

```yaml
apiVersion: cert-manager.io/v1
kind: ClusterIssuer
metadata:
  name: letsencrypt-staging
spec:
  acme:
    server: https://acme-staging-v02.api.letsencrypt.org/directory
    email: you@example.com
    privateKeySecretRef:
      name: letsencrypt-staging-key
    solvers:
      - http01:
          ingress:
            ingressClassName: nginx
---
apiVersion: cert-manager.io/v1
kind: ClusterIssuer
metadata:
  name: letsencrypt-production
spec:
  acme:
    server: https://acme-v02.api.letsencrypt.org/directory
    email: you@example.com
    privateKeySecretRef:
      name: letsencrypt-production-key
    solvers:
      - http01:
          ingress:
            ingressClassName: nginx
```

```bash
kubectl apply -f cluster-issuers.yaml
kubectl get clusterissuers   # both should report READY=True
```

## Step 4 â€” Install the NGINX Ingress controller

This is the single entry point. Installing it creates **one** AWS load balancer that all your apps share:

```bash
helm repo add ingress-nginx https://kubernetes.github.io/ingress-nginx && helm repo update

helm install nginx-ingress ingress-nginx/ingress-nginx \
  --namespace ingress-nginx --create-namespace
```

Find the load balancer's external DNS name:

```bash
kubectl get svc -n ingress-nginx
```

```text
NAME                                   TYPE           EXTERNAL-IP
nginx-ingress-ingress-nginx-controller LoadBalancer   a1f8...eu-central-1.elb.amazonaws.com
```

Create a DNS record for your domain (e.g. a `CNAME` for `shop.example.com`) pointing at that ELB hostname.

## Step 5 â€” Deploy PrestaShop

Deploy PrestaShop and its MySQL database, then expose it through an Ingress that references your production issuer. A minimal Ingress:

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: prestashop
  annotations:
    cert-manager.io/cluster-issuer: letsencrypt-production
    nginx.ingress.kubernetes.io/force-ssl-redirect: "true"
spec:
  ingressClassName: nginx
  rules:
    - host: shop.example.com
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: prestashop
                port:
                  number: 80
  tls:
    - hosts: [shop.example.com]
      secretName: prestashop-tls
```

```bash
kubectl apply -f deployment.yaml     # your PrestaShop + MySQL manifests
kubectl apply -f prestashop-ingress.yaml
```

cert-manager sees the Ingress, solves the HTTP-01 challenge through NGINX, and populates `prestashop-tls`. Within a minute or two, `https://shop.example.com` serves your shop with a valid certificate.

## The cost trap: Service type matters

This is the mistake that surprises people on AWS:

| Service type | What happens on AWS | Use for |
| --- | --- | --- |
| **LoadBalancer** | AWS creates a **brand-new load balancer per Service** â€” bills add up fast | Rarely; one-off L4 exposure |
| **NodePort** | Opens a port on every node; you manage ports + security groups | Quick testing, not production |
| **ClusterIP** | Internal only | Backends (like MySQL) |
| **Ingress (NGINX)** | **One** load balancer; add hostnames/paths for many apps | **This.** Production web traffic |

Put everything behind the **one Ingress controller** rather than giving each app a `type: LoadBalancer` Service, and you pay for a single load balancer no matter how many sites you host.

## Tear it down

To stop the charges:

```bash
kubectl delete -f prestashop-ingress.yaml -f deployment.yaml
helm uninstall nginx-ingress -n ingress-nginx   # removes the ELB
helm uninstall cert-manager -n cert-manager
# then delete the EKS cluster itself (eksctl/terraform/console)
```

Deleting the NGINX ingress release is what releases the AWS load balancer â€” don't forget it.

## Summary

- Point `kubectl` at EKS, then install **cert-manager** (with `crds.enabled=true`).
- Create **staging + production** ClusterIssuers; test on staging to dodge Let's Encrypt rate limits.
- Install **one NGINX Ingress** controller â€” it creates the single shared load balancer.
- Expose PrestaShop via an **Ingress** with `cluster-issuer` annotations for automatic TLS.
- Avoid per-service `LoadBalancer` Services, and **tear everything down** (especially the ingress release) to stop billing.
