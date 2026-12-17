---
title: "ByteStash: a self-hosted home for reusable code snippets"
date: 2026-12-16 16:00:00 -0800
categories: [development, selfhosting]
tags: [snippets, docker, self-hosted, developer-tools]
description: "Keep reusable code snippets searchable on your own server with ByteStash, Docker Compose, and optional API access."
toc: true
published: true
image:
  path: https://imagedelivery.net/WfhVb8dSNAAvdXUdMfBuPQ/bigsk1-blog/34f007ce6e2646dc918458a0f404429b/public
  alt: A small server beside organized drawers of code fragments
  hide_caption: true
---
A command you fixed six months ago is only useful if you can find it again. [ByteStash](https://github.com/jordan-dalby/ByteStash) gives that collection a home: a self-hosted web app for creating, editing, and filtering code snippets by language or content. It also exposes an API and an optional Model Context Protocol (MCP) endpoint for assistants.

This is an established project discovery, not a new launch. For a developer with fragments scattered across notes, shell history, and old repositories, the appeal is a small searchable library that runs on infrastructure you control. The tradeoff is familiar to self-hosters: you own the service, updates, access policy, and backups.

## What goes in the library?

Store the small things that are annoying to reconstruct: a known-good `curl` invocation with placeholders, a SQL query pattern, or a Compose fragment with a note about when to use it. Give each snippet enough context to distinguish it from a similar one. ByteStash's language and content filters can then narrow a search without asking you to remember which repository contained the original.

The project is GPL-3.0 and uses React and Node.js, with SQLite by default and optional PostgreSQL. Its [latest release, v1.6.2](https://github.com/jordan-dalby/ByteStash/releases/tag/v1.6.2), was published November 10, 2026. The maintainer describes security fixes in that release and says administrator grants moved to a container-side CLI; older `ADMIN_USERNAMES` settings no longer grant access.

A Git repository is still a good home for versioned, reviewed code alongside a project. ByteStash is useful when the retrieval problem cuts across projects and a browser-based library is more convenient. It is a service to maintain, and the [Wares directory](https://www.wares.gg/apps/bytestash) notes that it has a web interface and requires a server.

## Start with Docker Compose

On a machine with Docker and the Compose plugin, create a directory for the service and save the following as `compose.yaml`. It adapts the [upstream example](https://github.com/jordan-dalby/ByteStash) to bind the web port to loopback while you set up the first account. The image tag follows the project's documented `latest` tag; review release notes and plan updates instead of assuming it never changes.

```yaml
services:
  bytestash:
    image: ghcr.io/jordan-dalby/bytestash:latest
    restart: unless-stopped
    ports:
      - "127.0.0.1:5000:5000"
    volumes:
      - ./data:/data/snippets
    environment:
      BASE_PATH: ""
      TOKEN_EXPIRY: 24h
      ALLOW_NEW_ACCOUNTS: "true"
      DEBUG: "false"
      DISABLE_ACCOUNTS: "false"
      DISABLE_INTERNAL_ACCOUNTS: "false"
      OIDC_ENABLED: "false"
```

Run `docker compose up -d`, then open `http://127.0.0.1:5000` on that host and create an account. If Docker runs on a remote server, use an SSH local port forward or a properly configured access-controlled reverse proxy instead of assuming the loopback address is reachable from your laptop.

New accounts are not administrators. If you need the admin panel, grant that role to the account you actually created, substituting its username:

```bash
docker compose exec bytestash node src/scripts/admin.js grant YOUR_USERNAME
```

Sign out and back in to see the admin panel. After creating the accounts you need, change `ALLOW_NEW_ACCOUNTS` to `"false"` and run `docker compose up -d` again to apply the configuration. The project's [Compose file](https://github.com/jordan-dalby/ByteStash/blob/main/docker-compose.yaml) lists additional settings; unlike the prebuilt-image example above, that file builds the server from source.

## Keep the data and the access boundary in view

The mounted `./data` directory holds the SQLite database and, unless supplied separately, the generated JWT secret. Back it up and check that you can restore it. If you switch to PostgreSQL, the project still says to keep the volume: it contains the generated secret and the SQLite file used for migration. Back up both the volume and the PostgreSQL database according to your database's backup procedure. The documented migration copies SQLite into an empty PostgreSQL database; changes made afterward in PostgreSQL do not sync back to SQLite.

Loopback binding limits this example to the Docker host. For remote access, configure HTTPS and authentication at an appropriate reverse proxy, and review the project's OIDC and `PUBLIC_URL` guidance if using single sign-on. Treat snippets as potentially sensitive operational material: replace passwords, tokens, hostnames, and customer data with placeholders before saving or sharing them. Self-hosting alone does not make a copied secret safe.

## Give an assistant access deliberately

The [project documentation](https://github.com/jordan-dalby/ByteStash#mcp-ai-assistants) describes a Streamable HTTP MCP endpoint at `/mcp` on the same host and port as the app. Create an API key under Settings → API Keys and supply it to a compatible client as a bearer token. The documented tools can list, read, create, update, and delete snippets, as well as list metadata; they operate on snippets owned by the key's user.

That is more than a search permission. Give a client access only when you trust it with those operations, protect the key like a password, and use HTTPS when connecting remotely. The regular REST API is documented at `/api-docs` on a running instance if a script needs a narrower, explicit integration.

ByteStash fits best when retrieval is the friction: keep the snippets short, add context, and keep the backup and access rules as deliberate as the code you put inside.
