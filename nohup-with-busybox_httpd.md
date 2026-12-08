---
author: "Marcin M"
title: "A One-Line Web Server with BusyBox httpd and nohup"
date: 2022-09-04T09:30:34+01:00
lastmod: 2026-12-08T10:00:00+01:00
description: "Serve the current folder over HTTP in one line with BusyBox's httpd, and keep it running after you log out using nohup. Perfect for quick file transfers and testing on minimal systems."
summary: "Serve a directory over HTTP with BusyBox's tiny httpd, and keep it alive after logout with nohup. Handy for quick file sharing and testing on minimal or resource-constrained boxes â€” plus how to stop it cleanly."
aliases: ["Busybox"]
draft: false
categories: ["Linux", "Server"]
tags: ["busybox", "httpd", "nohup", "linux"]
ShowToc: true
TocOpen: false
searchHidden: false
cover:
  image: "https://marcinmitruk.link/img/nohup-with-busybox_httpd/cover.png"
  alt: "A one-line web server with BusyBox httpd and nohup"
  relative: false
editPost:
  URL: "https://github.com/Marcin13/posts/blob/master/nohup-with-busybox_httpd.md"
---

Sometimes you just need to serve a folder over HTTP for a minute â€” to pull a file onto another machine, or to test something. On a minimal box that has **BusyBox** (containers, routers, embedded Linux, rescue shells), you don't need Apache or even Python. BusyBox's built-in `httpd` does it in one line, and `nohup` keeps it alive after you disconnect.

## The one-liner

```bash
nohup busybox httpd -f -p 8080 &
```

This serves the **current directory** over HTTP on port 8080. Breaking it down â€” and clearing up a point the original note got backwards:

- `busybox httpd` â€” BusyBox's tiny HTTP server.
- `-f` â€” run in the **foreground** (don't self-daemonize). Counter-intuitively, this is what you *want* here, because...
- `nohup â€¦ &` â€” ...**`nohup` + `&`** is what detaches it from your terminal and keeps it running after logout. Letting `nohup` manage a foreground process is cleaner than `httpd` daemonizing itself, and it's why `nohup` output lands in `nohup.out`.
- `-p 8080` â€” listen on port 8080 (use `-p 80` for the default HTTP port; needs root).

So: `-f` keeps the process in the foreground, and `nohup â€¦ &` is what backgrounds *and* detaches it. The two work together.

## Confirm it's running

```bash
ps -ef | grep '[h]ttpd'      # the [h] trick hides the grep itself
curl -I http://localhost:8080
```

A `200 OK` (or `404` if the folder has no index file) means it's serving.

## Serving a specific directory

By default `httpd` serves the current directory. To serve a different one explicitly, use `-h` (home):

```bash
nohup busybox httpd -f -p 8080 -h /srv/files &
```

## Stopping it

Find the process and stop it. Prefer a normal `kill` (lets it shut down); only escalate to `-9` if it won't exit:

```bash
pkill -f 'busybox httpd'
# or, by PID:
ps -ef | grep '[h]ttpd'      # note the PID
kill <PID>                   # kill -9 <PID> only if it ignores that
```

## A word on security

BusyBox `httpd` is **plain HTTP with no authentication** â€” anyone who can reach the port can read every file in the served directory. That's fine for a quick transfer on a trusted network, but:

- Don't expose it to the public internet, and don't serve a directory with secrets in it.
- Bind it to a sensible network and shut it down when you're done.
- For anything long-lived, use a real web server ([NGINX](/posts/install-nginx-on-debian-ubuntu/)) with proper access control and TLS.

## Prerequisite check

Make sure BusyBox is present (it usually is on the systems where you'd want this):

```bash
busybox --help          # lists the applets this build includes
busybox httpd --help     # confirm httpd is one of them
```

## Summary

- `nohup busybox httpd -f -p 8080 &` serves the current folder over HTTP and **survives logout**.
- `-f` = foreground; **`nohup â€¦ &`** is what detaches it â€” they work together.
- Check with `ps`/`curl`; stop with `pkill -f 'busybox httpd'`.
- It's unauthenticated plain HTTP â€” great for quick transfers, **not** for anything public or sensitive.
