---
author: "Marcin M"
title: "Run MariaDB and phpMyAdmin with Docker Compose"
date: 2023-03-24T10:29:39Z
lastmod: 2026-12-07T10:00:00+01:00
description: "A clean, secure MariaDB + phpMyAdmin stack in a single Docker Compose file â€” with the database kept off the public internet and reached safely over an SSH tunnel."
summary: "Stand up MariaDB and phpMyAdmin with one Docker Compose file, keep the database bound to localhost (not the public internet), and reach the web UI safely through an SSH tunnel."
aliases: ["Docker", "Docker-Compose"]
draft: false
categories: ["Docker", "Databases"]
tags: ["docker", "docker-compose", "mariadb", "phpmyadmin"]
ShowToc: true
TocOpen: false
searchHidden: false
cover:
  image: "https://marcinmitruk.link/img/mariadb-phpmyadmin-docker/cover.png"
  alt: "MariaDB and phpMyAdmin running with Docker Compose"
  relative: false
editPost:
  URL: "https://github.com/Marcin13/posts/blob/master/How-to-install-mariadb-+-phpmyadmin-with-docker---compose.md"
---

When a web app â€” a [Django](https://www.djangoproject.com/) project, say â€” needs a database, I like reaching for **MariaDB** paired with **phpMyAdmin** for a friendly web UI to inspect and manage it. Docker Compose makes the whole stack a single file you can bring up, tear down and version-control.

The catch most quick tutorials miss is **security**: they publish the database port straight onto the public internet. This guide keeps the database private and reaches the UI over an SSH tunnel instead.

Here's the shape of it:

![Diagram: a browser connects over an SSH tunnel to a remote Docker host, where phpMyAdmin talks to MariaDB on a private Docker network; neither port is exposed to the public internet](https://marcinmitruk.link/img/mariadb-phpmyadmin-docker/network.png)

## Prerequisites

- [Docker](https://www.docker.com/) and the **Docker Compose plugin** installed (modern Docker ships `docker compose` as a subcommand â€” no separate `docker-compose` binary needed).
- SSH access to the host if it's a remote server.

## The Compose file

Create a folder and a `compose.yaml` inside it. Read the comments â€” the two things that matter are **strong passwords** and **binding ports to `127.0.0.1`**:

```yaml
services:
  mariadb:
    image: mariadb:11
    restart: unless-stopped
    environment:
      MARIADB_ROOT_PASSWORD: ${DB_ROOT_PASSWORD:?set in .env}
      MARIADB_DATABASE: appdb
      MARIADB_USER: ${DB_USER:?set in .env}
      MARIADB_PASSWORD: ${DB_PASSWORD:?set in .env}
    volumes:
      - mariadb_data:/var/lib/mysql
    networks:
      - db
    # NOTE: no "ports:" here. MariaDB is reachable only on the
    # internal "db" network, by phpMyAdmin. Nothing outside Docker
    # can touch it â€” which is exactly what you want for a database.

  phpmyadmin:
    image: phpmyadmin:latest
    restart: unless-stopped
    environment:
      PMA_HOST: mariadb
      PMA_PORT: 3306
    depends_on:
      - mariadb
    networks:
      - db
    ports:
      # Bind to localhost ONLY, not 0.0.0.0. The UI is not exposed
      # to the internet; you reach it through an SSH tunnel (below).
      - "127.0.0.1:40001:80"

volumes:
  mariadb_data:

networks:
  db:
    driver: bridge
```

Put the secrets in a `.env` file next to it (and add `.env` to your `.gitignore`):

```bash
DB_ROOT_PASSWORD=a-long-random-root-password
DB_USER=appuser
DB_PASSWORD=another-long-random-password
```

> **Why `127.0.0.1:40001:80` and not `40001:80`?** Publishing a port as `40001:80` binds it to `0.0.0.0` â€” every network interface, including the server's public IP. Anyone scanning the internet would find your phpMyAdmin login. Binding to `127.0.0.1` makes it reachable only from the server itself; you bridge to it securely with SSH.

## Bring the stack up

From the folder with your `compose.yaml`:

```bash
docker compose up -d
```

Check it's healthy:

```bash
docker compose ps
docker compose logs -f mariadb   # Ctrl-C to stop following
```

To stop it, or to wipe it completely (including the database volume):

```bash
docker compose down        # stop and remove containers
docker compose down -v     # ...and delete the data volume too
```

## Reach phpMyAdmin over an SSH tunnel

Because phpMyAdmin is bound to the server's localhost, you forward a local port to it over SSH. From **your** machine:

```bash
ssh -L 40001:127.0.0.1:40001 your-user@your-server
```

Leave that session open, then browse to **[http://localhost:40001](http://localhost:40001)** on your own machine. Traffic is tunnelled, encrypted, to the server's phpMyAdmin â€” with no database or admin port ever exposed to the internet. Log in with the `MARIADB_USER` / `MARIADB_PASSWORD` you set (or `root` with the root password).

> The tunnel lives as long as the SSH session. Close the terminal and the forward goes away â€” reconnect to use the UI again. On a local-only machine (Docker on your laptop) you can skip the tunnel entirely and just open `http://localhost:40001`.

## Connecting your app to the database

Your application connects to MariaDB too. If the app runs **in the same Compose project**, add it to the `db` network and use the host `mariadb` on port `3306` â€” no published port needed. If it runs on the **host**, add a localhost-bound port to the `mariadb` service (`"127.0.0.1:3306:3306"`) and connect to `127.0.0.1:3306`.

## Summary

- One `compose.yaml` gives you MariaDB + phpMyAdmin, versioned and reproducible.
- Keep secrets in `.env`, never in the YAML.
- **Don't** publish the database to `0.0.0.0`. Keep it on the internal network and bind the UI to `127.0.0.1`.
- Reach the UI with `ssh -L` â€” encrypted, with nothing exposed to the internet.
