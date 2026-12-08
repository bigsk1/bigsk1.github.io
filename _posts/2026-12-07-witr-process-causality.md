---
title: 'witr 0.4: Find What Started That Process'
date: 2026-12-07 16:00:00 -0800
categories: [technology]
tags: [linux, troubleshooting, devops, witr]
description: 'Trace a process, port, or container to its supervisor with witr, and understand the changes in version 0.4.'
toc: true
image:
  path: https://imagedelivery.net/WfhVb8dSNAAvdXUdMfBuPQ/bigsk1-blog/efed9cb75c68454e9206739b108676a7/public
  alt: A traced connection through server modules to a network port
  hide_caption: true
published: true
---
A port is occupied, but finding the PID is only the first question. Was the process started by a shell, a service manager, a container, or another supervisor that will bring it straight back after you kill it? [witr](https://github.com/pranshuparmar/witr/blob/v0.4.0/README.md) gathers that context into a report, a terminal interface, or JSON. It is a useful companion to the usual `ss`, `ps`, and `systemctl` investigation when the chain crosses several layers.

The project is an existing Apache-2.0 licensed Go tool, not a new launch. Its [0.4.0 release](https://github.com/pranshuparmar/witr/releases/tag/v0.4.0), published December 6, 2026, adds a host-wide process view, better attribution for cron and several process managers, and log-location hints. It also changes what appears in JSON, which matters if you save reports or feed them into another tool.

## Start with the occupied port

Install a package or a binary for your platform using the [project's installation instructions](https://github.com/pranshuparmar/witr/blob/v0.4.0/README.md#2-installation). The release provides Linux, macOS, Windows, and FreeBSD builds; community packages may lag. Check `witr --version` before relying on 0.4's options. Building this release from source requires Go 1.26 or later.

On a Linux host, point it at the port you are investigating:

```bash
witr --port 8080
```

The report is intended to identify the process and show its ancestry, likely source, context, and warnings. For example, a Node process may have been started by PM2, which itself runs under systemd. That relationship tells you where to look for configuration and logs before stopping anything. In 0.4, the source section can also point to an appropriate log command, such as `journalctl` for a systemd unit or a container runtime's logs command.

If you already have a PID, narrow the view to its ancestry and children:

```bash
witr --pid 1234 --tree
```

Replace `1234` with the actual PID. For a named container, use `witr --container redis`; matching can include a container name, image, Compose project or service, or ID. The relevant runtime's CLI needs to be available. Running `witr` without a target in a terminal opens the interactive view.

## Look across the host

Version 0.4 adds `witr all`, which collects processes in one run. For a first pass over services accepting connections, the documented filters can keep the result manageable:

```bash
witr all --listening --summary --tree
```

This asks for listening processes in a merged tree, including connecting ancestors where needed. Other filters include `--user`, `--source`, `--since`, `--parent`, and `--warnings`. Repeated values for one filter are alternatives; different filters must all match. The result is a snapshot, so processes may exit or change while it is collected.

For automation, request JSON explicitly:

```bash
witr all --listening --json > listening-processes.json
```

Treat the file as operational data: process names, commands, host details, and other context can still be sensitive. The [release notes](https://github.com/pranshuparmar/witr/releases/tag/v0.4.0) say full JSON no longer includes environment variables by default. `--env --json` opts into environment output, which can expose credentials; use it only when needed and protect the resulting file. Check existing consumers when upgrading, because that omission is a behavior change.

## Read the result as a lead

The source attribution is best effort. If the original parent has exited and other evidence cannot explain the process, witr can report the source as unknown instead of inventing a chain. A warning is an observation to investigate, not proof of compromise: listening on all interfaces or running as root can be intentional.

Permissions also shape what the report can see. On Linux, another user's port may be visible while its process details are not. The [platform notes](https://github.com/pranshuparmar/witr/blob/v0.4.0/README.md#92-permissions-note) describe permission-denied results and restrictions in containers. Elevate only when necessary and understand that the interactive interface can act on processes; root access is more than read-only inspection.

For scripts, distinguish a single-target lookup from `witr all`: the documented exit codes include warnings, not found, permission denied, invalid input, internal error, and unknown cause. `witr all` returns zero when it ran even if individual processes have warnings; check the JSON `Errors` and `Notes` as well as the exit status. Use the report to select the next native command, then verify the service configuration or container before changing it.
