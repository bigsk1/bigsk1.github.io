---
title: "Token Speed: Feel Local LLM Performance Before You Choose Hardware"
date: 2026-12-10 16:00:00 -0800
categories: [ai]
tags: [local-llm, inference, benchmarks, open-source]
description: "Compare simulated token rates and first-token delays before setting a target for local inference."
toc: true
published: true
image:
  path: https://imagedelivery.net/WfhVb8dSNAAvdXUdMfBuPQ/bigsk1-blog/509f568946c04831bc053ef026660ead/public
  alt: Two streams of illuminated tokens moving at different speeds
  hide_caption: true
---
A hardware review says a model generates 15 tokens per second. Is that fast enough to read comfortably, or will you be waiting for every answer? [Token Speed](https://github.com/bigsk1/token-speed) turns that number into a stream of text you can watch. It can put up to three rates side by side and add a separate wait before the first token.

Token Speed makes those numbers easier to picture when comparing local inference options. It is a simulator: it plays back existing text at rates you choose. It does **not** run a language model or benchmark your hardware. Its displayed measurements describe the playback, not the speed your computer would achieve.

## Try two speeds against the same answer

Download the appropriate package from the [v0.2.0 release](https://github.com/bigsk1/token-speed/releases/tag/v0.2.0). There are Windows installers, macOS builds for Apple silicon and Intel, and Linux AppImage, deb and rpm packages. The builds are unsigned, so Windows and macOS can warn before opening them; review the repository and release before deciding whether to run an unsigned download.

1. Choose **Chat answer**, **Code**, or **Your text**. A representative answer or code snippet makes the comparison more meaningful than a generic speed number.
2. Set the first lane to 15 tokens per second. Select **Compare another speed** and set the second to 50. These are illustrative inputs, not hardware benchmark results.
3. Leave the first-token wait equal in both lanes, press **Run**, and watch the same kind of output arrive at each rate. Adjust either rate while it streams.
4. Try a longer reply. Decide whether you read as it arrives or usually wait for the entire answer, then narrow the rates until you find a pace you would accept.

The app accepts rates from 1 to 3,000 tokens per second. It also has short, medium, long and endless playback, token coloring, and a background mode. The rate is a controlled approximation: the project's tokenizer divides text into pieces resembling tokens but does not use a particular model's vocabulary. Its words-per-second estimates assume 0.75 words per token, so they are a rough reading aid rather than a conversion for every language or model.

## The first token is a different wait

A fast stream can still feel slow if it takes a long time to start. **Time to first token** (TTFT) is the interval from submitting a request until the first output token arrives. As [NVIDIA's inference metrics guide](https://docs.nvidia.com/nim/benchmarking/llm/metrics) explains, that interval can include queuing, prompt processing and network latency. Longer prompts and a busy server can change it.

In each Token Speed lane, enter a value in **Wait before the first token**. Compare a one-second wait with a five-second wait at the same 50 tokens per second. Then keep the wait fixed and change the generation rate. This separates two experiences that a single throughput figure can hide: waiting for a reply to start and watching it finish.

For a rough illustration, 500 output tokens at 50 tokens per second take about 10 seconds of generation; at 15, they take about 33 seconds. Add a five-second starting wait and the totals are roughly 15 and 38 seconds. Real streams can arrive unevenly, and counting conventions and display timing vary. The simulator's fixed delay is a choice you enter, not a prediction of how long a prompt will take on a machine.

## Use presets as leads, not promises

**Use a published benchmark** opens the app's hardware and model presets. Each entry identifies the model and test conditions and links to its source. The project's preset collection was gathered on December 8, 2026. Follow the link and check the workload before comparing two entries: model, quantization, context length, runtime, drivers and hardware all matter. A rate for a small quantized model is not a reliable estimate for a larger model on the same GPU.

Some hosted reasoning-model presets average over the whole request, including thinking time. The project's README cautions that visible output can then stream faster than that average after a longer wait. Do not treat such a number as a directly comparable steady decode rate without checking the source's definition. Likewise, aggregate server throughput across concurrent requests is different from the speed one person sees in a single stream.

## Turn the simulation into a local target

Use the slowest comfortable playback rate and an acceptable first-token wait as **starting targets**, not universal thresholds. A chat user may read incrementally; a coding agent that needs a complete response before running a tool may care more about total completion time. Model quality, memory capacity, power use and cost still matter alongside speed.

Next, measure the actual model and quantization on the intended machine with representative prompt and output lengths. Record TTFT, output rate and end-to-end time, and repeat with the concurrency you expect. Check how the benchmark defines its rates before comparing them: [NVIDIA notes](https://docs.nvidia.com/nim/benchmarking/llm/metrics) that implementations vary. If the measured result misses your target, try a smaller model or different quantization and reassess the quality tradeoff. The simulator helps decide what to aim for; the real workload tells you whether the setup reaches it.
