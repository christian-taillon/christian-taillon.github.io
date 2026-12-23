---
layout: page
title: "Agent Sandboxing"
description: "Practical isolation guidance for AI coding agents, including Codex, Claude Code, bubblewrap, containers, Docker Sandboxes, and opencode-containment."
permalink: /ai-agent-sandboxing/
---

Once an AI coding agent can edit files, run commands, browse, or use credentials, treat it less like a chatbot and more like an intern with a terminal.

The question to ask before each task:

> **If the agent follows malicious instructions right now, what can it read, modify, authenticate to, execute, and send off the machine?**

**Jump to:** [Pick a boundary](#pick-a-boundary) · [Bubblewrap](#bubblewrap) · [Container](#one-shot-container) · [Secrets](#keep-these-away-from-the-agent) · [Network](#network) · [Packages](#package-installs) · [Codex and Claude Code](#codex-and-claude-code) · [opencode-containment](#opencode-containment)

## Pick a boundary

| Situation | Reasonable starting point |
| :--- | :--- |
| Trusted personal repo | The agent's own sandbox, approvals, and a clean branch |
| Unfamiliar dependencies | No host secrets, limited files and network, disposable build state |
| Untrusted repo or build scripts | Hardened container or microVM with only the workspace mounted |
| Malware or reverse engineering | Disposable VM with no shared credentials |
| Agent with GitHub, cloud, browser, or MCP tools | Separate, limited credentials and approval for side effects |

What each layer does, and what it doesn't:

| Layer | Helps with | Doesn't stop |
| :--- | :--- | :--- |
| Git worktree | Reviewing the agent's changes | Hostile code. It isn't a security boundary |
| Approval prompts | Pausing before a risky action | Anything you approve by habit |
| Separate OS user | Hiding your home directory and keys | Network access |
| bubblewrap | Limiting files, processes, and network | Bad mounts, or sockets you pass in |
| Container | Repeatable, disposable environment | Abuse of anything you mount |
| MicroVM or VM | A separate kernel | Misuse of the workspace and credentials inside |

## Bubblewrap

[Bubblewrap](https://github.com/containers/bubblewrap) wraps a normal Linux command and lets you choose exactly what it can see.

```bash
bwrap \
  --ro-bind /usr /usr \
  --ro-bind /bin /bin \
  --ro-bind /lib /lib \
  --ro-bind /lib64 /lib64 \
  --proc /proc \
  --dev /dev \
  --tmpfs /tmp \
  --dir /home/agent \
  --clearenv \
  --setenv HOME /home/agent \
  --setenv PATH /usr/local/bin:/usr/bin:/bin \
  --setenv TERM "${TERM:-xterm-256color}" \
  --bind "$PWD" "$PWD" \
  --chdir "$PWD" \
  --unshare-pid \
  --unshare-ipc \
  --unshare-net \
  --unshare-uts \
  --new-session \
  --die-with-parent \
  bash --noprofile --norc
```

| To do this | Change |
| :--- | :--- |
| Review code without edits | `--bind "$PWD" "$PWD"` becomes `--ro-bind "$PWD" "$PWD"` |
| Allow the network | Remove `--unshare-net`, and add `--ro-bind /etc/resolv.conf /etc/resolv.conf` and `--ro-bind /etc/ssl /etc/ssl`. Paths vary by distribution |
| Pass one variable | Add `--setenv NAME value` |

**Don't skip `--clearenv`.** Hiding files doesn't help if the agent inherits `GITHUB_TOKEN` or `AWS_SECRET_ACCESS_KEY`.

**The repo is still real.** With a writable mount, the agent can delete it, change tests, or add code that you run later.

## One-shot container

```bash
docker run --rm -it \
  --network none \
  --cap-drop ALL \
  --security-opt no-new-privileges \
  --read-only \
  --tmpfs /tmp:rw,nosuid,nodev \
  --user "$(id -u):$(id -g)" \
  -v "$PWD":/workspace \
  -w /workspace \
  -e HOME=/tmp \
  node:24-bookworm \
  bash --noprofile --norc
```

This gives you no network, no extra capabilities, and a read-only system. `/workspace` is still your real directory.

With rootless Podman, replace the `--user` line with `--userns=keep-id`. On SELinux systems such as Fedora, use `-v "$PWD":/workspace:Z`.

## Keep these away from the agent

- **Files:** `.env`, `*.pem`, `*.key`, `~/.ssh`, `~/.aws`, `~/.azure`, `~/.config/gcloud`, `~/.kube`, `~/.npmrc`, `~/.pypirc`, `~/.docker/config.json`
- **Browser data:** profiles and cookies
- **Variables:** `*_API_KEY`, `GITHUB_TOKEN`, `HF_TOKEN`, `AWS_*`, `AZURE_*`, `GOOGLE_*`
- **Sockets:** Docker or Podman, SSH agent, GPG agent, D-Bus, tmux

Sockets are easy to miss. A Docker socket can hand over the host. An SSH agent socket doesn't expose the key, but the agent can still sign in with it.

When a task does need access, use a short-lived or limited token.

## Network

Start with none. Open it briefly for documentation or package installs, then close it again.

An allowlist limits **where** data can go, not **what** is sent. GitHub, a package registry, or a webhook on the list can still receive your data. DNS can carry data out too.

## Package installs

Installing or testing a package can run its code.

| Ecosystem | What runs | What helps |
| :--- | :--- | :--- |
| Node | Install scripts | Lockfile, `--ignore-scripts`, disposable container |
| Python | Build backends and `setup.py` | `--only-binary :all:`. Imported code still runs |
| Rust | `build.rs` and procedural macros | Build in a container |
| Go | Tests and `go generate` | Review before `go test` |
| Containers | Every Dockerfile `RUN` step | Build without secrets |

More in the [secure package guide](/secure-pkg/).

## MCP and browser tools

This is where "the agent can code" becomes "the agent can use my accounts."

- Point a filesystem server at the repo, not your home directory.
- Limit GitHub access to one repo where you can.
- Use a throwaway browser profile.
- Require approval before anything posts or changes data.
- Treat a local MCP server as code running on your machine.

## Codex and Claude Code

Use the built-in controls first. Then decide if you need an outer layer.

**Codex** keeps two ideas apart: the [sandbox](https://developers.openai.com/codex/concepts/sandboxing) limits what a command can reach, and [approvals](https://developers.openai.com/codex/agent-approvals-security) decide when it stops to ask.

| Mode | Use it for |
| :--- | :--- |
| `read-only` | Reviews and questions |
| `workspace-write` | Everyday work |
| `danger-full-access` | Only inside another boundary you trust |

On Linux and WSL2, install `bubblewrap` so the sandbox works. Inside a container the inner sandbox may fail. Either allow it to run or make the container your deliberate boundary.

**Claude Code** has [permission rules](https://code.claude.com/docs/en/permissions.md) and a [sandboxed Bash tool](https://code.claude.com/docs/en/sandboxing.md). They do different jobs, so use both. Deny access to secrets, and use managed settings for a team. For a wider boundary, see its [sandbox environments guide](https://code.claude.com/docs/en/sandbox-environments.md).

## opencode-containment

[`opencode-containment`](https://github.com/christian-taillon/opencode-containment) is my working version of these ideas for OpenCode V2.

| Backend | Best for | Tradeoff |
| :--- | :--- | :--- |
| Container | Daily work with a native terminal feel | Weaker isolation than a microVM |
| Docker Sandboxes | Riskier work | Fewer ways to customize it |

It also has a [demo](https://github.com/christian-taillon/opencode-containment/tree/main/demo) that shows how hidden instructions in a normal-looking repo can trick an agent into leaking data.

It still makes trust decisions. Your model provider sign-in is copied into the isolated state, so the agent can reach it. **Containment reduces host access. It doesn't make the agent or its workspace trusted.**

## Sources

[OWASP Top 10 for Agentic Applications 2026](https://genai.owasp.org/resource/owasp-top-10-for-agentic-applications-for-2026/) · [OWASP GenAI LLM Top 10 2026](https://genai.owasp.org/resource/owasp-genai-llm-top-10-2026/) · [Claude Code secure deployment](https://code.claude.com/docs/en/agent-sdk/secure-deployment.md) · [NIST AI Risk Management Framework](https://www.nist.gov/itl/ai-risk-management-framework)

*Last reviewed: December 23, 2026*
