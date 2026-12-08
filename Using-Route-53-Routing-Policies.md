---
author: "Marcin M"
title: "AWS Route 53 Routing Policies, with a Latency Example"
date: 2022-07-30T17:55:02+01:00
lastmod: 2026-12-07T10:00:00+01:00
description: "What each Route 53 routing policy does â€” simple, weighted, latency, failover, geolocation â€” and a hands-on latency-based example that sends every visitor to the closest of two AWS regions."
summary: "A tour of Route 53 routing policies (simple, weighted, latency, failover, geolocation) plus a hands-on latency-based setup that routes each visitor to the nearest of two regions, with health checks."
aliases: ["AWS", "DNS"]
draft: false
categories: ["AWS", "DNS"]
tags: ["aws", "route53", "dns", "latency"]
ShowToc: true
TocOpen: false
searchHidden: false
cover:
  image: "https://marcinmitruk.link/img/Using-Route-53-Routing-Policies/cover.png"
  alt: "AWS Route 53 latency-based routing across two regions"
  relative: false
editPost:
  URL: "https://github.com/Marcin13/posts/blob/master/Using-Route-53-Routing-Policies.md"
---

Route 53 is AWS's DNS service, but it's far more than a name-to-IP lookup. Its **routing policies** let one DNS name answer *differently* depending on who's asking, how healthy your servers are, or where they are in the world. Pick the right policy and a single record can make your app faster and more resilient for free.

This guide tours the policies, then walks through a **latency-based** setup that sends every visitor to the closest of two regions.

## The routing policies at a glance

| Policy | What it does | Reach for it whenâ€¦ |
| --- | --- | --- |
| **Simple** | One record, one (set of) value(s). Plain DNS. | You have a single endpoint |
| **Weighted** | Splits traffic by percentages you set | A/B tests, canary releases, gradual migrations |
| **Latency** | Answers with the region lowest-latency to the user | You run in multiple regions and want speed |
| **Failover** | Primary, with a standby used only if the primary is unhealthy | Active/passive high availability |
| **Geolocation** | Routes by the user's continent/country | Compliance, language, or geo-licensing |
| **Geoproximity** | Routes by geographic distance, with a bias "knob" | Fine-grained geographic control |
| **Multivalue** | Returns several healthy records at once | Simple client-side load spreading |

All of the policies except *simple* can be paired with **health checks**, so an unhealthy endpoint is quietly dropped from the answers.

## A latency-based example

We'll point one name, `app.example.com`, at web servers in **two regions** and let Route 53 send each visitor to the nearer one.

![Diagram: users in Europe and the US query one Route 53 record; latency routing sends the European user to eu-west-3 and the US user to us-east-1](https://marcinmitruk.link/img/Using-Route-53-Routing-Policies/latency-routing.png)

### 1. Launch a web server in each region

Launch one EC2 instance in **each** region (e.g. `eu-west-3` Paris and `us-east-1` N. Virginia), each with a page that identifies itself so you can prove the routing works. Use this as **user data** (Amazon Linux 2023):

```bash
#!/bin/bash
dnf update -y
dnf install -y httpd
systemctl enable --now httpd

TOKEN=$(curl -sX PUT "http://169.254.169.254/latest/api/token" \
  -H "X-aws-ec2-metadata-token-ttl-seconds: 300")
REGION=$(curl -s -H "X-aws-ec2-metadata-token: $TOKEN" \
  http://169.254.169.254/latest/meta-data/placement/region)

echo "<center><h1>Served from region: ${REGION}</h1></center>" \
  > /var/www/html/index.html
```

> Like the Auto Scaling example, this uses `dnf` and **IMDSv2** (the token call). The old token-less metadata requests return `401` on current AMIs. Give each instance a security group that allows **HTTP (80)**.

### 2. You need a hosted zone (a domain)

Latency records resolve a real DNS name, so you need a registered domain with a **hosted zone** in Route 53. If you don't have one, [register a domain in Route 53](/posts/register-domain-with-route-53/) first â€” it creates the hosted zone for you automatically.

### 3. Create two latency records â€” same name

In your hosted zone, **Create record**, twice, both with the name `app` and type **A**:

| Setting | Record 1 | Record 2 |
| --- | --- | --- |
| Record name | `app.example.com` | `app.example.com` |
| Type | A | A |
| Value | Paris instance's public IP | Virginia instance's public IP |
| Routing policy | **Latency** | **Latency** |
| Region | `eu-west-3` | `us-east-1` |
| Record ID | `paris` | `virginia` |

The key is that **both records share the same name** but each is tagged with the region its server lives in. Route 53 uses that region tag to measure latency and answer each query with the closest one.

With the AWS CLI, each record is a change batch like this (repeat for the second region):

```bash
aws route53 change-resource-record-sets --hosted-zone-id Z123456 \
  --change-batch '{
    "Changes":[{
      "Action":"CREATE",
      "ResourceRecordSet":{
        "Name":"app.example.com","Type":"A",
        "SetIdentifier":"paris","Region":"eu-west-3",
        "TTL":60,"ResourceRecords":[{"Value":"13.38.0.0"}]
      }
    }]
  }'
```

### 4. Test it

From a machine in Europe and one in the US (or two cloud shells in different regions), query the name:

```bash
dig app.example.com +short
curl app.example.com
```

The European client should land on the Paris server, the US client on Virginia â€” each page prints the region that served it. You can also watch it resolve from locations worldwide with an online "global DNS" checker.

### 5. Add health checks (recommended)

Attach a Route 53 **health check** to each record (an HTTP check against port 80). If the Paris server fails its check, Route 53 stops handing out its IP and sends *everyone* to Virginia until it recovers â€” latency routing with an automatic failover safety net.

## Clean up

DNS records and running instances both cost money (and the records keep resolving to servers you're paying for). When you're done, delete the two A records, terminate both EC2 instances, and remove the health checks.

## Summary

- Route 53 **routing policies** turn one DNS name into a traffic-steering tool.
- **Latency** routing sends each visitor to the lowest-latency region â€” great for multi-region apps.
- Create **one record per region, same name**, each tagged with its region.
- Add **health checks** so an unhealthy region drops out automatically.
- Tidy up records, instances and health checks afterwards to avoid charges.
