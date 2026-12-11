# 03 — Dashboard JSON structure

The user imports the file through **Dashboards → Upload**. The file is the dashboard *content*, in the format below
(the same format the app exports with "Download").

## Skeleton

```json
{
  "version": 21,
  "variables": [],
  "tiles": {
    "0": {"type": "markdown", "content": "# dashboard-infrastructure-by-assist\n\nHealth of hosts and processes. Source: OneAgent metrics."},
    "1": {"type": "data", "title": "Average CPU (%)", "description": "Average of dt.host.cpu.usage across all hosts in the timeframe. Collected by OneAgent.",
          "query": "timeseries c = avg(dt.host.cpu.usage)\n| fieldsAdd CPU = arrayAvg(c)\n| fields CPU",
          "visualization": "singleValue",
          "visualizationSettings": {
            "singleValue": {"label": "Average CPU (%)", "recordField": "CPU", "alignment": "center",
                            "colorThresholdTarget": "background", "isIconVisible": true, "prefixIcon": "WarningIcon",
                            "sparklineSettings": {"isVisible": false}, "trend": {"isVisible": false, "trendType": "auto"}},
            "thresholds": [{"id": 1, "field": "CPU", "title": "", "isEnabled": true, "rules": [
              {"id": 0, "color": {"Default": "var(--dt-colors-charts-status-ideal-default, #2f6862)"}, "comparator": "≥", "label": "OK", "value": 0},
              {"id": 1, "color": {"Default": "var(--dt-colors-charts-status-warning-default, #eea53c)"}, "comparator": "≥", "label": "Warning", "value": 70},
              {"id": 2, "color": {"Default": "var(--dt-colors-charts-status-critical-default, #c62239)"}, "comparator": "≥", "label": "Critical", "value": 90}]}]
          },
          "querySettings": {}}
  },
  "layouts": {
    "0": {"x": 0, "y": 0, "w": 24, "h": 2},
    "1": {"x": 0, "y": 2, "w": 6, "h": 3}
  },
  "settings": {"defaultTimeframe": {"value": {"from": "now()-30m", "to": "now()"}, "enabled": true}}
}
```

## Rules

- `version` is always `21`.
- Tile ids are sequential numeric strings (`"0"`, `"1"`…). Every id in `tiles` has the **same** id in `layouts`.
- `layouts`: integer `x`, `y`, `w`, `h`; `x + w ≤ 24`; tiles do not overlap; every row adds up to 24.
- Data tile: `type: "data"`, `title`, `description`, `query`, `visualization`, `visualizationSettings` (object)
  and `querySettings` (object, usually `{}`).
- `description` is **mandatory** in this skill: what the number shows, how it is calculated and where it comes from
  (e.g. "Sum of dt.service.request.failure_count over dt.service.request.count. Collected by OneAgent on services.").
- The query is a JSON string: line breaks become `\n` and double quotes become `\"`. Backticks need no escaping.
- Markdown tile: `{"type": "markdown", "content": "..."}`. The `#` header is the dashboard name
  (`dashboard-<objective>-by-assist`); use `##` for sections.
- **Timeframe guardrail:** `settings.defaultTimeframe` is always `now()-30m` → `now()`, and every tile follows it.
  Never add a tile `timeframe` object and never put `from:`/`to:` in a tile query; the user widens the period with
  the dashboard time selector. Descriptions say "in the selected timeframe", not a fixed period.
- No measurement tag (`by_assist_...`) in the JSON queries: tags are only for the test runs.
- Variables: keep `variables: []` unless the user asks for filters.

## Threshold colors (design-system tokens)

| Level | Value |
|---|---|
| OK | `var(--dt-colors-charts-status-ideal-default, #2f6862)` |
| Warning | `var(--dt-colors-charts-status-warning-default, #eea53c)` |
| Critical | `var(--dt-colors-charts-status-critical-default, #c62239)` |

- **Higher is better** (availability, cache hit): rules `≥ 0` critical, `≥ warning` yellow, `≥ ok` green.
- **Lower is better** (errors, latency, CPU): rules `≥ 0` green, `≥ warning` yellow, `≥ critical` red.
- **Table:** yellow and red only, no base rule: a normal cell stays uncolored.
- **gauge and meterBar:** color comes from `coloring.colorRules`, not from `thresholds` (see `05-catalog-kpis.md`).
- Calibrate the values with the real query result, so the KPI shows the right color today.
- The exact `thresholds` and `coloring` formats are in the variations of catalogs 05 to 09. Copy them from there.

## singleValue icons

Use only names that appear in the app's icon picker: `SuccessIcon`, `WarningIcon`, `WarningFailedIcon`, `ErrorIcon`,
`CriticalIcon`, `AlertIcon`, `HeartIcon`, `MoneyIcon`, `AccountFilledIcon`, `GroupIcon`, `WorkflowIcon`,
`InternetIcon`, `DescriptionIcon`, `DatabaseIcon`, `StorageIcon`, `ServicesIcon`, `HostsIcon`, `ContainerIcon`,
`DataCenterFilledIcon`, `StopwatchIcon`, `DurationIcon`, `AIModelIcon`, `SecurityCriticalIcon`,
`SecurityResolvedIcon`, `ApplicationSecuritySignetIcon`, `ServiceLevelObjectivesIcon`.

Icon and background color only work with the keys **inside** `visualizationSettings.singleValue`
(`recordField`, `label`, `isIconVisible`, `prefixIcon`, `colorThresholdTarget`, `sparklineSettings`, `trend`) and
`thresholds` at the top level with `field` = the value field. Keys such as `showIcon` or `icon` at the top level are ignored.

## Units

Prefer putting the unit in the field name (`` `Avg response time (ms)` ``, `` `Failure rate (%)` ``). To format,
use `visualizationSettings.unitsOverrides`:

```json
[{"identifier": "Avg response time (ms)", "unitCategory": "time", "baseUnit": "millisecond", "displayUnit": null,
  "decimals": 0, "suffix": "", "delimiter": true}]
```

`unitCategory`/`baseUnit` pairs validated on screen: `time`/`millisecond`, `data`/`byte`, `percentage`/`percent`,
`unspecified`/`none` (plain number, with `delimiter: true` for thousands separators). Do not use other pairs.
