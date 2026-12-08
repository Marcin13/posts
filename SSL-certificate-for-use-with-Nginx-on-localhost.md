---
author: "Marcin M"
title: "A Self-Signed SSL Certificate for NGINX on localhost"
date: 2023-03-27T17:41:32+01:00
lastmod: 2026-12-08T10:00:00+01:00
description: "Serve your local NGINX dev site over HTTPS with a self-signed TLS certificate â€” the quick OpenSSL way, plus mkcert for a certificate your browser actually trusts (no scary warning)."
summary: "Generate a self-signed TLS certificate with OpenSSL and serve a local NGINX site over HTTPS, then use mkcert for a locally-trusted certificate with no browser warning. Includes an HTTPâ†’HTTPS redirect."
aliases: ["Nginx", "server"]
draft: false
categories: ["NGINX", "TLS"]
tags: ["nginx", "tls", "ssl", "openssl", "mkcert"]
ShowToc: true
TocOpen: false
searchHidden: false
cover:
  image: "https://marcinmitruk.link/img/SSL-certificate-for-use-with-Nginx-on-localhost/cover.png"
  alt: "Self-signed SSL certificate for NGINX on localhost"
  relative: false
editPost:
  URL: "https://github.com/Marcin13/posts/blob/master/SSL-certificate-for-use-with-Nginx-on-localhost.md"
---

Developing against `http://localhost` is fine until your app needs something that **only works over HTTPS** â€” secure cookies, service workers, `SameSite=None`, parts of the Web Crypto and geolocation APIs. The fix is to serve your local [NGINX](/posts/install-nginx-on-debian-ubuntu/) over TLS with your own certificate.

There are two routes. Start with the quick **self-signed** certificate; switch to **mkcert** when the browser warning annoys you.

## Option A â€” Self-signed with OpenSSL (quick)

One command generates a key and a certificate. The important addition over the old one-liner is `-addext "subjectAltName=DNS:localhost"` â€” **modern browsers reject certificates that have no Subject Alternative Name**, even for localhost:

```bash
openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
  -keyout localhost.key -out localhost.crt \
  -subj "/CN=localhost" \
  -addext "subjectAltName=DNS:localhost,IP:127.0.0.1"
```

- `-nodes` â€” don't password-protect the key (so NGINX can start unattended).
- `-subj` â€” fills in the certificate fields non-interactively (no prompts).
- `-addext â€¦` â€” the SAN entry browsers now require.

Move the files somewhere NGINX can read:

```bash
sudo mkdir -p /etc/nginx/ssl
sudo mv localhost.key localhost.crt /etc/nginx/ssl/
sudo chmod 600 /etc/nginx/ssl/localhost.key
```

## Configure NGINX

Create a server block that listens on 443 with the certificate, and redirect plain HTTP to HTTPS so you never silently hit the insecure port:

```nginx
# Redirect HTTP â†’ HTTPS
server {
    listen 80;
    server_name localhost;
    return 301 https://$host$request_uri;
}

# HTTPS
server {
    listen 443 ssl;
    server_name localhost;

    ssl_certificate     /etc/nginx/ssl/localhost.crt;
    ssl_certificate_key /etc/nginx/ssl/localhost.key;

    # Sensible modern defaults
    ssl_protocols       TLSv1.2 TLSv1.3;
    ssl_ciphers         HIGH:!aNULL:!MD5;

    location / {
        root  /var/www/html;
        index index.html;
    }
}
```

Test the config and reload â€” always in that order:

```bash
sudo nginx -t && sudo systemctl reload nginx
```

Now visit **[https://localhost](https://localhost)**.

## About that browser warning

With a self-signed certificate the browser shows a **"Not secure / your connection is not private"** warning. That's expected: the certificate isn't signed by a Certificate Authority your browser trusts â€” *you* signed it. For your own dev machine it's safe to click through (**Advanced â†’ Proceed**). The encryption is real; the browser just can't verify *who* issued the cert.

If clicking through every time gets old, use mkcert instead.

## Option B â€” mkcert (trusted locally, no warning)

[mkcert](https://github.com/FiloSottile/mkcert) creates a local Certificate Authority, installs it into your system/browser trust store, and issues certificates signed by it â€” so `https://localhost` shows the **padlock with no warning**, while the CA never leaves your machine.

```bash
# Install mkcert (examples)
sudo apt install -y libnss3-tools         # dependency on Debian/Ubuntu
# then grab the mkcert binary from its releases page, or:
brew install mkcert                        # macOS

# Create and install the local CA (one time)
mkcert -install

# Issue a cert for localhost (+ 127.0.0.1)
mkcert localhost 127.0.0.1
# -> localhost+1.pem  and  localhost+1-key.pem
```

Point NGINX at those two files instead of the OpenSSL pair:

```nginx
ssl_certificate     /etc/nginx/ssl/localhost+1.pem;
ssl_certificate_key /etc/nginx/ssl/localhost+1-key.pem;
```

Reload NGINX and reload the page â€” trusted HTTPS, no warning.

## Which should you use?

| | Self-signed (OpenSSL) | mkcert |
| --- | --- | --- |
| Setup | One command, zero install | Install mkcert + run `-install` once |
| Browser warning | Yes (click through) | **No** â€” fully trusted locally |
| Best for | A one-off quick HTTPS check | Day-to-day local development |

> Both are for **local development only**. For a public site, don't self-sign â€” get a free, publicly-trusted certificate from **Let's Encrypt** (e.g. via Certbot).

## Summary

- Generate a self-signed cert with OpenSSL â€” and include a **Subject Alternative Name**, which modern browsers require.
- Configure NGINX to listen on 443 and **redirect HTTPâ†’HTTPS**; `nginx -t` before every reload.
- The browser warning on a self-signed cert is normal and safe to bypass on your own machine.
- For warning-free local HTTPS, use **mkcert**; for production, use **Let's Encrypt**.
