---
author: "Marcin M"
title: "Defending Against Evilginx-Style AiTM Phishing"
date: 2024-05-31T16:01:59+01:00
lastmod: 2026-12-08T10:00:00+01:00
description: "A blue-team playbook against adversary-in-the-middle (AiTM) phishing like Evilginx: phishing-resistant MFA, conditional access, token protection, detection signals and user awareness â€” the layered controls that stop session-cookie theft."
summary: "A defender's playbook against Evilginx-style AiTM phishing: lead with FIDO2/passkeys, add conditional access and token protection, hunt for the detection signals (new-domain logins, impossible travel, session anomalies), and train users. Layered controls, most-effective first."
aliases: ["Phishing-defense"]
draft: false
categories: ["Security", "Defense"]
tags: ["phishing", "aitm", "mfa", "fido2", "blue-team"]
ShowToc: true
TocOpen: false
searchHidden: false
cover:
  image: "https://marcinmitruk.link/img/Evilginx-Phishing-Commands-Tutorial/cover.png"
  alt: "Defending against AiTM phishing"
  relative: false
editPost:
  URL: "https://github.com/Marcin13/posts/blob/master/Evilginx-Phishing-Commands-Tutorial.md"
---

If you've read [how AiTM phishing works](/posts/evilginx/), you know the bad news: adversary-in-the-middle tools like Evilginx proxy a real login to steal the **session cookie** and sail past OTP and push 2FA. The good news is that this attack has well-understood defences. This is the **blue-team playbook**, ordered most-effective first.

> This post is **defensive**. It's about protecting your users and tenant â€” not about operating the attack. For the mechanism, see the [companion explainer](/posts/evilginx/).

## 1. Phishing-resistant MFA (the decisive control)

Everything else is defence-in-depth; **this is the fix.**

- **Deploy FIDO2 security keys or passkeys (WebAuthn).** They bind authentication to the **real domain's origin**, so a proxy on a lookalike domain can't complete the login â€” the credential refuses to sign for the wrong origin. AiTM proxies cannot relay what they cannot reproduce.
- **Prefer it over OTP and push**, which are relayable in real time.
- In Microsoft Entra ID, enforce it with an **authentication-strength** Conditional Access policy requiring phishing-resistant methods for sensitive apps and admins.

If you do only one thing, do this.

## 2. Harden the session itself

Even where you can't roll out passkeys everywhere yet:

- **Conditional Access / context policies** â€” require a **compliant or hybrid-joined device**. A stolen cookie replayed from the attacker's unmanaged machine then fails device checks.
- **Token Protection / token binding** â€” binds the session token to the device so a lifted cookie is useless elsewhere.
- **Shorter session lifetimes & sign-in frequency** for high-value roles â€” narrows the window a stolen cookie is good for.
- **Continuous Access Evaluation** â€” revokes sessions quickly when risk is detected, rather than waiting for token expiry.

## 3. Reduce the chance the link ever lands

- **Email protection**: anti-phishing policies, impersonation protection, safe-links URL rewriting/detonation.
- **DNS / web filtering**: block **newly-registered** and **lookalike** domains â€” AiTM infrastructure is often freshly stood up.
- **Brand/domain monitoring**: watch for typosquats and homoglyph domains of your own brand and your identity provider.

## 4. Detect it when it happens

Hunt for the signals an AiTM attack leaves in your identity logs:

| Signal | Why it's suspicious |
| --- | --- |
| Sign-in from a **brand-new domain/ASN or hosting provider** | AiTM proxies run on freshly provisioned VPS infrastructure |
| **Impossible travel** / mismatched geolocation | The attacker replays the session from somewhere the user isn't |
| **New device / unfamiliar user-agent** reusing a session | A lifted cookie replayed elsewhere |
| **MFA satisfied but anomalous** sign-in risk | Entra ID Identity Protection risk detections |
| Mailbox rule changes right after login | Classic post-compromise step (hiding replies) |

Wire these into your SIEM and alert on them; Microsoft's AiTM detections and Identity Protection cover several automatically.

## 5. Prepare your response

Assume one will eventually succeed, and make recovery fast:

- **Revoke sessions and refresh tokens** immediately on suspicion (don't just reset the password â€” the stolen *cookie* is the problem).
- Require **re-authentication with a phishing-resistant method**.
- Review for persistence: **mailbox forwarding rules**, new **OAuth app consents**, added MFA methods.

## 6. Train users â€” but don't rely on it alone

User awareness helps, but AiTM is *specifically* hard to spot (the login really is the real one). So teach the few tells that still work, and lean on the technical controls above:

- Check the **domain in the address bar** before authenticating; navigate to important sites via bookmarks, not email links.
- Treat **unexpected login prompts** with suspicion.
- Report anything odd quickly â€” speed of reporting shrinks the attacker's window.

## The one-line takeaway

You cannot reliably train your way out of AiTM phishing, and OTP/push 2FA won't save you. **Phishing-resistant MFA (FIDO2/passkeys) is the control that actually breaks the attack** â€” everything else narrows the blast radius and helps you catch what gets through.

## Summary

- **Lead with FIDO2/passkeys** â€” origin-bound credentials defeat AiTM outright.
- Harden sessions with **Conditional Access, token protection and short lifetimes**.
- Filter **new/lookalike domains**, and **detect** replayed sessions via identity-log anomalies.
- On incident, **revoke tokens**, re-auth with a strong method, and hunt for persistence.
- See the [companion explainer](/posts/evilginx/) for how the attack works under the hood.
