---
title: "CyberChef: A Local Workbench for Decoding and Inspecting Data"
date: 2026-12-13 16:00:00 -0800
categories: [technology, security]
tags: [cyberchef, data analysis, open source, selfhosting]
description: "Build repeatable browser-based recipes for decoding, transforming, and inspecting data with CyberChef."
toc: true
published: true
image:
  path: https://imagedelivery.net/WfhVb8dSNAAvdXUdMfBuPQ/bigsk1-blog/d9ce322ab23b45e6a4b7a403a9b46eda/public
  alt: Data passes through a series of modular processing blocks
  hide_caption: true
---
An encoded string in a log, a certificate that needs inspecting, or a compressed blob in a capture can send you hunting for several small utilities. [CyberChef](https://github.com/gchq/CyberChef) puts those transformations into a browser workbench: feed in data, arrange operations in a recipe, and inspect the result at each step. It is useful for incident responders and developers who need to explore an unfamiliar value before deciding what to automate.

CyberChef is an established GCHQ project, not a new launch. Its [latest release, 11.7.0](https://github.com/gchq/CyberChef/releases/tag/v11.7.0), arrived on December 7, 2026; the [changelog](https://github.com/gchq/CyberChef/blob/master/CHANGELOG.md) lists dependency updates and maintenance for that release. The project is Apache 2.0 licensed. Its appeal is the recipe model, not a claim that every operation is new.

## Start with a small recipe

Open the [official CyberChef site](https://gchq.github.io/CyberChef/) or use a local copy described below. The [project documentation](https://github.com/gchq/CyberChef/blob/master/README.md) describes four areas: operations on the left, the recipe in the middle, and input and output on the right.

1. Paste `SGVsbG8sIHdvcmxkIQ==` into Input.
2. Search for **From Base64** and drag it into the recipe.
3. With Auto Bake enabled, Output should read `Hello, world!`.
4. Add another operation after it to transform that result; operation order matters. Use a breakpoint to pause before an operation and step through a longer recipe.

This example is harmless, but the same process helps with a real log value: decode one layer, examine the output, then decide whether a second operation makes sense. CyberChef's automatic detection can suggest possible encodings, but a plausible result is a lead, not proof of the original format. Base64 is an encoding, not encryption; decoding it needs no secret key.

The README also links an example that converts a hexdump and then decompresses it with **Gunzip**. That is a useful pattern for investigating a captured payload: each operation consumes the preceding result. If a step fails, check the expected input format and inspect the preceding output before adding more operations. Disable Auto Bake for large inputs or expensive recipes, then run them deliberately.

## Run it on your own machine

For a quick local service with Docker running, the project documents an official prebuilt image. This variation binds the published port to loopback, so it is available to the same machine rather than every network interface:

```bash
docker run --rm -it -p 127.0.0.1:8080:8080 ghcr.io/gchq/cyberchef:latest
```

Open `http://localhost:8080` and stop the container with Ctrl+C. The `latest` tag can change; for a reproducible deployment, select and verify an image version or digest according to your update policy. The project also provides a downloadable local copy and source-build instructions. Its current source instructions use Node.js 24; a source build is more work than running the published image but gives developers a path to modify the tool.

The Docker container serves the app; the documented transformations run in the browser. It does not need access to the files you paste into the page. Resource use depends on the browser, input, and operations. The README says large files may be supported depending on the browser, but individual operations can take a long time; start with a small representative sample.

## Keep the data and the recipe separate

The maintainers state that normal recipe processing happens client-side and that input and recipe configuration are not sent to the CyberChef web server. That is useful for sensitive analysis, but it is not a blanket security guarantee: trust the copy of the app and the browser environment, including extensions, and follow your organization's handling rules. A downloaded copy or an isolated machine may be appropriate for sensitive material.

A recipe can be saved in browser local storage. The project also supports shareable URLs containing both the recipe and input. **Do not share a recipe URL until you have removed sensitive input and checked operation parameters**; a key or sample embedded in the link can travel with it. Use synthetic data when sharing a demonstration.

CyberChef is excellent for interactive inspection and explaining a sequence to another analyst. A small script or command-line pipeline is often a better fit for scheduled processing, version-controlled tests, and large batches. Once you understand the transformation, capture the recipe and expected output alongside the script so the next person can reproduce the reasoning.
