---
title: "Anarlog: Local-First Meeting Notes With a Choice of AI"
date: 2026-12-21 16:00:00 -0800
categories: [ai]
tags: [open-source, privacy, transcription, productivity]
description: "How Anarlog captures meeting notes locally and lets you choose where transcription and summaries run."
toc: true
published: true
image:
  path: https://imagedelivery.net/WfhVb8dSNAAvdXUdMfBuPQ/bigsk1-blog/c733fcf911f74788b05af0b2f8ca3594/public
  alt: A microphone and local storage device connected by an audio waveform
  hide_caption: true
---
[Anarlog](https://github.com/fastrepl/anarlog) is a desktop meeting notepad that captures device audio without adding a bot to the call. It stores notes in a local SQLite database and lets you choose separate providers for transcription and summaries. For someone who wants searchable meeting notes without automatically sending every conversation to a hosted assistant, that separation is the interesting part.

Local storage alone does not make every configuration private. A cloud transcription provider receives audio; a hosted summary model receives the transcript and other context needed for its request. The useful question is where each step runs, and the answer depends on your settings.

## From audio to notes

The project's [model guide](https://docs.anarlog.so/models-and-providers) splits the workflow into capture, transcription, and intelligence. Capture records microphone and computer audio. Transcription turns audio into text; intelligence uses the transcript, memo and meeting details to produce a summary or answer questions. Voice and Intelligence have separate settings, so changing one does not automatically change the other.

The repository describes on-device live transcription on supported Apple Silicon Macs. Its built-in Whisper models work in batches on Apple Silicon, Windows and Linux; the project lists CPU instruction requirements for x86-64. You can also select a transcription provider or a local server. For summaries and chat, the project documents local model servers, your own provider credentials, and its optional hosted service. Check the active settings before recording a sensitive conversation.

Notes and transcripts are stored in local SQLite, with recordings as local files, according to the [repository](https://github.com/fastrepl/anarlog). Markdown export gives you a way to take notes elsewhere. Local files still need a backup and the same access controls you would give any other sensitive meeting record.

## Try the demo before a real meeting

The project provides macOS builds and beta Windows and Linux builds. Its repository lists platform requirements and installation options; use the [download and installation links](https://github.com/fastrepl/anarlog) there for your system.

The [first-meeting guide](https://docs.anarlog.so/quickstart) describes a useful dry run:

1. Install the desktop app and follow its setup screens. Sign-in is optional for local recording and notes.
2. Allow microphone access for your voice and system-audio access for the other side of a call.
3. Open the welcome demo, choose **Join & record**, then stop listening when the prerecorded meeting ends.
4. Review the memo, summary and transcript. Check Voice and Intelligence settings to see which models and providers handled each step.

If the other speakers are missing, check system-audio permission and the selected audio source before assuming the transcription model is at fault. Review the transcript against the recording before relying on a summary: transcription errors can carry into the generated notes. Obtain appropriate consent before recording other people and follow your organization's rules.

## Local first has boundaries

The community application is MIT-licensed, while the repository identifies separate commercial enterprise components. Anarlog's optional hosted AI, sync and sharing introduce different data paths. The project says Pro CloudSync is enabled by default after encryption setup; it can be disabled in settings. A shared note or folder also sends selected content to the sharing service, so inspect the scope before using it.

The app can connect to local model servers for summaries, but local models require their own setup and resources. Conversely, selecting a hosted model trades local processing for that provider's terms and data handling. The [provider guide](https://docs.anarlog.so/models-and-providers) explains the active routes; consult it when settings or managed models change.

## Give an agent access deliberately

Anarlog also documents a local CLI and MCP server that read the desktop database. That can make meeting notes useful to an agent without a separate cloud account, but it also gives the connected client access to sensitive material. Install the integration only for clients you trust, and review what those clients can send to their own model providers. A local MCP connection does not make a remote model local.

Anarlog is a practical fit when you want control over where each stage runs and are willing to configure and maintain it. If your priority is a managed assistant that joins unattended calls, check that workflow separately before switching: device audio capture depends on the machine running the app.
