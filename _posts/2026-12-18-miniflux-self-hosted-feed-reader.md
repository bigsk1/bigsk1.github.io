---
title: 'Miniflux: A Feed Reader You Can Run Yourself'
date: 2026-12-18 16:00:00 -0800
categories: [selfhosting]
tags: [rss, docker, homelab, open-source]
description: 'Collect your chosen feeds with Miniflux, PostgreSQL, and a small Docker Compose stack.'
toc: true
published: true
image:
  path: https://imagedelivery.net/WfhVb8dSNAAvdXUdMfBuPQ/bigsk1-blog/47263883f3494110bb09895be3a9f954/public
  alt: Paper feed strips arriving at a compact server
  hide_caption: true
---
A feed reader gives you one place to follow the sources you choose: project releases, technical blogs, news sites, and whatever else publishes a feed. [Miniflux](https://github.com/miniflux/v2) runs that reader on your own server. It collects RSS, Atom, and JSON Feed entries into a web interface, and it can import and export subscriptions as OPML.

This is an established project worth discovering, not a launch announcement. Miniflux is Apache-2.0 licensed and uses PostgreSQL for its data. The current [2.3.6 release](https://github.com/miniflux/v2/releases/tag/2.3.6) dates to November 29, 2026. Here's how to try it on a Docker host and what to consider before relying on it.

## What you get from a feed reader

Subscribe to a site's feed and Miniflux periodically retrieves its entries. The site decides what it puts in the feed: some provide full articles; others provide a headline and summary. Miniflux can fetch original page content for feeds that need it, and its documentation describes scraper and rewrite rules for cases that need adjustment. That extra fetch depends on the source site and may not produce a useful full article.

The [project README](https://github.com/miniflux/v2) also documents keyboard shortcuts, filters, third-party integrations, and an API. A browser is enough to read on multiple devices, while compatible clients can use its Fever or Google Reader APIs. Compared with a hosted reader, you control the server and its database, but you also own updates, access, and backups. A desktop-only reader may be simpler if you don't need shared access across devices.

## Start with Docker Compose

You need Docker Engine, the Compose plugin, and a host with space for PostgreSQL data. This example adapts the project's [Docker instructions](https://miniflux.app/docs/docker.html): it binds the web port to the host's loopback interface and pins the Miniflux version. Create a directory and save the following as `compose.yaml`:

```yaml
services:
  miniflux:
    image: miniflux/miniflux:2.3.6
    ports:
      - "127.0.0.1:8080:8080"
    depends_on:
      db:
        condition: service_healthy
    environment:
      DATABASE_URL: "postgres://miniflux:REPLACE_DB_PASSWORD@db/miniflux?sslmode=disable"
      RUN_MIGRATIONS: "1"
      CREATE_ADMIN: "1"
      ADMIN_USERNAME: "admin"
      ADMIN_PASSWORD: "REPLACE_ADMIN_PASSWORD"
  db:
    image: postgres:18
    environment:
      POSTGRES_USER: "miniflux"
      POSTGRES_PASSWORD: "REPLACE_DB_PASSWORD"
      POSTGRES_DB: "miniflux"
    volumes:
      - miniflux-db:/var/lib/postgresql
    healthcheck:
      test: ["CMD", "pg_isready", "-U", "miniflux"]
      interval: 10s
      start_period: 30s
volumes:
  miniflux-db:
```

Replace both instances of `REPLACE_DB_PASSWORD` with the same strong, randomly generated URL-safe password, and choose a different strong admin password. Keep the file readable only by trusted users: it contains credentials. The database password in the connection URL must be URL-encoded if it contains reserved URL characters. The database has no published host port in this example.

From that directory, start the stack:

```bash
docker compose up -d
docker compose ps
```

Open `http://127.0.0.1:8080` on the Docker host and sign in with the admin credentials. On a remote host, an SSH tunnel such as `ssh -L 8080:127.0.0.1:8080 user@server` lets you open that address on your workstation. If port 8080 is busy, change the first `8080` in the port mapping and tunnel to an unused local port.

The health check waits for PostgreSQL before Miniflux starts, and `RUN_MIGRATIONS` applies database migrations. The maintainers say the admin creation variables can be removed after the first start. If the page does not load, check `docker compose logs miniflux db` and confirm the database passwords match. Changing `POSTGRES_PASSWORD` in the file after the database is initialized does not by itself change the existing database user's password.

## Build a useful reading queue

Start with a few feeds you actually want to read. Add a feed URL through Miniflux, or import an OPML export from another reader. Group subscriptions into categories and use filters where a noisy feed needs trimming. Export OPML when you want a portable list of subscriptions; it is not a complete backup of the database and reading state.

Full-content fetching is useful for summary-only feeds, but it makes another request to the publisher. The project documents tracker removal and a media proxy; those features do not make requests to feed and article servers anonymous. Those servers can still see the IP address of the machine fetching their content. Check the [configuration options](https://github.com/miniflux/v2) and the behavior you enable before treating the service as a privacy boundary.

## Keep it running

The named volume holds PostgreSQL data beyond a container restart. It is not a backup. Make a database-consistent backup, store a copy away from the host, and test a restore. Avoid `docker compose down -v` unless you intend to delete the named volume and its data.

The loopback binding is a useful first boundary, not remote access by itself. For access away from the host, use a trusted private network or a properly configured HTTPS reverse proxy and authentication. Miniflux's [reverse-proxy guide](https://miniflux.app/docs/howto.html) covers proxy setup and passkey configuration. Keep both images updated deliberately: the Miniflux version tag is pinned here, while `postgres:18` can move within that major version. Read release notes and back up before upgrades, especially before changing PostgreSQL major versions.
