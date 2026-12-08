---
author: "Marcin M"
title: "Allow Downloads on an EC2 Windows Instance (IE ESC)"
date: 2022-07-30T20:53:43+01:00
lastmod: 2026-12-08T10:00:00+01:00
description: "Internet Explorer Enhanced Security Configuration blocks downloads on EC2 Windows Server. Here's how to turn it off â€” via Server Manager or a quick PowerShell one-liner â€” and the safer alternative to browsing from a server at all."
summary: "Turn off Internet Explorer Enhanced Security Configuration (IE ESC) on an EC2 Windows Server so you can download software â€” via Server Manager or PowerShell â€” plus why copying files from your workstation is the safer habit."
aliases: ["EC2", "Windows Server"]
draft: false
categories: ["AWS", "Windows Server"]
tags: ["aws", "ec2", "windows-server", "ie-esc"]
ShowToc: true
TocOpen: false
searchHidden: false
cover:
  image: "https://marcinmitruk.link/img/EC2-and-windows/cover.png"
  alt: "Allow downloads on an EC2 Windows instance"
  relative: false
editPost:
  URL: "https://github.com/Marcin13/posts/blob/master/EC2-and-windows.md"
---

You RDP into a fresh **EC2 Windows Server** instance, open Internet Explorer to grab some software, and every page is blocked with security warnings. That's **IE Enhanced Security Configuration (IE ESC)** â€” a hardening feature that's **on by default on Windows Server** and deliberately makes browsing painful. Here's how to turn it off when you genuinely need to, and a safer habit that avoids the problem entirely.

## The quick fix: Server Manager

1. RDP into the instance and open **Server Manager** (it launches on login by default).
2. Click **Local Server** in the left pane.
3. Find **IE Enhanced Security Configuration** â€” it reads **On**. Click it.
4. Set it **Off** for **Administrators** (and for **Users** too, if required).
5. Click **OK**, then close and reopen the browser.

Downloads now work.

## The faster fix: PowerShell

If you live in a terminal, skip the GUI. IE ESC is controlled by two registry keys â€” one for admins, one for standard users. Run PowerShell **as administrator**:

```powershell
# Admin component
$admin = "HKLM:\SOFTWARE\Microsoft\Active Setup\Installed Components\{A509B1A7-37EF-4b3f-8CFC-4F3A74704073}"
# User component
$user  = "HKLM:\SOFTWARE\Microsoft\Active Setup\Installed Components\{A509B1A8-37EF-4b3f-8CFC-4F3A74704073}"

Set-ItemProperty -Path $admin -Name "IsInstalled" -Value 0
Set-ItemProperty -Path $user  -Name "IsInstalled" -Value 0

# Apply without a reboot
Stop-Process -Name Explorer -Force
```

IE ESC is now disabled for both. (Restarting Explorer, or just signing out and back in, applies it immediately.)

## The safer habit: don't browse from the server

Turning off IE ESC lowers the server's defences â€” a server shouldn't really be surfing the web at all. Two better patterns:

- **Download on your workstation, copy over.** Fetch the installer on your own machine, then paste it into the RDP session (RDP supports clipboard/drive redirection) or drop it on an S3 bucket and pull it down.
- **Use a package manager.** On modern Windows Server, install software from the command line and skip the browser entirely:

  ```powershell
  # winget (built in on current Windows Server / Windows)
  winget install Git.Git

  # or Chocolatey
  Set-ExecutionPolicy Bypass -Scope Process -Force
  iwr https://community.chocolatey.org/install.ps1 -UseBasicParsing | iex
  choco install git -y
  ```

A package manager also gives you repeatable installs you can script into **EC2 user data**, so a new instance comes up with its tools already present â€” no manual downloading at all.

## A note on modern Windows Server

On recent Windows Server (2022/2025), **Microsoft Edge** is the default browser and Internet Explorer is retired, but the **IE ESC setting still exists** and still governs the legacy engine and some download prompts. The fixes above remain the right levers; for day-to-day use, prefer Edge plus winget.

## Summary

- Blocked downloads on EC2 Windows = **IE ESC**, on by default on Windows Server.
- Turn it off via **Server Manager â†’ Local Server**, or a **PowerShell** one-liner on the two registry keys.
- Better still: **don't browse from the server** â€” copy installers from your workstation, or use **winget/Chocolatey** (scriptable via EC2 user data).
