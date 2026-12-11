# 04 — Real-data DQL patterns

Queries executed successfully on a live environment. Adapt names and filters to what the scan found.
Tile queries never contain `from:`: every tile follows the dashboard timeframe (default 30 minutes). When you test a
query, add `, from:now()-30m` to its first command and the measurement tag at the end (see SKILL.md), then remove
both in the JSON. Use the user's timezone in `formatTimestamp`
(the examples use `UTC`).

## Pitfalls that cost iterations

- **Entity name:** metrics carry `dt.smartscape.host`, `dt.smartscape.process`, `dt.smartscape.frontend`.
  For the name: `getNodeName(dt.smartscape.host)`. Then drop the id (`fieldsRemove dt.smartscape.host`).
- **Comparing a Smartscape id with text** needs `toSmartscapeId("HOST-...")`, otherwise it returns nothing.
- **`smartscapeNodes` follows the timeframe:** a stopped entity disappears from a 30-minute dashboard.
  In the tile description say "entities seen in the selected timeframe"; the user widens the time selector to see
  older entities. (`from:` in a scan query is fine; in a tile query it is not.)
- **Metric keys with hyphens** need backticks: `` `sql-server.databases.size` ``.
- **Scalar vs series:** `timeseries ... scalar:true` returns one number (KPI, ranking, table). Without
  `scalar:true` it returns arrays (line charts). For a KPI from an array: `arrayAvg`, `arraySum`, `arrayMax`, `arrayLast`.
- **Several aggregations:** group them in braces: `timeseries {a = sum(...), b = avg(...)}`, `summarize {a = ..., b = ...}`.
- **Service response time** (`dt.service.request.response_time`) is in microseconds: divide by 1000 for ms.
- **Span duration** (`duration`) is in nanoseconds: `toDouble(duration) / 1000000.0` for ms.
- **Problems:** always `dedup display_id, sort:{timestamp desc}` and `dt.davis.is_duplicate == false`.
- **Vulnerabilities:** always `dedup {vulnerability.display_id, affected_entity.id}, sort:{timestamp desc}` on
  `VULNERABILITY_STATE_REPORT_EVENT`, then keep open and unmuted ones.
- **heatmap:** text axes. Format time with `formatTimestamp(..., format:"MM/dd HH'h'", timezone:"UTC")`.
- **barChart** is a time series. For categories use categoricalBarChart.
- Remove technical services from rankings: `filter not in(dt.service.name, {"<default>", "Requests to unmonitored hosts", "Requests to public networks"})`.

## Infrastructure (OneAgent metrics)

```dql
// Host availability (%)
timeseries {t = sum(dt.host.availability, scalar:true), u = sum(dt.host.availability, scalar:true, filter: availability.state == "up")}
| fieldsAdd Availability = 100.0 * u / t
| fields Availability
```
```dql
// Servers with OS and peak usage
timeseries {c = avg(dt.host.cpu.usage), m = avg(dt.host.memory.usage)}, by:{dt.smartscape.host}
| fieldsAdd Host = getNodeName(dt.smartscape.host), `Avg CPU (%)` = arrayAvg(c), `Peak CPU (%)` = arrayMax(c),
            `Avg memory (%)` = arrayAvg(m), `Peak memory (%)` = arrayMax(m)
| lookup [smartscapeNodes "HOST" | fields id, os.type], sourceField:dt.smartscape.host, lookupField:id, prefix:"h."
| fieldsAdd OS = if(h.os.type == "OS_TYPE_WINDOWS", "Windows", else: "Linux")
| fields Host, OS, `Avg CPU (%)`, `Peak CPU (%)`, `Avg memory (%)`, `Peak memory (%)`
| sort `Peak CPU (%)` desc
```
```dql
// Fullest disks
timeseries u = avg(dt.host.disk.used.percent), by:{dt.smartscape.host, dt.smartscape.disk}
| fieldsAdd Disk = concat(getNodeName(dt.smartscape.host), " ", getNodeName(dt.smartscape.disk)), Used = arrayLast(u)
| fields Disk, Used
| sort Used desc
| limit 12
```
```dql
// Top processes by CPU
timeseries {c = avg(dt.process.cpu.usage), m = avg(dt.process.memory.working_set_size)}, by:{dt.smartscape.process, dt.smartscape.host}
| fieldsAdd Process = getNodeName(dt.smartscape.process), Host = getNodeName(dt.smartscape.host),
            `Avg CPU (%)` = arrayAvg(c), `Memory (bytes)` = arrayAvg(m)
| fields Process, Host, `Avg CPU (%)`, `Memory (bytes)`
| sort `Avg CPU (%)` desc
| limit 15
```
Network: `dt.host.net.nic.bytes_rx` and `dt.host.net.nic.bytes_tx` with `by:{dt.smartscape.host}`.

## Databases

**Extension metrics** (find the keys with `metrics | filter startsWith(metric.key, "<prefix>.")`). MySQL example:
```dql
timeseries {SELECT = sum(mysql.statements.select.count), INSERT = sum(mysql.statements.insert.count),
            UPDATE = sum(mysql.statements.update.count), DELETE = sum(mysql.statements.delete.count)}
```
```dql
// Buffer pool hit ratio (gauge)
timeseries {req = sum(mysql.global_status.innodb_buffer_pool_read_requests, scalar:true),
            rd = sum(mysql.global_status.innodb_buffer_pool_reads, scalar:true)}
| fieldsAdd `Hit ratio` = if(req > 0, 100.0 * (1 - rd / req), else: 100.0), min_value = 0, max_value = 100
| fields `Hit ratio`, min_value, max_value
```
**Database calls made by applications** (spans, any technology; expensive: scans in proportion to the timeframe):
```dql
fetch spans
| filter isNotNull(db.system)
| summarize {Calls = count(), `Avg time (ms)` = avg(toDouble(duration)) / 1000000.0,
            `p95 (ms)` = percentile(toDouble(duration), 95) / 1000000.0, Failures = countIf(otel.status_code == "ERROR")},
            by:{Technology = db.system, Database = db.namespace, Server = server.address}
| sort Calls desc
```
Slowest statements: same `fetch`, `filter isNotNull(db.query.text)`, `summarize ... by:{Statement = db.query.text}`.

## Services

```dql
// Failure rate (%)
timeseries {r = sum(dt.service.request.count, scalar:true), f = sum(dt.service.request.failure_count, scalar:true)}
| fieldsAdd `Failure rate (%)` = if(r > 0, 100.0 * f / r, else: 0.0)
| fields `Failure rate (%)`
```
```dql
// p90 (ms)
timeseries p = percentile(dt.service.request.response_time, 90, scalar:true)
| fieldsAdd P90 = p / 1000.0
| fields P90
```
```dql
// Slowest endpoints
timeseries {r = sum(dt.service.request.count, scalar:true), m = avg(dt.service.request.response_time, scalar:true)}, by:{dt.service.name, endpoint.name}
| filter r > 50 and endpoint.name != "NON_KEY_REQUESTS"
| fields Service = dt.service.name, Endpoint = endpoint.name, Requests = r, `Avg response time (ms)` = m / 1000.0
| sort `Avg response time (ms)` desc
| limit 15
```

## Problems (Dynatrace Intelligence)

```dql
// Open problems now (table)
fetch dt.davis.problems
| dedup display_id, sort:{timestamp desc}
| filter dt.davis.is_duplicate == false and event.status == "ACTIVE"
| fieldsAdd `Duration (min)` = round(toDouble(now() - event.start) / 60000000000.0, decimals:0)
| sort event.start desc
| fields Problem = display_id, Name = event.name, Category = event.category, Start = event.start, `Duration (min)`,
         `Root cause` = root_cause_entity_name, Affected = arraySize(affected_entity_ids)
```
```dql
// Problems per category over time (barChart)
fetch dt.davis.problems
| dedup display_id, sort:{timestamp desc}
| filter dt.davis.is_duplicate == false
| makeTimeseries Problems = count(), by:{event.category}, time:event.start
```
Categories: `AVAILABILITY`, `ERROR`, `SLOWDOWN`, `RESOURCE_CONTENTION`, `CUSTOM_ALERT`.

## Vulnerabilities

Common base (repeat it in every tile):
```dql
fetch security.events
| filter event.type == "VULNERABILITY_STATE_REPORT_EVENT" and event.level == "ENTITY"
| dedup {vulnerability.display_id, affected_entity.id}, sort:{timestamp desc}
| filter vulnerability.resolution.status == "OPEN" and vulnerability.mute.status == "NOT_MUTED"
```
Continuations:
- By risk: `| filter vulnerability.risk.level == "HIGH" | summarize High = countDistinctExact(vulnerability.display_id)`
  (levels `CRITICAL`, `HIGH`, `MEDIUM`, `LOW`).
- Fix available: `| dedup vulnerability.display_id | summarize Fixable = countIf(vulnerability.is_fix_available == true)`.
- Internet-exposed: `| dedup vulnerability.display_id | summarize Exposed = countIf(vulnerability.davis_assessment.exposure_status == "PUBLIC_NETWORK")`.
- By technology: `| dedup vulnerability.display_id | summarize Vulnerabilities = count(), by:{Technology = vulnerability.technology}`.
- Most affected hosts: `| expand Host = related_entities.hosts.names | summarize Vulnerabilities = countDistinctExact(vulnerability.display_id), by:{Host}`.
- Prioritized list:
```dql
| summarize {Score = max(vulnerability.risk.score), Risk = takeFirst(vulnerability.risk.level),
            Title = takeFirst(vulnerability.title), CVE = takeFirst(vulnerability.references.cve),
            Component = takeFirst(affected_entity.vulnerable_component.name),
            Hosts = max(toLong(related_entities.hosts.count)),
            Exposure = takeFirst(vulnerability.davis_assessment.exposure_status)},
            by:{ID = vulnerability.display_id}
| sort Score desc
| limit 60
```
Status changes over time: `fetch security.events | filter event.type == "VULNERABILITY_STATUS_CHANGE_EVENT" |
makeTimeseries Changes = count(), by:{Status = vulnerability.resolution.status}`.

## Logs (expensive source: scans in proportion to the selected timeframe)

```dql
// Error %
fetch logs
| summarize {t = count(), e = countIf(in(loglevel, {"ERROR", "CRITICAL", "FATAL", "SEVERE", "EMERGENCY", "ALERT"}))}
| fieldsAdd `Errors (%)` = 100.0 * e / t
| fields `Errors (%)`
```
```dql
// Error heatmap host × 10 min
fetch logs
| filter in(loglevel, {"ERROR", "CRITICAL", "FATAL", "SEVERE", "EMERGENCY", "ALERT"})
| fieldsAdd Window = formatTimestamp(bin(timestamp, 10m), format:"HH:mm", timezone:"UTC")
| summarize Errors = count(), by:{Window, Host = host.name}
| sort Window asc
```
```dql
// HTTP responses per class (web server logs)
fetch logs
| filter isNotNull(http.response.status_code)
| fieldsAdd Class = concat(substring(toString(http.response.status_code), from:0, to:1), "xx")
| makeTimeseries Responses = count(), by:{Class}
```
```dql
// Most frequent error messages
fetch logs
| filter in(loglevel, {"ERROR", "CRITICAL", "FATAL"})
| fieldsAdd Message = substring(content, from:0, to:180)
| summarize {Occurrences = count(), Last = max(timestamp)}, by:{Host = host.name, Source = log.source, Message}
| sort Occurrences desc
| limit 25
```

## Frontends (RUM)

Prefer the `dt.frontend.*` metrics (free) over `fetch user.events` (expensive).
```dql
// Web Vitals: LCP p75 (ms); for INP use dt.frontend.web.page.interaction_to_next_paint
timeseries l = percentile(dt.frontend.web.page.largest_contentful_paint, 75, scalar:true)
| fields LCP = l
```
```dql
// Frontend table with volume, errors and Web Vitals
smartscapeNodes "FRONTEND"
| fields id, Frontend = name
| lookup [timeseries v = sum(dt.frontend.request.count, scalar:true), by:{dt.smartscape.frontend}],
         sourceField:id, lookupField:dt.smartscape.frontend, prefix:"r."
| lookup [timeseries v = sum(dt.frontend.error.count, scalar:true), by:{dt.smartscape.frontend}],
         sourceField:id, lookupField:dt.smartscape.frontend, prefix:"e."
| lookup [timeseries v = percentile(dt.frontend.web.page.largest_contentful_paint, 75, scalar:true), by:{dt.smartscape.frontend}],
         sourceField:id, lookupField:dt.smartscape.frontend, prefix:"l."
| fields Frontend, Requests = coalesce(r.v, 0), Errors = coalesce(e.v, 0), `LCP p75 (ms)` = l.v
| sort Requests desc
```
Other metrics: `dt.frontend.user_action.count`, `dt.frontend.user_action.duration`, dimensions `device.type`,
`browser.name`, `error.type`. Geography comes from `fetch user.events` (`geo.country.iso_code`,
`geo.region.iso_code`, `geo.city.name`); see `09-catalog-maps.md`.
