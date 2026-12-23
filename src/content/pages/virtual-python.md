---
layout: page
title: Simple Guide to Python3 Virtual Environments
description: Create, use, and remove a Python virtual environment.
permalink: /pyhon3virt/
---

A virtual environment gives a project its own Python packages, so they can't clash with your operating system or your other projects. ☕

## Quick start

On Debian, Ubuntu, or Kali, install the module first:

```bash
sudo apt install python3 python3-venv
```

Then, in your project folder:

```bash
python3 -m venv .venv             # create it
source .venv/bin/activate         # turn it on
python -m pip install requests    # install into it
deactivate                        # turn it off
```

Your prompt shows `(.venv)` while it's active.

## Common tasks

| Goal | Command |
| :--- | :--- |
| Save your packages | `python -m pip freeze > requirements.txt` |
| Install from that file | `python -m pip install -r requirements.txt` |
| Run without activating | `.venv/bin/python script.py` |
| Remove the environment | `rm -rf .venv` |

Add `.venv/` to your `.gitignore`. An environment can't be moved, so recreate it instead of copying it.

## "externally-managed-environment"?

Newer Debian, Ubuntu, and Fedora releases can block `pip install` outside a virtual environment to protect the system. Use a virtual environment for projects, and `pipx` for command-line tools:

```bash
pipx install sigma-cli
```

## Faster option

[`uv`](https://docs.astral.sh/uv/) creates environments and locks dependencies in one tool. See [Secure Package Management](/secure-pkg/) for the settings I'd use.
