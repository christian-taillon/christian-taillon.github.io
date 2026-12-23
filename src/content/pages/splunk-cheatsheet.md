---
layout: page
title: "Splunk Cheatsheet | Splunk Commands Reference"
description: "Copy-ready SPL snippets for log analysis, threat hunting, and SIEM operations."
permalink: /spl
---

Snippets that start with `|` go after your base search. New to SPL? Start with the [beginner guide](/spl-beginner).

**Jump to:** [Explore](#explore-your-data) · [Time](#time) · [Clean up fields](#clean-up-fields) · [Multivalue](#multivalue-fields) · [Hunt and enrich](#hunt-and-enrich) · [Visualize](#visualize)

## Explore your data

**Indexes that contain events**

```
| eventcount summarize=false index=*
| search count!=0
| dedup index
| fields - server
```

**Sourcetypes in an index**

```
| metadata type=sourcetypes index=foo
| foreach firstTime lastTime recentTime
    [ eval <<FIELD>>=strftime('<<FIELD>>', "%Y-%m-%d %H:%M:%S") ]
```

**Field summary with event coverage**

```
index=pa_log sourcetype="pan:traffic"
| fieldsummary
| eventstats max(count) as total
| eval event_coverage=round((count/total)*100, 2)."%"
```

**Alert volume per shift, day, and week**

Set `days` to match your time range and `shift_hours` to match your team.

```
| stats count by signature
| eval days=10, shift_hours=8
| eval per_shift=round(count/(days*24/shift_hours), 2)
| eval per_day=round(count/days, 2)
| eval per_week=round(count/(days/7), 2)
| sort - count
| table signature per_shift per_day per_week
| addcoltotals labelfield=signature label=Total
```

**Your user context**

```
| rest /services/authentication/current-context splunk_server=local
```

## Time

**Readable time**

```
| eval mytime=strftime(_time, "%Y-%m-%d %H:%M:%S")
```

**First and last time a value was seen**

```
| stats earliest(_time) as firstTime latest(_time) as lastTime by dest
| convert ctime(firstTime) ctime(lastTime)
```

**Time buckets for `stats`**

```
| eval day=strftime(_time, "%d %B")
| eval hour=strftime(_time, "%j %H")
| eval week=strftime(_time, "%U")
```

**Start of yesterday**

```
| eval yesterday=relative_time(now(), "-1d@d")
```

**Filter a lookup by time**

Uses the Enterprise Security incident review lookup as an example.

```
| inputlookup incident_review_lookup
| addinfo
| where time>=relative_time(now(), "-1d@d") AND time<=info_max_time
```

**Hosts not seen in 30 days**

Search a window longer than 30 days, or nothing can match.

```
| stats earliest(_time) as firstTime latest(_time) as lastTime by host
| where lastTime < relative_time(now(), "-30d")
| convert ctime(firstTime) ctime(lastTime)
```

## Clean up fields

**Lowercase every field**

```
| foreach * [ eval "<<FIELD>>"=lower('<<FIELD>>') ]
```

**Drop the domain from a hostname, leave IPs alone**

```
| eval dest=if(match(dest, "^\d{1,3}(\.\d{1,3}){3}$"), dest, mvindex(split(dest, "."), 0))
```

**Drop the domain from a Windows user**

```
| eval user=lower(replace(user, "^.*\\\\", ""))
```

**Group IPs by subnet**

```
| rex field=src_ip "^(?<net16>\d+\.\d+)\."
| rex field=src_ip "^(?<net24>\d+\.\d+\.\d+)\."
| stats count by net16 net24
```

## Multivalue fields

| Goal | SPL |
| :--- | :--- |
| Join values into one string | `eval foo_csv=mvjoin(foo, ", ")` |
| One row per value | `mvexpand foo` |
| Combine rows into one multivalue row | `mvcombine foo` |
| Pick the first value | `eval first=mvindex(foo, 0)` |
| Count values | `eval n=mvcount(foo)` |

## Hunt and enrich

**Reverse DNS**

```
| lookup dnslookup clientip as dest_ip OUTPUT clienthost as dest_host
```

**Resolve from an asset lookup instead of DNS**

Swap `tHostInfo` for your own lookup. The `$...$` values are dashboard tokens.

```
| inputlookup tHostInfo
| search src_ip="$IPADDRESS$" OR src_host="$HOSTNAME$"
```

**Combine two sources**

Try `stats` first. It scales better than `join`, and `join` silently drops results past the subsearch limits.

```
(index=proxy) OR (index=edr)
| stats values(url) as url values(process) as process by host
```

**Join, when you need it**

```
index=auth
| join type=left max=0 user
    [ search index=hr | fields user department ]
```

**Feed CVEs from IPS alerts into vulnerability data**

Corelight and Tenable are the examples here.

```
index=tenable
    [ search index=corelight earliest=-2h uid IN (123456789)
      | rex "(?<cve>CVE-\d{4}-\d{4,})"
      | dedup cve
      | table cve ]
```

**Split CPE 2.2 strings**

```
| rename installed_software{} as cpe
| mvexpand cpe
| eval part=split(cpe, ":")
| eval vendor=mvindex(part,2), product=mvindex(part,3), version=mvindex(part,4)
| table host vendor product version cpe
```

## Visualize

**Sankey, two stages**

```
| stats count by src_ip dest_port dest_ip
| appendpipe [ stats sum(count) as count by src_ip dest_port | rename src_ip as source, dest_port as target ]
| appendpipe [ stats sum(count) as count by dest_port dest_ip | rename dest_port as source, dest_ip as target ]
| search source=*
| fields source target count
```

For a third stage, add its field to the first `stats` and one more `appendpipe` for each new pair.

## Reference

- [Splunk search command reference](https://help.splunk.com/en/splunk-enterprise/search/spl-search-reference)
