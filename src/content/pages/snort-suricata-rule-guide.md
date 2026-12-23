---
layout: page
title: "Snort and Suricata Rule Guide"
description: "Rule structure, actions, and working HTTP examples for Snort 3 and Suricata."
permalink: /snort-suricata-guide
---

Snort and Suricata are open-source network IDS/IPS engines with similar rule languages. I prefer Suricata.

| | Snort | Suricata |
| :--- | :--- | :--- |
| Maintained by | Cisco Talos | OISF |
| Multithreaded | Since Snort 3 | Yes |
| Rules | Snort 2 and Snort 3 syntax differ | Close to Snort 2, with its own keywords |

Rules don't always move between them unchanged. Check the [differences from Snort](https://docs.suricata.io/en/latest/rules/differences-from-snort.html) and test each one.

## Anatomy

```
action protocol src_ip src_port direction dst_ip dst_port (options)
```

The part before the parentheses is the header. The options say what to match and how to report it.

## The same rule in both

**Suricata**

```
alert http $HOME_NET any -> $EXTERNAL_NET any (msg:"LOCAL Outbound curl user agent"; flow:established,to_server; http.user_agent; content:"curl/"; startswith; classtype:policy-violation; sid:1000001; rev:1;)
```

**Snort 3**

```
alert http (msg:"LOCAL Outbound curl user agent"; flow:established,to_server; http_header:field user-agent; content:"curl/"; classtype:policy-violation; sid:1000001; rev:1;)
```

In both, the buffer comes first and `content` after it. The older `content:"GET"; http_method;` order is Snort 2 style.

## Header

| Part | Options |
| :--- | :--- |
| Action | `alert`, `pass`, `drop`, `reject` |
| Protocol | `ip`, `tcp`, `udp`, `icmp`, or an app protocol such as `http`, `dns`, `tls` |
| Address | `any`, `10.0.0.0/8`, `[10.0.0.1,10.0.0.2]`, `!10.0.0.1`, `$HOME_NET` |
| Port | `any`, `80`, `[80,443]`, `1024:`, `:1024`, `1024:2048` |
| Direction | `->` one way, `<>` both ways |

- `drop` needs inline (IPS) mode.
- In Suricata, `reject` sends a TCP reset or an ICMP error to the sender.

## Common options

| Option | Use |
| :--- | :--- |
| `msg` | Alert text |
| `flow` | Direction and state, such as `established,to_server` |
| `content` | Bytes to match. Hex goes in pipes: `\|0d 0a\|` |
| `nocase` | Ignore case for that `content` |
| `pcre` | Regular expression. Pair it with a `content` match |
| `threshold` | Limit how often it alerts (Suricata) |
| `classtype` | Category |
| `sid`, `rev` | Rule ID and revision |

Use `sid` 1000000 to 1999999 for local rules. That range is [reserved for local use](https://sidallocation.org/).

## Test before you deploy

```bash
# Suricata: check the rules, then replay a capture
suricata -T -c /etc/suricata/suricata.yaml -S local.rules
suricata -r sample.pcap -S local.rules -l ./logs

# Snort 3
snort -c snort.lua -R local.rules -r sample.pcap -A alert_fast
```

## Good habits

- Raise `rev` every time you change a rule.
- Use `flow` and app-layer buffers to cut false positives.
- Give each rule at least one distinctive `content` match.

## Reference

- [Suricata rules](https://docs.suricata.io/en/latest/rules/index.html)
- [Snort 3 rule writing guide](https://docs.snort.org/)
