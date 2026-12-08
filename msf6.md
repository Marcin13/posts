---
author: "Marcin M"
title: "Metasploit Basics: Database, db_nmap and Workspaces"
date: 2022-12-01T18:03:31Z
lastmod: 2026-12-08T10:00:00+01:00
description: "Get started with the Metasploit Framework for authorized testing: set up the database, scan with db_nmap so results are stored, organize engagements with workspaces, and query hosts and services."
summary: "A beginner's tour of the Metasploit Framework for authorized labs/CTFs: initialise the database, scan with db_nmap so findings are saved, use workspaces to separate engagements, and query hosts/services/vulns from the console."
aliases: ["Metasploit"]
draft: false
categories: ["Security", "Pentesting"]
tags: ["metasploit", "msf6", "pentest", "security"]
ShowToc: true
TocOpen: false
searchHidden: false
cover:
  image: "https://marcinmitruk.link/img/msf6/cover.png"
  alt: "Metasploit Framework basics"
  relative: false
editPost:
  URL: "https://github.com/Marcin13/posts/blob/master/msf6.md"
---

The [Metasploit Framework](https://www.metasploit.com/) is best known for exploitation, but a huge amount of its day-to-day value is far more mundane: it's an excellent way to **organize an assessment** â€” scanning, storing results, and tracking hosts, services and findings in one database. This post covers that foundation, which you'll want solid before anything else.

> **Authorization first.** Metasploit is a dual-use tool. Use it only against systems you **own** or are **explicitly authorized** to test â€” a lab you built, a CTF, or a scoped engagement with written permission. The examples use private lab addresses.

## Start the database (so findings are saved)

Metasploit can store scan and host data in PostgreSQL â€” which is what makes it more than a one-off scanner. On Kali:

```bash
sudo systemctl start postgresql
sudo msfdb init            # first time only
msfconsole                 # launch the console
```

Inside the console, confirm the database is connected:

```text
msf6 > db_status
[*] Connected to msf. Connection type: postgresql.
```

## Use a workspace per engagement

Workspaces keep the data from different labs or targets separate â€” don't let a new scan pollute an old one:

```text
msf6 > workspace -a lab-acme     # create and switch to "lab-acme"
msf6 > workspace                 # list; * marks the active one
```

## Scan with db_nmap (results go into the database)

`db_nmap` runs Nmap exactly as usual, but stores everything it finds in the current workspace:

```text
msf6 > db_nmap -sV 10.0.0.5
[*] Nmap: 22/tcp open  ssh   OpenSSH 8.9p1
[*] Nmap: 80/tcp open  http  nginx 1.24.0
```

Now query what it discovered â€” no re-scanning needed:

```text
msf6 > hosts        # every host seen
msf6 > services     # every open port/service
msf6 > services -p 80
```

For a non-intrusive vulnerability pass with Nmap's NSE from inside Metasploit:

```text
msf6 > db_nmap -sV --script vuln 10.0.0.5
```

> The `vuln` scripts probe for known weaknesses and are **noisy and sometimes disruptive** â€” run them only against lab/authorized targets, never opportunistically.

## Search and use auxiliary modules

Metasploit's **auxiliary** modules include many safe scanners (not exploits). Find and inspect one:

```text
msf6 > search type:auxiliary http_version
msf6 > use auxiliary/scanner/http/http_version
msf6 > info
msf6 > set RHOSTS 10.0.0.5
msf6 > run
```

Because the database is connected, module results also get stored against your hosts.

## Report what you found

Export the workspace's data for your notes or a report:

```text
msf6 > hosts -o hosts.csv
msf6 > services -o services.csv
msf6 > vulns
```

## The defender's view

If you run an environment, this workflow is also how you **audit yourself**: scan your own ranges, store a baseline, and watch for new hosts/services appearing over time. Every open service Metasploit catalogs is something to justify, patch or close â€” same lesson as with plain [Nmap](/posts/nmap/).

## Summary

- Metasploit's real starting point is its **database** â€” `msfdb init`, then `db_status` to confirm.
- Separate work with **`workspace`**; scan with **`db_nmap`** so results are saved and queryable.
- Use **`hosts` / `services` / `vulns`** to review findings and `-o` to export them.
- Keep `vuln` scripts and exploit modules for **authorized** targets only.
