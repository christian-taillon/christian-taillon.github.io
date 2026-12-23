---
layout: page
title: "ClamAV Guide"
description: "Install ClamAV, scan files, use custom signatures, and turn on real-time scanning."
permalink: /clamav-guide
---

ClamAV is a free, open-source antivirus engine. It's handy for checking a suspicious file, sweeping a folder, or running community and custom signatures.

It works best alongside an EDR, not in place of one.

## The tools

| Tool | What it does |
| :--- | :--- |
| `clamscan` | One-off scanner. Loads the signature database every time, so it's slow to start |
| `clamd` | Daemon that keeps the database in memory |
| `clamdscan` | Sends files to `clamd`. Best for frequent or large scans |
| `clamonacc` | Real-time (on-access) scanning on Linux. Needs `clamd` |
| `freshclam` | Updates the signatures |

## Install on Debian, Ubuntu, or Kali

```bash
sudo apt update
sudo apt install clamav clamav-daemon
sudo systemctl enable --now clamav-freshclam   # signatures first
sudo systemctl enable --now clamav-daemon      # won't start without them
```

## Scan

| Goal | Command |
| :--- | :--- |
| Scan a folder | `clamscan -r ~/Downloads` |
| Show only infected files | `clamscan -r -i ~/Downloads` |
| Use your own signatures | `clamscan -r -d ~/rules/ ~/samples` |
| Move detections to quarantine | `clamscan -r --move=/var/quarantine ~/Downloads` |
| Fast scan through the daemon | `clamdscan --multiscan --fdpass ~/Downloads` |

- `-d` also accepts YARA rules (`.yar` or `.yara`).
- `--fdpass` lets the daemon scan files that its own user can't read.
- The quarantine folder has to exist first.
- Avoid `--remove`. It deletes on detection, and false positives happen.

## Update signatures by hand

The service already does this. To run it yourself, stop the service first, or `freshclam` can't get its log file:

```bash
sudo systemctl stop clamav-freshclam
sudo freshclam
sudo systemctl start clamav-freshclam
```

## Real-time scanning

The daemon alone doesn't scan files as they're opened. That's the job of `clamonacc`. Add this to `/etc/clamav/clamd.conf`:

```
OnAccessIncludePath /home
OnAccessPrevention yes
OnAccessExcludeUname clamav
```

Then restart the daemon and start the scanner:

```bash
sudo systemctl restart clamav-daemon
sudo clamonacc
```

Test it with the harmless [EICAR file](https://www.eicar.org/download-anti-malware-testfile/) before you rely on it.

## Scheduled scan

Every day at 2 AM, from `crontab -e`:

```
0 2 * * * clamscan -r -i /home --log=$HOME/clamscan.log
```

## What about ClamTK?

ClamTK was the usual graphical front end. It's [no longer maintained](https://github.com/dave-theunsub/clamtk), so I'd stick with the command line.

## Reference

- [ClamAV documentation](https://docs.clamav.net/)
- [On-access scanning](https://docs.clamav.net/manual/OnAccess.html)
