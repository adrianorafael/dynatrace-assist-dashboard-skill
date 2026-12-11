# 10 — Delivery checklist, import options and consumption report

## Before delivering (every item)

1. Every query was executed with Run query **in this environment**, on a 30-minute window, and returned records.
2. Every query result has the shape the visualization requires ("Result shape" section of catalogs 05 to 09).
3. Every field referenced in `visualizationSettings` (`recordField`, `field`, `dataMapping`, `identifier`) exists in
   the query result with exactly the same name and spelling.
4. Settings were copied from a catalog variation, with no invented keys.
5. Thresholds are calibrated with today's real value: the KPI color matches its title.
6. `version: 21`; every tile has a `layouts` entry with the same id; no row exceeds 24 columns; nothing overlaps.
7. Every data tile has a `description` with the calculation and the data origin.
8. The JSON is valid: double quotes, no trailing commas, query line breaks as `\n`, inner quotes as `\"`.
9. No text says "Davis"; no data was fabricated with `data record`, except reference tables (centroids).
10. At most ~16 data tiles, so the JSON fits in one response.
11. The name follows `dashboard-<objective>-by-assist` in the dashboard header and in the file name.
12. **Timeframe guardrails:** `settings.defaultTimeframe` is `now()-30m` → `now()`; no tile has a `timeframe`
    object; no tile query contains `from:` or `to:`; no title or label names a period.
13. **No tags in the JSON:** no tile query contains `by_assist_` (the tags are only for the test runs).
14. Every tile query was tested with its tile tag `by_assist_<objective>_r<N>_tile_<id>`, so the report can find it.

## Final response format

1. **Summary** (3 to 5 lines): what the dashboard shows and 2 or 3 real findings seen in the queries
   (e.g. "one disk is above 90% usage", "one service accounts for half of the failures").
2. **Limitations** (if any): tiles removed for lack of data.
3. **The whole JSON in a single code block** (` ```json `). Do not split it and do not abbreviate it with "...".
4. **How to import** (offer both options):

   **Option A: upload a file**
   1. Copy the block and save it as `dashboard-<objective>-by-assist.json` (the approved name).
   2. Open the **Dashboards** app → **Upload** and select the file.
   3. If the dashboard shows a different name after the upload, rename it to `dashboard-<objective>-by-assist`.

   **Option B: paste into a blank dashboard (no file needed)**
   1. In the **Dashboards** app, create a new blank dashboard.
   2. Open the dashboard menu and select **Edit JSON**.
   3. Replace the whole content with the copied JSON block and apply the change.
   4. Save the dashboard and rename it to `dashboard-<objective>-by-assist`.

   Then, for both options: check the tiles (the default timeframe is the last 30 minutes; use the dashboard time
   selector for a longer period) and, to share it, use **Share** → **People in your environment with the link**.
5. **Consumption report** (see below).
6. **Stop and ask:** "Do you want to adjust this dashboard or move on to the next one? Which one?"

Never generate the next dashboard without that answer.

## Consumption report

Built from the environment's query log, `dt.system.query_executions`. In both queries replace `<objective>` and
`<N>` with the values of this build (e.g. `kubernetes` and `1`). The measurement queries themselves scan nothing.

Entries take 1 to 2 minutes to appear in the log, and you cannot wait. Because tile runs are spread over the build,
most of them are already there when you deliver. **Reconcile:** compare the tiles returned by query 2 with the data
tiles in the JSON. If any is missing, list the missing tile ids, mark the report as **partial** and tell the user to
ask "consumption report" again in a minute (then run both queries again, with the same `<objective>` and `<N>`).

**1. What building this dashboard scanned** (scan and tile tests):

```dql
fetch dt.system.query_executions, from:now()-6h
| filter contains(query_string, "by_assist_<objective>_r<N>_")
| filter table != "dt.system.events"
| fieldsAdd Phase = if(contains(query_string, "by_assist_<objective>_r<N>_tile_"), "Tile tests", else: "Scan")
| summarize {Queries = countDistinct(query_id), `Scanned (GB)` = sum(toDouble(scanned_bytes)) / 1e9,
             `On-demand (GB)` = sum(toDouble(scanned_bytes.on_demand)) / 1e9,
             `Included (GB)` = sum(toDouble(scanned_bytes.included)) / 1e9}, by:{Phase, Table = table}
| sort Phase asc, `Scanned (GB)` desc
```

**2. What each dashboard refresh is expected to scan** (latest test run of each tile, on the 30-minute window):

```dql
fetch dt.system.query_executions, from:now()-6h
| filter contains(query_string, "by_assist_<objective>_r<N>_tile_")
| filter table != "dt.system.events"
| parse query_string, "DATA 'by_assist_<objective>_r<N>_tile_' INT:Tile"
| summarize {Scanned = sum(toDouble(scanned_bytes)), Run = max(timestamp), Tables = collectDistinct(table)}, by:{Tile, query_id}
| dedup Tile, sort:{Run desc}
| fieldsAdd `Scanned per refresh (GB)` = Scanned / 1e9, `Estimate at 24 h (GB)` = Scanned / 1e9 * 48
| fields Tile, Tables, `Scanned per refresh (GB)`, `Estimate at 24 h (GB)`
| sort Tile asc
```

Present the report as two short tables and a few lines:

| Phase | Table | Queries | Scanned (GB) | On-demand (GB) | Included (GB) |
|---|---|---|---|---|---|

| Tile | Title | Source | Per refresh, 30 min (GB) | If the user selects 24 h (GB) |
|---|---|---|---|---|

- **Build total:** sum of query 1. **Per refresh:** sum of query 2. Each opening of the dashboard, each manual
  refresh and each change of the time selector runs every tile once.
- **How it scales:** tiles on `metrics` and `smartscape` scan close to nothing at any timeframe. Tiles on `logs`,
  `spans`, `user.events`, `bizevents` and `security.events` scan roughly in proportion to the selected period
  (24 h ≈ 48 × the 30-minute value); point out the most expensive tiles by name.
- **On-demand vs included:** on-demand bytes are billed as query consumption; included bytes are covered by a
  retention plan with included queries. Do not convert to money: prices depend on the contract's rate card.
- The values are measurements of the test runs, so the real refresh can differ slightly (data volume changes during
  the day, and the platform may cache results).
- If `dt.system.query_executions` cannot be read (missing permission), say so, report the scanned bytes shown by
  Run query for each tile if they are available, and mark the report as partial. Never estimate without data.
