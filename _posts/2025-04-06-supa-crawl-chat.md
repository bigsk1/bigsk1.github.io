---
layout: post
title: "Supa-Crawl-Chat: Crawl, Search, and Chat with Your Own Sources"
date: 2025-04-06 20:04:01 -500
description: Run a web crawler, searchable document store, and source-linked chat with the current Docker Compose stack.
categories: [ai, docker]
tags: [crawl4ai, docker, search, selfhosting, supabase]
toc: true
published: true
image:
  path: https://imagedelivery.net/WfhVb8dSNAAvdXUdMfBuPQ/bigsk1-blog/5def5fea2bed449181d87e8e644f0f78/public
  alt: Web pages flow through a server into a searchable archive and sourced answer
  hide_caption: true
---

[Supa-Crawl-Chat](https://github.com/bigsk1/supa-crawl-chat) turns crawled websites into a searchable collection you can question through a chat interface. Crawl4AI fetches the pages; PostgreSQL with pgvector stores the content and embeddings; the application combines retrieval with an LLM response and links back to the source pages. It is useful for building a working reference from documentation you are allowed to crawl.

## Start with Docker

You need Docker with **Compose v2.20 or newer**, and credentials for the providers you choose. The default configuration uses OpenAI for both chat and embeddings. From a fresh clone, follow the project's [Docker quick start](https://github.com/bigsk1/supa-crawl-chat#quick-start-docker):

```bash
git clone https://github.com/bigsk1/supa-crawl-chat.git
cd supa-crawl-chat
cp .env.example .env
# Edit .env and set OPENAI_API_KEY before starting.
docker compose up -d --build
```

Open `http://localhost:3001` for the UI or `http://localhost:8001/docs` for the API documentation. The root `compose.yaml` starts the API and UI alongside the default `pgvector` and `crawl4ai` profiles. The database schema is initialized on startup. Check the containers and logs if a service is still starting:

```bash
docker compose ps
docker compose logs --tail=100 api crawl4ai
```

The example configuration contains development credentials. Before exposing the stack, change the database password and matching `DATABASE_URL`, replace the crawler token, configure authentication, and restrict network access. The [Compose file](https://github.com/bigsk1/supa-crawl-chat/blob/main/compose.yaml) publishes the UI, API, database and crawler ports on the host by default; `localhost` URLs are convenient access addresses, not proof that those ports are limited to loopback. Review firewall and binding rules for your host. Keep `.env` and provider keys private.

## From a site to an answer

1. In the UI, submit a website or sitemap to crawl. Start with a small collection you have permission to fetch; check the resulting pages before expanding the scope.
2. The application stores the extracted content and embeddings in PostgreSQL. Search the collection to find relevant passages, and inspect the matching pages when you need context.
3. Ask a question in chat. The application retrieves relevant material and streams a response with numbered source cards. Follow those links and verify the answer against the pages: retrieval can miss context, and a model can still make mistakes.

The project's [README](https://github.com/bigsk1/supa-crawl-chat) describes both vector and full-text search. Hybrid search combines their rankings with reciprocal rank fusion: semantic similarity can find related wording, while keyword search can help with exact terms. This is useful for documentation containing both concepts and precise identifiers; the returned sources still deserve review.

## Choose the services and models

The defaults are a local pgvector database and a bundled Crawl4AI service. `COMPOSE_PROFILES` in `.env` selects optional services. You can instead point `DATABASE_URL` and `CRAWL4AI_BASE_URL` at compatible external services and omit their local profiles. The repository also documents optional Supabase Studio, MCP and Streamlit explorer profiles. Check the [profile table and configuration examples](https://github.com/bigsk1/supa-crawl-chat#choosing-services-with-profiles) before changing them.

Chat and embeddings are configured separately. The project supports several chat providers, including OpenAI, Anthropic, Ollama, OpenRouter and OpenAI-compatible servers. Anthropic does not supply embeddings through this integration, so an Anthropic chat configuration also needs a supported embedding provider. Set the embedding model and dimensions deliberately before the first crawl; the configured dimensions must match the database vector column. Provider calls and hosted services may incur their own costs.

## What changed from the original setup

The [December 2026 overhaul](https://github.com/bigsk1/supa-crawl-chat/pull/50) replaced the earlier collection of Docker Compose files with the root `compose.yaml` and optional profiles. It also introduced versioned database migrations, hybrid search, streaming chat with sources, and a shared provider layer. Existing installations should read the pull request and current configuration before migrating, back up their data, and check their environment settings; a fresh-clone command is not a migration plan.

For troubleshooting, start with `docker compose ps` and the relevant service logs. A missing provider key, an unreachable database or crawler, or a port already in use can prevent the workflow from starting. The repository's configuration and API documentation are the reference for current settings and endpoints.
