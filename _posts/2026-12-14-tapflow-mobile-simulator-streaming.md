---
title: Share Mobile Simulators in the Browser With tapflow
date: 2026-12-14 16:00:00 -0800
categories: [development]
tags: [mobile, testing, self-hosted, open-source]
description: Run a shared mobile QA session from a browser using a self-hosted relay and simulator host.
toc: true
published: true
image:
  path: https://imagedelivery.net/WfhVb8dSNAAvdXUdMfBuPQ/bigsk1-blog/7a132fe94c3e4679ba0740c5125ef2ec/public
  alt: A simulator host connects to browser screens across a local network
  hide_caption: true
---
A designer needs to check a mobile build, but doesn't have Xcode or an Android development environment. Sending the build over is only half the problem: someone still has to install and run it. [tapflow](https://github.com/jo-duchan/tapflow) puts a shared simulator session in a browser while the simulator itself runs on infrastructure your team controls.

The MIT-licensed project is an early-stage tool, currently in the v0.x series. Its [v0.34.0 release](https://github.com/jo-duchan/tapflow/releases) on December 9 added visible touch markers and other QA improvements. This is a look at the project and its manual testing workflow, not a claim that it replaces a physical device lab.

## One host, several roles

The [architecture](https://www.tapflow.dev/get-started/introduction) has three parts: a relay serves the dashboard and stores accounts and builds; an agent drives simulators or emulators; and a teammate uses the dashboard in a browser. The relay can run on the same Mac as the agent or separately on Linux, macOS, or in Docker. The agent connects to the relay, and the browser sends interaction through it.

That division is useful when a product manager needs to reproduce a bug on a particular build without setting up the mobile toolchain. The mobile developer still builds the app; the operator maintains the host; the reviewer gets a browser session. Compared with a hosted testing service, you keep the infrastructure and its maintenance. Compared with physical phones, you lose hardware-specific coverage: check camera, sensors, performance and other device-dependent behavior on actual hardware too.

## Start with one Mac

The project's [quick start](https://www.tapflow.dev/get-started/quick-start) uses an Apple silicon Mac, Node.js 22 or later, and a simulator or emulator build. For iOS, install Xcode and a simulator runtime; tapflow's iOS components require Apple silicon. For Android, provide an APK; on Apple silicon an APK containing native code needs an `arm64-v8a` ABI. An iOS device `.ipa` is not a simulator build: use a simulator `.app.zip`, `.tar.gz`, or `.tgz` instead.

On the Mac that will run the devices:

```bash
npm install -g tapflow
tapflow setup
tapflow doctor
```

Setup can ask for administrator credentials to install prerequisites and finish Xcode setup. It does not install Xcode itself. If Android is included, its SDK packages are installed and their licenses accepted during setup. Read the prompts and the linked setup guide before proceeding; `tapflow setup ios` and `tapflow setup android` select a single platform.

For a first session on a trusted local network, start the relay and agent together:

```bash
tapflow start
```

For an Android-only setup without Xcode, use `tapflow start --platform android`. Once ready, the documented local address is `http://localhost:4000`. Keep the process running. Open that address on the host, create the first admin account and sign in. In App Center, upload a compatible build, select **Start QA**, choose the Mac and an available device, then launch the app after installation. Click to tap, drag to swipe, and focus the device screen to type. If startup fails, run `tapflow doctor` and follow the project's troubleshooting guide.

## Give a teammate access deliberately

An admin can generate an invitation in the dashboard's Team settings. The documented invite is single-use and valid for seven days; the teammate needs an address they can actually reach. A `localhost` address refers to their own computer, not the host Mac. The quick start explains how the invitation address is chosen and how to configure a reachable domain.

The default local configuration uses plain HTTP, which sends sign-ins unencrypted. Do not expose that default to an untrusted network. `tapflow init` can configure HTTPS or a tunnel; HTTPS requires a domain you control or an existing certificate. Review the [quick start's access guidance](https://www.tapflow.dev/get-started/quick-start) and restrict access to the people who need the builds. A self-hosted relay still holds sensitive app artifacts and account data, so its host and backups need the same care as other internal services.

## Where it fits

tapflow documents manual sessions, screenshots, recordings and device controls. Its documentation labels much of its AI-agent and automation material experimental; treat those paths as separate evaluations rather than assuming manual QA guarantees carry over. Simulator capacity depends on the host and workload, so start with one session and watch the Mac before planning a larger pool.

The practical win is the handoff: a developer produces the right build once, and a teammate can inspect it without acquiring a complete mobile development setup. Keep a physical-device test in the release process for the behavior a simulator cannot establish.
