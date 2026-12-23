---
layout: page
title: "Endpoint Forensics"
description: "Quick notes for collecting and analyzing disk, memory, and registry evidence."
permalink: /ep-forensics
---

**The process:** acquire, recover, analyze, report. **The response:** contain, remediate, restore.

Collect the most short-lived evidence first: memory, then network connections, then disk.

**Jump to:** [Disk](#disk) · [Memory](#memory) · [Registry](#registry) · [Tools](#tools)

## Disk

| Step | Tool |
| :--- | :--- |
| Create an image | FTK Imager: **File > Create Disk Image > Physical Drive** |
| Create an image on Linux | `dd` or `dc3dd`, through a write blocker |
| Open an image | FTK Imager: **File > Add Evidence Item > Image File** |
| Analyze | [Autopsy](https://www.autopsy.com/), built on The Sleuth Kit |

Hash the original and the copy, and write both hashes down.

## Memory

Memory can hold running processes, network connections, passwords, clipboard contents, browser sessions, chats, and malware that never touches the disk.

**Capture:** FTK Imager, **File > Capture Memory**.

| File | What it holds |
| :--- | :--- |
| `pagefile.sys` | Memory that Windows moved to disk |
| `hiberfil.sys` | A copy of memory from hibernation or fast startup |
| `swapfile.sys` | Suspended Windows app data |
| `.vmem` | Memory of a VMware virtual machine |
| `.vmss`, `.vmsn` | VMware suspend and snapshot state. Keep it with the `.vmem` file |

**Analyze with [Volatility 3](https://github.com/volatilityfoundation/volatility3).** The original Volatility is archived.

```bash
vol -f memory.raw windows.info       # confirm the image is readable
vol -f memory.raw windows.pstree     # processes and their parents
vol -f memory.raw windows.cmdline    # command lines
vol -f memory.raw windows.netscan    # network connections
vol -f memory.raw windows.malware.malfind    # injected code
```

## Registry

| Source | How to collect |
| :--- | :--- |
| Live system | FTK Imager: **File > Obtain Protected Files** |
| One hive, live | `reg save HKLM\SYSTEM system.hiv` |
| Disk image, system hives | Export from `%SystemRoot%\System32\Config` |
| Disk image, user hives | Export `C:\Users\<user>\NTUSER.DAT` and `UsrClass.dat` |

Parse hives with [RECmd](https://github.com/EricZimmerman/RECmd) or Registry Explorer. Collect the `.LOG1` and `.LOG2` files too. A "dirty" hive has recent changes that exist only in those logs.

## Tools

| Tool | Use |
| :--- | :--- |
| [KAPE](https://www.kroll.com/en/services/cyber/incident-response-recovery/kroll-artifact-parser-and-extractor-kape) | Collect and process key artifacts quickly |
| [Eric Zimmerman's tools](https://ericzimmerman.github.io/) | ShellBags Explorer, JumpList Explorer, and more |
| [Arsenal Image Mounter](https://arsenalrecon.com/products/) | Mount disk images as real disks |
| [NirSoft](https://www.nirsoft.net/) | Small, focused Windows viewers |
| [DB Browser for SQLite](https://github.com/sqlitebrowser/sqlitebrowser) | Browser and app databases |
| [ShadowExplorer](https://www.shadowexplorer.com/downloads.html) | Browse volume shadow copies |
| [VBoxDump-GUI](https://github.com/onSec-fr/VBoxDump-GUI) | Capture memory from a VirtualBox machine |
| Magnet AXIOM | Commercial all-in-one suite |

**Further reading:** [SANS on ShellBags](https://www.sans.org/blog/computer-forensic-artifacts-windows-7-shellbags/)
