---
author: "Marcin M"
title: "Register a Domain with Amazon Route 53"
date: 2022-07-16T10:30:26+01:00
lastmod: 2026-12-08T10:00:00+01:00
description: "Register a domain name directly in Amazon Route 53, get its hosted zone created automatically, and have DNS ready for the rest of your AWS setup. Console and CLI, with the gotchas that actually matter."
summary: "Register a domain in Amazon Route 53 â€” in the console or with the CLI â€” get an automatic hosted zone, and understand WHOIS privacy, auto-renew and the verification email. The groundwork for latency routing and more."
aliases: []
draft: false
categories: ["AWS", "DNS"]
tags: ["aws", "route53", "dns", "domains"]
ShowToc: true
TocOpen: false
searchHidden: false
cover:
  image: "https://marcinmitruk.link/img/Register-domain-with-route-53/cover.png"
  alt: "Registering a domain with Amazon Route 53"
  relative: false
editPost:
  URL: "https://github.com/Marcin13/posts/blob/master/Register-Domain-with-Route-53.md"
---

Registering your domain **inside** AWS with Route 53 has one big advantage: AWS automatically creates a **hosted zone** for it and wires the domain's name servers to that zone. There's no copy-pasting NS records between a third-party registrar and AWS â€” DNS is ready the moment registration completes. That's the foundation for everything else, like [latency-based routing across regions](/posts/using-route-53-routing-policies/).

Here's how to do it, and the few things worth knowing before you pay.

## Before you start

- You need an AWS account with a valid **payment method** â€” domains aren't free (typically ~$12â€“15/year for a `.com`).
- Have your **contact details** ready; registries require real registrant information.
- Decide on **WHOIS privacy** (Route 53 offers it free for most TLDs â€” keep it on).

## Register in the console

1. **Open Route 53** â†’ **Registered domains** â†’ **Register domains**.
2. **Search** for the domain you want. Route 53 shows availability and price; if it's taken, it suggests alternatives.
3. **Add** the available domain to your cart and choose the **registration period** (1 year is fine; you can auto-renew).
4. **Enter contact details** â€” registrant, admin and tech contacts (usually all the same).
5. **Privacy protection** â€” leave it **enabled** to keep your personal details out of the public WHOIS database.
6. **Auto-renew** â€” leave it on unless you specifically want the domain to expire; a lapsed domain can be snapped up by someone else.
7. **Review**, accept the terms, and **complete the purchase**.

> **Check your email.** For many TLDs, ICANN requires you to **verify the registrant email address**. AWS sends a confirmation link â€” if you don't click it within ~15 days, the domain can be *suspended*. This is the single most common "my domain stopped working" cause.

Registration isn't instant â€” it usually completes within a few minutes to a few hours, occasionally up to a day for some TLDs. You'll get an email when it's done.

## Or register with the AWS CLI

Check availability first:

```bash
aws route53domains check-domain-availability --domain-name myapp.com
# { "Availability": "AVAILABLE" }
```

Registering via CLI needs a contact JSON. Create `contact.json`:

```json
{
  "FirstName": "Jane", "LastName": "Doe",
  "ContactType": "PERSON",
  "AddressLine1": "1 Example Street",
  "City": "London", "CountryCode": "GB",
  "ZipCode": "EC1A 1BB",
  "PhoneNumber": "+44.2071234567",
  "Email": "jane@example.com"
}
```

Then register (note: `route53domains` commands must run in **us-east-1**):

```bash
aws route53domains register-domain \
  --region us-east-1 \
  --domain-name myapp.com \
  --duration-in-years 1 \
  --auto-renew \
  --admin-contact file://contact.json \
  --registrant-contact file://contact.json \
  --tech-contact file://contact.json \
  --privacy-protect-admin-contact \
  --privacy-protect-registrant-contact \
  --privacy-protect-tech-contact
```

## After registration: your hosted zone

Once it's done, Route 53 has already created a **public hosted zone** for your domain. Find it under **Hosted zones** â€” it comes with an **NS** record (the four name servers AWS assigned) and an **SOA** record. Because AWS registered the domain, those name servers are already set on the domain, so the zone is live immediately.

From here you add records:

```bash
# Get your hosted zone ID
aws route53 list-hosted-zones-by-name --dns-name myapp.com \
  --query 'HostedZones[0].Id' --output text
```

Point the apex at a server, add a `www`, set up mail, or go straight to [latency / weighted / failover routing policies](/posts/using-route-53-routing-policies/).

## Managing it later

In **Registered domains** you can:

- **Transfer** the domain in or out of Route 53.
- **Toggle auto-renew** and see the expiry date.
- **Update contacts** and privacy settings.
- **Change name servers** (only if you want DNS hosted somewhere other than Route 53 â€” rare, since the whole point is keeping it in AWS).

## Summary

- Registering in Route 53 **auto-creates the hosted zone** and wires the name servers â€” no manual NS juggling.
- Keep **WHOIS privacy** and **auto-renew** on.
- **Verify the registrant email** AWS sends, or the domain gets suspended.
- `route53domains` CLI commands run in **us-east-1**.
- Once registered, you're ready to add records and [routing policies](/posts/using-route-53-routing-policies/).
