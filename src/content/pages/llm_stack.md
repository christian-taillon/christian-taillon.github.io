---
layout: page
title: Local LLM Stack Guide
description: "Run Open WebUI, Ollama, private web search, and speech on your own hardware with Podman."
permalink: /llm_stack
---

A private AI setup on your own machine: **Ollama** runs the models, **Open WebUI** is the interface, **SearXNG** adds web search, and a speech server adds a voice.

**Jump to:** [Quick start](#quick-start) · [Run it as a service](#run-it-as-a-service) · [Web search](#add-web-search) · [Speech](#add-speech) · [Security](#security) · [Fix problems](#fix-problems)

## Quick start

Already running Ollama on this machine? This is all you need:

```bash
docker run -d --name open-webui --restart always \
  -p 127.0.0.1:3000:8080 \
  --add-host=host.docker.internal:host-gateway \
  -v open-webui:/app/backend/data \
  ghcr.io/open-webui/open-webui:main
```

Open `http://localhost:3000`. The first account you create is the admin.

**No models listed?** Ollama listens only on `127.0.0.1` by default, so a container can't reach it. Set `OLLAMA_HOST` for the Ollama service ([how to](https://docs.ollama.com/faq)), and block port 11434 from the rest of your network.

| Need | Change |
| :--- | :--- |
| Ollama included | Use the `:ollama` image, and add `-v ollama:/root/.ollama` |
| NVIDIA GPU with Docker | Use the `:cuda` or `:ollama` image, and add `--gpus all` |
| Ollama on another server | Add `-e OLLAMA_BASE_URL=http://server:11434` |
| A cloud provider | Add its key in the admin settings, not on the command line |

## Run it as a service

With Podman, a **Quadlet** file turns a container into a systemd service. No root needed.

Create `~/.config/containers/systemd/open-webui.container`:

```ini
[Unit]
Description=Open WebUI

[Container]
Image=ghcr.io/open-webui/open-webui:main
ContainerName=open-webui
PublishPort=127.0.0.1:3000:8080
Volume=open-webui:/app/backend/data
Environment=OLLAMA_BASE_URL=http://host.containers.internal:11434

[Service]
Restart=always

[Install]
WantedBy=default.target
```

Start it, and keep it running after you log out:

```bash
systemctl --user daemon-reload
systemctl --user start open-webui
loginctl enable-linger $USER
```

There's no `systemctl enable` step. Podman reads the `[Install]` section for you.

**GPU:** use the `:cuda` image and add `AddDevice=nvidia.com/gpu=all`. The [CDI guide](/cdi) covers the setup.

## Add web search

**1.** Create `~/searxng/settings.yml`. Open WebUI needs the `json` format:

```yaml
use_default_settings: true
server:
  secret_key: "replace-me"   # openssl rand -hex 32
search:
  formats:
    - html
    - json
```

**2.** Create `~/.config/containers/systemd/searxng.container`:

```ini
[Unit]
Description=SearXNG

[Container]
Image=docker.io/searxng/searxng:latest
ContainerName=searxng
PublishPort=127.0.0.1:8081:8080
Volume=%h/searxng:/etc/searxng:Z

[Service]
Restart=always

[Install]
WantedBy=default.target
```

**3.** Let the two containers talk. Create an empty network file, `~/.config/containers/systemd/ai.network`, containing only `[Network]`. Add `Network=ai.network` to the `[Container]` section of both services, then reload and restart them.

**4.** In Open WebUI, go to the admin **Settings > Web Search**. Turn it on, choose `searxng`, and set the query URL to `http://searxng:8080/search`.

## Add speech

This guide used to cover OpenedAI Speech, which is [no longer updated](https://github.com/matatonic/openedai-speech). Its author points to these instead. Both offer an OpenAI-compatible API:

| Project | Good for |
| :--- | :--- |
| [Kokoro-FastAPI](https://github.com/remsky/Kokoro-FastAPI) | Text to speech, on a CPU or GPU |
| [Speaches](https://speaches.ai/) | Speech to text and text to speech |

```bash
podman run -d --name kokoro -p 127.0.0.1:8880:8880 \
  ghcr.io/remsky/kokoro-fastapi-cpu:latest
```

Then set the audio engine to OpenAI in Open WebUI's admin audio settings, and point it at the server's `/v1` address.

## Security

- **Keep ports local.** The examples publish on `127.0.0.1` only. For remote access, use a VPN or a reverse proxy with sign-in.
- **Avoid `--network=host`.** It removes the container's network isolation.
- **Functions and tools run Python on your server.** Read them before you install them.
- **Rootless isn't bulletproof.** A mounted folder, a GPU, or an API key is still exposed to the container.
- **Check the model file too.** See [LLM Model Format Security](/llm_security).

## Fix problems

| Problem | Try |
| :--- | :--- |
| Service won't start | `journalctl --user -u open-webui` |
| Quadlet file ignored | `/usr/lib/systemd/system-generators/podman-system-generator --user --dryrun` |
| No models listed | Check `OLLAMA_HOST`, as in the [quick start](#quick-start) |
| Search returns `403` | Add `json` to SearXNG's `formats` |
| GPU not found | `nvidia-ctk cdi list` |

## Reference

- [Open WebUI documentation](https://docs.openwebui.com/)
- [Podman Quadlet](https://docs.podman.io/en/latest/markdown/podman-systemd.unit.5.html)
