---
layout: page
title: "Sigma Rule Guide"
description: "A working Sigma rule, what each field means, and how to convert it for your SIEM."
permalink: /sigma-rule-guide
---

Sigma is an open, generic format for detections. Write the rule once in YAML, then convert it to your SIEM's query language.

## A complete rule

```yaml
title: Encoded PowerShell Command Line
id: 5b1f7c1e-2f0a-4c55-9f57-0d6f3f6f7a10
status: experimental
description: Detects PowerShell started with an encoded command.
references:
    - https://attack.mitre.org/techniques/T1059/001/
author: Your Name
date: 2026-12-23
tags:
    - attack.execution
    - attack.t1059.001
logsource:
    category: process_creation
    product: windows
detection:
    selection_image:
        Image|endswith:
            - '\powershell.exe'
            - '\pwsh.exe'
    selection_args:
        CommandLine|contains:
            - ' -enc '
            - ' -EncodedCommand '
    filter_known:
        ParentImage|endswith: '\approved-tool.exe'
    condition: all of selection_* and not filter_known
falsepositives:
    - Management tools that pass encoded scripts
level: medium
```

Generate a new UUID for every rule you write.

## Fields

| Field | Use |
| :--- | :--- |
| `title` | Short and specific |
| `id` | A unique UUID that never changes |
| `status` | `experimental`, `test`, `stable`, `deprecated`, or `unsupported` |
| `logsource` | What data the rule needs: `category`, `product`, `service` |
| `detection` | Named selections plus a `condition` |
| `level` | `informational`, `low`, `medium`, `high`, or `critical` |
| `tags` | Namespaced, such as `attack.t1059.001` |

## How matching works

- Fields in one selection are joined with **AND**.
- Values in a list are joined with **OR**.
- Add `|all` when every value in the list must match.
- Matching ignores case unless you add `|cased`.

| Modifier | Matches |
| :--- | :--- |
| `contains` | Anywhere in the value |
| `startswith`, `endswith` | One end of the value |
| `re` | A regular expression |
| `cidr` | An IP range |

| Condition | Meaning |
| :--- | :--- |
| `selection and not filter` | Match, minus known noise |
| `1 of selection_*` | Any of these selections |
| `all of selection_*` | All of these selections |

## Convert it

```bash
pipx install sigma-cli
sigma plugin install splunk
sigma plugin install sysmon
sigma convert -t splunk -p sysmon rule.yml
```

`-t` is the target and `-p` is the pipeline that maps field names. Run `sigma list targets` and `sigma list pipelines` to see yours. Always test the converted query against your own data.

## Reference

- [Sigma documentation](https://sigmahq.io/docs/)
- [Rule specification](https://github.com/SigmaHQ/sigma-specification)
- [Community rules](https://github.com/SigmaHQ/sigma)
