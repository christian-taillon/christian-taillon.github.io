---
layout: page
title: "Yara Rule Guide"
description: "YARA rule structure, strings, and conditions, with examples you can run."
permalink: /yara-rule-guide
---

YARA finds files that match patterns you describe. Each rule has optional metadata, some strings, and a condition that decides the match.

> The original YARA is in [maintenance mode](https://github.com/VirusTotal/yara). VirusTotal now develops [YARA-X](https://virustotal.github.io/yara-x/), a rewrite in Rust that runs most existing rules.

## A complete rule

```yara
rule Suspicious_PE_Downloader
{
    meta:
        description = "Small PE that references a download API and a URL"
        author = "Your Name"
        date = "2026-12-23"

    strings:
        $api1 = "URLDownloadToFile" ascii wide
        $api2 = "WinHttpOpen" ascii wide
        $url  = /https?:\/\/[a-z0-9.\-]{4,60}\// nocase

    condition:
        uint16(0) == 0x5A4D and
        filesize < 500KB and
        any of ($api*) and
        $url
}
```

Rule names use letters, digits, and underscores. They can't start with a digit or contain a hyphen.

## Strings

| Type | Example |
| :--- | :--- |
| Text | `$a = "cmd.exe" nocase` |
| Hex | `$b = { 4D 5A 90 00 }` |
| Hex with wildcards and a jump | `$c = { E8 ?? ?? ?? ?? [2-6] C3 }` |
| Regex | `$d = /user=[a-z]{3,8}/` |

| Modifier | Effect |
| :--- | :--- |
| `nocase` | Ignore case |
| `wide` | UTF-16 style, two bytes per character |
| `ascii` | Plain text. Use with `wide` to match both |
| `fullword` | Only when not surrounded by letters or digits |

## Conditions

| Condition | True when |
| :--- | :--- |
| `$a and $b` | Both strings are present |
| `any of them` | At least one string is present |
| `2 of ($api*)` | Two **different** `$api` strings are present |
| `#a >= 3` | `$a` appears three or more times |
| `$a at 0` | `$a` is at the start of the file |
| `$a in (0..1024)` | `$a` is in the first 1,024 bytes |
| `filesize < 1MB` | The file is under 1 MB |
| `uint16(0) == 0x5A4D` | The file starts with `MZ` |

`2 of them` counts different strings, not repeats. To count repeats, use `#a`.

## Run it

```bash
yara -r -s rule.yar ./samples     # YARA: recurse and show matching strings
yr scan rule.yar ./samples        # YARA-X
```

## Tips

- Check cheap things first: file type and size, then strings.
- Pick strings that would be hard for the author to change.
- Test on clean files as well as samples.

## Reference

- [Writing YARA rules](https://yara.readthedocs.io/en/stable/writingrules.html)
- [YARA-X documentation](https://virustotal.github.io/yara-x/docs/)
