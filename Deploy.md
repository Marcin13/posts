---
author: "Marcin M"
title: "Deploy a Hugo Site to AWS S3 with One Command"
date: 2022-03-10T20:50:29Z
lastmod: 2026-12-08T10:00:00+01:00
description: "How this blog ships: a short, practical guide to Hugo's built-in deploy feature â€” the config.yml target, cache-control matchers, and the hugo && hugo deploy workflow to push a static site to AWS S3 (and invalidate CloudFront)."
summary: "Hugo has deployment built in. Point a target at your S3 bucket, add matchers for cache-control and gzip, and ship the whole site with hugo && hugo deploy â€” the exact setup this blog uses."
aliases: []
draft: false
categories: ["Hugo", "AWS"]
tags: ["hugo", "s3", "cloudfront", "deploy", "static-site"]
ShowToc: true
TocOpen: false
searchHidden: false
cover:
  image: "https://marcinmitruk.link/img/Deploy/cover.png"
  alt: "Deploy a Hugo site to AWS S3"
  relative: false
editPost:
  URL: "https://github.com/Marcin13/posts/blob/master/Deploy.md"
---

This is how this very blog gets published. Hugo has a **`deploy`** command built in, so once it's configured you build and ship the whole static site to **AWS S3** with a single line â€” no separate sync script, no CI needed for a simple setup.

## 1. Configure the deployment target

Add a `deployment` block to your site config (`config.yml` / `hugo.yaml`). It tells Hugo which S3 bucket to upload to and how to set cache headers:

```yaml
deployment:
  targets:
    - name: "production"
      URL: "s3://your-bucket-name?region=eu-central-1"
      # If you front the bucket with CloudFront, add your distribution ID
      # so Hugo invalidates the cache after each deploy:
      # cloudFrontDistributionID: <CF-Distribution-ID>
  matchers:
    # Fingerprinted/static assets: cache them hard, and gzip them.
    - pattern: ^.+\.(js|css|svg|ttf|woff|woff2|eot|png|jpg|gif)$
      cacheControl: "max-age=630720000, no-transform, public"
      gzip: true
    # HTML/XML/JSON: gzip, but let them revalidate so new posts show up.
    - pattern: ^.+\.(html|xml|json)$
      gzip: true
```

> The long `max-age` on static assets is safe because Hugo fingerprints their filenames â€” a changed file gets a new name, so a stale cache is never served.

Your AWS credentials come from the usual places (`~/.aws/credentials`, `AWS_PROFILE`, or env vars), and the IAM user needs `s3:PutObject` / `s3:DeleteObject` on the bucket (plus `cloudfront:CreateInvalidation` if you set the distribution ID).

## 2. Write a post

```shell
hugo new posts/some-title.md
```

Then edit the generated file and flip `draft: false` when it's ready. Preview locally with the live-reload server:

```shell
hugo server
```

## 3. Build and deploy

```shell
hugo && hugo deploy
```

`hugo` renders the site into `public/`, and `hugo deploy` uploads only the files that changed to S3 (and, if configured, invalidates CloudFront). That's the whole release.

> Need an S3 bucket to point at first? See [Create an Amazon S3 bucket](/posts/create-amazon-s3-bucket/).

## Summary

- Hugo deploys natively â€” add a `deployment` target for your S3 bucket in the site config.
- Use **matchers** to cache fingerprinted assets aggressively and keep HTML revalidating.
- Set `cloudFrontDistributionID` so each deploy invalidates the CDN automatically.
- Ship with `hugo && hugo deploy`. Simple.
