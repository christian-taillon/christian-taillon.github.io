---
layout: page
title: "SOC Analyst Interview"
description: "SOC interview questions with short answers, from core terms to triage."
permalink: /socinterview
---

Short answers to use as a starting point. In an interview, add an example of your own.

**Jump to:** [Core terms](#core-terms) · [Malware](#malware) · [Windows events](#windows-events) · [Detection](#detection) · [Triage](#triage-and-response) · [Network](#network) · [Web](#web-attacks) · [Crypto](#cryptography) · [L2](#soc-l2)

## Core terms

| Term | Meaning |
| :--- | :--- |
| CIA triad | Confidentiality, integrity, availability |
| Asset | What you're protecting |
| Threat | Something that could harm an asset |
| Vulnerability | A weakness that a threat can use |
| Exploit | Code or a technique that uses a vulnerability |
| Risk | How likely harm is, and how bad it would be |
| IoC | Evidence that a compromise may have happened |
| IoA | Behavior that suggests an attack is under way |

**Name some common indicators.** IP address, domain, URL, file hash, filename, mutex, registry key, email address, email subject, user agent.

**What else might point to a compromise?** Regular beaconing, impossible travel, a spike in failed logons, new unapproved accounts, unknown software, or odd registry changes.

## Malware

| Type | What it does |
| :--- | :--- |
| Virus | Attaches to other files and spreads when they run |
| Worm | Spreads by itself over a network |
| Trojan | Pretends to be something you want |
| Ransomware | Encrypts data for payment. Double extortion also steals it and threatens to leak it |
| Infostealer | Takes passwords, cookies, and tokens |
| Bot, botnet | A controlled machine, and a group of them |
| Cryptominer | Uses your hardware to mine cryptocurrency |
| Adware, PUP | Unwanted ads or software |
| Scareware | Fake warnings that push you to pay |

## Windows events

**Which logs matter most?** Security, System, and Application, plus PowerShell and Sysmon if they're enabled.

| ID | Meaning |
| :--- | :--- |
| 4624 / 4625 | Logon succeeded / failed |
| 4634 | Logoff |
| 4648 | Logon with explicit credentials |
| 4672 | Special privileges given to a new logon |
| 4688 | Process created |
| 4697 | Service installed |
| 4698 to 4702 | Scheduled task created, deleted, enabled, disabled, or updated |
| 4719 | Audit policy changed |
| 4720, 4722, 4725 | User account created, enabled, disabled |
| 4723, 4724 | Password change attempted, password reset attempted |
| 4728, 4732, 4756 | Member added to a global, local, or universal security group |
| 4740, 4767 | Account locked, unlocked |
| 4768, 4769, 4771 | Kerberos ticket requested, service ticket requested, pre-authentication failed |
| 1102 | Security log cleared |

## Detection

**IDS or IPS?** An IDS detects and alerts. An IPS sits in the traffic path and can block.

**What does a SIEM add?** It collects events from many sources so you can search, correlate, and alert on them. An IDS is one of those sources.

**What is EDR?** Endpoint detection and response. It records activity on a device, detects suspicious behavior, and lets you respond, for example by isolating the host.

**Name some common controls.** Firewall, EDR, NDR, email gateway, web proxy, MFA, application allowlisting, vulnerability scanner, secrets manager, SIEM, SOAR.

**How is machine learning used in security?** Open-ended. Listen for a real example and its limits.

## Triage and response

**How would you check the reputation of an IP or hash?** VirusTotal, Cisco Talos, AlienVault OTX, AbuseIPDB, GreyNoise, or your own threat intelligence platform.

**How would you analyze a file safely?** In a sandbox such as Hybrid Analysis, ANY.RUN, or Joe Sandbox. Public sandboxes can share what you upload, so never send sensitive files.

**An IP address is attacking you. What do you do?** Check whether anything got through, block it, look for the same activity from other sources, and write it up. A block alone isn't the whole answer.

**Drop or reject?** A drop discards traffic silently. A reject tells the sender, with a TCP reset or an ICMP unreachable message.

## Network

**TCP or UDP?** TCP sets up a connection and delivers data reliably and in order. UDP just sends, which is faster but not guaranteed.

**What is the TCP handshake?** SYN, SYN-ACK, ACK.

**Name the OSI layers.** Physical, data link, network, transport, session, presentation, application.

**What is SNMP?** Simple Network Management Protocol, for monitoring and managing devices. It works at the application layer, usually over UDP 161 and 162.

**What is ARP poisoning?** ARP maps IP addresses to MAC addresses on a local network. An attacker sends false replies so traffic for another host comes to them.

**What is MAC spoofing?** Changing the MAC address a device reports in software.

**List five common ports.** 22 SSH, 53 DNS, 80 HTTP, 443 HTTPS, 3389 RDP.

## Web attacks

**What are the types of SQL injection?** In-band, inferential (blind), and out-of-band.

**How do you prevent it?** Parameterized queries first. Then input validation and least-privilege database accounts.

**How do you prevent XSS?** Encode output for its context, sanitize any HTML you must accept, and add a content security policy.

**What is CSRF?** A site tricks a signed-in user's browser into sending a request. Anti-CSRF tokens and SameSite cookies help prevent it.

## Cryptography

| Question | Answer |
| :--- | :--- |
| Encoding | Changes the format. Anyone can reverse it |
| Encryption | Hides data. You need the key to read it |
| Hashing | One-way fingerprint, used to check integrity |
| Symmetric | One shared key encrypts and decrypts |
| Asymmetric | A public key encrypts, and the private key decrypts |
| Salt | Random data added to each password before hashing. It defeats precomputed tables |

**What does TLS do?** It encrypts traffic, protects it from changes, and proves the server's identity with a certificate. SSL is its older, insecure predecessor.

## Open-ended

- Pick phishing, XSS, CSRF, or SQL injection. How would you detect and prevent it?
- How would you secure a new server?
- What do you know about application security?

## SOC L2

- Write a [Suricata or Snort rule](/snort-suricata-guide) or a [YARA rule](/yara-rule-guide).
- Which details in an alert help you triage it?
- Why is DNS monitoring so useful?
- What is a mutex, and why would malware create one?
- How would you restrict a Linux host with `nftables` or `iptables`?
- **Explain POODLE.** A man-in-the-middle forces a fallback to SSL 3.0, then uses a padding flaw to recover data, at about 256 requests per byte.
- **Explain Heartbleed.** A missing length check in OpenSSL's heartbeat let anyone read up to 64 KB of server memory per request, including keys and passwords.
