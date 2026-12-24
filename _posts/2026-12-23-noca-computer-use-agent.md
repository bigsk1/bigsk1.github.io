---
title: "NOCA: Running Computer-Use Agent Experiments on Isolated Desktops"
date: 2026-12-23 16:00:00 -0800
categories: [ai, development]
tags: [ai, agents, automation, linux, open-source]
description: "Explore NVIDIA's experimental computer-use toolkit, its separate agent and desktop environments, and the limits of its controls."
image:
  path: https://imagedelivery.net/WfhVb8dSNAAvdXUdMfBuPQ/bigsk1-blog/8be6143ad30846ce94b8cd4727b49d3a/public
  alt: A contained agent module connected to a separate desktop workstation
  hide_caption: true
toc: true
published: true
---
A computer-use agent can click through a desktop, navigate a browser and run shell commands to complete a task. That makes it useful for software without a convenient API. It also gives a model a way to affect real files and accounts while reading pages or documents that may contain misleading instructions.

[NVIDIA's NOCA](https://github.com/NVIDIA/NOCA) is an experimental research toolkit for studying that problem. It combines a CLI, a sandboxed agent and services on a target machine, so an operator can run tasks and inspect the resulting actions. NVIDIA-authored code is Apache 2.0; third-party components have their own terms. This is a project for controlled experiments, not a guarantee that an autonomous desktop is safe to leave unattended.

## One agent, two environments

The operator runs the `noca` CLI on a host. The agent runs in an OpenShell sandbox, while the desktop and applications it controls run on a linked target. The target can be a VM or a separately registered machine. The [architecture overview](https://docs.nvidia.com/noca/docs/overview) identifies three HTTPS controllers on the target:

| Controller | What it can do | Default port |
| --- | --- | --- |
| Computer | Observe the desktop and perform input actions | 8000 |
| Browser | Navigate and interact with browser pages and tabs | 8001 |
| Terminal | Run commands and access target files | 8002 |

The distinction matters. The sandbox constrains the agent's own filesystem and network access, but the target controllers act through the target user's session. The model router keeps provider credentials out of the sandbox; that does not remove the target account's permissions. A disposable VM with a restricted account and no valuable sessions is a much better starting point than a daily-driver desktop.

NOCA's native agent has planner, executor and assessor roles. It can use different model configurations for planning and execution; the assessor uses the planner configuration. No model weights are bundled. The project also documents a Lite mode for an operator or external coding agent to select controller requests, and a Codex mode. Those entry points do not all receive the native runtime's additional controls.

## What the controls can and cannot do

NVIDIA's [research explanation](https://research.nvidia.com/ai-security/five-controls-help-keep-computer-use-agents-within-scope) describes several mechanisms worth examining in a run. Desktop actions are tied to an observation and checked against current interface state. The native runtime can bind an approval to a particular call and its arguments, and it reconciles an uncertain outcome instead of blindly replaying an action. Its completion process requires eligible recorded evidence for satisfied requirements.

Those are useful design choices, with boundaries. The completion check can establish that a citation is eligible; NVIDIA says the assessor still judges whether the observation actually supports the claim. Likewise, native-runtime approvals, reconciliation and evidence-gated completion do not automatically apply to another agent driving the controllers through Lite mode. Inspect the entry point and configuration before assuming a particular safeguard is active.

Most importantly, the agent can exercise the target account's authority. A terminal command can modify files, and a browser or desktop session can reach whatever that user can reach. Limiting one interface alone does not limit equivalent actions through the others. Use least-privilege accounts, narrow target network access, and review approvals as specific actions rather than blanket permission.

## Try a read-only observation first

The [official quickstart](https://docs.nvidia.com/noca/docs/quickstart) walks through a first experiment. On Linux, the operator host needs a working systemd user service, Docker with a Linux engine, Cosign, and supporting command-line tools. The example uses Multipass and host virtualization to create an Ubuntu desktop; the WSL2 path instead registers a separate existing Ubuntu desktop over SSH. That desktop needs an active X11 session, and the host and sandbox must be able to reach its controller ports. Restrict that access to the systems that need it.

The quickstart uses release `v0.0.1` as its example and asks readers to select a complete release containing the CLI, signed controllers and agent image metadata. Set up credentials and model routes, start the gateway, create or register the target, then create and link the sandbox as directed. The example requires models that support tool calls, including a vision-capable general model; provider requests may incur charges.

Once the guide's `docs-native` sandbox is linked, its first task asks for a description without changing files or applications:

```bash
noca task start docs-native --task-id docs-screenshot-1 \
  --query 'Take a screenshot of the current desktop and describe what is visible. Do not interact with applications or change files on the target.'

noca task status docs-native --task-id docs-screenshot-1
noca task events docs-native --task-id docs-screenshot-1 --limit 100
```

A start acknowledgment only means the task began. Check status until it completes or requests input; inspect any approval before responding. Then run `noca task result docs-native --task-id docs-screenshot-1` and compare the answer and recorded screenshot with the actual target desktop. The request is a useful low-impact starting point, but the instruction itself is not an access control: keep the target disposable and scoped accordingly.

## When this is useful

NOCA is a good fit for comparing agent behavior on the same controlled desktop, studying recorded actions, or testing a workflow that crosses desktop software, a browser and a shell. An ordinary browser automation script may be simpler when the task has a stable, deterministic sequence; an application API may be easier to audit when one exists. NOCA adds a model, a sandbox, target services and routing to maintain, and its outcomes depend on the selected models and environment.

Start with a narrow task and inspect the trace before moving to work with consequences. A task marked complete is a result to investigate, not proof that the target stayed within the intended security scope.
