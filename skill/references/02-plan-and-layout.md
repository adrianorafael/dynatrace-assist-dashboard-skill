# 02 — Plan and layout of one dashboard

## Naming

The name is **`dashboard-<objective>-by-assist`**, used for the dashboard, its markdown header and the JSON file.

- `<objective>`: 1 to 3 English words that state what the dashboard is for, lowercase, hyphen-separated.
- Examples: `dashboard-kubernetes-by-assist`, `dashboard-infrastructure-by-assist`, `dashboard-databases-by-assist`,
  `dashboard-services-by-assist`, `dashboard-vulnerabilities-by-assist`, `dashboard-log-errors-by-assist`,
  `dashboard-web-vitals-by-assist`, `dashboard-cockpit-by-assist`.
- Before proposing a name, use the document search tool to check whether a dashboard with that name already exists.
  If it does, make the objective more specific (e.g. `dashboard-kubernetes-production-by-assist`).

## Plan template (show exactly this; stop for approval unless the user chose direct creation)

1. **Name:** `dashboard-<objective>-by-assist`.
2. **Question the dashboard answers** (1 sentence) and **audience** (operations, management, security…).
3. **Default timeframe:** always the last 30 minutes, and every tile follows it (guardrail: no tile has its own
   timeframe). The user widens the period with the time selector. Mention the most expensive sources in the plan.
4. **Tile table:**

| # | Section | Title | Question | Visualization | Source (metric/table) | w × h |
|---|---|---|---|---|---|---|

5. **What was left out and why** (e.g. "no sessions: the metric has no data in this environment").
6. Closing line, depending on the mode chosen in step 0:
   - *Review the plan first:* **"Do you approve this plan? Shall I generate the JSON?"**, then stop.
   - *Create directly:* **"Plan approved automatically (direct creation)."**, then continue with the build in the
     same response, without asking.

Size: **10 to 16 data tiles** + 1 to 4 markdown tiles. More than that makes the JSON too long for one response.

## Structure that tells a story

1. **Header** (markdown, w=24, h=2): the dashboard name, what it shows and where the data comes from.
2. **KPI row** (singleValue, h=3): 4 to 6 numbers that answer "is everything OK?", colored by threshold.
3. **Trend** (line/area/bar, h=6): how the KPIs behaved over the timeframe.
4. **Where the problem is** (categoricalBar, topList, honeycomb, heatmap, treemap): ranking and concentration.
5. **Details to act on** (table): a list of what to investigate, worst first.

## Suggested sections per topic

| Topic | KPIs | Trend | Where | Details |
|---|---|---|---|---|
| Infrastructure | hosts, availability, average CPU and memory, resource problems | CPU and memory per host | host × hour heatmap, fullest disks, CPU honeycomb | servers with peaks, top processes |
| Databases | availability, queries, slow queries, connections (extension metrics) | statements by type, connections | size per database, calls per technology (spans) | slowest statements, databases and servers called |
| Services | requests, failure rate, median and p90, open problems | requests per service, p10–p90 band | services with most failures, volume × latency | service table, slow endpoints, recent problems |
| Vulnerabilities | critical, high, medium, low, fix available, internet-exposed | status changes | by risk, by technology, Dynatrace Intelligence assessment, hosts | prioritized list by score |
| Logs | lines, errors, error %, sources | volume per level, errors per host | error heatmap, HTTP responses per class, 5xx per source | most frequent error messages, URLs with 5xx |
| Frontends | frontends, user actions, requests, errors, LCP and INP p75 | actions per frontend, errors per frontend | LCP per frontend, device, browser | frontend table with Web Vitals, errors by type |
| Kubernetes | clusters, nodes, pods, restarts, OOM kills | CPU/memory per workload | pods per namespace, restarts per workload | workloads with problems |
| Cockpit | 1 KPI per domain (problems, hosts, services, vulnerabilities, frontends) | requests and failures | CPU honeycomb, services with most failures | open problems now |

## Grid

- 24 columns. Each row adds up to 24 (e.g. 6+6+6+6, 8+8+8, 12+12, 16+8, 24).
- Heights: KPI 3; charts 6; tables 7 to 9; section markdown 1 or 2.
- Reading order top to bottom, left to right, following the story above.
- For a cockpit that links to other dashboards, add a markdown tile with the links (a dashboard link is its URL in
  the Dashboards app; ask the user for the URLs of the dashboards already imported).

## Choosing the visualization

| Question | Visualization |
|---|---|
| One number and whether it is good | singleValue with threshold background |
| Rate against a 0–100 target | gauge or meterBar |
| Evolution over time | lineChart (≤ 6 series), areaChart (volume), barChart (counts per hour/day) |
| Median with a band | bandChart |
| Pattern per hour × item | heatmap |
| Duration distribution | histogram |
| Ranking | categoricalBarChart (horizontal) or topList |
| Simple composition (≤ 6 parts) | donutChart or pieChart |
| Hierarchy (group → item) | treemap |
| Health of many items | honeycomb |
| Relationship between two measures | scatterplot |
| List to act on | table, with yellow/red alerts only |
| Geography | bubbleMap (regions) or choropleth (countries) |

Do not use `raw` or `nodeGraph`.
