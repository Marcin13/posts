---
author: "Marcin M"
title: "Permanently Mount a Windows (CIFS/SMB) Share on Linux"
date: 2022-07-12T17:34:02+01:00
lastmod: 2026-12-08T10:00:00+01:00
description: "Auto-mount a Windows or Samba (CIFS/SMB) share on Linux at every boot via /etc/fstab â€” the right way, with credentials kept in a root-only file instead of in plain text in fstab."
summary: "Mount a Windows/Samba CIFS share permanently on Linux through /etc/fstab, keeping the username and password in a root-only credentials file (not world-readable in fstab), with nofail and _netdev so a missing share never blocks boot."
aliases: ["cifs", "sharing folders"]
draft: false
categories: ["Linux", "Networking"]
tags: ["cifs", "smb", "samba", "fstab", "linux"]
ShowToc: true
TocOpen: false
searchHidden: false
cover:
  image: "https://marcinmitruk.link/img/Mount-windows-shares-folder-permanently/cover.png"
  alt: "Permanently mount a Windows CIFS share on Linux"
  relative: false
editPost:
  URL: "https://github.com/Marcin13/posts/blob/master/Mount-windows-shares-folder-permanently.md"
---

Mounting a **Windows or Samba share** on Linux so it reappears automatically after every reboot is an `/etc/fstab` job. The common guides get the *mechanics* right but the *security* wrong: they put the share's username and password straight into `/etc/fstab`, which is **world-readable**. Here's the version that keeps your credentials in a root-only file instead.

## Assumptions

For the examples:

- The share host is `nas` (an IP or name) and the share is `sharename` â†’ `//nas/sharename`.
- You want it mounted at `/media/windowsshare`.
- Your Windows/Samba login is `WINUSER` with password `WINPASS`.

## 1. Install cifs-utils

You need `cifs-utils` to mount SMB/CIFS shares:

```bash
sudo apt update && sudo apt install -y cifs-utils
```

(Note the `&&` â€” run update and install as a chain, not with a single `&`.)

## 2. Create the mount point

One directory per share:

```bash
sudo mkdir -p /media/windowsshare
```

## 3. Store credentials in a root-only file

This is the key difference. Put the login in a file **only root can read**, not in fstab:

```bash
sudo tee /etc/cifs-credentials-nas >/dev/null <<'EOF'
username=WINUSER
password=WINPASS
domain=WORKGROUP
EOF

sudo chmod 600 /etc/cifs-credentials-nas
sudo chown root:root /etc/cifs-credentials-nas
```

`chmod 600` means no other user on the system can read your password â€” unlike credentials sitting in `/etc/fstab`.

## 4. Add the fstab entry

Edit fstab:

```bash
sudo nano /etc/fstab
```

Add one line (all on one line):

```text
//nas/sharename  /media/windowsshare  cifs  credentials=/etc/cifs-credentials-nas,uid=1000,gid=1000,iocharset=utf8,vers=3.0,_netdev,nofail,x-systemd.automount  0  0
```

What each option does:

| Option | Why |
| --- | --- |
| `credentials=â€¦` | Reads the login from the root-only file |
| `uid=1000,gid=1000` | Makes the mounted files owned by your user (check yours with `id`) |
| `vers=3.0` | Use SMB 3 â€” modern, secure. Avoid SMB1 |
| `iocharset=utf8` | Correct handling of non-ASCII filenames |
| `_netdev` | Wait for the network before mounting â€” essential for a network share |
| `nofail` | **Don't block boot** if the share is unavailable |
| `x-systemd.automount` | Mount lazily on first access â€” faster, more resilient |

**Spaces in the path?** Replace each space with `\040`, e.g. `//nas/My\040Documents`.

> **Why `nofail` matters:** without it, if the NAS is off when the machine boots, the boot can hang or drop to an emergency shell. `nofail` + `x-systemd.automount` means a missing share is simply skipped until it's reachable.

## 5. Mount it

Reload systemd's view of fstab, then mount everything:

```bash
sudo systemctl daemon-reload
sudo mount -a
```

Verify:

```bash
df -h /media/windowsshare
ls /media/windowsshare
```

From now on the share mounts automatically on every boot (or on first access, with `x-systemd.automount`).

## Troubleshooting

| Symptom | Likely cause |
| --- | --- |
| `mount error(13): Permission denied` | Wrong username/password/domain in the credentials file |
| `mount error(112): Host is down` | Wrong `vers=` â€” try `vers=2.1` or `vers=1.0` for very old hosts |
| `Permission denied` on the files after mount | Wrong `uid`/`gid` â€” set them to your user (`id -u`, `id -g`) |
| Boot hangs waiting for the share | `nofail` (and ideally `_netdev`) missing from the fstab line |

## Summary

- Install **cifs-utils**, create a mount point, add an **fstab** entry.
- **Never** put the password in fstab â€” use a `chmod 600` **credentials file**.
- Add `vers=3.0`, `_netdev`, **`nofail`** and `x-systemd.automount` for a secure, boot-safe mount.
- `sudo mount -a` to mount now; it's automatic from here on.
