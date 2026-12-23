---
layout: page
title: "Security Engineer Interview"
description: "Security engineering interview questions with short answers and what to listen for."
permalink: /securityengineer
---

Core terms, networking, and cryptography are covered in the [SOC analyst questions](/socinterview). This page has the ones that lean toward building and running controls.

## Foundations

**What is AAA?** Authentication proves who you are. Authorization decides what you can do. Accounting records what you did.

**What does least privilege look like in practice?** Listen for role-based access, just-in-time admin rights, and regular reviews.

**Static or dynamic analysis?** Static looks at a file without running it. Dynamic runs it and watches what it does.

**How does anti-malware work?** Signatures, heuristics, behavior monitoring, and cloud reputation. A good answer names a weakness of each.

## Controls

**Which controls would you put in place first at a company with none?** Open-ended. MFA, patching, backups, EDR, and central logging are strong starts. Listen for why, not only what.

**How do a SIEM, an IDS, and an IPS differ?** An IDS alerts on suspicious activity. An IPS can block it. A SIEM collects events from everywhere so you can search and correlate them.

**How would you roll out a new blocking control?** Listen for testing in monitor mode, a pilot group, exceptions, and a way to roll back.

## Network

**What do the TCP flags do?**

| Flag | Use |
| :--- | :--- |
| SYN | Starts a connection |
| ACK | Confirms data was received |
| PSH | Hands data to the application right away |
| URG | Marks urgent data. Rarely used |
| FIN | Closes a connection cleanly |
| RST | Ends a connection at once |

**An attack comes from a whole network, not one IP. What do you do?** Block by CIDR range or ASN, after checking who else you'd cut off. Rate limiting, a WAF, or your provider's DDoS protection may be a better fit.

**When would you drop traffic, and when would you reject it?** Dropping gives an outsider less to work with. Rejecting fails fast, which is kinder to internal users and easier to troubleshoot.

## Scenarios

- How would you secure a new Linux server that faces the internet?
- How would you store and rotate secrets for an application?
- A critical patch breaks a business application. What now?
- How would you find out whether a control still works a year later?
- What do you know about application security?
