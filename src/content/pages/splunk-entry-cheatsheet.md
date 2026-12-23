---
layout: page
title: "Splunk Beginner Cheatsheet"
description: "The handful of SPL commands that cover most first searches."
permalink: /spl-beginner
---

SPL reads left to right. Find events first, then pipe (`|`) them through commands.

```
index=main sourcetype=syslog error earliest=-1h latest=now
| stats count by host
| sort - count
```

## Find events

| Part | What it does | Example |
| :--- | :--- | :--- |
| `index` | Where the data is stored | `index=main` |
| `sourcetype` | The kind of data | `sourcetype=syslog` |
| Search terms | Text to look for | `error`, `"failed password"` |
| `field=value` | Match a field | `host=web01` |
| `earliest`, `latest` | Time range | `earliest=-24h latest=now` |

Always set an index and a time range. It's the easiest way to make a search faster.

## Filter and shape

| Command | What it does | Example |
| :--- | :--- | :--- |
| `where` | Filter with an expression | `where count > 10` |
| `eval` | Create or change a field | `eval mb=round(bytes/1024/1024, 2)` |
| `table` | Show only these columns | `table _time host user` |
| `sort` | Sort, `-` for descending | `sort - count` |
| `dedup` | Keep the first event per value | `dedup host` |

In `where`, quote text values: `where host="web01"`. Without quotes, Splunk reads the value as a field name.

## Count and summarize

| Command | What it does | Example |
| :--- | :--- | :--- |
| `stats` | Count, sum, average, and more | `stats count avg(bytes) by host` |
| `timechart` | Trend over time | `timechart span=1h count by host` |
| `chart` | Table ready for a chart | `chart count over host by status` |
| `top` | Most common values | `top limit=10 host` |
| `rare` | Least common values | `rare limit=10 process` |

## Subsearches

The search in brackets runs first and feeds its results to the outer search. This finds errors from the noisiest host:

```
index=main sourcetype=syslog error
    [ search index=main sourcetype=syslog error
      | top limit=1 host
      | fields host ]
```

Keep the `fields host` line. `top` also returns `count` and `percent`, and the outer search would try to match those too.

## Save it

- **Report:** a search saved for reuse.
- **Scheduled report:** a report that runs on a timer.
- **Alert:** a saved search that acts when its results meet a condition.

Next: the [Splunk cheatsheet](/spl).
