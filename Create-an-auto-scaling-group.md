---
author: "Marcin M"
title: "Create an AWS Auto Scaling Group with a Launch Template"
date: 2022-07-16T18:26:57+01:00
lastmod: 2026-12-07T10:00:00+01:00
description: "Build a self-healing, self-scaling fleet of EC2 instances on AWS: a launch template defines the blueprint, an Auto Scaling Group keeps the right number alive across Availability Zones. Console and CLI, with working user-data."
summary: "Create an EC2 launch template and an Auto Scaling Group that keeps a healthy fleet alive across Availability Zones and scales on demand. Covers the console flow and the equivalent AWS CLI, with a working Apache user-data script."
aliases: ["AWS", "Autoscaling group"]
draft: false
categories: ["AWS", "Compute"]
tags: ["aws", "ec2", "autoscaling", "launch-template"]
ShowToc: true
TocOpen: false
searchHidden: false
cover:
  image: "https://marcinmitruk.link/img/Create-an-auto-scaling-group/cover.png"
  alt: "AWS Auto Scaling Group spanning two Availability Zones"
  relative: false
editPost:
  URL: "https://github.com/Marcin13/posts/blob/master/Create-an-auto-scaling-group.md"
---

A single EC2 instance is a single point of failure: if it dies, your app dies with it. An **Auto Scaling Group (ASG)** fixes that. It keeps a defined number of identical instances running, replaces any that fail health checks, spreads them across Availability Zones, and can add or remove capacity as load changes.

It's built from two pieces, and understanding the split is most of the battle:

- A **launch template** â€” the *blueprint* for an instance (which AMI, which instance type, key pair, security group, and startup script).
- An **Auto Scaling Group** â€” the *manager* that launches instances from that blueprint and keeps the fleet at the size you asked for.

![Diagram: a launch template feeds an Auto Scaling Group that runs EC2 instances across two Availability Zones, replacing failed ones and scaling on demand](https://marcinmitruk.link/img/Create-an-auto-scaling-group/asg-diagram.png)

## Part 1 â€” Create a launch template

### In the console

EC2 â†’ **Launch Templates** â†’ **Create launch template**. The fields that matter:

| Field | What to set | Notes |
| --- | --- | --- |
| Name | `LT1` | Any name; "LT1" = Launch Template 1 |
| AMI | Amazon Linux 2023 | Or your own golden AMI |
| Instance type | `t2.micro` / `t3.micro` | Free-tier friendly |
| Key pair | your key | Create one if you don't have it |
| Security group | allow HTTP (80) + SSH (22) | SSH from your IP only |
| Advanced â†’ User data | the script below | Runs at first boot |

Leave everything else at its defaults, and paste this into **User data**. It installs Apache and writes a page that shows which subnet the instance landed in â€” handy for *seeing* the ASG spread work:

```bash
#!/bin/bash
dnf update -y
dnf install -y httpd
systemctl enable --now httpd

# Query the instance metadata service (IMDSv2) for this instance's subnet
TOKEN=$(curl -sX PUT "http://169.254.169.254/latest/api/token" \
  -H "X-aws-ec2-metadata-token-ttl-seconds: 300")
IFACE=$(curl -s -H "X-aws-ec2-metadata-token: $TOKEN" \
  http://169.254.169.254/latest/meta-data/network/interfaces/macs/)
SUBNET=$(curl -s -H "X-aws-ec2-metadata-token: $TOKEN" \
  http://169.254.169.254/latest/meta-data/network/interfaces/macs/${IFACE}subnet-id)

echo "<center><h1>This instance is in subnet: ${SUBNET}</h1></center>" \
  > /var/www/html/index.html
```

> **Two fixes over the old version of this script:** it uses `dnf` (Amazon Linux 2023, not the retired AL2 `yum`), and it uses **IMDSv2** â€” the token-based metadata service that's now the default. The old token-less `curl http://169.254.169.254/...` calls return `401 Unauthorized` on modern AMIs.

### Or with the AWS CLI

```bash
aws ec2 create-launch-template \
  --launch-template-name LT1 \
  --launch-template-data '{
    "ImageId":"ami-xxxxxxxx",
    "InstanceType":"t3.micro",
    "KeyName":"my-key",
    "SecurityGroupIds":["sg-xxxxxxxx"],
    "UserData":"'"$(base64 -w0 userdata.sh)"'"
  }'
```

(`UserData` must be base64-encoded for the CLI â€” the console does that for you.)

## Part 2 â€” Create the Auto Scaling Group

### In the console

EC2 â†’ **Auto Scaling Groups** â†’ **Create**:

1. **Name** it (`ASG1`) and pick your **launch template** (`LT1`).
2. **Network:** choose your VPC and **two or more subnets in different Availability Zones**. This is the whole point â€” spreading across AZs is what makes the fleet resilient.
3. **Group size:**
   - **Desired** â€” how many you want running normally (e.g. `2`).
   - **Minimum** â€” never drop below this (`2`).
   - **Maximum** â€” never exceed this (`4`), the ceiling for scaling.
4. Skip load balancing and scaling policies for a first pass; you can add them later.
5. Review and create.

Within a minute or two, check EC2 â†’ **Instances**: you'll see your **desired** number of instances come up, split across the AZs you chose. Kill one manually and the ASG launches a replacement â€” that's the self-healing in action.

### Or with the AWS CLI

```bash
aws autoscaling create-auto-scaling-group \
  --auto-scaling-group-name ASG1 \
  --launch-template "LaunchTemplateName=LT1,Version=\$Latest" \
  --min-size 2 --max-size 4 --desired-capacity 2 \
  --vpc-zone-identifier "subnet-aaaa,subnet-bbbb"
```

Watch the fleet:

```bash
aws autoscaling describe-auto-scaling-groups \
  --auto-scaling-group-names ASG1 \
  --query 'AutoScalingGroups[0].Instances[].{Id:InstanceId,AZ:AvailabilityZone,State:LifecycleState}'
```

## Scaling on demand (the next step)

A fixed desired count already gives you resilience. To make it *scale*, attach a **target tracking policy** â€” for example, keep average CPU at 50%:

```bash
aws autoscaling put-scaling-policy \
  --auto-scaling-group-name ASG1 \
  --policy-name cpu50 \
  --policy-type TargetTrackingScaling \
  --target-tracking-configuration '{
    "PredefinedMetricSpecification":{"PredefinedMetricType":"ASGAverageCPUUtilization"},
    "TargetValue":50.0
  }'
```

Now the ASG adds instances (up to `max`) when CPU climbs and removes them (down to `min`) when it falls.

## Clean up

To avoid charges, delete the group (which terminates its instances) when you're done:

```bash
aws autoscaling delete-auto-scaling-group \
  --auto-scaling-group-name ASG1 --force-delete
```

## Summary

- A **launch template** is the instance blueprint; an **ASG** keeps a fleet of them alive.
- Span **multiple AZs** so one zone failing doesn't take you down.
- `desired` / `min` / `max` define the fleet size and the room to scale.
- Add a **target tracking policy** to scale on real load â€” then tear it down when you're finished.
