# KPIs: singleValue, gauge and meterBar

Catalog distilled from a Dynatrace visualization showcase: every variation below was executed and checked rendered on screen. Copy the `visualizationSettings` object of the variation that fits your data and change only the field names (`recordField`, `field`, `dataMapping`, `identifier`…) to the fields of your query. Do not invent keys that do not appear here.

Field names inside the settings (e.g. `availability_pct`, `service`, `requests`) come from the showcase; replace them with the aliases of your own query.

Timeframe guardrail: every tile follows the dashboard timeframe (default 30 minutes). Never add a tile `timeframe` or a `from:` to a tile query, and do not put a period in labels (e.g. "(7d)"); the variations that used their own timeframe were removed from this catalog.

## `singleValue`

**Result shape:** 1 record with the numeric value. Sparkline and trend only work if the record keeps `timeframe` + `interval` + the series array (`fieldsKeep timeframe, interval, value, series`).

**Real-data example** (Service failure rate (%), single value with background color):

```dql
timeseries {r = sum(dt.service.request.count, scalar:true), f = sum(dt.service.request.failure_count, scalar:true)}
| fieldsAdd `Failure rate (%)` = if(r > 0, 100.0 * f / r, else: 0.0)
| fields `Failure rate (%)`
```

**With sparkline/trend** (Requests with sparkline/trend: keep timeframe and interval in the record):

```dql
timeseries r = sum(dt.service.request.count)
| fieldsAdd Requests = arraySum(r)
| fieldsKeep timeframe, interval, Requests, r
```

**Validated variations (34):**

- **SV · green background** — thresholds with background; 99.05 ≥ 98.8 → green
  - result fields: `timeframe, interval, availability_pct, series`
  - `visualizationSettings`: `{"singleValue":{"label":"Availability (%)","recordField":"availability_pct","alignment":"center","colorThresholdTarget":"background","isIconVisible":true,"prefixIcon":"SuccessIcon","sparklineSettings":{"isVisible":false},"trend":{"isVisible":false,"trendType":"auto"}},"thresholds":[{"id":1,"field":"availability_pct","title":"","isEnabled":true,"rules":[{"id":0,"color":{"Default":"var(--dt-colors-charts-status-critical-default, #c62239)"},"comparator":"≥","label":"Critical","value":0},{"id":1,"color":{"Default":"var(--dt-colors-charts-status-warning-default, #eea53c)"},"comparator":"≥","label":"Warning","value":98.0},{"id":2,"color":{"Default":"var(--dt-colors-charts-status-ideal-default, #2f6862)"},"comparator":"≥","label":"OK","value":98.8}]}]}`
- **SV · yellow background** — yellow background: 30.7 between 25 and 40
  - result fields: `timeframe, interval, cpu_pct, series`
  - `visualizationSettings`: `{"singleValue":{"label":"Average CPU (%)","recordField":"cpu_pct","alignment":"center","colorThresholdTarget":"background","isIconVisible":true,"prefixIcon":"WarningIcon","sparklineSettings":{"isVisible":false},"trend":{"isVisible":false,"trendType":"auto"}},"thresholds":[{"id":1,"field":"cpu_pct","title":"","isEnabled":true,"rules":[{"id":0,"color":{"Default":"var(--dt-colors-charts-status-ideal-default, #2f6862)"},"comparator":"≥","label":"OK","value":0},{"id":1,"color":{"Default":"var(--dt-colors-charts-status-warning-default, #eea53c)"},"comparator":"≥","label":"Warning","value":25},{"id":2,"color":{"Default":"var(--dt-colors-charts-status-critical-default, #c62239)"},"comparator":"≥","label":"Critical","value":40}]}]}`
- **SV · red background** — red background: 0.95 ≥ 0.8
  - result fields: `timeframe, interval, error_pct, series`
  - `visualizationSettings`: `{"singleValue":{"label":"Error rate (%)","recordField":"error_pct","alignment":"center","colorThresholdTarget":"background","isIconVisible":true,"prefixIcon":"CriticalIcon","sparklineSettings":{"isVisible":false},"trend":{"isVisible":false,"trendType":"auto"}},"thresholds":[{"id":1,"field":"error_pct","title":"","isEnabled":true,"rules":[{"id":0,"color":{"Default":"var(--dt-colors-charts-status-ideal-default, #2f6862)"},"comparator":"≥","label":"OK","value":0},{"id":1,"color":{"Default":"var(--dt-colors-charts-status-warning-default, #eea53c)"},"comparator":"≥","label":"Warning","value":0.5},{"id":2,"color":{"Default":"var(--dt-colors-charts-status-critical-default, #c62239)"},"comparator":"≥","label":"Critical","value":0.8}]}]}`
- **SV · color on value only** — colorThresholdTarget = value
  - result fields: `timeframe, interval, error_pct, series`
  - `visualizationSettings`: `{"singleValue":{"label":"Error rate (%)","recordField":"error_pct","alignment":"center","colorThresholdTarget":"value","isIconVisible":true,"prefixIcon":"ErrorIcon","sparklineSettings":{"isVisible":false},"trend":{"isVisible":false,"trendType":"auto"}},"thresholds":[{"id":1,"field":"error_pct","title":"","isEnabled":true,"rules":[{"id":0,"color":{"Default":"var(--dt-colors-charts-status-ideal-default, #2f6862)"},"comparator":"≥","label":"OK","value":0},{"id":1,"color":{"Default":"var(--dt-colors-charts-status-warning-default, #eea53c)"},"comparator":"≥","label":"Warning","value":0.5},{"id":2,"color":{"Default":"var(--dt-colors-charts-status-critical-default, #c62239)"},"comparator":"≥","label":"Critical","value":0.8}]}]}`
- **SV · color via colorRules** — coloring.colorRules instead of thresholds
  - result fields: `timeframe, interval, availability_pct, series`
  - `visualizationSettings`: `{"singleValue":{"label":"Availability (%)","recordField":"availability_pct","alignment":"center","colorThresholdTarget":"background","isIconVisible":true,"prefixIcon":"HeartIcon","sparklineSettings":{"isVisible":false},"trend":{"isVisible":false,"trendType":"auto"}},"coloring":{"colorRules":[{"colorMode":"single-color","color":"var(--dt-colors-charts-status-critical-default, #c62239)","comparator":"≥","field":"availability_pct","type":"double","value":null},{"colorMode":"single-color","color":"var(--dt-colors-charts-status-warning-default, #eea53c)","comparator":"≥","field":"availability_pct","type":"double","value":98.0},{"colorMode":"single-color","color":"var(--dt-colors-charts-status-ideal-default, #2f6862)","comparator":"≥","field":"availability_pct","type":"double","value":98.8}]}}`
- **SV · fixed color by single rule** — single colorRule without limit: constant color
  - result fields: `timeframe, interval, requests, series`
  - `visualizationSettings`: `{"singleValue":{"label":"Requests","recordField":"requests","alignment":"center","colorThresholdTarget":"background","isIconVisible":true,"prefixIcon":"ServicesIcon","sparklineSettings":{"isVisible":false},"trend":{"isVisible":false,"trendType":"auto"}},"coloring":{"colorRules":[{"colorMode":"single-color","color":"#1496FF","comparator":"≥","field":"requests","type":"double","value":null}]}}`
- **SV · no color** — no rule: default color
  - result fields: `timeframe, interval, requests, series`
  - `visualizationSettings`: `{"singleValue":{"label":"Requests","recordField":"requests","alignment":"center","colorThresholdTarget":"value","isIconVisible":true,"prefixIcon":"ServicesIcon","sparklineSettings":{"isVisible":false},"trend":{"isVisible":false,"trendType":"auto"}}}`
- **SV · icon by rule** — iconRules: the icon changes with the value
  - result fields: `timeframe, interval, error_pct, series`
  - `visualizationSettings`: `{"singleValue":{"label":"Error rate (%)","recordField":"error_pct","alignment":"center","colorThresholdTarget":"background","isIconVisible":true,"prefixIcon":"SuccessIcon","sparklineSettings":{"isVisible":false},"trend":{"isVisible":false,"trendType":"auto"}},"thresholds":[{"id":1,"field":"error_pct","title":"","isEnabled":true,"rules":[{"id":0,"color":{"Default":"var(--dt-colors-charts-status-ideal-default, #2f6862)"},"comparator":"≥","label":"OK","value":0},{"id":1,"color":{"Default":"var(--dt-colors-charts-status-warning-default, #eea53c)"},"comparator":"≥","label":"Warning","value":0.5},{"id":2,"color":{"Default":"var(--dt-colors-charts-status-critical-default, #c62239)"},"comparator":"≥","label":"Critical","value":0.8}]}],"iconRules":[{"icon":"SuccessIcon","field":"error_pct","comparator":"<","value":0.5},{"icon":"WarningIcon","field":"error_pct","comparator":"≥","value":0.5},{"icon":"CriticalIcon","field":"error_pct","comparator":"≥","value":0.8}]}`
- **SV · custom label** — labelMode = custom
  - result fields: `timeframe, interval, requests, series`
  - `visualizationSettings`: `{"singleValue":{"label":"Requests","recordField":"requests","alignment":"center","colorThresholdTarget":"value","isIconVisible":false,"prefixIcon":"","sparklineSettings":{"isVisible":false},"trend":{"isVisible":false,"trendType":"auto"},"labelMode":"custom"}}`
- **SV · no label** — labelMode = none
  - result fields: `timeframe, interval, requests, series`
  - `visualizationSettings`: `{"singleValue":{"label":"","recordField":"requests","alignment":"center","colorThresholdTarget":"value","isIconVisible":false,"prefixIcon":"","sparklineSettings":{"isVisible":false},"trend":{"isVisible":false,"trendType":"auto"},"labelMode":"none"}}`
- **SV · label from data** — labelMode = data + recordLabel = service
  - result fields: `service, requests`
  - `visualizationSettings`: `{"singleValue":{"label":"","recordField":"requests","alignment":"center","colorThresholdTarget":"value","isIconVisible":false,"prefixIcon":"","sparklineSettings":{"isVisible":false},"trend":{"isVisible":false,"trendType":"auto"},"labelMode":"data","recordLabel":"service"}}`
- **SV · left aligned** — alignment = start
  - result fields: `timeframe, interval, requests, series`
  - `visualizationSettings`: `{"singleValue":{"label":"Requests","recordField":"requests","alignment":"start","colorThresholdTarget":"value","isIconVisible":true,"prefixIcon":"ServicesIcon","sparklineSettings":{"isVisible":false},"trend":{"isVisible":false,"trendType":"auto"}}}`
- **SV · centered** — alignment = center
  - result fields: `timeframe, interval, requests, series`
  - `visualizationSettings`: `{"singleValue":{"label":"Requests","recordField":"requests","alignment":"center","colorThresholdTarget":"value","isIconVisible":true,"prefixIcon":"ServicesIcon","sparklineSettings":{"isVisible":false},"trend":{"isVisible":false,"trendType":"auto"}}}`
- **SV · right aligned** — alignment = end
  - result fields: `timeframe, interval, requests, series`
  - `visualizationSettings`: `{"singleValue":{"label":"Requests","recordField":"requests","alignment":"end","colorThresholdTarget":"value","isIconVisible":true,"prefixIcon":"ServicesIcon","sparklineSettings":{"isVisible":false},"trend":{"isVisible":false,"trendType":"auto"}}}`
- **SV · no icon** — isIconVisible = false
  - result fields: `timeframe, interval, requests, series`
  - `visualizationSettings`: `{"singleValue":{"label":"Requests","recordField":"requests","alignment":"center","colorThresholdTarget":"value","isIconVisible":false,"prefixIcon":"","sparklineSettings":{"isVisible":false},"trend":{"isVisible":false,"trendType":"auto"}}}`
- **SV · label from data + background** — label from data with threshold background
  - result fields: `service, requests`
  - `visualizationSettings`: `{"singleValue":{"label":"","recordField":"requests","alignment":"center","colorThresholdTarget":"background","isIconVisible":true,"prefixIcon":"ServicesIcon","sparklineSettings":{"isVisible":false},"trend":{"isVisible":false,"trendType":"auto"},"labelMode":"data","recordLabel":"service"},"thresholds":[{"id":1,"field":"requests","title":"","isEnabled":true,"rules":[{"id":0,"color":{"Default":"var(--dt-colors-charts-status-critical-default, #c62239)"},"comparator":"≥","label":"Critical","value":0},{"id":1,"color":{"Default":"var(--dt-colors-charts-status-warning-default, #eea53c)"},"comparator":"≥","label":"Warning","value":50000},{"id":2,"color":{"Default":"var(--dt-colors-charts-status-ideal-default, #2f6862)"},"comparator":"≥","label":"OK","value":65000}]}]}`
- **SV · relative trend (%)** — trend auto, isRelative = true
  - result fields: `timeframe, interval, requests, series`
  - `visualizationSettings`: `{"singleValue":{"label":"Requests","recordField":"requests","alignment":"center","colorThresholdTarget":"value","isIconVisible":true,"prefixIcon":"ServicesIcon","sparklineSettings":{"isVisible":false},"trend":{"isVisible":true,"trendType":"auto","isRelative":true}}}`
- **SV · absolute trend** — trend auto, isRelative = false
  - result fields: `timeframe, interval, requests, series`
  - `visualizationSettings`: `{"singleValue":{"label":"Requests","recordField":"requests","alignment":"center","colorThresholdTarget":"value","isIconVisible":true,"prefixIcon":"ServicesIcon","sparklineSettings":{"isVisible":false},"trend":{"isVisible":true,"trendType":"auto","isRelative":false}}}`
- **SV · trend with label** — trend.isLabelVisible + label
  - result fields: `timeframe, interval, requests, series`
  - `visualizationSettings`: `{"singleValue":{"label":"Requests","recordField":"requests","alignment":"center","colorThresholdTarget":"value","isIconVisible":true,"prefixIcon":"ServicesIcon","sparklineSettings":{"isVisible":false},"trend":{"isVisible":true,"trendType":"auto","isLabelVisible":true,"label":"vs. start"}}}`
- **SV · custom trend (field)** — trendType = custom + trendField = previous
  - `visualizationSettings`: `{"singleValue":{"label":"Requests today","recordField":"current","alignment":"center","colorThresholdTarget":"value","isIconVisible":true,"prefixIcon":"ServicesIcon","sparklineSettings":{"isVisible":false},"trend":{"isVisible":true,"trendType":"custom","trendField":"previous"}}}`
- **SV · trend, inverted colors** — trend.upward red / downward green
  - result fields: `timeframe, interval, error_pct, series`
  - `visualizationSettings`: `{"singleValue":{"label":"Error rate (%)","recordField":"error_pct","alignment":"center","colorThresholdTarget":"value","isIconVisible":true,"prefixIcon":"ErrorIcon","sparklineSettings":{"isVisible":false},"trend":{"isVisible":true,"trendType":"auto","upward":"var(--dt-colors-charts-status-critical-default, #c62239)","downward":"var(--dt-colors-charts-status-ideal-default, #2f6862)","neutral":"#9AA0A6"}}}`
- **SV · trend + background** — trend over yellow background
  - result fields: `timeframe, interval, latency_ms, series`
  - `visualizationSettings`: `{"singleValue":{"label":"Latency (ms)","recordField":"latency_ms","alignment":"center","colorThresholdTarget":"background","isIconVisible":true,"prefixIcon":"DurationIcon","sparklineSettings":{"isVisible":false},"trend":{"isVisible":true,"trendType":"auto"}},"thresholds":[{"id":1,"field":"latency_ms","title":"","isEnabled":true,"rules":[{"id":0,"color":{"Default":"var(--dt-colors-charts-status-ideal-default, #2f6862)"},"comparator":"≥","label":"OK","value":0},{"id":1,"color":{"Default":"var(--dt-colors-charts-status-warning-default, #eea53c)"},"comparator":"≥","label":"Warning","value":150},{"id":2,"color":{"Default":"var(--dt-colors-charts-status-critical-default, #c62239)"},"comparator":"≥","label":"Critical","value":250}]}],"unitsOverrides":[{"identifier":"latency_ms","unitCategory":"time","baseUnit":"millisecond","displayUnit":null,"decimals":0,"suffix":"","delimiter":true,"added":1796149572446}]}`
- **SV · trend + sparkline** — trend and sparkline together
  - result fields: `timeframe, interval, revenue, series`
  - `visualizationSettings`: `{"singleValue":{"label":"Revenue ($)","recordField":"revenue","alignment":"center","colorThresholdTarget":"value","isIconVisible":true,"prefixIcon":"MoneyIcon","sparklineSettings":{"isVisible":true,"record":"series","variant":"area"},"trend":{"isVisible":true,"trendType":"auto"}}}`
- **SV · line sparkline** — sparklineSettings.variant = line
  - result fields: `timeframe, interval, requests, series`
  - `visualizationSettings`: `{"singleValue":{"label":"Requests","recordField":"requests","alignment":"center","colorThresholdTarget":"value","isIconVisible":false,"prefixIcon":"","sparklineSettings":{"isVisible":true,"record":"series","variant":"line"},"trend":{"isVisible":false,"trendType":"auto"}}}`
- **SV · area sparkline** — variant = area
  - result fields: `timeframe, interval, requests, series`
  - `visualizationSettings`: `{"singleValue":{"label":"Requests","recordField":"requests","alignment":"center","colorThresholdTarget":"value","isIconVisible":false,"prefixIcon":"","sparklineSettings":{"isVisible":true,"record":"series","variant":"area"},"trend":{"isVisible":false,"trendType":"auto"}}}`
- **SV · bar sparkline** — variant = bar
  - result fields: `timeframe, interval, requests, series`
  - `visualizationSettings`: `{"singleValue":{"label":"Requests","recordField":"requests","alignment":"center","colorThresholdTarget":"value","isIconVisible":false,"prefixIcon":"","sparklineSettings":{"isVisible":true,"record":"series","variant":"bar"},"trend":{"isVisible":false,"trendType":"auto"}}}`
- **SV · sparkline with min/max** — showContextValues = true
  - result fields: `timeframe, interval, latency_ms, series`
  - `visualizationSettings`: `{"singleValue":{"label":"Latency (ms)","recordField":"latency_ms","alignment":"center","colorThresholdTarget":"value","isIconVisible":false,"prefixIcon":"","sparklineSettings":{"isVisible":true,"record":"series","variant":"area","showContextValues":true},"trend":{"isVisible":false,"trendType":"auto"}},"unitsOverrides":[{"identifier":"latency_ms","unitCategory":"time","baseUnit":"millisecond","displayUnit":null,"decimals":0,"suffix":"","delimiter":true,"added":1796149572446}]}`
- **SV · red sparkline** — sparklineSettings.color
  - result fields: `timeframe, interval, error_pct, series`
  - `visualizationSettings`: `{"singleValue":{"label":"Error rate (%)","recordField":"error_pct","alignment":"center","colorThresholdTarget":"value","isIconVisible":false,"prefixIcon":"","sparklineSettings":{"isVisible":true,"record":"series","variant":"area","color":"var(--dt-colors-charts-status-critical-default, #c62239)"},"trend":{"isVisible":false,"trendType":"auto"}}}`
- **SV · bytes unit** — unitsOverrides bytes
  - `visualizationSettings`: `{"singleValue":{"label":"Traffic","recordField":"traffic_bytes","alignment":"center","colorThresholdTarget":"value","isIconVisible":true,"prefixIcon":"StorageIcon","sparklineSettings":{"isVisible":false},"trend":{"isVisible":false,"trendType":"auto"}},"unitsOverrides":[{"identifier":"traffic_bytes","unitCategory":"data","baseUnit":"byte","displayUnit":null,"decimals":1,"suffix":"","delimiter":true,"added":1796149572446}]}`
- **SV · ms unit** — unitsOverrides ms
  - result fields: `timeframe, interval, latency_ms, series`
  - `visualizationSettings`: `{"singleValue":{"label":"Latency","recordField":"latency_ms","alignment":"center","colorThresholdTarget":"value","isIconVisible":true,"prefixIcon":"DurationIcon","sparklineSettings":{"isVisible":false},"trend":{"isVisible":false,"trendType":"auto"}},"unitsOverrides":[{"identifier":"latency_ms","unitCategory":"time","baseUnit":"millisecond","displayUnit":null,"decimals":0,"suffix":"","delimiter":true,"added":1796149572446}]}`
- **SV · % suffix** — suffix %
  - result fields: `timeframe, interval, availability_pct, series`
  - `visualizationSettings`: `{"singleValue":{"label":"Availability","recordField":"availability_pct","alignment":"center","colorThresholdTarget":"value","isIconVisible":false,"prefixIcon":"","sparklineSettings":{"isVisible":false},"trend":{"isVisible":false,"trendType":"auto"}},"unitsOverrides":[{"identifier":"availability_pct","unitCategory":"unspecified","baseUnit":"none","displayUnit":null,"decimals":2,"suffix":"%","delimiter":true,"added":1796149572446}]}`
- **SV · currency suffix, 0 decimals** — suffix and decimals
  - result fields: `timeframe, interval, revenue, series`
  - `visualizationSettings`: `{"singleValue":{"label":"Revenue","recordField":"revenue","alignment":"center","colorThresholdTarget":"value","isIconVisible":true,"prefixIcon":"MoneyIcon","sparklineSettings":{"isVisible":false},"trend":{"isVisible":false,"trendType":"auto"}},"unitsOverrides":[{"identifier":"revenue","unitCategory":"unspecified","baseUnit":"none","displayUnit":null,"decimals":0,"suffix":" $","delimiter":true,"added":1796149572446}]}`
- **SV · with link** — customLinkSettings (tile menu)
  - result fields: `timeframe, interval, requests, series`
  - `visualizationSettings`: `{"singleValue":{"label":"Requests","recordField":"requests","alignment":"center","colorThresholdTarget":"value","isIconVisible":true,"prefixIcon":"ServicesIcon","sparklineSettings":{"isVisible":false},"trend":{"isVisible":false,"trendType":"auto"}}}`
- **SV · link with data field** — urlPattern with {{service}}
  - result fields: `service, requests`
  - `visualizationSettings`: `{"singleValue":{"label":"","recordField":"requests","alignment":"center","colorThresholdTarget":"value","isIconVisible":false,"prefixIcon":"","sparklineSettings":{"isVisible":false},"trend":{"isVisible":false,"trendType":"auto"},"labelMode":"data","recordLabel":"service"}}`

## `gauge`

**Result shape:** 1 record with value, minimum and maximum as numbers (`fieldsAdd min_value = 0, max_value = 100`). Color only through `coloring.colorRules`; `thresholds` does not color a gauge.

**Real-data example** (Average host CPU against 0–100 (also works for meterBar)):

```dql
timeseries c = avg(dt.host.cpu.usage)
| fieldsAdd CPU = arrayAvg(c), min_value = 0, max_value = 100
| fields CPU, min_value, max_value
```

**Validated variations (11):**

- **Gauge · green** — colorRules ≥ (green) + min/max data-field
  - result fields: `availability_pct, min_value, max_value`
  - `visualizationSettings`: `{"dataMapping":{"value":"availability_pct","minDataField":"min_value","maxDataField":"max_value"},"label":{"showLabel":true,"label":"Availability (%)"},"coloring":{"colorRules":[{"colorMode":"single-color","color":"var(--dt-colors-charts-status-critical-default, #c62239)","comparator":"≥","field":"availability_pct","type":"double","value":null},{"colorMode":"single-color","color":"var(--dt-colors-charts-status-warning-default, #eea53c)","comparator":"≥","field":"availability_pct","type":"double","value":98.0},{"colorMode":"single-color","color":"var(--dt-colors-charts-status-ideal-default, #2f6862)","comparator":"≥","field":"availability_pct","type":"double","value":98.8}]},"valueBoundaries":{"min":{"mode":"data-field"},"max":{"mode":"data-field"}}}`
- **Gauge · yellow** — colorRules lower is better → yellow
  - result fields: `cpu_pct, min_value, max_value`
  - `visualizationSettings`: `{"dataMapping":{"value":"cpu_pct","minDataField":"min_value","maxDataField":"max_value"},"label":{"showLabel":true,"label":"Average CPU (%)"},"coloring":{"colorRules":[{"colorMode":"single-color","color":"var(--dt-colors-charts-status-ideal-default, #2f6862)","comparator":"≥","field":"cpu_pct","type":"double","value":null},{"colorMode":"single-color","color":"var(--dt-colors-charts-status-warning-default, #eea53c)","comparator":"≥","field":"cpu_pct","type":"double","value":25},{"colorMode":"single-color","color":"var(--dt-colors-charts-status-critical-default, #c62239)","comparator":"≥","field":"cpu_pct","type":"double","value":40}]}}`
- **Gauge · red** — colorRules → red
  - result fields: `error_pct, min_value, max_value`
  - `visualizationSettings`: `{"dataMapping":{"value":"error_pct","minDataField":"min_value","maxDataField":"max_value"},"label":{"showLabel":true,"label":"Error (%)"},"coloring":{"colorRules":[{"colorMode":"single-color","color":"var(--dt-colors-charts-status-ideal-default, #2f6862)","comparator":"≥","field":"error_pct","type":"double","value":null},{"colorMode":"single-color","color":"var(--dt-colors-charts-status-warning-default, #eea53c)","comparator":"≥","field":"error_pct","type":"double","value":0.5},{"colorMode":"single-color","color":"var(--dt-colors-charts-status-critical-default, #c62239)","comparator":"≥","field":"error_pct","type":"double","value":0.8}]},"valueBoundaries":{"max":{"mode":"data-field"}}}`
- **Gauge · no color** — no rule: default color
  - result fields: `target_pct, min_value, max_value`
  - `visualizationSettings`: `{"dataMapping":{"value":"target_pct","minDataField":"min_value","maxDataField":"max_value"},"label":{"showLabel":true,"label":"Revenue target (%)"}}`
- **Gauge · fixed color** — colorModeType.color
  - result fields: `target_pct, min_value, max_value`
  - `visualizationSettings`: `{"dataMapping":{"value":"target_pct","minDataField":"min_value","maxDataField":"max_value"},"label":{"showLabel":true,"label":"Revenue target (%)"},"colorModeType":{"color":"#2F6F57"}}`
- **Gauge · custom icon** — icon.icon = MoneyIcon
  - result fields: `target_pct, min_value, max_value`
  - `visualizationSettings`: `{"dataMapping":{"value":"target_pct","minDataField":"min_value","maxDataField":"max_value"},"label":{"showLabel":true,"label":"Revenue target (%)"},"icon":{"showIcon":true,"icon":"MoneyIcon"}}`
- **Gauge · no icon** — icon.showIcon = false
  - result fields: `target_pct, min_value, max_value`
  - `visualizationSettings`: `{"dataMapping":{"value":"target_pct","minDataField":"min_value","maxDataField":"max_value"},"label":{"showLabel":true,"label":"Revenue target (%)"},"icon":{"showIcon":false,"icon":""}}`
- **Gauge · no label** — label.showLabel = false
  - result fields: `availability_pct, min_value, max_value`
  - `visualizationSettings`: `{"dataMapping":{"value":"availability_pct","minDataField":"min_value","maxDataField":"max_value"},"label":{"showLabel":false,"label":""},"valueBoundaries":{"min":{"mode":"data-field"},"max":{"mode":"data-field"}}}`
- **Gauge · max from data** — max = data-field
  - result fields: `revenue, min_value, max_value`
  - `visualizationSettings`: `{"dataMapping":{"value":"revenue","minDataField":"min_value","maxDataField":"max_value"},"label":{"showLabel":true,"label":"Revenue ($)"},"valueBoundaries":{"max":{"mode":"data-field"}}}`
- **Gauge · fixed bounds 0–150** — valueBoundaries custom
  - result fields: `cpu_pct, min_value, max_value`
  - `visualizationSettings`: `{"dataMapping":{"value":"cpu_pct","minDataField":"min_value","maxDataField":"max_value"},"label":{"showLabel":true,"label":"CPU (%)"},"valueBoundaries":{"min":{"mode":"custom","value":0},"max":{"mode":"custom","value":150}}}`
- **Gauge · % unit** — unitsOverrides percent
  - result fields: `cpu_pct, min_value, max_value`
  - `visualizationSettings`: `{"dataMapping":{"value":"cpu_pct","minDataField":"min_value","maxDataField":"max_value"},"label":{"showLabel":true,"label":"CPU (%)"},"unitsOverrides":[{"identifier":"cpu_pct","unitCategory":"percentage","baseUnit":"percent","displayUnit":null,"decimals":0,"suffix":"","delimiter":true,"added":1796149572446}]}`

## `meterBar`

**Result shape:** Same as gauge: 1 record with value, minimum and maximum. Color only through `coloring.colorRules`.

**Real-data example** (Average host CPU against 0–100 (also works for meterBar)):

```dql
timeseries c = avg(dt.host.cpu.usage)
| fieldsAdd CPU = arrayAvg(c), min_value = 0, max_value = 100
| fields CPU, min_value, max_value
```

**Validated variations (8):**

- **MeterBar · green** — colorRules → green + scale 95–100
  - result fields: `availability_pct, min_value, max_value`
  - `visualizationSettings`: `{"dataMapping":{"value":"availability_pct","minDataField":"min_value","maxDataField":"max_value"},"label":{"showLabel":true,"label":"Availability"},"coloring":{"colorRules":[{"colorMode":"single-color","color":"var(--dt-colors-charts-status-critical-default, #c62239)","comparator":"≥","field":"availability_pct","type":"double","value":null},{"colorMode":"single-color","color":"var(--dt-colors-charts-status-warning-default, #eea53c)","comparator":"≥","field":"availability_pct","type":"double","value":98.0},{"colorMode":"single-color","color":"var(--dt-colors-charts-status-ideal-default, #2f6862)","comparator":"≥","field":"availability_pct","type":"double","value":98.8}]},"valueBoundaries":{"min":{"mode":"data-field"},"max":{"mode":"data-field"}}}`
- **MeterBar · yellow** — colorRules → yellow
  - result fields: `cpu_pct, min_value, max_value`
  - `visualizationSettings`: `{"dataMapping":{"value":"cpu_pct","minDataField":"min_value","maxDataField":"max_value"},"label":{"showLabel":true,"label":"Average CPU"},"coloring":{"colorRules":[{"colorMode":"single-color","color":"var(--dt-colors-charts-status-ideal-default, #2f6862)","comparator":"≥","field":"cpu_pct","type":"double","value":null},{"colorMode":"single-color","color":"var(--dt-colors-charts-status-warning-default, #eea53c)","comparator":"≥","field":"cpu_pct","type":"double","value":25},{"colorMode":"single-color","color":"var(--dt-colors-charts-status-critical-default, #c62239)","comparator":"≥","field":"cpu_pct","type":"double","value":40}]}}`
- **MeterBar · red** — colorRules → red
  - result fields: `error_pct, min_value, max_value`
  - `visualizationSettings`: `{"dataMapping":{"value":"error_pct","minDataField":"min_value","maxDataField":"max_value"},"label":{"showLabel":true,"label":"Error rate"},"coloring":{"colorRules":[{"colorMode":"single-color","color":"var(--dt-colors-charts-status-ideal-default, #2f6862)","comparator":"≥","field":"error_pct","type":"double","value":null},{"colorMode":"single-color","color":"var(--dt-colors-charts-status-warning-default, #eea53c)","comparator":"≥","field":"error_pct","type":"double","value":0.5},{"colorMode":"single-color","color":"var(--dt-colors-charts-status-critical-default, #c62239)","comparator":"≥","field":"error_pct","type":"double","value":0.8}]},"valueBoundaries":{"max":{"mode":"data-field"}}}`
- **MeterBar · no icon** — icon.showIcon = false
  - result fields: `target_pct, min_value, max_value`
  - `visualizationSettings`: `{"dataMapping":{"value":"target_pct","minDataField":"min_value","maxDataField":"max_value"},"label":{"showLabel":true,"label":"Weekly target"},"icon":{"showIcon":false,"icon":""}}`
- **MeterBar · no label** — label.showLabel = false
  - result fields: `target_pct, min_value, max_value`
  - `visualizationSettings`: `{"dataMapping":{"value":"target_pct","minDataField":"min_value","maxDataField":"max_value"},"label":{"showLabel":false,"label":""}}`
- **MeterBar · custom icon** — icon.icon = MoneyIcon
  - result fields: `target_pct, min_value, max_value`
  - `visualizationSettings`: `{"dataMapping":{"value":"target_pct","minDataField":"min_value","maxDataField":"max_value"},"label":{"showLabel":true,"label":"Weekly target"},"icon":{"showIcon":true,"icon":"MoneyIcon"}}`
- **MeterBar · fixed color** — colorModeType.color
  - result fields: `target_pct, min_value, max_value`
  - `visualizationSettings`: `{"dataMapping":{"value":"target_pct","minDataField":"min_value","maxDataField":"max_value"},"label":{"showLabel":true,"label":"Weekly target"},"colorModeType":{"color":"#7C38A1"}}`
- **MeterBar · max from data** — max = data-field
  - result fields: `revenue, min_value, max_value`
  - `visualizationSettings`: `{"dataMapping":{"value":"revenue","minDataField":"min_value","maxDataField":"max_value"},"label":{"showLabel":true,"label":"Revenue ($)"},"valueBoundaries":{"max":{"mode":"data-field"}}}`
