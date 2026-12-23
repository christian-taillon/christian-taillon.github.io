---
layout: page
title: "Falcon LogScale Cheatsheet (CQL)"
description: "CrowdStrike Query Language snippets for Falcon LogScale and Next-Gen SIEM: filters, aggregation, joins, and hunting queries."
permalink: /logscale
---

LogScale searches use the **CrowdStrike Query Language (CQL)**. FQL, the Falcon Query Language, is the separate filter syntax used by the Falcon APIs.

**Jump to:** [Filter](#filter) · [Aggregate](#aggregate) · [Time](#time) · [Fields](#work-with-fields) · [Joins and lookups](#joins-and-lookups) · [Hunting](#hunting-queries)

## Filter

| Goal | CQL |
| :--- | :--- |
| Free text, case-sensitive | `"failed password"` |
| Free text, any case | `/failed password/i` |
| Field match | `UserName = "svc-backup"` |
| Wildcard | `CommandLine = "*powershell*"` |
| Regex | `CommandLine = /-enc/i` |
| Field exists | `UserName = *` |
| Field is missing | `UserName != *` |
| In a subnet | `cidr(RemoteAddressIP4, subnet=["10.0.0.0/8", "192.168.0.0/16"])` |
| Not in a subnet | `!cidr(RemoteAddressIP4, subnet="10.0.0.0/8")` |

Filters next to each other are joined with `and`. Put tag filters such as `#event_simpleName` first.

## Aggregate

| Goal | CQL |
| :--- | :--- |
| Count events | `count()` |
| Count unique values (estimate) | `count(UserName, distinct=true)` |
| Group and count | `groupBy([UserName, ComputerName])` |
| Most common values | `top(UserName, limit=10)` |
| Rarest first | `groupBy(FileName) \| sort(_count, order=asc, limit=20)` |

After an aggregate, only its output is left. To calculate several things at once, pass them as a list:

```
groupBy(ComputerName, function=[count(), avg(Duration), max(Duration)])
```

`sort()` returns 200 rows unless you set `limit`.

## Time

```
timeChart(span=1h)
```

```
timeChart(series=UserName, span=15m, function=count())
```

```
bucket(span=1h, function=count())
```

`timeChart()` draws a chart. `bucket()` gives you the rows.

## Work with fields

**Extract with a named group**

```
regex("Error (?<code>\d+)", field=Message)
```

**Parse JSON, with a prefix on the new fields**

```
parseJson(Details, prefix="json.")
```

**Build a field**

```
format("%s\\%s", field=[Domain, UserName], as=FullUser)
```

**Lowercase into a new field**

```
user := lower(UserName)
```

## Joins and lookups

**Look up values in a CSV file**

```
match(file="bad_ips.csv", field=RemoteAddressIP4, column=ip, include=[threat])
```

**Join events with `defineTable()`**

Which PowerShell processes made network connections?

```
defineTable(
  query={#event_simpleName=ProcessRollup2 ImageFileName=/\\powershell\.exe$/i},
  include=[aid, TargetProcessId, CommandLine],
  name="ps"
)
| #event_simpleName=NetworkConnectIP4
| match(table="ps", field=[aid, ContextProcessId], column=[aid, TargetProcessId])
| table([ComputerName, CommandLine, RemoteAddressIP4, RemotePort])
```

A process is `TargetProcessId` in its own `ProcessRollup2` event, and `ContextProcessId` in the events it causes. `join()` also works, but CrowdStrike advises against using it in live queries.

## Hunting queries

**Encoded PowerShell**

```
#event_simpleName=ProcessRollup2
| ImageFileName=/\\(powershell|pwsh)\.exe$/i
| CommandLine=/\s-e(nc|ncodedcommand)?\s/i
| table([@timestamp, ComputerName, UserName, CommandLine])
```

**Rare parent and child pairs**

```
#event_simpleName=ProcessRollup2
| groupBy([ParentBaseFileName, FileName])
| sort(_count, order=asc, limit=20)
```

**Failed logons over time**

```
#event_simpleName=UserLogonFailed2
| timeChart(series=UserName, span=5m)
```

**Connections by country**

```
#event_simpleName=NetworkConnectIP4
| ipLocation(RemoteAddressIP4)
| groupBy(RemoteAddressIP4.country)
| sort(_count, order=asc, limit=20)
```

## Reference

- [CQL syntax](https://library.humio.com/crowdstrike-query-language/syntax.html)
- [CQL functions](https://library.humio.com/crowdstrike-query-language/functions.html)
- [CrowdStrike community queries](https://github.com/CrowdStrike/logscale-community-content)
