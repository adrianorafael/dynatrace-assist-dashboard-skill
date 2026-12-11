# Real-data Dashboard Builder for Dynatrace

🌐 **Project page:** https://adrianorafael.github.io/dynatrace-assist-dashboard-skill/

A **skill for [Dynatrace Assist](https://docs.dynatrace.com/latest/intelligence/chat-with-dynatrace-assist)**,
distributed through the **[Dynatrace Knowledge Base](https://docs.dynatrace.com/latest/intelligence/agent-studio)**.
You upload it once; from then on, you ask Assist for a dashboard and it builds one from the data your own
Dynatrace environment already collects: it scans what is monitored, plans the tiles, validates every DQL query
on a 30-minute window and hands back a ready-to-import dashboard JSON plus a report of how much data the
dashboard will scan.

It runs **entirely inside Dynatrace**: no internet access, no external research, no data leaves the
environment, and nothing is fabricated.

> ⚠️ **Disclaimer**
>
> This skill is provided by the developer with **no affiliation with Dynatrace** and
> **no responsibility** for any failures, issues, or consumption of resources and
> licenses. It is a **study version with no official support**.
>
> Deciding to download and install it in your environment is **at the user's own risk**.
> You are equally free to improve and expand its features.

## Overview

| | |
|---|---|
| **What it is** | A *custom skill* (a `SKILL.md` plus 10 reference files) for the Dynatrace Knowledge Base, packaged as a zip you build from `skill/`. |
| **Who runs it** | [Dynatrace Assist](https://docs.dynatrace.com/latest/intelligence/chat-with-dynatrace-assist), the chat assistant inside Dynatrace. Per the Knowledge Base documentation, custom skills are available in Assist only. |
| **What it produces** | One dashboard per conversation turn, named `dashboard-<objective>-by-assist` (e.g. `dashboard-kubernetes-by-assist`), as a version-21 dashboard JSON. |
| **What it does not do** | It does not save anything in the environment. Assist's platform access is read-only, so you import the JSON yourself (two ways, below). |
| **License** | [MIT](LICENSE): free to use, copy, modify and share. |
| **Current version** | `0.1.2` (see [CHANGELOG](CHANGELOG.md)) |

### How it works, step by step

1. **Asks how to proceed:** review the plan first, or create the dashboard directly (the plan is still shown, and
   treated as approved).
2. **Scans** the environment with a few cheap queries (entities, metric families, services, problems, security,
   logs, spans, frontends, business events) and reports which domains have data and which do not.
3. **Plans one dashboard:** name, the question it answers, the tile table (visualization, source, size). In
   review mode it stops until you approve.
4. **Builds:** every tile query is executed with Assist's *Run query* on a 30-minute window; tiles without data
   are dropped and reported. Visualization settings are copied from a catalog of 198 validated variations.
5. **Delivers:** a short summary with real findings, the whole JSON in one code block, two import instructions
   and the **consumption report**. Then it stops and asks which dashboard comes next.

It always builds **one dashboard at a time**, even when you ask for several.

## Table of Contents

- [Prerequisites](#prerequisites)
- [Installation](#installation)
- [Using it](#using-it)
- [Importing the generated dashboard](#importing-the-generated-dashboard)
- [What the skill enforces](#what-the-skill-enforces)
- [Query cost & consumption (DPS)](#query-cost--consumption-dps)
- [Important behaviors and known limitations](#important-behaviors-and-known-limitations)
- [Repository structure](#repository-structure)
- [Contributing and releases](#contributing-and-releases)

## Prerequisites

- A Dynatrace SaaS environment (3rd generation) with **Dynatrace Assist** and the **Knowledge Base** available
  to your user.
- Permission to upload a skill to the Knowledge Base.
- Data in Grail worth showing (hosts, services, logs, frontends…). The skill reports honestly when a domain has
  none.
- Permission to read the tables the dashboard will use. For the consumption report, also permission to read
  `dt.system.query_executions`; without it the report is marked partial.

## Installation

1. Clone or download this repository and build the upload package (a zip is not versioned here):
   ```bash
   cd skill && mkdir -p ../dist && rm -f ../dist/real-data-dashboard-builder.zip && zip -X ../dist/real-data-dashboard-builder.zip SKILL.md references/*.md
   ```
2. In Dynatrace, open the **Knowledge Base** and upload `dist/real-data-dashboard-builder.zip` as a skill.
3. Keep the skill enabled.

The zip layout matters: `SKILL.md` at the root and the 10 reference files in a `references/` folder below it. The
Knowledge Base only accepts references that sit in a folder below `SKILL.md`; files beside it are skipped.

```
SKILL.md
references/01-tenant-scan.md … references/10-delivery-checklist.md
```

The skill name `real-data-dashboard-builder` is unique and **permanent** once created in the Knowledge Base. If
you upload a new version, remove or update the previous skill first.

## Using it

Open Dynatrace Assist and ask in any language. Naming the skill in the prompt, as below, makes sure Assist uses it. Assist answers in the language you write in; dashboard names and
tile titles are in English so that global teams can share them.

### Example prompts

| Goal | Prompt |
|---|---|
| **Databases** | `Use the skill real-data-dashboard-builder and create a dashboard for the databases monitored in this tenant.` |
| **Infrastructure, no plan review** | `Build an infrastructure dashboard using the skill real-data-dashboard-builder with hosts, disks and processes. Create it directly, no plan review.` |
| **Kubernetes, plan first** | `Use the skill real-data-dashboard-builder to build a Kubernetes dashboard. Show me the plan first.` |
| **Logs** | `Use the skill real-data-dashboard-builder to create a logs dashboard focused on errors by host and by source.` |
| **Frontends** | `Use the skill real-data-dashboard-builder to build a dashboard for my web frontends: traffic, errors and Web Vitals.` |
| **Security** | `Use the skill real-data-dashboard-builder to create a vulnerabilities dashboard: open findings by severity and the most affected entities.` |
| **Overall view** | `Use the skill real-data-dashboard-builder to build an overall cockpit dashboard for this environment.` |
| **Not sure where to start** | `What dashboards can real-data-dashboard-builder skill build from the data in this environment?` |

Tips:
- Say **"create it directly"** to skip the plan review, or **"show me the plan first"** to approve the tiles before the
  JSON is generated. If you say neither, the skill asks.
- The skill builds **one dashboard per turn**. When you ask for several, it proposes an order and starts with the first.
- After the JSON, reply with an adjustment ("replace the logs tile with a metric", "add a table of the slowest
  endpoints") or with the name of the next dashboard.
- Ask **"consumption report"** again a minute later if the first report came back partial.

## Importing the generated dashboard

Assist cannot save dashboards, so it returns the JSON. Two ways to import it:

**Option A: upload a file**
1. Save the JSON as `dashboard-<objective>-by-assist.json`.
2. **Dashboards** app → **Upload** → select the file.
3. Rename the dashboard if the name differs.

**Option B: paste into a blank dashboard**
1. In the **Dashboards** app, create a new blank dashboard.
2. Open the dashboard menu → **Edit JSON**.
3. Replace the whole content with the JSON, apply, save and rename it.

To share it: **Share** → **People in your environment with the link**.

## What the skill enforces

| Rule | Why |
|---|---|
| **Real data only** | Every query reads `timeseries`, `fetch`, `smartscapeNodes` or `metrics`. No `data record(...)` fabrication (the only exception is a fixed reference table, such as region centroids for a map). |
| **One dashboard at a time** | The plan, the validation and the consumption report are per dashboard. |
| **Every query is executed before it ships** | A tile that fails or returns nothing is removed and reported. |
| **30-minute guardrail** | The dashboard opens on the last 30 minutes; every tile follows the dashboard timeframe (no tile has its own); every test query runs on the same 30-minute window. |
| **No invented settings** | `visualizationSettings` are copied from the catalog (`references/05` to `09`), with only field names and labels changed. |
| **Consumption is measured, not guessed** | Test queries carry a neutral tag so the report can read their scanned bytes from the query log. |
| **Naming** | `dashboard-<objective>-by-assist`, checked for uniqueness before proposing. |

## Query cost & consumption (DPS)

> ⚠️ **Read this before using the skill in a production environment.** Building a dashboard makes Assist run live
> DQL queries against Grail, and the dashboard you import runs them again every time it is opened or refreshed.
> That consumes Dynatrace Platform Subscription (DPS) budget. Understand and measure it to avoid surprises on
> your bill.

The skill is built to keep this small, and to **tell you the number** at the end of every dashboard.

**What drives cost**

| Factor | Effect | Notes |
|---|---|---|
| **Source table of each tile** | 🔴 **Dominant** | `logs`, `spans`, `user.events`, `bizevents` and `security.events` scan data in proportion to the timeframe. `metrics` and `smartscape` are close to free. |
| **Dashboard timeframe** | 🟠 High | The skill sets 30 minutes as default. Selecting 24 h makes expensive tiles scan roughly 48 times more. |
| **Opens and refreshes** | 🟠 Linear | Each open, manual refresh and time-selector change runs every tile once. |
| **Number of users and tabs** | 🟠 Linear | Each open dashboard queries independently. |
| **Data volume** | Environment-dependent | More records in the window means more GB scanned. |

**Formula**

```
GB per month ≈ GB_per_refresh × refreshes_per_day × days × concurrent_users
cost         ≈ GB per month × your DPS "Grail Query – data analyzed" rate
```

Illustrative scenarios for a dashboard whose expensive tiles scan **2 GB per refresh** at 30 minutes (your number
will differ; the skill measures yours):

| Scenario | Refreshes / month | GB scanned | Note |
|---|---|---|---|
| Opened 10 times a day by 1 person | ~300 | ~600 GB | Moderate |
| Opened 10 times a day by 5 people | ~1,500 | ~3 TB | ⚠️ Watch this |
| Same, but users select 24 h | ×48 on expensive tiles | — | ⚠️ Very high |

The dollar amount depends entirely on your contract's rate card, so **measure before relying on estimates**. The
skill never prints a currency figure.

**How the skill measures it.** Each test query carries a no-op tag, a field that is added and removed at the end
(`| fieldsAdd by_assist_<objective>_r<N>_tile_<id> = 1 | fieldsRemove …`). The environment's query log keeps field
names, so the consumption report finds the runs and sums `scanned_bytes`. These are the two queries the skill
runs for the report (replace `<objective>` and `<N>`):

```dql
// 1. What building the dashboard scanned
fetch dt.system.query_executions, from:now()-6h
| filter contains(query_string, "by_assist_<objective>_r<N>_")
| filter table != "dt.system.events"
| fieldsAdd Phase = if(contains(query_string, "by_assist_<objective>_r<N>_tile_"), "Tile tests", else: "Scan")
| summarize {Queries = countDistinct(query_id), `Scanned (GB)` = sum(toDouble(scanned_bytes)) / 1e9,
             `On-demand (GB)` = sum(toDouble(scanned_bytes.on_demand)) / 1e9,
             `Included (GB)` = sum(toDouble(scanned_bytes.included)) / 1e9}, by:{Phase, Table = table}
| sort Phase asc, `Scanned (GB)` desc
```

```dql
// 2. What each dashboard refresh is expected to scan (latest test of each tile, 30 minutes)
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

**How to reduce it**

- Keep the 30-minute default; widen the timeframe only when you need to.
- Prefer metric-based tiles over `logs`/`spans` tiles where a metric exists (the skill already prefers them).
- Ask the skill to drop or replace the most expensive tiles named in its report.
- Avoid leaving many dashboard tabs open.
- Confirm real aggregates in **Account Management → Cost & usage → Grail Query**.

## Important behaviors and known limitations

- **Assist is read-only.** The skill cannot publish the dashboard; you import the JSON (two ways above). Publishing
  automatically would need a write path that the Assist documentation does not describe.
- **The consumption report can lag.** The query log takes 1 to 2 minutes to show a query, and Assist cannot wait.
  The skill reconciles the tiles it found against the tiles in the JSON; if some are missing it says the report
  is *partial* and asks you to request "consumption report" again a minute later.
- **Not all behavior is verified end to end inside Assist.** The DQL examples and the measurement queries were
  executed on a live environment, but I have not confirmed that (a) queries run by Assist always appear in
  `dt.system.query_executions`, (b) every Assist user can read that table, or (c) the Knowledge Base accepts the
  largest reference files (the biggest is about 31 KB; the documentation states no size limit). If the report
  cannot be built, the skill says so and marks it partial.
- **Assist may ask for confirmation** when a request needs many tool calls (the documentation mentions a
  confirmation above 20 tool calls). Building one dashboard involves many `Run query` calls.
- **Maps use reference data.** The `bubbleMap` example embeds a small centroid table for one country as fixed
  reference data. Replace it with the regions you need; `choropleth` by country code works anywhere.
- **Business events, spans and logs depend on your data.** Domains with no data are reported, not invented.

## Repository structure

```
dynatrace-assist-dashboard-skill/
├── skill/
│   ├── SKILL.md                      # workflow, rules, guardrails, consumption tags
│   └── references/
│       ├── 01-tenant-scan.md         # inventory queries and cost rules
│       ├── 02-plan-and-layout.md     # naming, plan template, sections per topic, grid
│       ├── 03-json-structure.md      # dashboard JSON skeleton, colors, icons, units
│       ├── 04-real-data-dql.md       # real-data DQL per domain and common pitfalls
│       ├── 05-catalog-kpis.md        # singleValue, gauge, meterBar
│       ├── 06-catalog-time-series.md # line, area, bar, band, heatmap, histogram
│       ├── 07-catalog-categories.md  # categorical bar, pie, donut, topList, treemap, honeycomb, scatterplot
│       ├── 08-catalog-tables.md      # table, recordView
│       ├── 09-catalog-maps.md        # bubbleMap, dotMap, connectionMap, choropleth
│       └── 10-delivery-checklist.md  # final checks, import options, consumption report
├── docs/                             # GitHub Pages project page
├── CHANGELOG.md
└── README.md
```

The visualization catalogs (198 variations) were distilled from a showcase dashboard in which every tile was
executed and inspected on screen; variations without a visible effect, and the ones that used a tile-specific
timeframe, were left out. The tooling that regenerates them depends on a private showcase and is not part of
this repository.

## Contributing and releases

The project is under the [MIT license](LICENSE): you are free to use it, fork it, improve it and adapt it. Each release bumps the version in the [CHANGELOG](CHANGELOG.md),
this README and the project page together. Keep the `.md` references inside `skill/references/` and cited from
`SKILL.md`, and keep every DQL example executable.

---

Not affiliated with, endorsed by, or supported by Dynatrace. Provided "as is" for study and demonstration
purposes. Dynatrace and the Dynatrace logo are trademarks of Dynatrace LLC.
