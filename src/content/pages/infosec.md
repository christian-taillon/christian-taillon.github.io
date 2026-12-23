---
layout: page
title: "Infosec"
description: "Threat research sources, lookup tools, and how my home lab is set up."
permalink: /infosec
---

For the full, maintained list, see [Cybersecurity Resources](/cyberresources). This page has the smaller set I reach for, plus my home lab notes.

## Start with MITRE ATT&CK

[MITRE ATT&CK](https://attack.mitre.org/) catalogs how adversaries operate. You don't need to memorize it. I got a lot out of reading through the techniques and looking up whatever I didn't understand.

## Threat research

| Source | Good for |
| :--- | :--- |
| [CrowdStrike](https://www.crowdstrike.com/en-us/blog/) | Named adversaries and their tradecraft |
| [Unit 42](https://unit42.paloaltonetworks.com/) | Campaign analysis |
| [Cisco Talos](https://blog.talosintelligence.com/) | Malware and vulnerability research |
| [Intel 471](https://intel471.com/blog) | Cybercrime underground |
| [ThreatConnect](https://threatconnect.com/blog/) | Threat intelligence practice |
| [CISA advisories](https://www.cisa.gov/news-events/cybersecurity-advisories) | US government alerts |
| [APT Groups and Operations](https://apt.threattracking.com) | Matching one vendor's group names to another's |

## Lookups

| Tool | Look up |
| :--- | :--- |
| [VirusTotal](https://www.virustotal.com/) | Files, URLs, domains, IPs |
| [AlienVault OTX](https://otx.alienvault.com/) | Community indicators |
| [IBM X-Force Exchange](https://exchange.xforce.ibmcloud.com/) | IPs, URLs, hashes, CVEs |
| [Talos Intelligence](https://talosintelligence.com/) | IP and domain reputation |
| [DomainTools Whois](https://whois.domaintools.com/) | Domain registration |
| [DNSDumpster](https://dnsdumpster.com/) | DNS records and subdomains |
| [Shodan](https://www.shodan.io/) | Internet-facing systems |
| [Google Messageheader](https://toolbox.googleapps.com/apps/messageheader/) | Email headers |

## Sandboxes

[Hybrid Analysis](https://www.hybrid-analysis.com/) and [Joe Sandbox](https://www.joesandbox.com/) run a file and report what it does. Free tiers can make your upload public, so don't send anything sensitive.

## Train hard, train smart

Knowing things matters. Being able to act on them matters just as much, and practice is how you get there.

Capture the flag events teach you how an attacker thinks. Get more from them by also playing defender: record what the attack leaves behind, then hunt for it. Useful sources are system logs, Suricata or Snort, Zeek, and packet captures.

[VulnHub](https://www.vulnhub.com/) has free, deliberately vulnerable virtual machines. After you break into one, try to detect yourself in the logs, then fix the hole.

## My home lab

It has grown over the years and it isn't perfect, but it may give you ideas.

| Network | What's on it |
| :--- | :--- |
| CTF targets | Community-made machines, such as those from VulnHub |
| Attack targets | Windows and Linux servers and clients that look like a typical office |
| Monitoring | Security tools and domain services |
| Clients | My laptops and attacking VMs |
| Log collection | Logstash and Splunk Universal Forwarder |

A pfSense firewall sits between the lab and my home router.

**What I collect**

- **Windows:** Sysmon and the System, Security, and Application logs
- **Linux:** `/var/log/messages` and `/var/log/secure`, or `/var/log/syslog` and `/var/log/auth.log`
- **Both:** regular output from tools such as `netstat` and a process list
- **Network:** Zeek and Suricata logs from Corelight, fed by a mirror port on a $30 TP-Link switch

**Two tips**

- Snapshot a "golden image" that already has your monitoring tools installed. Ansible or Puppet works too.
- Take a snapshot before major updates, so you can go back and test attacks you've since patched.
