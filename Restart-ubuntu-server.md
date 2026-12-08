---
author: "Marcin M"
title: "Schedule an Automatic Reboot with a systemd Timer"
date: 2023-07-06T18:32:43+01:00
lastmod: 2026-12-08T10:00:00+01:00
description: "Automate a recurring server reboot on Ubuntu using a native systemd timer and service â€” the clean, modern alternative to a cron @reboot hack. With the honest caveat about when you shouldn't."
summary: "Schedule a recurring reboot on Ubuntu with a native systemd timer + oneshot service (cleaner than cron). Includes the correct unit files, verification with list-timers, and the honest caveat that scheduled reboots are usually a band-aid."
aliases: ["ubuntu", "server"]
draft: false
categories: ["Linux", "systemd"]
tags: ["ubuntu", "systemd", "timer", "reboot"]
ShowToc: true
TocOpen: false
searchHidden: false
cover:
  image: "https://marcinmitruk.link/img/Restart-ubuntu-server/cover.png"
  alt: "Schedule a reboot with a systemd timer"
  relative: false
editPost:
  URL: "https://github.com/Marcin13/posts/blob/master/Restart-ubuntu-server.md"
---

Sometimes you want a server to reboot on a schedule â€” to pick up a new kernel, clear out a memory-leaking app as a stopgap, or satisfy a maintenance-window policy. On a modern Ubuntu box the clean way to do this is a **systemd timer** paired with a **oneshot service**, not a `cron @reboot` hack.

> **An honest caveat first.** A recurring reboot is usually a *band-aid*, not a fix. If an app leaks memory, fix the app or add a `systemd` restart policy. If it's kernel updates you're after, `unattended-upgrades` + `needrestart` handle that more surgically. Use a scheduled reboot when you genuinely want the whole machine cycled on a timetable â€” and keep reading for how to do it properly.

## How it fits together

Two small unit files:

- A **service** (`reboot.service`) â€” a oneshot that just runs `systemctl reboot`.
- A **timer** (`reboot.timer`) â€” says *when* to trigger that service.

The timer is the thing you enable; the service is only ever triggered *by* the timer, so you never enable or start the service directly.

## 1. Create the service unit

```bash
sudo nano /etc/systemd/system/reboot.service
```

```ini
[Unit]
Description=Scheduled reboot

[Service]
Type=oneshot
ExecStart=/usr/bin/systemctl reboot
```

> Note: there's **no `[Install]` section**. This service is launched by the timer, so it doesn't need to be enabled on its own. (The old version of this guide added `WantedBy=default.target` and enabled the service â€” which would be wrong here.)

## 2. Create the timer unit

```bash
sudo nano /etc/systemd/system/reboot.timer
```

```ini
[Unit]
Description=Reboot the system on a schedule

[Timer]
OnCalendar=*-*-* 06:00:00
Persistent=true

[Install]
WantedBy=timers.target
```

- `OnCalendar=*-*-* 06:00:00` â€” every day at **06:00**. Change the pattern for a different cadence (e.g. `Sun *-*-* 06:00:00` for weekly on Sunday).
- `Persistent=true` â€” if the machine was off at the trigger time, run it at next boot so a missed window isn't skipped forever.

## 3. Enable the timer

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now reboot.timer
```

## 4. Verify

Check the timer is active and see the next trigger:

```bash
systemctl status reboot.timer
systemctl list-timers reboot.timer
```

```text
NEXT                        LEFT     UNIT          ACTIVATES
Fri 2026-12-12 06:00:00 UTC 12h left reboot.timer  reboot.service
```

The **timer** shows `active (waiting)`; the **service** shows `inactive (dead)` until the timer fires it â€” that's exactly right, not an error.

## Test without waiting

To confirm the service actually reboots (it will reboot the machine â€” only do this when that's safe):

```bash
sudo systemctl start reboot.service
```

To validate your `OnCalendar` expression without rebooting anything:

```bash
systemd-analyze calendar "*-*-* 06:00:00"
```

## Turn it off

```bash
sudo systemctl disable --now reboot.timer
```

## Summary

- Use a **timer + oneshot service**; enable the **timer**, never the service.
- The service needs **no `[Install]`** section â€” the timer triggers it.
- `OnCalendar` sets the schedule; `Persistent=true` catches missed windows.
- Verify with `systemctl list-timers`; validate expressions with `systemd-analyze calendar`.
- And remember: a scheduled reboot is a blunt instrument â€” reach for it only when cycling the whole box is really what you want.
