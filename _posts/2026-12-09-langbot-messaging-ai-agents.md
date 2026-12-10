---
title: "LangBot: Connect AI Agents to the Chats You Already Use"
date: 2026-12-09 16:00:00 -0800
categories: [ai, selfhosting]
tags: [langbot, chatbots, telegram, docker, open-source]
description: "Run a messaging bot with LangBot, connect a model and processor, and understand the 4.12.1 upgrade."
toc: true
published: true
image:
  path: https://imagedelivery.net/WfhVb8dSNAAvdXUdMfBuPQ/bigsk1-blog/c59d8fcadc2646f087bd6136dc86459a/public
  alt: Message channels connect through a central routing module to model and workflow modules
  hide_caption: true
---
A useful bot needs more than a model prompt. It needs a way to receive a message, decide what should handle it, and send the result back to the right conversation. [LangBot](https://github.com/langbot-app/LangBot) puts those pieces behind a web interface, with adapters for services including Telegram, Discord and Slack, and connections to models, agents and workflows.

This is an established Apache-2.0 project, not a new launch. Its [December 8 release, v4.12.1](https://github.com/langbot-app/LangBot/releases/tag/v4.12.1), adds visibility into plugin activity and changes a setting during a database migration. Here is how the pieces fit together, how to try a Telegram bot, and what to check before an upgrade.

## Messages, processors and replies

A bot connects LangBot to a messaging service. An event route binds incoming activity to a processor. For a simple question-and-answer bot, a Chat processor uses a configured model; an Agent can use tools, while a plugin processor handles events through an extension. The distinction matters when debugging: a message can reach LangBot even if the processor fails or never sends a reply.

LangBot also has a visual [workflow editor](https://langbot.app/docs/en/usage/workflows/) in beta. A workflow can start on a message, command, schedule, event or webhook and run fixed steps such as a model call, condition or API request. That's useful for a predictable sequence, such as looking up information before replying. An agent with tools is a different choice: it can decide which tools to use within its instructions and permissions.

The project lists Ollama and LM Studio alongside hosted model providers, plus integrations such as Dify and n8n. Self-hosting LangBot does not make a hosted model local: check where messages, attachments and tool requests go before connecting real users. Plugins and external tools add their own permissions and dependencies.

## Start with Docker Compose

On Linux, install Git, Docker and the Compose plugin first. The [official Docker guide](https://langbot.app/docs/en/deploy/langbot/docker/) uses a writable directory and the repository's Compose configuration:

```bash
git clone https://github.com/langbot-app/LangBot
cd LangBot/docker
docker compose --profile all up -d
```

The first run pulls images. Open `http://localhost:5300` on the host, complete initialization, and configure a model. On a remote server, restrict the dashboard and runtime ports to trusted sources with a firewall; do not expose the management panel indiscriminately. Review the Compose file and image tags before deploying, and plan persistent data backups. The guide uses the current default images, so review the release and image versions before upgrading an existing installation.

## Connect a Telegram test bot

The [Telegram guide](https://langbot.app/docs/en/usage/platforms/telegram/) describes the newer adapter, `telegram-omni`, rather than the deprecated legacy adapter. A small private test is a good way to verify the whole path:

1. Create a bot with Telegram's BotFather using `/newbot`. Treat the resulting token as a secret.
2. In LangBot, configure a working model and create a Chat processor. Under Bots, select Telegram and enter the token.
3. Bind the processor to `message.received`, enable the bot and save. Save again after changing bindings.
4. Open the bot's private Telegram chat, press Start and send a message. Check both the reply and the processor run in LangBot.

The adapter uses long polling and needs outbound access to `api.telegram.org`; it does not require an inbound webhook to receive messages. Only one polling instance should use a given token. For a group, Telegram's delivery rules and LangBot's trigger rules both apply. Start in a test group and grant only the permissions the bot needs.

If there is no reply, check that the bot is enabled, its binding was saved, the private chat was started, and the trigger rules match. Then inspect the processor run and model errors separately. With an Agent, the docs say to configure a sending tool such as `event_reply`: model text alone does not prove a message was delivered. Overlapping processor subscriptions can also produce duplicate replies.

## What changed in 4.12.1

The release notes say Monitoring now records plugin webhook requests, proactive plugin messages and command replies, including request details, status codes and messages. That can help separate a platform delivery problem from a processor or plugin problem. The release also fixes `/mcp` access through domains, LAN addresses and reverse proxies, and makes a malformed plugin tool manifest affect that plugin rather than every query.

For an existing installation, the important detail is migration **0067**: the pipeline's remove-thinking switch moves into the selected Runner's configuration. The maintainers instruct operators to back up `data/` and, when used, PostgreSQL before upgrading; a downgrade requires restoring that backup. Check the Runner setting and test a known conversation after the upgrade. [Read the full release notes](https://github.com/langbot-app/LangBot/releases/tag/v4.12.1) for the other changes.

## Where it fits

LangBot is useful when the hard part is connecting a bot to several chat systems and managing the route from one place. If you already have an n8n or Dify workflow, its integrations may let you reuse that logic instead of rebuilding it. A single-purpose bot written directly against one platform's API can be smaller and easier to audit; LangBot adds a management service, storage, plugins and upgrades to operate.

Treat a workflow simulation as a structural check, not an end-to-end delivery test: the [workflow documentation](https://langbot.app/docs/en/usage/workflows/) says simulation does not call the live model, API or platform. Test with a real message and a limited account before opening the bot to a larger group. Keep model credentials, bot tokens and webhook URLs out of chat, and review plugin permissions before enabling them.
