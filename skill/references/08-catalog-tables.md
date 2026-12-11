# Tables and records: table and recordView

Catalog distilled from a Dynatrace visualization showcase: every variation below was executed and checked rendered on screen. Copy the `visualizationSettings` object of the variation that fits your data and change only the field names (`recordField`, `field`, `dataMapping`, `identifier`…) to the fields of your query. Do not invent keys that do not appear here.

Field names inside the settings (e.g. `availability_pct`, `service`, `requests`) come from the showcase; replace them with the aliases of your own query.

Timeframe guardrail: every tile follows the dashboard timeframe (default 30 minutes). Never add a tile `timeframe` or a `from:` to a tile query, and do not put a period in labels (e.g. "(7d)"); the variations that used their own timeframe were removed from this catalog.

## `table`

**Result shape:** Any shape. Arrays become sparklines with `enableSparklines`. Rename columns with `fields Alias = field`.

**Real-data example** (Services: volume, failures and latency):

```dql
timeseries {r = sum(dt.service.request.count, scalar:true), f = sum(dt.service.request.failure_count, scalar:true),
            m = avg(dt.service.request.response_time, scalar:true), p = percentile(dt.service.request.response_time, 90, scalar:true)},
           by:{dt.service.name}
| fieldsAdd `Failure rate (%)` = if(r > 0, 100.0 * f / r, else: 0.0), `Avg response time (ms)` = m / 1000.0, `p90 (ms)` = p / 1000.0
| fields Service = dt.service.name, Requests = r, Failures = f, `Failure rate (%)`, `Avg response time (ms)`, `p90 (ms)`
| sort Requests desc
| limit 25
```

**Validated variations (18):**

- **Table · condensed** — rowDensity = condensed
  - result fields: `service, requests, error_pct, latency_ms, revenue`
  - `visualizationSettings`: `{"table":{"rowDensity":"condensed","enableSparklines":false}}`
- **Table · default** — rowDensity = default
  - result fields: `service, requests, error_pct, latency_ms, revenue`
  - `visualizationSettings`: `{"table":{"rowDensity":"default","enableSparklines":false}}`
- **Table · comfortable** — rowDensity = comfortable
  - result fields: `service, requests, error_pct, latency_ms, revenue`
  - `visualizationSettings`: `{"table":{"rowDensity":"comfortable","enableSparklines":false}}`
- **Table · monospaced font** — monospacedFontColumns
  - result fields: `service, requests, error_pct, latency_ms, revenue`
  - `visualizationSettings`: `{"table":{"rowDensity":"condensed","enableSparklines":false,"monospacedFontEnabled":true,"monospacedFontColumns":[["service"],["requests"]]}}`
- **Table · line wrap** — linewrapEnabled + lineWrapIds
  - result fields: `diagnosis, error_pct, latency_ms`
  - `visualizationSettings`: `{"table":{"rowDensity":"condensed","enableSparklines":false,"linewrapEnabled":true,"lineWrapIds":[["diagnosis"]]}}`
- **Table · no wrap** — truncated text (default)
  - result fields: `diagnosis, error_pct, latency_ms`
  - `visualizationSettings`: `{"table":{"rowDensity":"condensed","enableSparklines":false}}`
- **Table · automatic sparklines** — enableSparklines (arrays with timeframe/interval)
  - result fields: `service, requests_hour, latency_hour, error_pct, latency_ms, timeframe, interval`
  - `visualizationSettings`: `{"table":{"rowDensity":"condensed","enableSparklines":true,"hiddenColumns":[["timeframe"],["interval"]]}}`
- **Table · area sparkline column** — columnTypeOverrides = sparkline-area
  - result fields: `service, requests_hour, latency_hour, error_pct, latency_ms, timeframe, interval`
  - `visualizationSettings`: `{"table":{"rowDensity":"condensed","enableSparklines":false,"columnTypeOverrides":[{"id":1000001,"fields":["requests_hour"],"value":"sparkline-area","disableRemoval":false},{"id":1000002,"fields":["latency_hour"],"value":"sparkline-area","disableRemoval":false}],"hiddenColumns":[["timeframe"],["interval"]]}}`
- **Table · bar sparkline column** — columnTypeOverrides = sparkline-bar
  - result fields: `service, requests_hour, latency_hour, error_pct, latency_ms, timeframe, interval`
  - `visualizationSettings`: `{"table":{"rowDensity":"condensed","enableSparklines":false,"columnTypeOverrides":[{"id":1000003,"fields":["requests_hour"],"value":"sparkline-bar","disableRemoval":false},{"id":1000004,"fields":["latency_hour"],"value":"sparkline-bar","disableRemoval":false}],"hiddenColumns":[["timeframe"],["interval"]]}}`
- **Table · sparkline with min/max** — showSparklineContextValues
  - result fields: `service, requests_hour, latency_hour, error_pct, latency_ms, timeframe, interval`
  - `visualizationSettings`: `{"table":{"rowDensity":"condensed","enableSparklines":false,"columnTypeOverrides":[{"id":1000005,"fields":["requests_hour"],"value":"sparkline","disableRemoval":false},{"id":1000006,"fields":["latency_hour"],"value":"sparkline","disableRemoval":false}],"hiddenColumns":[["timeframe"],["interval"]],"showSparklineContextValues":true}}`
- **Table · meterbar column** — columnTypeOverrides = meterbar
  - result fields: `service, cpu_pct, error_pct`
  - `visualizationSettings`: `{"table":{"rowDensity":"condensed","enableSparklines":false,"columnTypeOverrides":[{"id":1000007,"fields":["cpu_pct"],"value":"meterbar","disableRemoval":false}]}}`
- **Table · markdown column** — columnTypeOverrides = markdown
  - result fields: `detail, error_pct`
  - `visualizationSettings`: `{"table":{"rowDensity":"condensed","enableSparklines":false,"columnTypeOverrides":[{"id":1000008,"fields":["detail"],"value":"markdown","disableRemoval":false}]}}`
- **Table · color on value** — thresholds, color on text
  - result fields: `service, requests, error_pct, latency_ms, revenue`
  - `visualizationSettings`: `{"table":{"rowDensity":"condensed","enableSparklines":false,"colorThresholdTarget":"value"},"thresholds":[{"id":1,"field":"error_pct","title":"","isEnabled":true,"rules":[{"id":0,"color":{"Default":"var(--dt-colors-charts-status-warning-default, #eea53c)"},"comparator":"≥","label":"Warning","value":0.9},{"id":1,"color":{"Default":"var(--dt-colors-charts-status-critical-default, #c62239)"},"comparator":"≥","label":"Critical","value":1.3}]},{"id":2,"field":"latency_ms","title":"","isEnabled":true,"rules":[{"id":0,"color":{"Default":"var(--dt-colors-charts-status-warning-default, #eea53c)"},"comparator":"≥","label":"Warning","value":150},{"id":1,"color":{"Default":"var(--dt-colors-charts-status-critical-default, #c62239)"},"comparator":"≥","label":"Critical","value":250}]}]}`
- **Table · cell background color** — thresholds, background
  - result fields: `service, requests, error_pct, latency_ms, revenue`
  - `visualizationSettings`: `{"table":{"rowDensity":"condensed","enableSparklines":false,"colorThresholdTarget":"background"},"thresholds":[{"id":1,"field":"error_pct","title":"","isEnabled":true,"rules":[{"id":0,"color":{"Default":"var(--dt-colors-charts-status-warning-default, #eea53c)"},"comparator":"≥","label":"Warning","value":0.9},{"id":1,"color":{"Default":"var(--dt-colors-charts-status-critical-default, #c62239)"},"comparator":"≥","label":"Critical","value":1.3}]},{"id":2,"field":"latency_ms","title":"","isEnabled":true,"rules":[{"id":0,"color":{"Default":"var(--dt-colors-charts-status-warning-default, #eea53c)"},"comparator":"≥","label":"Warning","value":150},{"id":1,"color":{"Default":"var(--dt-colors-charts-status-critical-default, #c62239)"},"comparator":"≥","label":"Critical","value":250}]}]}`
- **Table · whole row colored** — line color by error
  - result fields: `service, requests, error_pct, latency_ms, revenue`
  - `visualizationSettings`: `{"table":{"rowDensity":"condensed","enableSparklines":false,"colorThresholdTarget":"background","enableThresholdInRow":true,"selectedColumnForRowThreshold":"error_pct"},"thresholds":[{"id":1,"field":"error_pct","title":"","isEnabled":true,"rules":[{"id":0,"color":{"Default":"var(--dt-colors-charts-status-warning-default, #eea53c)"},"comparator":"≥","label":"Warning","value":0.9},{"id":1,"color":{"Default":"var(--dt-colors-charts-status-critical-default, #c62239)"},"comparator":"≥","label":"Critical","value":1.3}]}]}`
- **Table · sorted by error** — sortBy error_pct desc
  - result fields: `service, requests, error_pct, latency_ms, revenue`
  - `visualizationSettings`: `{"table":{"rowDensity":"condensed","enableSparklines":false,"sortBy":[{"columnId":"[\"error_pct\"]","direction":"descending"}]}}`
- **Table · hidden columns** — hiddenColumns
  - result fields: `service, requests, error_pct, latency_ms, revenue`
  - `visualizationSettings`: `{"table":{"rowDensity":"condensed","enableSparklines":false,"hiddenColumns":[["revenue"],["requests"]]}}`
- **Table · duration and date** — formatted duration and timestamp types
  - result fields: `service, error_pct, worst_latency, last`
  - `visualizationSettings`: `{"table":{"rowDensity":"condensed","enableSparklines":false}}`

## `recordView`

**Result shape:** 1 record; shows each field and value one below the other.

**Real-data example** (Details of the most recent problem (1 record)):

```dql
fetch dt.davis.problems
| dedup display_id, sort:{timestamp desc}
| filter dt.davis.is_duplicate == false
| sort event.start desc
| limit 1
| fields Problem = display_id, Name = event.name, Category = event.category, Status = event.status, Start = event.start
```

**Validated variations (1):**

- **Record · recordView** — recordView (field/value)
  - result fields: `service, requests, error_pct, latency_ms, revenue`
  - `visualizationSettings`: `{}`
