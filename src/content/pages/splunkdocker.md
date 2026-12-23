---
layout: page
title: "Splunk Docker"
description: "Run a standalone Splunk Enterprise lab with Docker or Podman Compose."
permalink: /splunkdocker
---

A small Compose setup for a standalone Splunk Enterprise lab on your workstation or LAN. The code is at [christian-taillon/splunk-docker](https://github.com/christian-taillon/splunk-docker).

## Quick start

Set your admin password and accept the Splunk terms in `.env`, as the README describes. Then:

```bash
docker compose up -d splunk
docker compose logs -f splunk
```

Open `http://<host-ip>:8000` and sign in as `admin`. With Podman, use `./run-podman.sh`.

## Ports

| Port | Use |
| :--- | :--- |
| 8000 | Web UI |
| 8088 | HTTP Event Collector |
| 8089 | Management API |
| 9997 | Forwarder data |

These listen on every interface, so keep the lab on a network you trust.

## Extras

| Script | What it does |
| :--- | :--- |
| `./install-bots.sh` | Adds the BOTS v3 practice dataset |
| `./install-app.sh app.spl` | Installs a local Splunk app |

**Start over:** `docker compose down -v --remove-orphans` deletes the lab and all its data.

Want something to search? Try the [BOTSv2 walkthrough](/splunkbotsv2) or the [SPL cheatsheet](/spl).
