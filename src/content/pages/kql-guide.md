---
layout: page
title: "KQL Beginner Guide | Kusto Query Language"
description: "KQL basics and security queries for Microsoft Sentinel, Defender XDR, and Azure Monitor."
permalink: /kql-guide
---

KQL starts with a table and pipes rows through operators. The same language works in Microsoft Sentinel, Defender XDR advanced hunting, and Azure Monitor Logs.

```kql
SecurityEvent
| where TimeGenerated > ago(24h)
| where EventID == 4625
| project TimeGenerated, Computer, TargetAccount
| take 100
```

**Watch the time column.** Sentinel and Log Analytics use `TimeGenerated`. Defender XDR advanced hunting uses `Timestamp`.

**Jump to:** [Filter](#filter) · [Text](#text) · [Time](#time) · [Summarize](#summarize) · [Join](#join) · [Security queries](#security-queries) · [Speed](#keep-it-fast)

## Filter

| Goal | KQL |
| :--- | :--- |
| Equal, not equal | `EventID == 4625`, `EventID != 4624` |
| Equal, ignoring case | `Account =~ "contoso\\admin"` |
| In a list | `EventID in (4624, 4625, 4634)` |
| Not in a list | `EventID !in (4624, 4625)` |
| Range, inclusive | `EventID between (4720 .. 4726)` |
| Combine | `(EventID == 4624 or EventID == 4625) and LogonType == 10` |

## Text

| Operator | Matches | Case |
| :--- | :--- | :--- |
| `has` | A whole term. Fast, uses the index | Ignored |
| `contains` | Any substring. Slower | Ignored |
| `startswith` | The beginning | Ignored |
| `matches regex` | A regular expression | Sensitive |

Add `_cs` for a case-sensitive version (`has_cs`), or `!` to negate (`!has`).

```kql
SecurityEvent
| where TimeGenerated > ago(1d)
| extend Domain = tostring(split(TargetAccount, "\\")[0])
| extend User = tostring(split(TargetAccount, "\\")[1])
| extend Label = strcat(User, " on ", Computer)
```

## Time

```kql
// Fixed window
| where TimeGenerated between (datetime(2026-01-01) .. datetime(2026-01-31))

// Between one day and one hour ago
| where TimeGenerated between (ago(1d) .. ago(1h))

// Count per hour
| summarize Count = count() by bin(TimeGenerated, 1h)

// Gap since the previous event (sort first)
| sort by TimeGenerated asc
| extend Gap = TimeGenerated - prev(TimeGenerated)
```

## Summarize

| Goal | KQL |
| :--- | :--- |
| Count rows | `summarize count() by EventID` |
| Count unique values (estimate) | `summarize dcount(Computer)` |
| Count on a condition | `summarize countif(EventID == 4625)` |
| First and last seen | `summarize min(TimeGenerated), max(TimeGenerated)` |
| Latest full row per group | `summarize arg_max(TimeGenerated, *) by Computer` |
| Collect unique values | `summarize make_set(TargetAccount, 100)` |

## Join

```kql
let Hosts = Heartbeat
    | where TimeGenerated > ago(1d)
    | summarize arg_max(TimeGenerated, OSType) by Computer
    | project Computer, OSType;
SecurityEvent
| where TimeGenerated > ago(1d) and EventID == 4625
| join kind=leftouter Hosts on Computer
```

- `inner` keeps only matches. `leftouter` keeps every left row.
- Set `kind` yourself. The default, `innerunique`, removes duplicate keys from the left side.
- Put the smaller table on the left.

## Security queries

**Failed logons by account**

```kql
SecurityEvent
| where TimeGenerated > ago(24h) and EventID == 4625
| summarize Attempts = count(), Sources = make_set(IpAddress, 20),
    First = min(TimeGenerated), Last = max(TimeGenerated)
    by TargetAccount, Computer
| where Attempts > 5
| sort by Attempts desc
```

**Account lockouts**

```kql
SecurityEvent
| where TimeGenerated > ago(24h) and EventID == 4740
| project TimeGenerated, Computer, TargetAccount
```

**Encoded PowerShell**

Needs process command lines enabled in the 4688 audit policy.

```kql
SecurityEvent
| where TimeGenerated > ago(24h) and EventID == 4688
| where NewProcessName has_any ("powershell.exe", "pwsh.exe")
| where CommandLine matches regex @"(?i)\s-e(nc|ncodedcommand)?\s"
| project TimeGenerated, Computer, Account, ParentProcessName, CommandLine
```

**Busy outbound connections (Defender XDR)**

```kql
DeviceNetworkEvents
| where Timestamp > ago(1d)
| where ActionType == "ConnectionSuccess" and RemoteIPType == "Public"
| summarize Connections = count() by DeviceName, RemoteIP, InitiatingProcessFileName
| where Connections > 100
| sort by Connections desc
```

**Executables dropped in Temp or Downloads (Defender XDR)**

```kql
DeviceFileEvents
| where Timestamp > ago(1d)
| where ActionType == "FileCreated" and FileName endswith ".exe"
| where FolderPath has_any ("Temp", "Downloads")
| project Timestamp, DeviceName, FileName, FolderPath, SHA256, InitiatingProcessFileName
```

## Keep it fast

1. Filter on time first, right after the table name.
2. Use `has` instead of `contains` when you're matching whole words.
3. Use `=~` instead of `tolower()`.
4. Add `take 100` while you explore.

## Reference

- [KQL quick reference](https://learn.microsoft.com/en-us/kusto/query/kql-quick-reference)
- [KQL best practices](https://learn.microsoft.com/en-us/kusto/query/best-practices)
- [SecurityEvent columns](https://learn.microsoft.com/en-us/azure/azure-monitor/reference/tables/securityevent)
- [Advanced hunting tables](https://learn.microsoft.com/en-us/defender-xdr/advanced-hunting-schema-tables)
