---
title: 'Horizon: Build a News Briefing Around Your Own Sources'
date: 2026-12-30 16:00:00 -0800
categories: [technology]
tags: [open-source, selfhosting, ai, news]
description: 'Use Horizon to collect feeds, rank stories with configurable profiles, and produce a daily briefing.'
toc: true
published: true
image:
  path: https://imagedelivery.net/WfhVb8dSNAAvdXUdMfBuPQ/bigsk1-blog/ad9d938e6a1941a68ea12f4720519028/public
  alt: Several information streams converge into a filtered briefing
  hide_caption: true
---
Keeping up with a handful of technical feeds can turn into a daily tour of tabs. [Horizon](https://github.com/Thysrael/Horizon) collects items from sources you choose, uses an AI model to score and organize them, and writes a briefing you can read as Markdown or deliver elsewhere. Its most useful idea is that an engineering article and a news report need different treatment: a profile can ask for the problem and solution in one, and the event and context in the other.

Horizon is an MIT-licensed Python project, not a news source in its own right. Its [v2.1.0 release](https://github.com/Thysrael/Horizon/releases/tag/v2.1.0), published December 28, adds Bluesky and GitHub Trending sources among other changes. The project is worth exploring if you want to choose the inputs and editorial rules behind a digest, with the usual caveat that a model-generated briefing needs checking against the original material.

## From feeds to a briefing

Horizon supports RSS and Atom feeds, Hacker News, Reddit, public Telegram channels, GitHub activity and releases, and other sources. The exact options differ: for example, the project documents public Bluesky feeds and keyword searches without a login, while X collection has different requirements. Check the [repository's source table](https://github.com/Thysrael/Horizon) before planning around a particular feed.

Each item is routed to a processing profile, scored, filtered and deduplicated. Optional limits can keep one category from taking over the digest. The resulting Markdown is saved under `data/summaries/`; delivery options include email, webhooks and a GitHub Pages site. Publishing a digest is a separate choice from generating it locally.

That pipeline is different from an ordinary RSS reader. A reader generally shows the feeds and leaves the sorting to you; Horizon spends model calls to rank and enrich items first. That can save reading time, but it can also discard a story you wanted or give a confident summary of a weak source. Keep original links in reach and treat the score as a configurable filter, not a measure of truth.

## Start with a small set of sources

The [documented CLI setup](https://github.com/Thysrael/Horizon) requires Python 3.11.5 or newer and recommends `uv`. Review the repository and its dependencies before running a third-party project. Then clone it and install its environment:

```bash
git clone https://github.com/Thysrael/Horizon.git
cd Horizon
uv sync
uv run horizon-wizard
```

The wizard writes `data/config.json` and asks about interests and model configuration. Choose a supported provider and follow its credential instructions; model use may incur charges depending on the provider. Start with a few sources you already trust so you can compare the digest against their original feeds. Avoid putting credentials into a public repository or publishing private feed URLs and generated content by accident.

Run a single collection with:

```bash
uv run horizon --hours 24
```

The documented default window is 24 hours, and the generated files go into `data/summaries/`. Read the output alongside the source material. If an expected item is missing, check the collection window, source configuration and profile threshold before assuming it was never fetched. A broader collection window or a lower threshold can increase noise and model usage as well as recall.

## Give different material different rules

A [processing profile](https://github.com/Thysrael/Horizon/blob/main/docs/profiles.md) defines routing, a scoring rubric and the structure of the generated output. Horizon includes `tech-news` for developments and `tech-blog` for engineering deep dives. You can pin a feed to one profile, supply a list of candidates for model routing, or let the model choose from the available profiles.

For example, the profile documentation shows an RSS source assigned to `tech-blog`, with `trafilatura` extraction to fetch article text. If extraction fails, Horizon falls back to the feed excerpt. That distinction matters: an excellent article may look thin when the model sees only its short feed description.

A custom profile lives in a directory containing `profile.json`, `match.md`, `analysis.md` and `enrichment.md`. Copy an existing profile, give it a unique ID, then edit the matching rules, scoring criteria and requested output. Keep runtime preferences such as sources, thresholds and delivery settings in `data/config.json`. Start with a built-in profile and change one rule at a time; compare both kept and missing stories before tightening the score threshold.

The documentation also distinguishes two optional enrichment tools: `history_search` searches previous Horizon digests, while `web_search` finds external results. Tool use depends on the profile's block configuration. The project checks citation identifiers against results, but says that check does not establish the truth of the generated prose. Follow the cited links when a claim matters.

## Operate it like a small publishing pipeline

The project also documents a Docker Compose route. Its [Compose file](https://github.com/Thysrael/Horizon/blob/main/docker-compose.yml) mounts `data` for state and `.env` read-only for configuration; it runs a one-shot command rather than exposing a web service. The README notes that native Linux users may need to build the image with the host owner's UID and GID so the container can read private configuration and write the data directory. Consult the current instructions before deploying or scheduling it.

Back up the configuration and generated summaries if they matter to you, and protect the credentials and source lists with normal file permissions. Review what a selected model provider receives: self-hosting the pipeline does not by itself make a remote model call local. Public Pages or webhook delivery can also send generated content beyond the machine.

A useful first trial is a private daily digest of a few trusted engineering feeds. Tune the profile after comparing its selections with the feeds, and only add delivery or automation once the output is worth receiving. The original article remains the place to verify a version number, security claim or consequential detail.
