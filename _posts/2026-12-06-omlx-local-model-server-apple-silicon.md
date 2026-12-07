---
title: Run Local Models on Apple Silicon With oMLX
date: 2026-12-06 16:00:00 -0800
categories: [ai]
tags: [local ai, apple silicon, open source, llm]
description: Serve local models on an Apple Silicon Mac with oMLX, and understand its caching and deployment tradeoffs.
toc: true
published: true
image:
  path: https://imagedelivery.net/WfhVb8dSNAAvdXUdMfBuPQ/bigsk1-blog/49376e48a6574194bd574c6568f6471d/public
  alt: A compact computer routing model requests between memory and solid-state storage
  hide_caption: true
---
A local model is more useful when more than one tool can reach it. [oMLX](https://github.com/jundot/omlx/blob/main/README.md) turns an Apple Silicon Mac into a model server with an OpenAI-compatible API, a browser dashboard, and a menu bar app. It can manage several models and keep reusable prompt state in memory or on the SSD. That makes it interesting for a developer switching between a chat client, an embedding model, and a coding tool on the same machine.

This is a look at an existing Apache-2.0 project, not a new launch. Its [0.8.5 release](https://github.com/jundot/omlx/releases/tag/v0.8.5), published December 4, adds Qwen4 support and an experimental Transformers engine. The project targets Apple Silicon and macOS 15 or later; it is not a general Linux server for a homelab rack.

## What the server manages

Point oMLX at a directory of models and it discovers model subdirectories. The documented server supports language and vision-language models, embeddings, and rerankers. Clients can use the `/v1` API, while the dashboard at `/admin` handles model settings and downloads. The project also documents integrations for coding agents. API compatibility helps connect existing clients, but it does not make every model equally capable at tool calling or every client compatible with every endpoint.

The useful distinction is how the server handles scarce memory. The documentation describes automatic eviction of least-recently-used models when memory runs low, manual loading and unloading, model pinning, and per-model idle timeouts. Pinning a favorite avoids waiting for it to reload, but leaves less room for other models and their context. Model weights, context length, concurrent requests, and the rest of macOS all compete for the same finite memory.

## Why cache goes to disk

A language model builds key/value (KV) state as it processes a prompt. When a later request shares the same prefix, reusing that state can avoid processing the shared portion again. oMLX documents a hot tier in RAM and a cold tier on SSD: when the hot cache fills, blocks can move to disk and be restored for a matching prefix, including after a server restart. It also describes prefix sharing and copy-on-write for its block-based cache.

That is useful for repeated long instructions or a coding conversation with a substantial shared prefix. A different prefix will not get the same reuse, and reading from SSD has its own latency and storage cost. Cache is also data derived from prompts: consider the sensitivity of what is sent to the server when choosing disk protection, retention, and access controls.

## Start with the Mac app

The project's [installation and quickstart instructions](https://github.com/jundot/omlx/blob/main/README.md#install) provide a DMG and a Homebrew route. For a first look:

1. On an Apple Silicon Mac running macOS 15 or later, download the appropriate DMG from the [release page](https://github.com/jundot/omlx/releases/tag/v0.8.5) and drag the app to Applications.
2. Launch oMLX. Its welcome screen walks through choosing a model directory, starting the server, and downloading a first model. Choose a compatible model that fits the Mac's memory and available storage; model downloads can be large.
3. Open `http://localhost:8000/admin/chat` for the documented chat UI, or point a compatible client at `http://localhost:8000/v1`. Check the model list and use the actual model ID returned by the server in your client.

The app bundles precompiled native kernels. The README says some model families use slower fallback paths without those kernels; a source build with them requires full Xcode and the Metal toolchain. That distinction matters if you later switch installation methods. Keep the initial service local while getting it working, and review authentication and network settings before exposing an inference API to other machines.

For a foreground server with an existing model directory, the documented CLI is:

```bash
omlx serve --model-dir ~/models
```

The macOS app installs a CLI shim under `~/.omlx/bin`; ensure it is on your shell's path before invoking it. Use a separate foreground server only when the app-managed server is stopped or configured to avoid a port conflict. If a model is missing from the list, check the selected model directory, its subdirectory layout, and compatibility with the chosen engine.

## What changed in 0.8.5

The release notes say 0.8.5 supports Qwen4 mixture-of-experts models and adds an experimental Transformers engine using PyTorch for supported models without an MLX port. The latter typically loads official-format weights such as BF16 rather than MLX-quantized checkpoints, so disk and memory requirements can be very different. The release calls for enabling it in Settings and choosing it per model. Treat the maintainer's performance figures as workload-specific measurements, not a promise for a different Mac or model.

There are upgrade details worth reading before clicking update. The release notes say embeddings for LaBSE and EmbeddingGemma changed and existing stored vectors should be re-embedded. They also document a manual DMG installation workaround for certain 0.8.5 release candidates on macOS 26. If a retrieval system depends on an existing vector index, plan the re-embedding before changing its serving version.

## Where it fits

Compared with a single command-line model runner, oMLX puts model lifecycle, a dashboard, and a shared API in one Mac-focused service. That is convenient when several local clients need the same machine. The tradeoff is an additional server and its storage, updates, and access settings to operate. Start with one small model, check that the client can reach it, and add larger models or concurrent workloads only after watching memory and disk use. Local execution reduces the need to send inference requests to a hosted model service; model downloads and any external tools connected to a client still have their own data paths.
