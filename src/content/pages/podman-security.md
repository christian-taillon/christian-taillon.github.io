---
layout: page
title: "Podman vs Docker: Security Angle"
description: "Why Podman is attractive from a container security perspective, and the migration caveats that matter."
permalink: /podman-security
---

Podman isn't automatically secure, and Docker isn't automatically insecure. Both can run rootless and both follow the OCI standards. What differs is the **default**.

## The short version

| | Podman | Docker Engine |
| :--- | :--- | :--- |
| **Rootless** | The normal way for a regular user to run it | Available, but you [set it up separately](https://docs.docker.com/engine/security/rootless/) |
| **Daemon** | None needed | Long-running `dockerd`, as root by default |
| **Root inside a container** | Maps to your regular user on the host when rootless | Is root on the host, unless you use rootless mode or `userns-remap` |
| **API socket** | Optional | Central to how it works |
| **License** | Apache 2.0 | Apache 2.0 (Docker Desktop has its own terms) |

## Why the default matters

- **No standing root process.** Anyone who can reach Docker's root socket effectively has root on the host. Podman has no such service running unless you turn it on.
- **A softer landing.** If a process escapes a rootless container, it lands as an unprivileged user, not as root.
- **Separate users.** One user's rootless containers aren't visible to another user.

## What still depends on you

These weaken either engine:

- `--privileged`, extra `--cap-add` capabilities, and host network or PID namespaces
- mounting `/`, `/home`, `/etc`, or an engine socket into a container
- images from sources you haven't checked. Use full image names and pin digests
- an unpatched kernel or runtime

## Before you switch

`alias docker=podman` covers most daily commands. Test these before you commit:

| Area | What changes |
| :--- | :--- |
| **Compose** | `podman compose` hands the work to an external tool, such as `docker-compose` |
| **Networking** | Rootless containers use `pasta` by default, so name lookup and source addresses can behave differently |
| **Ports** | Regular users can't publish ports below 1024 by default |
| **Volumes** | Rootless data lives in `~/.local/share/containers/storage`. File ownership can surprise you |
| **Socket tools** | They need Podman's Docker-compatible socket |
| **macOS and Windows** | Containers run in a Linux VM through `podman machine` |

## Which one I'd pick

**Podman** for Linux development and CI, for builds I don't fully trust, and for GPU work. See the [CDI guide](/cdi) for NVIDIA setup.

**Docker** when the platform, the team's tools, or Docker Desktop already depend on it.

## Sources

[Podman manual](https://docs.podman.io/en/latest/markdown/podman.1.html) · [Podman rootless limits](https://github.com/containers/podman/blob/main/rootless.md) · [Docker Engine](https://docs.docker.com/engine/) · [Docker rootless mode](https://docs.docker.com/engine/security/rootless/) · [Docker security](https://docs.docker.com/engine/security/)
