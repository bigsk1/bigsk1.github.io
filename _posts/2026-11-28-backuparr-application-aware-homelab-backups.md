---
title: 'Backuparr: Application-Aware Backups for Your Homelab'
date: 2026-11-28 16:00:00 -0800
categories: [selfhosting]
tags: [backup, docker, homelab, selfhosting]
description: 'Schedule application-level backups, understand the recovery limits, and keep the keys needed to restore them.'
toc: true
image:
  path: https://imagedelivery.net/WfhVb8dSNAAvdXUdMfBuPQ/bigsk1-blog/1d37d35577004a8f8d1a2e9e05174f3f/public
  alt: Server modules feeding separate archive cartridges in a dark rack
  hide_caption: true
published: true
---
A successful VM snapshot is useful, but it can be a blunt instrument when all you need back is one application's configuration. [Backuparr](https://github.com/rsaturns/backuparr) schedules backups of supported self-hosted services and collects them in one place. It generally asks an application for its own backup through its API or web interface, then sends the result to the destinations you choose.

The project began with the *arr media stack and has expanded into network, home automation and server applications, according to its maintainer's [community introduction](https://www.reddit.com/r/SelfHosting/comments/1y71q7c/backuparr_scheduled_encrypted_backups_of_the_apps/). It is a project discovery, not a claim that application backups replace a recovery plan. Backuparr is AGPLv3-licensed; its latest full release at this writing, [3.0.1](https://github.com/rsaturns/backuparr/releases/tag/v3.0.1), arrived November 24, 2026.

## What gets backed up

The [supported list](https://docs.backuparr.com/) includes Radarr, Sonarr, Plex, Pi-hole, Home Assistant, Vaultwarden and several NAS and firewall platforms. The method varies: most use an app's API or web interface, while some also need an application folder mounted into the Backuparr container. Check the individual app's instructions before assuming its backup contains everything you need.

You can enable local storage, Google Drive, OneDrive or Dropbox, set a schedule and retention, and send run summaries to a notification service. Backuparr encrypts archives by default before upload; encryption is mandatory for certain sensitive apps. Its maintainer says it uploads each app backup whole, which makes large media libraries a poor fit for this particular job.

A file backup tool can cover media, documents, Compose files and other data outside an application's own export. A VM backup can recover a whole machine. Keep those layers where they make sense: an app export may get one service back faster, but it does not automatically rebuild the host, its network, or every external file the service uses.

## Start with one service

The project's [Docker example](https://github.com/rsaturns/backuparr) uses a persistent `/config/backuparr` mount and publishes HTTPS on port 8991. With Docker Engine and Compose available, a small initial deployment can bind the UI to the host's loopback interface:

```yaml
services:
  backuparr:
    image: rsaturns/backuparr:3.0.1
    restart: unless-stopped
    environment:
      TZ: America/Los_Angeles
      PUID: 1000
      PGID: 1000
    ports:
      - "127.0.0.1:8991:8991"
    volumes:
      - ./backuparr-config:/config/backuparr
```

Save this as `compose.yaml` in a dedicated directory, adjust the timezone and UID/GID for your host, and make sure the directory is writable by that user. Run `docker compose up -d`, then open `https://127.0.0.1:8991` on the Docker host. The service uses a self-signed certificate, so the browser will warn until you establish trust. On a remote host, an SSH tunnel can carry that loopback port to your workstation. The pinned image gives you control over updates; check the project's release notes before changing the tag.

Create the admin account and save the encryption key somewhere protected and separate from the server. Enable one app, enter its reachable URL and required credentials, and use **Test connection**. Containers on a shared Compose network can use service names; a separate Compose project needs network access configured explicitly. Enable a destination, set retention and a schedule, save, then run that one backup from **Run & Status**. The History view should show the result. Consult the app-specific documentation for permissions and any extra mounts before adding more services.

## Treat restore as the real test

The [restore guide](https://docs.backuparr.com/restoring/) says Backuparr checks the installed application version against the backup and generally refuses a mismatch. For a rebuilt server, install the matching app version, restore, then update normally. Some applications need to be stopped; others restart during recovery. Firewalls and several other platforms are restored manually using the downloaded file and instructions in the UI.

Try a restore to a disposable instance before relying on the schedule. The restore screen supports a different target, but a restore can replace data or restart services, so keep the production instance out of the exercise. Verify that the recovered application actually opens and contains the expected configuration. Keep the app version, Compose configuration, destination access and recovery instructions available when the original server is down.

Backuparr can also back up its own settings and login. Its recovery requires the saved encryption key. Store a protected copy of that key away from both the host and the backup destination; an encrypted archive without its key is not a recovery plan.

## The new trust boundary

A backup coordinator accumulates powerful credentials. Backuparr's [security documentation](https://docs.backuparr.com/security-principles/) says app credentials are encrypted in its configuration using an installation key. The [threat model](https://docs.backuparr.com/threat-model/) is explicit that someone with host root access, or both the configuration volume and key, can read the protected material. Encryption at rest does not protect a running, compromised host.

Keep the interface on a trusted network or behind a VPN, restrict access to its configuration and backup destinations, and use the least privilege each integration supports. The documentation describes `BACKUPARR_SECRETS_KEY` for keeping the key off the configuration volume; that separation helps against a copied volume, but also creates another secret to preserve for recovery. Review the project's updates and test the actual restore path for each important app instead of treating a green backup notification as proof of recoverability.
