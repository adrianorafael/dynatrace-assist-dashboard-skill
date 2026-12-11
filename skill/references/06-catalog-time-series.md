# Time series and distributions: line, area, bar, band, heatmap and histogram

Catalog distilled from a Dynatrace visualization showcase: every variation below was executed and checked rendered on screen. Copy the `visualizationSettings` object of the variation that fits your data and change only the field names (`recordField`, `field`, `dataMapping`, `identifier`…) to the fields of your query. Do not invent keys that do not appear here.

Field names inside the settings (e.g. `availability_pct`, `service`, `requests`) come from the showcase; replace them with the aliases of your own query.

Timeframe guardrail: every tile follows the dashboard timeframe (default 30 minutes). Never add a tile `timeframe` or a `from:` to a tile query, and do not put a period in labels (e.g. "(7d)"); the variations that used their own timeframe were removed from this catalog.

## `lineChart`

**Result shape:** `timeframe` + `interval` + one or more arrays (output of `timeseries` or `makeTimeseries`). Up to ~6 readable series.

**Real-data example** (CPU per host over time):

```dql
timeseries CPU = avg(dt.host.cpu.usage), by:{dt.smartscape.host}
| fieldsAdd Host = getNodeName(dt.smartscape.host)
| fieldsRemove dt.smartscape.host
```

**Validated variations (19):**

- **Line · linear (default, 6 h)** — no settings: linear curve
  - `visualizationSettings`: `{}`
- **Line · smooth curve (6 h)** — chartSettings.curve = smooth
  - `visualizationSettings`: `{"chartSettings":{"curve":"smooth"}}`
- **Line · always show points** — chartSettings.pointsDisplay = always
  - result fields: `timeframe, interval, error_pct`
  - `visualizationSettings`: `{"chartSettings":{"pointsDisplay":"always"}}`
- **Line · one per service** — six series (by: service)
  - `visualizationSettings`: `{}`
- **Line · 100% proportion** — chartSettings.valueRepresentation = relative
  - `visualizationSettings`: `{"chartSettings":{"valueRepresentation":"relative"}}`
- **Line · legend at the bottom** — chartSettings.legend.position = bottom
  - `visualizationSettings`: `{"chartSettings":{"legend":{"position":"bottom","hidden":false}}}`
- **Line · legend on the right** — legend.position = right
  - `visualizationSettings`: `{"chartSettings":{"legend":{"position":"right","hidden":false}}}`
- **Line · hidden legend** — chartSettings.legend.hidden = true
  - `visualizationSettings`: `{"chartSettings":{"legend":{"position":"auto","hidden":true}}}`
- **Line · axis titles** — leftYAxisSettings.label + xAxisLabel visible
  - `visualizationSettings`: `{"chartSettings":{"leftYAxisSettings":{"label":"Latency","isLabelVisible":true},"xAxisLabel":"Hour","xAxisIsLabelVisible":true},"unitsOverrides":[{"identifier":"latency_ms","unitCategory":"time","baseUnit":"millisecond","displayUnit":null,"decimals":0,"suffix":"","delimiter":true,"added":1796149572447}]}`
- **Line · Y axis 0 to 5,000** — leftYAxisSettings min/max custom
  - `visualizationSettings`: `{"chartSettings":{"leftYAxisSettings":{"min":{"mode":"custom","value":0},"max":{"mode":"custom","value":5000}}}}`
- **Line · logarithmic Y axis** — leftYAxisSettings.scale = log
  - `visualizationSettings`: `{"chartSettings":{"leftYAxisSettings":{"scale":"log"}}}`
- **Line · threshold as line** — thresholdRules mode = line
  - result fields: `timeframe, interval, error_pct`
  - `visualizationSettings`: `{"coloring":{"thresholdRules":[{"colorMode":"single-color","color":"var(--dt-colors-charts-status-warning-default, #eea53c)","mode":"line","position":"left","strokeOnly":false,"value":1.3,"label":"Warning"},{"colorMode":"single-color","color":"var(--dt-colors-charts-status-critical-default, #c62239)","mode":"line","position":"left","strokeOnly":false,"value":1.8,"label":"Critical"}]}}`
- **Line · SLA ranges** — thresholdRules mode = range
  - result fields: `timeframe, interval, error_pct`
  - `visualizationSettings`: `{"coloring":{"thresholdRules":[{"colorMode":"single-color","color":"var(--dt-colors-charts-status-ideal-default, #2f6862)","mode":"range","position":"left","strokeOnly":false,"min":null,"max":1.3,"label":"OK"},{"colorMode":"single-color","color":"var(--dt-colors-charts-status-warning-default, #eea53c)","mode":"range","position":"left","strokeOnly":false,"min":1.3,"max":1.8,"label":"Warning"},{"colorMode":"single-color","color":"var(--dt-colors-charts-status-critical-default, #c62239)","mode":"range","position":"left","strokeOnly":false,"min":1.8,"max":null,"label":"Critical"}]}}`
- **Line · range outline only** — strokeOnly = true
  - result fields: `timeframe, interval, error_pct`
  - `visualizationSettings`: `{"coloring":{"thresholdRules":[{"colorMode":"single-color","color":"var(--dt-colors-charts-status-critical-default, #c62239)","mode":"range","position":"left","strokeOnly":true,"min":1.8,"max":null,"label":"Critical"}]}}`
- **Line · fireplace palette** — colorRules color-palette = fireplace
  - `visualizationSettings`: `{"coloring":{"colorRules":[{"colorMode":"color-palette","colorPalette":"fireplace","comparator":"= *value*","field":"DT.name","type":"string","value":""}]}}`
- **Line · highlight one series** — colorRules by series name (DT.name)
  - `visualizationSettings`: `{"coloring":{"colorRules":[{"colorMode":"single-color","color":"var(--dt-colors-charts-status-critical-default, #c62239)","comparator":"=","field":"DT.name","type":"string","value":"Payments"},{"colorMode":"single-color","color":"var(--dt-colors-charts-status-warning-default, #eea53c)","comparator":"=","field":"DT.name","type":"string","value":"Checkout"}]}}`
- **Line · single color** — colorRules single-color for all
  - `visualizationSettings`: `{"coloring":{"colorRules":[{"colorMode":"single-color","color":"#7C38A1","comparator":"= *value*","field":"DT.name","type":"string","value":""}]}}`
- **Line · series as area** — requests drawn as area
  - `visualizationSettings`: `{"chartSettings":{"seriesOverrides":[{"seriesId":["requests"],"override":{"geometry":"area"}}]}}`
- **Line · series as bar** — requests drawn as bar
  - `visualizationSettings`: `{"chartSettings":{"seriesOverrides":[{"seriesId":["requests"],"override":{"geometry":"bar"}}]}}`

## `areaChart`

**Result shape:** Same as lineChart.

**Real-data example** (Requests of the 8 busiest services):

```dql
timeseries Requests = sum(dt.service.request.count), by:{dt.service.name}
| fieldsAdd t = arraySum(Requests)
| sort t desc
| limit 8
| fieldsRemove t
```

**Validated variations (8):**

- **Area · simple** — one series
  - `visualizationSettings`: `{}`
- **Area · stacked by service** — six stacked series
  - `visualizationSettings`: `{}`
- **Area · 100% proportion** — valueRepresentation = relative
  - `visualizationSettings`: `{"chartSettings":{"valueRepresentation":"relative"}}`
- **Area · smooth curve (6 h)** — curve = smooth
  - `visualizationSettings`: `{"chartSettings":{"curve":"smooth"}}`
- **Area · hidden legend** — legend.hidden = true
  - `visualizationSettings`: `{"chartSettings":{"legend":{"position":"auto","hidden":true}}}`
- **Area · blue-steel palette** — colorRules palette
  - `visualizationSettings`: `{"coloring":{"colorRules":[{"colorMode":"color-palette","colorPalette":"blue-steel","comparator":"= *value*","field":"DT.name","type":"string","value":""}]}}`
- **Area · series as line** — errors as line
  - `visualizationSettings`: `{"chartSettings":{"seriesOverrides":[{"seriesId":["errors_x10"],"override":{"geometry":"line"}}]}}`
- **Area · threshold as line** — thresholdRules line
  - result fields: `timeframe, interval, error_pct`
  - `visualizationSettings`: `{"coloring":{"thresholdRules":[{"colorMode":"single-color","color":"var(--dt-colors-charts-status-critical-default, #c62239)","mode":"line","position":"left","strokeOnly":false,"value":1.8,"label":"Critical"}]}}`

## `barChart`

**Result shape:** Time series (same as lineChart). For values per category use categoricalBarChart.

**Real-data example** (Log lines per level (time series; barChart needs time)):

```dql
fetch logs
| makeTimeseries Lines = count(), by:{loglevel}
```

**Validated variations (8):**

- **Bar · hourly** — 1 h interval
  - `visualizationSettings`: `{}`
- **Bar · daily by service** — 24 h interval, stacked
  - `visualizationSettings`: `{}`
- **Bar · daily, proportional** — valueRepresentation = relative
  - `visualizationSettings`: `{"chartSettings":{"valueRepresentation":"relative"}}`
- **Bar · legend on the right** — legend.position = right
  - `visualizationSettings`: `{"chartSettings":{"legend":{"position":"right","hidden":false}}}`
- **Bar · fireplace palette** — colorRules palette
  - `visualizationSettings`: `{"coloring":{"colorRules":[{"colorMode":"color-palette","colorPalette":"fireplace","comparator":"= *value*","field":"DT.name","type":"string","value":""}]}}`
- **Bar · highlight one series** — colorRules per series
  - `visualizationSettings`: `{"coloring":{"colorRules":[{"colorMode":"single-color","color":"var(--dt-colors-charts-status-critical-default, #c62239)","comparator":"=","field":"DT.name","type":"string","value":"Payments"}]}}`
- **Bar · series as line** — errors as line
  - `visualizationSettings`: `{"chartSettings":{"seriesOverrides":[{"seriesId":["errors_x10"],"override":{"geometry":"line"}}]}}`
- **Bar · threshold range** — thresholdRules range
  - result fields: `timeframe, interval, error_pct`
  - `visualizationSettings`: `{"coloring":{"thresholdRules":[{"colorMode":"single-color","color":"var(--dt-colors-charts-status-critical-default, #c62239)","mode":"range","position":"left","strokeOnly":false,"min":1.8,"max":null,"label":"Critical"}]}}`

## `bandChart`

**Result shape:** Time series with 3 arrays: main series, lower and upper bound (mapped in `chartSettings.bandChartSettings`).

**Real-data example** (Response time: median with p10–p90 band (ms)):

```dql
timeseries {p10 = percentile(dt.service.request.response_time, 10),
            Median = percentile(dt.service.request.response_time, 50),
            p90 = percentile(dt.service.request.response_time, 90)}
| fieldsAdd p10 = p10[] / 1000.0, Median = Median[] / 1000.0, p90 = p90[] / 1000.0
```

**Validated variations (3):**

- **Band · default** — bandChartSettings lower/upper
  - `visualizationSettings`: `{"chartSettings":{"bandChartSettings":{"lower":"expected_min","upper":"expected_max"}},"dataMapping":{"min":"expected_min","max":"expected_max"}}`
- **Band · hidden legend** — legend.hidden + ms unit
  - `visualizationSettings`: `{"chartSettings":{"legend":{"position":"auto","hidden":true},"bandChartSettings":{"lower":"expected_min","upper":"expected_max"}},"dataMapping":{"min":"expected_min","max":"expected_max"},"unitsOverrides":[{"identifier":"latency_ms","unitCategory":"time","baseUnit":"millisecond","displayUnit":null,"decimals":0,"suffix":"","delimiter":true,"added":1796149572447},{"identifier":"expected_min","unitCategory":"time","baseUnit":"millisecond","displayUnit":null,"decimals":0,"suffix":"","delimiter":true,"added":1796149572447},{"identifier":"expected_max","unitCategory":"time","baseUnit":"millisecond","displayUnit":null,"decimals":0,"suffix":"","delimiter":true,"added":1796149572447}]}`
- **Band · threshold as line** — thresholdRules line
  - `visualizationSettings`: `{"chartSettings":{"bandChartSettings":{"lower":"expected_min","upper":"expected_max"}},"dataMapping":{"min":"expected_min","max":"expected_max"},"coloring":{"thresholdRules":[{"colorMode":"single-color","color":"var(--dt-colors-charts-status-critical-default, #c62239)","mode":"line","position":"left","strokeOnly":false,"value":300,"label":"Floor"}]}}`

## `heatmap`

**Result shape:** X axis and Y axis as text (or timeframe/range) + numeric value. Never a raw timestamp: format it with `formatTimestamp`.

**Real-data example** (CPU host × 5-minute slot (text axes; never a raw timestamp)):

```dql
timeseries c = avg(dt.host.cpu.usage), by:{dt.smartscape.host}, interval:5m
| fieldsAdd Host = getNodeName(dt.smartscape.host), start = timeframe[start], step = interval
| fieldsAdd z = iCollectArray(record(i = iIndex(), v = c[]))
| expand z
| fieldsAdd Time = formatTimestamp(start + toLong(z[i]) * step, format:"HH:mm", timezone:"UTC"), CPU = z[v]
| fields Time, Host, CPU
```

**Validated variations (8):**

- **Heatmap · day × hour** — text axes
  - `visualizationSettings`: `{"dataMapping":{"xAxis":"hour","yAxis":"day","bucketValue":"requests"}}`
- **Heatmap · time series** — makeTimeseries directly (X axis = time)
  - `visualizationSettings`: `{}`
- **Heatmap · green→red palette** — colorModeType.numericColorPalette
  - result fields: `city, day, error_pct`
  - `visualizationSettings`: `{"dataMapping":{"xAxis":"day","yAxis":"city","bucketValue":"error_pct"},"colorModeType":{"colorMode":"color-palette","numericColorPalette":"red-green-inverted"}}`
- **Heatmap · palette via colorRules** — colorRules color-palette = petrol (official example)
  - `visualizationSettings`: `{"coloring":{"colorRules":[{"colorMode":"color-palette","colorPalette":"petrol","field":"latency_ms","type":"array"}]}}`
- **Heatmap · Y axis title** — axes.yAxis.showLabel
  - `visualizationSettings`: `{"dataMapping":{"xAxis":"hour","yAxis":"service","bucketValue":"latency_ms"},"axes":{"yAxis":{"label":"Service","showLabel":true}}}`
- **Heatmap · axes on top and right** — xAxis.position = top, yAxis.position = right
  - result fields: `city, day, error_pct`
  - `visualizationSettings`: `{"dataMapping":{"xAxis":"day","yAxis":"city","bucketValue":"error_pct"},"axes":{"xAxis":{"position":"top"},"yAxis":{"position":"right"}}}`
- **Heatmap · reversed axes** — axes.*.reversed = true
  - `visualizationSettings`: `{"dataMapping":{"xAxis":"hour","yAxis":"day","bucketValue":"requests"},"axes":{"xAxis":{"reversed":true},"yAxis":{"reversed":true}}}`
- **Heatmap · no legend** — legend.showLegend = false
  - result fields: `city, day, error_pct`
  - `visualizationSettings`: `{"dataMapping":{"xAxis":"day","yAxis":"city","bucketValue":"error_pct"},"legend":{"showLegend":false}}`

## `histogram`

**Result shape:** A `range(value, width)` field + a numeric count.

**Real-data example** (Server span duration distribution (50 ms buckets)):

```dql
fetch spans
| filter span.kind == "server"
| fieldsAdd ms = toDouble(duration) / 1000000.0
| filter ms < 2000
| summarize Spans = count(), by:{Bucket = range(ms, 50)}
```

**Validated variations (3):**

- **Histogram · 50 ms buckets** — range(latency, 50), no settings
  - `visualizationSettings`: `{}`
- **Histogram · 20 ms buckets** — range(latency, 20)
  - `visualizationSettings`: `{}`
- **Histogram · titles and log scale** — histogram.xAxis/yAxis + scale log
  - `visualizationSettings`: `{"histogram":{"dataMappings":[{"rangeAxis":"latency_ms","valueAxis":"records"}],"xAxis":{"label":"Latency (ms)","isLabelVisible":true},"yAxis":{"label":"Records (log)","isLabelVisible":true,"scale":"log"}}}`
