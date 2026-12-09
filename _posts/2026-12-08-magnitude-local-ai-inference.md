---
title: "Magnitude: Run Local AI Models Across GPU, RAM, and SSD"
date: 2026-12-08 16:00:00 -0800
categories: [ai, selfhosting]
tags: [local-llm, inference, homelab]
description: "A practical look at Magnitude's tiered local inference engine, setup, and hardware tradeoffs."
toc: true
published: true
image:
  path: https://imagedelivery.net/WfhVb8dSNAAvdXUdMfBuPQ/bigsk1-blog/dc263d896313445ebf4085e2ddd06184/public
  alt: "Model components moving between an SSD, memory, and a GPU"
  hide_caption: true
---
A model that exceeds your GPU's memory does not necessarily need to stay out of reach. [Magnitude](https://github.com/magnitudedev/magnitude) is an Apache-2.0 local inference project that uses GPU memory, system RAM, and SSD storage to run supported models on a workstation. It provides a desktop app, a headless server, and an OpenAI-compatible API for connecting other tools.

The attraction for a homelab is control over where inference runs and how hardware is used. The tradeoff is that capacity and speed are different problems: moving model data from slower memory or storage can make a model fit while still leaving it too slow for a particular workflow. This is a look at an existing project, rather than a claim that it has just launched.

## Why split a model across memory tiers?

Magnitude's README describes a strategy for sparse mixture-of-experts (MoE) models. These models contain many expert networks, but use a subset for a given token. The project says it keeps shared layers and frequently used experts in GPU memory, places others in RAM, and stores the remainder on NVMe. It predicts and prefetches experts as they are needed. The exact placement depends on the machine and model. [The project's explanation](https://github.com/magnitudedev/magnitude) is useful context for choosing hardware, not a guarantee that every model will perform well.

A larger GPU cache can reduce trips to slower tiers; more RAM can keep more data off disk. SSD speed matters when the workload spills there. The maintainers say GPU memory must at least accommodate a model's active experts. Context length and concurrent requests also consume memory, so leave headroom rather than sizing solely from the model file. A dense model will not necessarily benefit from expert streaming in the same way as a sparse MoE.

The project lists Apple Silicon, NVIDIA, AMD, Intel and CPU execution on macOS, Windows and Linux. It supports GGUF models in supported families; a GGUF extension alone does not promise that every architecture or quantization will work. Check the current model catalog and license before committing to a large download.

## Start on a workstation

The [quick start](https://docs.magnitude.dev/get-started) describes a desktop workflow:

1. Install the package for your operating system and open Magnitude.
2. Let it inspect the hardware and suggest models, then choose and download one. Account for both disk space and the memory needed to run it.
3. Try a prompt in Chat after the model loads. Then open Connections, choose an agent and model, and follow the generated connection instructions from your project directory.

For an initial comparison, use a prompt representative of your work and record the model, quantization, context length, hardware, and response time. Repeat with a smaller model or context if the machine stalls. The project publishes its own performance claims, but actual speed depends on the model and hardware; those numbers should not be treated as a universal benchmark.

## Run a headless server

For a machine without the desktop app, the [CLI guide](https://docs.magnitude.dev/installation/cli-only) documents an installer for macOS and Linux. Review the script before running it; it installs under the user's home directory and does not require sudo. Open a new terminal after installation, then start the service:

```bash
magnitude serve
```

In another terminal, check it with:

```bash
magnitude status
```

The documented browser app is at `http://127.0.0.1:10100` on the same machine. Choose a model there and use Connections to configure a client. The guide also documents Docker and operating-system service definitions if the process needs to survive a logout or reboot.

Keep the first test local. For a remote client, follow the project's network-access instructions and configure a key before exposing the inference API. The documented remote base URL is `http://SERVER_IP:10100/inference/v1`; plain HTTP on a network does not encrypt traffic. Use a trusted network or a protected tunnel and restrict access. The browser app requires a separate SSH tunnel for remote access according to the guide. A local model also does not stop an agent's other tools from reading files, running commands, or contacting the network; review those permissions independently.

## Updates and operational limits

The CLI guide says `magnitude serve` checks for updates, downloads them, and installs them when no inference request is running, then restarts. That is convenient on a personal workstation but can surprise an operator who expects a fixed deployment. The guide documents disabling automatic downloads or pinning a version with `magnitude update pin`; plan updates and rollbacks around your workload.

The [0.3.20 release](https://github.com/magnitudedev/magnitude/releases/tag/%40magnitudedev/cli%400.3.20), published December 8 UTC, lists multi-device inference and per-model context settings alongside a substantial set of fixes. Those additions make multi-GPU hosts and context sizing worth investigating, but release notes are not a substitute for testing the specific devices and model you intend to serve. The pace and breadth of fixes also make a staged update sensible.

Magnitude is worth considering when a supported model nearly fits your available hardware and you want a local endpoint for an agent or application. Start with a smaller model, observe memory pressure and latency, then move up only if the quality gain justifies the extra storage traffic. A conventional engine with a model that fits entirely in GPU memory may be a simpler choice when predictable latency matters more than maximum model size.
