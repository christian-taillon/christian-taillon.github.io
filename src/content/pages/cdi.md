---
layout: page
title: "Container Device Interface"
description: "Give Podman containers access to NVIDIA GPUs with CDI."
permalink: /cdi
---

The **Container Device Interface (CDI)** is an open specification for giving containers access to devices such as GPUs. A spec file describes the device, and the container engine applies it.

For NVIDIA GPUs with Podman, CDI is the method NVIDIA recommends. You need Podman 4.1 or newer and the [NVIDIA Container Toolkit](https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/latest/install-guide.html).

## Use a GPU

```bash
nvidia-ctk cdi list      # what's available

podman run --rm --device nvidia.com/gpu=all \
  --security-opt=label=disable ubuntu nvidia-smi -L
```

| Goal | Flag |
| :--- | :--- |
| All GPUs | `--device nvidia.com/gpu=all` |
| First GPU | `--device nvidia.com/gpu=0` |
| A MIG slice | `--device nvidia.com/gpu=1:0` |

`label=disable` turns off SELinux separation for that container. You only need it on SELinux systems such as Fedora and RHEL.

## After a driver update

**Toolkit 1.18 and newer** refreshes the spec for you. A systemd service, `nvidia-cdi-refresh`, rewrites `/var/run/cdi/nvidia.yaml` when the driver or toolkit changes. You don't need your own script or timer.

If a container still can't find the GPU:

```bash
sudo systemctl restart nvidia-cdi-refresh.service
nvidia-ctk cdi list
sudo journalctl -u nvidia-cdi-refresh.service
```

Restart it by hand after you change MIG devices, because the service doesn't notice that.

**Older toolkits** need the file generated after every driver update:

```bash
sudo nvidia-ctk cdi generate --output=/etc/cdi/nvidia.yaml
```

## Reference

- [NVIDIA: CDI support](https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/latest/cdi-support.html)
- [CDI specification](https://github.com/cncf-tags/container-device-interface)
- [Local LLM stack guide](/llm_stack)
