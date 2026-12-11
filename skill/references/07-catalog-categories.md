# Categories and proportions: categoricalBar, pie, donut, topList, treemap, honeycomb and scatterplot

Catalog distilled from a Dynatrace visualization showcase: every variation below was executed and checked rendered on screen. Copy the `visualizationSettings` object of the variation that fits your data and change only the field names (`recordField`, `field`, `dataMapping`, `identifier`…) to the fields of your query. Do not invent keys that do not appear here.

Field names inside the settings (e.g. `availability_pct`, `service`, `requests`) come from the showcase; replace them with the aliases of your own query.

Timeframe guardrail: every tile follows the dashboard timeframe (default 30 minutes). Never add a tile `timeframe` or a `from:` to a tile query, and do not put a period in labels (e.g. "(7d)"); the variations that used their own timeframe were removed from this catalog.

## `categoricalBarChart`

**Result shape:** 1 text (category) + one or more scalar numbers, no arrays. Order with `sort`.

**Real-data example** (Services with the most failures):

```dql
timeseries f = sum(dt.service.request.failure_count, scalar:true), by:{dt.service.name}
| filter f > 0
| fields Service = dt.service.name, Failures = f
| sort Failures desc
| limit 10
```

**Validated variations (16):**

- **Categorical bar · horizontal** — layout = horizontal
  - `visualizationSettings`: `{"chartSettings":{"categoricalBarChartSettings":{"categoryAxis":["service"],"valueAxis":["revenue"],"layout":"horizontal"}}}`
- **Categorical bar · vertical** — layout = vertical
  - `visualizationSettings`: `{"chartSettings":{"categoricalBarChartSettings":{"categoryAxis":["service"],"valueAxis":["revenue"],"layout":"vertical"}}}`
- **Categorical bar · stacked** — groupMode = stacked
  - `visualizationSettings`: `{"chartSettings":{"categoricalBarChartSettings":{"categoryAxis":["service"],"valueAxis":["success_total","errors_x20"],"layout":"vertical","groupMode":"stacked"}}}`
- **Categorical bar · grouped** — groupMode = grouped
  - `visualizationSettings`: `{"chartSettings":{"categoricalBarChartSettings":{"categoryAxis":["service"],"valueAxis":["success_total","errors_x20"],"layout":"vertical","groupMode":"grouped"}}}`
- **Categorical bar · 100% proportion** — scale = relative
  - `visualizationSettings`: `{"chartSettings":{"categoricalBarChartSettings":{"categoryAxis":["service"],"valueAxis":["success_total","errors_x20"],"layout":"horizontal","groupMode":"stacked","scale":"relative"}}}`
- **Categorical bar · subcategory** — subcategory = region
  - `visualizationSettings`: `{"chartSettings":{"categoricalBarChartSettings":{"categoryAxis":["service"],"valueAxis":["requests"],"layout":"horizontal","groupMode":"stacked","subcategory":"region"}}}`
- **Categorical bar · vertical labels** — categoryAxisTickLayout = vertical
  - `visualizationSettings`: `{"chartSettings":{"categoricalBarChartSettings":{"categoryAxis":["route"],"valueAxis":["requests"],"layout":"vertical","categoryAxisTickLayout":"vertical"}}}`
- **Categorical bar · log scale** — valueAxisScale = log
  - `visualizationSettings`: `{"chartSettings":{"categoricalBarChartSettings":{"categoryAxis":["service"],"valueAxis":["revenue"],"layout":"vertical","valueAxisScale":"log"}}}`
- **Categorical bar · axis titles** — categoryAxisLabel/valueAxisLabel
  - `visualizationSettings`: `{"chartSettings":{"categoricalBarChartSettings":{"categoryAxis":["service"],"valueAxis":["revenue"],"layout":"horizontal","categoryAxisLabel":"Service","isCategoryLabelVisible":true,"valueAxisLabel":"Revenue ($)","isValueLabelVisible":true}}}`
- **Categorical bar · no axis titles** — isCategoryLabelVisible/isValueLabelVisible = false
  - `visualizationSettings`: `{"chartSettings":{"categoricalBarChartSettings":{"categoryAxis":["service"],"valueAxis":["revenue"],"layout":"horizontal","categoryAxisLabel":"","isCategoryLabelVisible":false,"valueAxisLabel":"","isValueLabelVisible":false}}}`
- **Categorical bar · bounds 0–2** — min/max custom
  - result fields: `service, error_pct`
  - `visualizationSettings`: `{"chartSettings":{"categoricalBarChartSettings":{"categoryAxis":["service"],"valueAxis":["error_pct"],"layout":"vertical","min":{"mode":"custom","value":0},"max":{"mode":"custom","value":2}}}}`
- **Categorical bar · hidden legend** — legend.hidden = true
  - `visualizationSettings`: `{"chartSettings":{"categoricalBarChartSettings":{"categoryAxis":["service"],"valueAxis":["success_total","errors_x20"],"layout":"horizontal"},"legend":{"position":"auto","hidden":true}}}`
- **Categorical bar · palette** — colorRules palette purple-rain
  - `visualizationSettings`: `{"chartSettings":{"categoricalBarChartSettings":{"categoryAxis":["service"],"valueAxis":["revenue"],"layout":"horizontal"}},"coloring":{"colorRules":[{"colorMode":"color-palette","colorPalette":"purple-rain","comparator":"= *value*","field":"DT.name","type":"string","value":""}]}}`
- **Categorical bar · single color** — colorRules single-color
  - `visualizationSettings`: `{"chartSettings":{"categoricalBarChartSettings":{"categoryAxis":["service"],"valueAxis":["revenue"],"layout":"horizontal"}},"coloring":{"colorRules":[{"colorMode":"single-color","color":"#1496FF","comparator":"= *value*","field":"DT.name","type":"string","value":""}]}}`
- **Categorical bar · color by value** — colorRules ≥ (green/yellow/red)
  - result fields: `service, error_pct`
  - `visualizationSettings`: `{"chartSettings":{"categoricalBarChartSettings":{"categoryAxis":["service"],"valueAxis":["error_pct"],"layout":"horizontal"}},"coloring":{"colorRules":[{"colorMode":"single-color","color":"var(--dt-colors-charts-status-ideal-default, #2f6862)","comparator":"≥","field":"error_pct","type":"double","value":null},{"colorMode":"single-color","color":"var(--dt-colors-charts-status-warning-default, #eea53c)","comparator":"≥","field":"error_pct","type":"double","value":0.9},{"colorMode":"single-color","color":"var(--dt-colors-charts-status-critical-default, #c62239)","comparator":"≥","field":"error_pct","type":"double","value":1.3}]}}`
- **Categorical bar · threshold range** — thresholdRules range
  - result fields: `service, error_pct`
  - `visualizationSettings`: `{"chartSettings":{"categoricalBarChartSettings":{"categoryAxis":["service"],"valueAxis":["error_pct"],"layout":"horizontal"}},"coloring":{"thresholdRules":[{"colorMode":"single-color","color":"var(--dt-colors-charts-status-critical-default, #c62239)","mode":"range","position":"left","strokeOnly":false,"min":1.3,"max":null,"label":"Critical"}]}}`

## `pieChart`

**Result shape:** 1 text + 1 scalar number; up to ~6 slices.

**Real-data example** (Log lines by level (pie/donut: up to ~6 slices)):

```dql
fetch logs
| summarize Lines = count(), by:{Level = loglevel}
| sort Lines desc
| limit 6
```

**Validated variations (8):**

- **Pie · absolute label** — circleChartSettings.valueType = absolute
  - `visualizationSettings`: `{"chartSettings":{"categoricalBarChartSettings":{"categoryAxis":["service"],"categoryAxisLabel":"service","valueAxis":["requests"],"valueAxisLabel":"requests"},"circleChartSettings":{"valueType":"absolute"}}}`
- **Pie · relative label (%)** — valueType = relative
  - `visualizationSettings`: `{"chartSettings":{"categoricalBarChartSettings":{"categoryAxis":["service"],"categoryAxisLabel":"service","valueAxis":["requests"],"valueAxisLabel":"requests"},"circleChartSettings":{"valueType":"relative"}}}`
- **Pie · no labels** — hideLabels = true
  - `visualizationSettings`: `{"chartSettings":{"categoricalBarChartSettings":{"categoryAxis":["service"],"categoryAxisLabel":"service","valueAxis":["requests"],"valueAxisLabel":"requests"},"circleChartSettings":{"hideLabels":true}}}`
- **Pie · legend on the right** — chartSettings.legend.position = right
  - `visualizationSettings`: `{"chartSettings":{"categoricalBarChartSettings":{"categoryAxis":["service"],"categoryAxisLabel":"service","valueAxis":["requests"],"valueAxisLabel":"requests"},"legend":{"position":"right","hidden":false}}}`
- **Pie · hidden legend** — legend.hidden = true
  - `visualizationSettings`: `{"chartSettings":{"categoricalBarChartSettings":{"categoryAxis":["service"],"categoryAxisLabel":"service","valueAxis":["requests"],"valueAxisLabel":"requests"},"legend":{"position":"auto","hidden":true}}}`
- **Pie · 3 slices + Others** — groupingThresholdType = number-of-slices
  - `visualizationSettings`: `{"chartSettings":{"categoricalBarChartSettings":{"categoryAxis":["service"],"categoryAxisLabel":"service","valueAxis":["requests"],"valueAxisLabel":"requests"},"circleChartSettings":{"groupingThresholdType":"number-of-slices","groupingThresholdValue":3,"groupingName":"Others"}}}`
- **Pie · palette** — colorRules palette
  - `visualizationSettings`: `{"chartSettings":{"categoricalBarChartSettings":{"categoryAxis":["region"],"categoryAxisLabel":"region","valueAxis":["revenue"],"valueAxisLabel":"revenue"}},"coloring":{"colorRules":[{"colorMode":"color-palette","colorPalette":"blue-steel","comparator":"= *value*","field":"DT.name","type":"string","value":""}]}}`
- **Pie · highlight one slice** — colorRules per category
  - `visualizationSettings`: `{"chartSettings":{"categoricalBarChartSettings":{"categoryAxis":["service"],"categoryAxisLabel":"service","valueAxis":["requests"],"valueAxisLabel":"requests"}},"coloring":{"colorRules":[{"colorMode":"color-palette","colorPalette":"categorical","comparator":"= *value*","field":"DT.name","type":"string","value":""},{"colorMode":"single-color","color":"var(--dt-colors-charts-status-critical-default, #c62239)","comparator":"=","field":"DT.name","type":"string","value":"Payments"}]}}`

## `donutChart`

**Result shape:** Same as pieChart.

**Real-data example** (Log lines by level (pie/donut: up to ~6 slices)):

```dql
fetch logs
| summarize Lines = count(), by:{Level = loglevel}
| sort Lines desc
| limit 6
```

**Validated variations (8):**

- **Donut · total in the center** — showTotalValue + totalValueLabel
  - `visualizationSettings`: `{"chartSettings":{"categoricalBarChartSettings":{"categoryAxis":["region"],"categoryAxisLabel":"region","valueAxis":["revenue"],"valueAxisLabel":"revenue"},"circleChartSettings":{"showTotalValue":true,"totalValueLabel":"Revenue"}}}`
- **Donut · no total** — default (no total)
  - `visualizationSettings`: `{"chartSettings":{"categoricalBarChartSettings":{"categoryAxis":["region"],"categoryAxisLabel":"region","valueAxis":["revenue"],"valueAxisLabel":"revenue"}}}`
- **Donut · relative label (%)** — valueType = relative
  - `visualizationSettings`: `{"chartSettings":{"categoricalBarChartSettings":{"categoryAxis":["service"],"categoryAxisLabel":"service","valueAxis":["requests"],"valueAxisLabel":"requests"},"circleChartSettings":{"valueType":"relative","showTotalValue":true,"totalValueLabel":"Requests"}}}`
- **Donut · no labels** — hideLabels = true
  - `visualizationSettings`: `{"chartSettings":{"categoricalBarChartSettings":{"categoryAxis":["service"],"categoryAxisLabel":"service","valueAxis":["requests"],"valueAxisLabel":"requests"},"circleChartSettings":{"hideLabels":true,"showTotalValue":true,"totalValueLabel":"Requests"}}}`
- **Donut · legend on the right** — legend right
  - `visualizationSettings`: `{"chartSettings":{"categoricalBarChartSettings":{"categoryAxis":["service"],"categoryAxisLabel":"service","valueAxis":["requests"],"valueAxisLabel":"requests"},"legend":{"position":"right","hidden":false}}}`
- **Donut · hidden legend** — legend hidden
  - `visualizationSettings`: `{"chartSettings":{"categoricalBarChartSettings":{"categoryAxis":["service"],"categoryAxisLabel":"service","valueAxis":["requests"],"valueAxisLabel":"requests"},"legend":{"position":"auto","hidden":true}}}`
- **Donut · 3 slices + Others** — grouping
  - `visualizationSettings`: `{"chartSettings":{"categoricalBarChartSettings":{"categoryAxis":["service"],"categoryAxisLabel":"service","valueAxis":["requests"],"valueAxisLabel":"requests"},"circleChartSettings":{"groupingThresholdType":"number-of-slices","groupingThresholdValue":3,"groupingName":"Others"}}}`
- **Donut · palette** — colorRules palette
  - `visualizationSettings`: `{"chartSettings":{"categoricalBarChartSettings":{"categoryAxis":["service"],"categoryAxisLabel":"service","valueAxis":["requests"],"valueAxisLabel":"requests"}},"coloring":{"colorRules":[{"colorMode":"color-palette","colorPalette":"fireplace","comparator":"= *value*","field":"DT.name","type":"string","value":""}]}}`

## `topList`

**Result shape:** 1 text (label) + 1 number, already sorted.

**Real-data example** (Services ranked by requests):

```dql
timeseries r = sum(dt.service.request.count, scalar:true), by:{dt.service.name}
| fields Service = dt.service.name, Requests = r
| sort Requests desc
| limit 10
```

**Validated variations (8):**

- **Top list · default** — default (labelMode = category)
  - `visualizationSettings`: `{"dataMapping":{"label":"service","value":"requests"}}`
- **Top list · value label** — bars.labelMode = value
  - `visualizationSettings`: `{"dataMapping":{"label":"service","value":"requests"},"bars":{"showLabels":true,"labelMode":"value"}}`
- **Top list · category and value** — bars.labelMode = all
  - `visualizationSettings`: `{"dataMapping":{"label":"service","value":"requests"},"bars":{"showLabels":true,"labelMode":"all"}}`
- **Top list · no labels** — bars.showLabels = false
  - `visualizationSettings`: `{"dataMapping":{"label":"service","value":"requests"},"bars":{"showLabels":false}}`
- **Top list · ascending order** — bars.sortOrder = asc
  - `visualizationSettings`: `{"dataMapping":{"label":"service","value":"requests"},"bars":{"showLabels":true,"labelMode":"all","sortOrder":"asc"}}`
- **Top list · single color** — colorRules single-color
  - `visualizationSettings`: `{"dataMapping":{"label":"route","value":"latency_ms"},"coloring":{"colorRules":[{"colorMode":"single-color","color":"var(--dt-colors-charts-status-critical-default, #c62239)","comparator":"= *value*","field":"DT.name","type":"string","value":""}]}}`
- **Top list · color by value** — colorRules ≥
  - `visualizationSettings`: `{"dataMapping":{"label":"route","value":"latency_ms"},"bars":{"showLabels":true,"labelMode":"all"},"coloring":{"colorRules":[{"colorMode":"single-color","color":"var(--dt-colors-charts-status-ideal-default, #2f6862)","comparator":"≥","field":"latency_ms","type":"double","value":null},{"colorMode":"single-color","color":"var(--dt-colors-charts-status-warning-default, #eea53c)","comparator":"≥","field":"latency_ms","type":"double","value":250},{"colorMode":"single-color","color":"var(--dt-colors-charts-status-critical-default, #c62239)","comparator":"≥","field":"latency_ms","type":"double","value":400}]}}`
- **Top list · ms unit** — unitsOverrides ms
  - `visualizationSettings`: `{"dataMapping":{"label":"route","value":"latency_ms"},"bars":{"showLabels":true,"labelMode":"all"},"unitsOverrides":[{"identifier":"latency_ms","unitCategory":"time","baseUnit":"millisecond","displayUnit":null,"decimals":0,"suffix":"","delimiter":true,"added":1796149572447}]}`

## `treemap`

**Result shape:** Exactly 2 texts (group, item) + 1 number, in this order.

**Real-data example** (Memory per process within each host (2 texts + 1 number, in this order)):

```dql
timeseries m = avg(dt.process.memory.working_set_size), by:{dt.smartscape.process, dt.smartscape.host}
| fieldsAdd Host = getNodeName(dt.smartscape.host), Process = getNodeName(dt.smartscape.process), Memory = arrayAvg(m)
| fields Host, Process, Memory
| sort Memory desc
| limit 20
```

**Validated variations (7):**

- **Treemap · default** — no settings
  - `visualizationSettings`: `{}`
- **Treemap · labels: items only** — labelsDisplay = nodes
  - `visualizationSettings`: `{"dataMapping":{"clusters":"region","nodes":"service","value":"revenue"},"legend":{"labelsDisplay":"nodes"}}`
- **Treemap · labels: groups only** — labelsDisplay = clusters
  - `visualizationSettings`: `{"dataMapping":{"clusters":"region","nodes":"service","value":"revenue"},"legend":{"labelsDisplay":"clusters"}}`
- **Treemap · groups and values** — labelsDisplay = clusters-and-values
  - `visualizationSettings`: `{"dataMapping":{"clusters":"region","nodes":"service","value":"revenue"},"legend":{"labelsDisplay":"clusters-and-values"}}`
- **Treemap · no labels** — labelsDisplay = none
  - `visualizationSettings`: `{"dataMapping":{"clusters":"region","nodes":"service","value":"revenue"},"legend":{"labelsDisplay":"none"}}`
- **Treemap · legend per item, palette** — nameAccessor = nodes + colorPalette
  - `visualizationSettings`: `{"dataMapping":{"clusters":"service","nodes":"city","value":"requests"},"legend":{"nameAccessor":"nodes"},"colorModeType":{"colorPalette":"blue-steel"}}`
- **Treemap · no legend** — legend.showLegend = false
  - `visualizationSettings`: `{"dataMapping":{"clusters":"region","nodes":"service","value":"revenue"},"legend":{"showLegend":false}}`

## `honeycomb`

**Result shape:** 1 text (item name) + 1 number; color comes from thresholds.

**Real-data example** (CPU per host (name + number; color from thresholds)):

```dql
timeseries c = avg(dt.host.cpu.usage), by:{dt.smartscape.host}
| fieldsAdd Host = getNodeName(dt.smartscape.host), CPU = arrayAvg(c)
| fields Host, CPU
```

**Validated variations (10):**

- **Honeycomb · hexagons** — shape = hexagon, red-green-inverted palette
  - result fields: `service_city, error_pct`
  - `visualizationSettings`: `{"dataMapping":{"dimension":"service_city","displayedFields":["service_city"]},"honeycomb":{"shape":"hexagon","colorMode":"color-palette","colorPalette":"red-green-inverted","dataMappings":{"value":"error_pct"},"displayedFields":["service_city"]}}`
- **Honeycomb · squares** — shape = square
  - result fields: `service_city, error_pct`
  - `visualizationSettings`: `{"dataMapping":{"dimension":"service_city","displayedFields":["service_city"]},"honeycomb":{"shape":"square","colorMode":"color-palette","colorPalette":"red-green-inverted","dataMappings":{"value":"error_pct"},"displayedFields":["service_city"]}}`
- **Honeycomb · circles** — shape = circle
  - result fields: `service_city, error_pct`
  - `visualizationSettings`: `{"dataMapping":{"dimension":"service_city","displayedFields":["service_city"]},"honeycomb":{"shape":"circle","colorMode":"color-palette","colorPalette":"red-green-inverted","dataMappings":{"value":"error_pct"},"displayedFields":["service_city"]}}`
- **Honeycomb · with labels** — labels.showLabels = true
  - result fields: `service, availability_pct`
  - `visualizationSettings`: `{"dataMapping":{"dimension":"service","displayedFields":["service"]},"honeycomb":{"shape":"hexagon","colorMode":"color-palette","colorPalette":"red-green-inverted","dataMappings":{"value":"availability_pct"},"displayedFields":["service"],"labels":{"showLabels":true}}}`
- **Honeycomb · blue palette** — colorPalette = blue
  - result fields: `service_city, error_pct`
  - `visualizationSettings`: `{"dataMapping":{"dimension":"service_city","displayedFields":["service_city"]},"honeycomb":{"shape":"hexagon","colorMode":"color-palette","colorPalette":"blue","dataMappings":{"value":"error_pct"},"displayedFields":["service_city"]}}`
- **Honeycomb · thresholds (lower is better)** — customColors ≥ 0.9 / 1.3
  - result fields: `service_city, error_pct`
  - `visualizationSettings`: `{"dataMapping":{"dimension":"service_city","displayedFields":["service_city"]},"honeycomb":{"shape":"hexagon","colorMode":"custom-colors","colorPalette":"red-green-inverted","dataMappings":{"value":"error_pct"},"displayedFields":["service_city"],"customColors":[{"id":0,"value":0,"comparator":"≥","color":{"Default":"var(--dt-colors-charts-status-ideal-default, #2f6862)"}},{"id":1,"value":0.9,"comparator":"≥","color":{"Default":"var(--dt-colors-charts-status-warning-default, #eea53c)"}},{"id":2,"value":1.3,"comparator":"≥","color":{"Default":"var(--dt-colors-charts-status-critical-default, #c62239)"}}]}}`
- **Honeycomb · color by text** — customColors with = comparator
  - result fields: `service_city, state`
  - `visualizationSettings`: `{"dataMapping":{"dimension":"service_city","displayedFields":["service_city"]},"honeycomb":{"shape":"hexagon","colorMode":"custom-colors","colorPalette":"red-green-inverted","dataMappings":{"value":"state"},"displayedFields":["service_city"],"customColors":[{"id":0,"value":"ok","comparator":"=","color":{"Default":"var(--dt-colors-charts-status-ideal-default, #2f6862)"}},{"id":1,"value":"warning","comparator":"=","color":{"Default":"var(--dt-colors-charts-status-warning-default, #eea53c)"}},{"id":2,"value":"critical","comparator":"=","color":{"Default":"var(--dt-colors-charts-status-critical-default, #c62239)"}}]}}`
- **Honeycomb · legend on the right** — legend.position = right
  - result fields: `service_city, error_pct`
  - `visualizationSettings`: `{"dataMapping":{"dimension":"service_city","displayedFields":["service_city"]},"honeycomb":{"shape":"hexagon","colorMode":"color-palette","colorPalette":"red-green-inverted","dataMappings":{"value":"error_pct"},"displayedFields":["service_city"],"legend":{"hidden":false,"position":"right"}}}`
- **Honeycomb · hidden legend** — legend.hidden = true
  - result fields: `service_city, error_pct`
  - `visualizationSettings`: `{"dataMapping":{"dimension":"service_city","displayedFields":["service_city"]},"honeycomb":{"shape":"hexagon","colorMode":"color-palette","colorPalette":"red-green-inverted","dataMappings":{"value":"error_pct"},"displayedFields":["service_city"],"legend":{"hidden":true}}}`
- **Honeycomb · bounds 0–3** — min/max custom
  - result fields: `service_city, error_pct`
  - `visualizationSettings`: `{"dataMapping":{"dimension":"service_city","displayedFields":["service_city"]},"honeycomb":{"shape":"hexagon","colorMode":"color-palette","colorPalette":"red-green-inverted","dataMappings":{"value":"error_pct"},"displayedFields":["service_city"],"min":{"mode":"custom","value":0},"max":{"mode":"custom","value":3}}}`

## `scatterplot`

**Result shape:** 2 numbers (x, y) + optional text for the tooltip; 50 to 500 points.

**Real-data example** (Volume × average response time per service):

```dql
timeseries {r = sum(dt.service.request.count, scalar:true), m = avg(dt.service.request.response_time, scalar:true)}, by:{dt.service.name}
| filter r > 0
| fields Requests = r, `Avg response time (ms)` = m / 1000.0, Service = dt.service.name
```

**Validated variations (3):**

- **Scatter · default** — xAxis/yAxis
  - result fields: `service, city, latency_ms, error_pct`
  - `visualizationSettings`: `{"dataMapping":{"xAxis":"latency_ms","yAxis":"error_pct"}}`
- **Scatter · titles and minimum** — axes label + yAxis.min custom
  - result fields: `service, city, latency_ms, error_pct`
  - `visualizationSettings`: `{"dataMapping":{"xAxis":"latency_ms","yAxis":"error_pct","displayedFields":["service","city"]},"axes":{"xAxis":{"label":"Latency (ms)","showLabel":true},"yAxis":{"label":"Error (%)","showLabel":true,"min":{"mode":"custom","value":0}}}}`
- **Scatter · opposite axes** — yAxis.position = right, xAxis.position = top
  - result fields: `service, city, latency_ms, error_pct`
  - `visualizationSettings`: `{"dataMapping":{"xAxis":"latency_ms","yAxis":"error_pct"},"axes":{"yAxis":{"position":"right"},"xAxis":{"position":"top"}}}`
