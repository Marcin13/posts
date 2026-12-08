---
author: "Marcin M"
title: "AiTM Phishing Explained: How Evilginx Defeats 2FA"
date: 2024-05-31T20:21:23+01:00
lastmod: 2026-12-08T10:00:00+01:00
description: "A defender's explanation of adversary-in-the-middle (AiTM) phishing and tools like Evilginx: how a reverse proxy steals session cookies and bypasses OTP two-factor auth â€” and why phishing-resistant MFA stops it."
summary: "Understand the threat model behind Evilginx-style adversary-in-the-middle (AiTM) phishing: how a reverse proxy relays a real login to capture the password, the live OTP and the session cookie â€” and why FIDO2/passkeys defeat it. Written for defenders."
aliases: []
draft: false
categories: ["Security", "Threats"]
tags: ["phishing", "aitm", "mfa", "blue-team", "security"]
ShowToc: true
TocOpen: false
searchHidden: false
cover:
  image: "https://marcinmitruk.link/img/evilginx/cover.png"
  alt: "AiTM phishing explained"
  relative: false
editPost:
  URL: "https://github.com/Marcin13/posts/blob/master/evilginx.md"
---

You've enabled two-factor authentication, so phishing can't hurt you â€” right? Unfortunately, a whole class of attacks called **adversary-in-the-middle (AiTM)** phishing is designed specifically to defeat the most common forms of 2FA. Tools like **[Evilginx](https://github.com/kgretzky/evilginx2)** (an open-source reverse-proxy framework used in *authorized* red-team engagements) demonstrate the technique. This post explains the threat model so you can **defend** against it â€” no attack recipe, just how it works and what stops it.

> This article is deliberately **defensive**. It covers the mechanism and the countermeasures, not how to operate an attack. Evilginx's legitimate use is in sanctioned penetration tests with written permission; its operational setup is out of scope here.

## The problem with "2FA solves phishing"

Classic phishing steals your **password** via a fake login page. 2FA was supposed to make that useless: even with your password, the attacker lacks your second factor. AiTM phishing breaks that assumption by **not building a fake page at all** â€” it proxies the *real* one.

## How adversary-in-the-middle works

![Diagram: a victim clicks a lookalike link to an attacker's reverse proxy, which relays the login to the real site and captures the password, the live OTP and the session cookie](https://marcinmitruk.link/img/evilginx/aitm-flow.png)

1. The victim clicks a link to a **lookalike domain** that sits in front of an attacker-controlled **reverse proxy**.
2. The proxy **forwards every request to the real site** (Microsoft 365, Google, etc.) and streams the real responses back. The victim sees the genuine login â€” because it *is* genuine, just relayed.
3. The victim types their **password** â†’ the proxy records it and passes it on.
4. The site prompts for the **OTP / push approval** â†’ the victim provides it, and the proxy relays it **in real time**. The second factor is satisfied.
5. The real site returns a **session cookie** proving the user is logged in â†’ the proxy **captures that cookie**.

With the stolen session cookie, the attacker imports it into their own browser and is logged in **as the victim â€” no password or 2FA prompt needed**, because the session is already authenticated.

## Why OTP and push 2FA fall short

- **One-time codes (TOTP/SMS):** relayed live through the proxy. They're valid for ~30 seconds, which is plenty.
- **Push "approve" prompts:** the victim approves what looks like their own login â€” because it is, just proxied.
- The real prize isn't the code at all; it's the **session cookie** issued afterwards. Stealing an authenticated session sidesteps the whole login.

## What actually stops it

The good news: this attack has a hard counter.

- **FIDO2 / WebAuthn / passkeys** â€” the decisive fix. These bind the authentication cryptographically to the **real domain's origin**. When the browser is talking to the attacker's lookalike domain, the check **fails** â€” the passkey simply won't produce a valid assertion for the wrong origin. The proxy can relay traffic, but it cannot relay a domain-bound credential.
- **Phishing-resistant MFA in general** (hardware security keys, platform passkeys, certificate-based auth).

That's the headline. Everything else is defence-in-depth, which I cover in the companion post: [defending against AiTM phishing](/posts/evilginx-phishing-commands-tutorial/).

## Summary

- **AiTM phishing proxies the real login site**, so the page is authentic and 2FA prompts look normal.
- It captures the password, relays the **OTP live**, and steals the **session cookie** â€” then rides that cookie in, bypassing 2FA entirely.
- **OTP and push are relayable; FIDO2/passkeys are not** â€” origin-bound credentials are the decisive defence.
- For the full blue-team playbook, see [defending against AiTM phishing](/posts/evilginx-phishing-commands-tutorial/).
