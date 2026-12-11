# 01 — Tenant scan

Goal: find out, with a few cheap queries, which data exists and which dashboards can be built.

## Cost rules (apply to the whole skill)

- **Free or almost free:** `smartscapeNodes`, `metrics` and `timeseries` (metrics). Prefer metrics whenever they exist.
- **Expensive:** `fetch logs`, `fetch spans`, `fetch user.events`, `fetch bizevents`. In the scan use
  `from:now()-15m` to `from:now()-30m`; tile tests always use `from:now()-30m`. Never more than 30 minutes on these
  sources. In large environments, 7 days of user events can scan hundreds of GB.
- **Tag every query** with `| fieldsAdd by_assist_<objective>_r<N>_scan = 1 | fieldsRemove by_assist_<objective>_r<N>_scan`
  so the consumption report can find it (see SKILL.md, "Consumption tags"). The examples below omit the tag.
- Use `summarize` and `limit`; never pull raw records "to see what they look like".
- Run query returns at most 1,000 records. Aggregate first.
- Run **at most 10 queries** in the scan. Skip the ones that do not serve the requested topic.

## Inventory queries

Run them in order and note the result. All of them were tested on a live environment.

**1. Monitored entities (free):** hosts, processes, services, frontends, databases, Kubernetes, cloud, etc.
```dql
smartscapeNodes "*"
| summarize Entities = count(), by:{type}
| sort Entities desc
| limit 40
```
How to read it: `HOST`, `PROCESS`, `DISK` → infrastructure. `SERVICE` → services. `FRONTEND` → frontends.
`DB_*` → databases. `K8S_*` → Kubernetes. `AWS_*`, `AZURE_*`, `GCP_*` → cloud.
`SYNTHETIC_*`, `HTTP_MONITOR*` → synthetic monitors.

**2. Metric families (free):** reveals extensions (e.g. `mysql.*`, `sql-server.*`, `oracle.*`).
```dql
metrics
| summarize Series = count(), by:{Prefix = splitString(metric.key, ".")[0]}
| sort Series desc
| limit 20
```
To list the keys of one family: `metrics | filter startsWith(metric.key, "mysql.") | summarize by:{metric.key} | limit 100`.

**3. Busiest services (free):**
```dql
timeseries r = sum(dt.service.request.count, scalar:true), by:{dt.service.name}
| sort r desc
| limit 15
| fields Service = dt.service.name, Requests = r
```
Note technical services that pollute rankings (e.g. `<default>`, `Requests to unmonitored hosts`,
`Requests to public networks`, caches) so you can filter them out later with `not in(dt.service.name, {...})`.

**4. Problems detected by Dynatrace Intelligence (cheap):**
```dql
fetch dt.davis.problems, from:now()-7d
| dedup display_id, sort:{timestamp desc}
| filter dt.davis.is_duplicate == false
| summarize Problems = count(), by:{event.status, event.category}
```

**5. Security (cheap):** if `VULNERABILITY_STATE_REPORT_EVENT` exists, a vulnerability dashboard is possible.
```dql
fetch security.events, from:now()-24h
| summarize Events = count(), by:{event.type, event.provider}
| sort Events desc
| limit 15
```

**6. Logs (expensive, short window):** levels, sources and hosts. Multiply lines by 4 to estimate hourly volume.
```dql
fetch logs, from:now()-15m
| summarize {Lines = count(), Sources = countDistinctExact(log.source), Hosts = countDistinctExact(host.name)}, by:{loglevel}
| sort Lines desc
```

**7. Spans and database calls (expensive, short window):**
```dql
fetch spans, from:now()-15m
| summarize Spans = count(), by:{span.kind, db.system}
| sort Spans desc
| limit 15
```

**8. Frontends with traffic (free, metrics):**
```dql
timeseries {a = sum(dt.frontend.user_action.count, scalar:true), r = sum(dt.frontend.request.count, scalar:true)}, by:{dt.smartscape.frontend}
| fields Frontend = getNodeName(dt.smartscape.frontend), Actions = a, Requests = r
| sort Requests desc
| limit 15
```

**9. Business events (expensive, short window):**
```dql
fetch bizevents, from:now()-30m
| summarize Events = count(), by:{event.provider, event.type}
| sort Events desc
| limit 15
```

## How to present the scan

A short table, without dumping the results:

| Domain | What exists | Possible dashboard |
|---|---|---|
| Infrastructure | 25 hosts, 300 processes, 60 disks (example) | yes |
| Databases | database extension (metric prefix) + database calls in spans | yes |
| Kubernetes | nothing | no |

Then suggest the order of the dashboards. The user picks the first one.
