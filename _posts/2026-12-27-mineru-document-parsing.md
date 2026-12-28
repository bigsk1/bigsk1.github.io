---
title: 'MinerU: turn difficult documents into usable Markdown'
date: 2026-12-27 16:00:00 -0800
categories: [technology]
tags: [documents, ocr, selfhosting, ai]
description: 'Parse PDFs and office documents locally with MinerU, and inspect the results before putting them into a search or AI pipeline.'
toc: true
published: true
image:
  path: https://imagedelivery.net/WfhVb8dSNAAvdXUdMfBuPQ/bigsk1-blog/f02f939e117847b7aa998e443a23bbec/public
  alt: A technical document separated into structured pages and table fragments
  hide_caption: true
---
A PDF can look perfectly readable while giving a search index a jumble of columns, table cells, and figure captions. Copying its text is often enough for a simple report. For a scanned manual or a paper with dense tables, the reading order and page structure matter as much as the words.

[MinerU's repository](https://github.com/opendatalab/MinerU) describes a document parser that turns PDFs, images, and office files into Markdown and structured output. It can run locally, with a command line, browser interface, Python SDK, or HTTP service. The useful question is not whether it can make a PDF disappear into a model's context window. It is whether the extracted material remains useful when you go back to check it.

MinerU is an established project, not a new launch. Its [4.5.6 release](https://github.com/opendatalab/MinerU/releases/tag/mineru-4.5.6-released) arrived December 26 and changes how grouped visual blocks and captions are represented in intermediate coordinates. That detail matters if you build downstream tooling against the intermediate JSON; the release notes recommend upgrading the SDK, server, and WebUI together.

## Choose the work before choosing the tier

MinerU's [tier guide](https://opendatalab.github.io/MinerU/usage/tiers/) separates the parsing strategy from the runtime used to execute it:

| Tier | Intended use | What runs locally |
| --- | --- | --- |
| Flash | Fast previews and indexing | Native document or PDF text parsing, with OCR for scans and images |
| Basic | OCR, formulas, and tables | Small models without a local vision-language model |
| Standard | More complex layouts | Small models plus a vision-language model |
| Advanced | More demanding parsing | Standard's models with more inference computation |

PDFs and images support all four tiers; office and other native document formats use Flash. Start with a representative file, then compare the output against the original before committing a whole archive. A more expensive tier is not a guarantee that a table or equation is correct. Check column order, dropped footnotes, table headers, and figures that depend on nearby captions.

The base package supports CPU fallback and can use compatible accelerators. The project notes that resource needs depend on the engine, input size, and concurrency; its higher-throughput guidance starts at 16 GB system memory. CPU execution can be a useful starting point, but allow for slower processing on difficult documents. Consult the tier guide for platform and GPU details before sizing a service.

## Convert a PDF on a local machine

The following follows the project's [quick start](https://opendatalab.github.io/MinerU/quick_start/) for Linux or macOS. It needs Python 3.12 and `uv`; MinerU supports Python 3.11 through 3.14. Work in a dedicated directory and put a test file named `document.pdf` there:

```bash
uv venv --python 3.12 .venv
source .venv/bin/activate
uv pip install 'mineru==4.5.6'
mineru-kit parse document.pdf -o document.md --tier standard
```

Open `document.md` and compare it with the original. This command processes all PDF pages by default. The first model-backed run downloads approximately 2–3 GB of weights according to the quick start, so plan disk space and network access before starting. For an office file, use its native Flash path:

```bash
mineru-kit parse report.docx -o report.md --tier flash
```

For a directory, the output path must be a directory. If a conversion fails, check the installed version, available disk space, and the project's model download and runtime guidance first. A CPU fallback may explain a long wait even when the command has not failed.

## Keep the result tied to its source

Markdown is convenient for inspection and downstream text processing, but it is not a perfect facsimile. A source page remains the authority when the meaning of a number, formula, or table cell matters. Keep the original file and review a sample of results before indexing them. For a retrieval system, preserve the document identity and a way back to the relevant page instead of treating extracted text as an unquestionable answer.

The [output reference](https://opendatalab.github.io/MinerU/reference/output_files/) distinguishes command responses from saved formats. `mineru-kit parse` can produce Markdown, Middle JSON, or a ZIP; its ZIP bundles can include image assets. Do not assume every interface returns the same JSON shape. In 4.5.6, the release notes say the top-level Middle JSON bounding box can include a visual block's attached captions and footnotes, while `block.body.bbox` identifies the body for cropping. Existing consumers should check that change before upgrading.

For a browser review, install the WebUI extra and bind it to loopback:

```bash
uv pip install 'mineru[webui]==4.5.6'
mineru-kit webui --server-name 127.0.0.1 --server-port 7860
```

Open `http://127.0.0.1:7860` on the same machine. The documented interface lets you inspect recognition alongside the source and download results. Loopback keeps this example local; publishing a parsing service to other users requires separate access controls and deployment planning.

## Privacy and license boundaries

Local parsing avoids sending the document to a hosted demo, but it does not mean every component is silent on the network. The first model-backed run downloads weights. The quick start also says the optional document library's diagnostic telemetry is enabled initially; it documents `mineru telemetry status` and `mineru telemetry disable`, as well as `MINERU_TELEMETRY_DISABLED=1` before server startup. The project says document contents, filenames, and paths are excluded from that telemetry. Review its details for your environment, especially for sensitive material.

Read the [license](https://github.com/opendatalab/MinerU/blob/master/LICENSE.md) before incorporating MinerU into a service. It is based on Apache 2.0 with additional terms, including attribution for third-party online services and a separate commercial-license requirement above specified usage or revenue thresholds. Model and dependency terms may also need review. For a plain text PDF, a lightweight text extractor may be enough. MinerU earns its extra models and setup when preserving layout, tables, and source context is worth the work of checking the result.
