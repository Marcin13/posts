---
author: "Marcin M"
title: "Create an Amazon S3 Bucket (the Safe Way)"
date: 2022-07-31T11:09:34+01:00
lastmod: 2026-12-08T10:00:00+01:00
description: "Create your first Amazon S3 bucket, upload objects, and understand the access model: private by default, encrypted at rest, and the right way to share a file without exposing the whole bucket."
summary: "Create an S3 bucket in the console or with the CLI, upload objects, and understand S3's access model â€” private by default, encrypted with SSE-S3, and pre-signed URLs for sharing instead of making buckets public."
aliases: ["AWS", "S3"]
draft: false
categories: ["AWS", "Storage"]
tags: ["aws", "s3", "storage"]
ShowToc: true
TocOpen: false
searchHidden: false
cover:
  image: "https://marcinmitruk.link/img/Create-amazon-S3-bucket/cover.png"
  alt: "Creating an Amazon S3 bucket"
  relative: false
editPost:
  URL: "https://github.com/Marcin13/posts/blob/master/Create-amazon-S3-bucket.md"
---

Amazon **S3** (Simple Storage Service) is object storage: you put files ("objects") into "buckets" and get them back over HTTPS, with effectively unlimited capacity and very high durability. It's one of the first AWS services most people touch â€” and one where the defaults have changed for the better, so a lot of older tutorials now give *dangerous* advice (like "turn off encryption" or "make it public"). Here's the current, safe way.

The single most important thing to understand is the **access model**:

![Diagram: an S3 bucket is private by default with Block Public Access on; access is granted via IAM policies, time-limited pre-signed URLs, or â€” carefully â€” a public bucket policy](https://marcinmitruk.link/img/Create-amazon-S3-bucket/access-model.png)

## Buckets, objects and names

- A **bucket** is a container for objects, created in a specific **region**.
- An **object** is a file plus metadata, identified by its **key** (e.g. `img/logo.png`).
- Bucket names are **globally unique** across all of AWS â€” if `photos` is taken (it is), you need something like `myapp-photos-2026`. Use lowercase, numbers and hyphens.

## Create a bucket in the console

1. **S3 â†’ Create bucket.**
2. **Name** it (globally unique) and pick the **region** closest to your users.
3. **Block Public Access** â€” **leave all four boxes checked** (the default). This is your safety net; you almost never want to uncheck them.
4. **Bucket Versioning** â€” consider **enabling** it. It keeps old versions of objects so you can recover from an accidental overwrite or delete.
5. **Encryption** â€” leave the default on. S3 now **encrypts every object at rest automatically** (SSE-S3); there's no reason to disable it, and older guides saying "we choose not to have encryption" are simply out of date.
6. **Create bucket.**

Then open the bucket and **Upload** files or folders â€” drag them in, hit Upload, and they're stored.

## Or do it with the AWS CLI

Once you've [configured credentials](https://docs.aws.amazon.com/cli/latest/userguide/cli-configure-files.html) (`aws configure`):

```bash
# Create a bucket (outside us-east-1 you must pass the region constraint)
aws s3 mb s3://myapp-photos-2026 --region eu-west-3

# Upload a file and a folder
aws s3 cp report.pdf s3://myapp-photos-2026/
aws s3 cp ./site/ s3://myapp-photos-2026/site/ --recursive

# List what's in it
aws s3 ls s3://myapp-photos-2026/
```

Turn on versioning:

```bash
aws s3api put-bucket-versioning \
  --bucket myapp-photos-2026 \
  --versioning-configuration Status=Enabled
```

## Accessing your objects â€” three correct ways

By default the bucket is private: only you (and whatever you explicitly authorise) can read it. Here are the right ways to grant access, from safest to least:

### 1. IAM â€” for your apps and users (the default)

Give an IAM user or role a policy allowing the actions it needs on the bucket. Your application authenticates with credentials; nothing is public. This is how 95% of S3 access should work.

### 2. Pre-signed URL â€” to share one file, temporarily

Need to send someone a single file without making anything public? Generate a **time-limited link**:

```bash
aws s3 presign s3://myapp-photos-2026/report.pdf --expires-in 3600
```

That URL works for one hour, for that one object, then stops. No bucket exposure.

### 3. Public bucket policy â€” only for genuinely public content

Only when you *want* the world to read it â€” a static website, public downloads. You'd turn off Block Public Access **deliberately** and attach a bucket policy allowing `s3:GetObject`. Treat this as the exception, and never put anything sensitive in a public bucket.

> **The object URL** (`https://<bucket>.s3.<region>.amazonaws.com/<key>`) exists for every object, but it returns **Access Denied** unless the object is public or the request is signed. Seeing that error usually means your access is working *correctly*.

## Clean up

S3 bills for stored data and requests. To remove a bucket you must empty it first:

```bash
aws s3 rm s3://myapp-photos-2026 --recursive
aws s3 rb s3://myapp-photos-2026
```

## Summary

- Buckets hold objects; names are **globally unique**; pick a region near your users.
- **Keep Block Public Access on** and **leave encryption on** â€” both are the safe defaults now.
- Enable **versioning** to protect against accidental overwrites.
- Share files with **IAM** or a **pre-signed URL**, not by making the bucket public.
- Empty a bucket before you can delete it.
