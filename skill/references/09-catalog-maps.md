# Maps: bubbleMap, dotMap, connectionMap and choropleth

Catalog distilled from a Dynatrace visualization showcase: every variation below was executed and checked rendered on screen. Copy the `visualizationSettings` object of the variation that fits your data and change only the field names (`recordField`, `field`, `dataMapping`, `identifier`…) to the fields of your query. Do not invent keys that do not appear here.

Field names inside the settings (e.g. `availability_pct`, `service`, `requests`) come from the showcase; replace them with the aliases of your own query.

Timeframe guardrail: every tile follows the dashboard timeframe (default 30 minutes). Never add a tile `timeframe` or a `from:` to a tile query, and do not put a period in labels (e.g. "(7d)"); the variations that used their own timeframe were removed from this catalog.

## `bubbleMap`

**Result shape:** Numeric latitude and longitude + a number for the radius; optional color (number or text).

**Real-data example** (RUM sessions per region of one country. RUM provides the region ISO code; coordinates come from a fixed centroid table (reference data, not fabricated metrics). Example for Brazil: replace the table with the regions of the country you need):

```dql
fetch user.events
| filter geo.country.iso_code == "BR" and isNotNull(geo.region.iso_code)
| summarize {Sessions = countDistinct(dt.rum.session.id), Events = count()}, by:{code = geo.region.iso_code}
| lookup [data record(code = "AC", lat = -9.0, lon = -70.5), record(code = "AL", lat = -9.6, lon = -36.6), record(code = "AM", lat = -4.2, lon = -64.6), record(code = "AP", lat = 1.4, lon = -51.8), record(code = "BA", lat = -12.6, lon = -41.7), record(code = "CE", lat = -5.2, lon = -39.5), record(code = "DF", lat = -15.8, lon = -47.8), record(code = "ES", lat = -19.6, lon = -40.6), record(code = "GO", lat = -15.9, lon = -49.6), record(code = "MA", lat = -5.0, lon = -45.3), record(code = "MG", lat = -18.5, lon = -44.6), record(code = "MS", lat = -20.5, lon = -54.8), record(code = "MT", lat = -12.9, lon = -55.9), record(code = "PA", lat = -3.8, lon = -52.5), record(code = "PB", lat = -7.2, lon = -36.6), record(code = "PE", lat = -8.4, lon = -37.9), record(code = "PI", lat = -7.4, lon = -42.7), record(code = "PR", lat = -24.6, lon = -51.6), record(code = "RJ", lat = -22.3, lon = -42.7), record(code = "RN", lat = -5.8, lon = -36.6), record(code = "RO", lat = -10.9, lon = -63.0), record(code = "RR", lat = 2.0, lon = -61.4), record(code = "RS", lat = -29.7, lon = -53.3), record(code = "SC", lat = -27.3, lon = -50.5), record(code = "SE", lat = -10.6, lon = -37.4), record(code = "SP", lat = -22.2, lon = -48.7), record(code = "TO", lat = -10.2, lon = -48.3)], sourceField:code, lookupField:code, fields:{lat, lon}
| filter isNotNull(lat)
| fields code, latitude = lat, longitude = lon, Sessions, Events
```

**Validated variations (6):**

- **bubbleMap · numeric color** — country-level zoom, BR outline, numeric color
  - result fields: `city, region, latitude, longitude, revenue, error_pct`
  - `visualizationSettings`: `{"dataMapping":{"latitude":"latitude","longitude":"longitude","radius":"revenue","displayedFields":["city","region"],"dimension":"error_pct"},"mapRadius":{"sizeInterpolation":"fixed","scale":"linear","radius":12,"radiusRange":[4,10]},"mapView":{"defaultZoom":"custom","latitude":-14.5,"longitude":-52.0,"zoom":3.1},"regions":{"showRegions":true,"regions":["BR"]}}`
- **bubbleMap · categorical color** — text dimension
  - result fields: `city, region, latitude, longitude, revenue, error_pct`
  - `visualizationSettings`: `{"dataMapping":{"latitude":"latitude","longitude":"longitude","radius":"revenue","displayedFields":["city"],"dimension":"region"},"mapRadius":{"sizeInterpolation":"fixed","scale":"linear","radius":12,"radiusRange":[4,10]},"mapView":{"defaultZoom":"custom","latitude":-14.5,"longitude":-52.0,"zoom":3.1},"regions":{"showRegions":true,"regions":["BR"]}}`
- **bubbleMap · custom colors** — categoricalCustomColors
  - result fields: `city, latitude, longitude, revenue, state`
  - `visualizationSettings`: `{"dataMapping":{"latitude":"latitude","longitude":"longitude","radius":"revenue","displayedFields":["city"],"dimension":"state"},"mapRadius":{"sizeInterpolation":"fixed","scale":"linear","radius":12,"radiusRange":[4,10]},"mapView":{"defaultZoom":"custom","latitude":-14.5,"longitude":-52.0,"zoom":3.1},"regions":{"showRegions":true,"regions":["BR"]},"colorModeType":{"colorMode":"custom-colors","categoricalCustomColors":[{"value":"success","comparator":"=","color":"var(--dt-colors-charts-status-ideal-default, #2f6862)"},{"value":"failure","comparator":"=","color":"var(--dt-colors-charts-status-critical-default, #c62239)"}]}}`
- **bubbleMap · numeric palette** — numericColorPalette = red
  - result fields: `city, region, latitude, longitude, revenue, error_pct`
  - `visualizationSettings`: `{"dataMapping":{"latitude":"latitude","longitude":"longitude","radius":"revenue","displayedFields":["city"],"dimension":"error_pct"},"mapRadius":{"sizeInterpolation":"fixed","scale":"linear","radius":12,"radiusRange":[4,10]},"mapView":{"defaultZoom":"custom","latitude":-14.5,"longitude":-52.0,"zoom":3.1},"regions":{"showRegions":true,"regions":["BR"]},"colorModeType":{"colorMode":"color-palette","numericColorPalette":"red"}}`
- **bubbleMap · world, bubble grows with zoom** — defaultZoom world + sizeInterpolation zoom
  - result fields: `city, region, latitude, longitude, revenue, error_pct`
  - `visualizationSettings`: `{"dataMapping":{"latitude":"latitude","longitude":"longitude","radius":"revenue","displayedFields":["city"],"dimension":"error_pct"},"mapRadius":{"sizeInterpolation":"zoom","scale":"linear","radius":12,"radiusRange":[6,30]},"mapView":{"defaultZoom":"world","latitude":0,"longitude":0,"zoom":0},"regions":{"showRegions":true,"regions":["BR"]}}`
- **bubbleMap · no legend, no outline** — defaultZoom data, showLegend false
  - result fields: `city, region, latitude, longitude, revenue, error_pct`
  - `visualizationSettings`: `{"dataMapping":{"latitude":"latitude","longitude":"longitude","radius":"revenue","displayedFields":["city"],"dimension":"error_pct"},"mapRadius":{"sizeInterpolation":"fixed","scale":"linear","radius":12,"radiusRange":[4,39]},"mapView":{"defaultZoom":"data","latitude":0,"longitude":0,"zoom":0},"regions":{"showRegions":false,"regions":[]},"legend":{"showLegend":false}}`

## `dotMap`

**Result shape:** Numeric latitude and longitude; optional color.

**Real-data example** (RUM sessions per region of one country. RUM provides the region ISO code; coordinates come from a fixed centroid table (reference data, not fabricated metrics). Example for Brazil: replace the table with the regions of the country you need):

```dql
fetch user.events
| filter geo.country.iso_code == "BR" and isNotNull(geo.region.iso_code)
| summarize {Sessions = countDistinct(dt.rum.session.id), Events = count()}, by:{code = geo.region.iso_code}
| lookup [data record(code = "AC", lat = -9.0, lon = -70.5), record(code = "AL", lat = -9.6, lon = -36.6), record(code = "AM", lat = -4.2, lon = -64.6), record(code = "AP", lat = 1.4, lon = -51.8), record(code = "BA", lat = -12.6, lon = -41.7), record(code = "CE", lat = -5.2, lon = -39.5), record(code = "DF", lat = -15.8, lon = -47.8), record(code = "ES", lat = -19.6, lon = -40.6), record(code = "GO", lat = -15.9, lon = -49.6), record(code = "MA", lat = -5.0, lon = -45.3), record(code = "MG", lat = -18.5, lon = -44.6), record(code = "MS", lat = -20.5, lon = -54.8), record(code = "MT", lat = -12.9, lon = -55.9), record(code = "PA", lat = -3.8, lon = -52.5), record(code = "PB", lat = -7.2, lon = -36.6), record(code = "PE", lat = -8.4, lon = -37.9), record(code = "PI", lat = -7.4, lon = -42.7), record(code = "PR", lat = -24.6, lon = -51.6), record(code = "RJ", lat = -22.3, lon = -42.7), record(code = "RN", lat = -5.8, lon = -36.6), record(code = "RO", lat = -10.9, lon = -63.0), record(code = "RR", lat = 2.0, lon = -61.4), record(code = "RS", lat = -29.7, lon = -53.3), record(code = "SC", lat = -27.3, lon = -50.5), record(code = "SE", lat = -10.6, lon = -37.4), record(code = "SP", lat = -22.2, lon = -48.7), record(code = "TO", lat = -10.2, lon = -48.3)], sourceField:code, lookupField:code, fields:{lat, lon}
| filter isNotNull(lat)
| fields code, latitude = lat, longitude = lon, Sessions, Events
```

**Validated variations (5):**

- **dotMap · pin** — shape = pin
  - result fields: `city, region, latitude, longitude, error_pct, direction_deg`
  - `visualizationSettings`: `{"mapView":{"defaultZoom":"custom","latitude":-14.5,"longitude":-52.0,"zoom":3.1},"regions":{"showRegions":true,"regions":["BR"]},"dataMapping":{"latitude":"latitude","longitude":"longitude","dimension":"error_pct","displayedFields":["city"]},"mapShape":{"shapeStyle":"shape","shape":"pin","shapeSize":32}}`
- **dotMap · star** — shape = star
  - result fields: `city, region, latitude, longitude, error_pct, direction_deg`
  - `visualizationSettings`: `{"mapView":{"defaultZoom":"custom","latitude":-14.5,"longitude":-52.0,"zoom":3.1},"regions":{"showRegions":true,"regions":["BR"]},"dataMapping":{"latitude":"latitude","longitude":"longitude","dimension":"region","displayedFields":["city"]},"mapShape":{"shapeStyle":"shape","shape":"star","shapeSize":28}}`
- **dotMap · triangle with direction** — shape = triangle, bearing = data
  - result fields: `city, region, latitude, longitude, error_pct, direction_deg`
  - `visualizationSettings`: `{"mapView":{"defaultZoom":"custom","latitude":-14.5,"longitude":-52.0,"zoom":3.1},"regions":{"showRegions":true,"regions":["BR"]},"dataMapping":{"latitude":"latitude","longitude":"longitude","bearingValue":"direction_deg","dimension":"city","displayedFields":["error_pct"]},"mapShape":{"shapeStyle":"shape","shape":"triangle","shapeSize":28,"bearing":"data"}}`
- **dotMap · icon** — shapeStyle = icon + icon.icon
  - result fields: `city, region, latitude, longitude, error_pct, direction_deg`
  - `visualizationSettings`: `{"mapView":{"defaultZoom":"custom","latitude":-14.5,"longitude":-52.0,"zoom":3.1},"regions":{"showRegions":true,"regions":["BR"]},"dataMapping":{"latitude":"latitude","longitude":"longitude","dimension":"region","displayedFields":["city"]},"mapShape":{"shapeStyle":"icon","shapeSize":28},"icon":{"showIcon":true,"icon":"DataCenterFilledIcon"}}`
- **dotMap · emoji** — shapeStyle = emoji
  - result fields: `city, region, latitude, longitude, error_pct, direction_deg`
  - `visualizationSettings`: `{"mapView":{"defaultZoom":"custom","latitude":-14.5,"longitude":-52.0,"zoom":3.1},"regions":{"showRegions":true,"regions":["BR"]},"dataMapping":{"latitude":"latitude","longitude":"longitude","displayedFields":["city"]},"mapShape":{"shapeStyle":"emoji","shapeSize":28},"emoji":"🏢"}`

## `connectionMap`

**Result shape:** Arrays of latitudes and longitudes per row (origin → destination) + optional number for color. Only use it if the data has real coordinate pairs.

**Real-data example:** there is no standard source with coordinate pairs; only use this visualization if the scan finds origin and destination with latitude/longitude.

**Validated variations (3):**

- **connectionMap · solid, arrow at start** — solid, smooth, start, thickness 2
  - result fields: `route, latitudes, longitudes, traffic_req, error_pct`
  - `visualizationSettings`: `{"dataMapping":{"latitudeList":"latitudes","longitudeList":"longitudes","dimension":"error_pct","displayedFields":["route"]},"mapLine":{"curve":"smooth","directionIndicator":"start","line":"solid","thickness":2},"mapView":{"defaultZoom":"custom","latitude":-14.5,"longitude":-52.0,"zoom":3.1},"regions":{"showRegions":true,"regions":["BR"]}}`
- **connectionMap · dashed, arrow at end** — dashed, linear, end, thickness 4
  - result fields: `route, latitudes, longitudes, traffic_req, error_pct`
  - `visualizationSettings`: `{"dataMapping":{"latitudeList":"latitudes","longitudeList":"longitudes","dimension":"route"},"mapLine":{"curve":"linear","directionIndicator":"end","line":"dashed","thickness":4},"mapView":{"defaultZoom":"data","latitude":0,"longitude":0,"zoom":0}}`
- **connectionMap · arrows on both ends** — directionIndicator = both, thickness 6
  - result fields: `route, latitudes, longitudes, traffic_req, error_pct`
  - `visualizationSettings`: `{"dataMapping":{"latitudeList":"latitudes","longitudeList":"longitudes","dimension":"route"},"mapLine":{"curve":"smooth","directionIndicator":"both","line":"solid","thickness":6},"mapView":{"defaultZoom":"data","latitude":0,"longitude":0,"zoom":0}}`

## `choropleth`

**Result shape:** ISO 3166-1 alpha-2 country code (e.g. `US`, `BR`) + a number.

**Real-data example** (RUM sessions per country (ISO 3166-1 alpha-2 code)):

```dql
fetch user.events
| filter isNotNull(geo.country.iso_code)
| summarize Sessions = countDistinct(dt.rum.session.id), by:{country = geo.country.iso_code}
```

**Validated variations (3):**

- **choropleth · numeric palette** — numericColorPalette = red
  - result fields: `country_iso, requests_k`
  - `visualizationSettings`: `{"dataMapping":{"countryCode":"country_iso","dimension":"requests_k"},"colorModeType":{"colorMode":"color-palette","numericColorPalette":"red"},"mapView":{"defaultZoom":"world","latitude":0,"longitude":0,"zoom":0}}`
- **choropleth · colors by threshold** — sequentialCustomColors ≥ 0 / 40 / 150
  - result fields: `country_iso, requests_k`
  - `visualizationSettings`: `{"dataMapping":{"countryCode":"country_iso","dimension":"requests_k"},"colorModeType":{"colorMode":"custom-colors","sequentialCustomColors":[{"value":0,"comparator":"≥","color":"var(--dt-colors-charts-status-ideal-default, #2f6862)"},{"value":40,"comparator":"≥","color":"var(--dt-colors-charts-status-warning-default, #eea53c)"},{"value":150,"comparator":"≥","color":"var(--dt-colors-charts-status-critical-default, #c62239)"}]},"mapView":{"defaultZoom":"world","latitude":0,"longitude":0,"zoom":0}}`
- **choropleth · categorical, no legend** — categoricalCustomColors + showLegend false
  - result fields: `country_iso, band`
  - `visualizationSettings`: `{"dataMapping":{"countryCode":"country_iso","dimension":"band"},"colorModeType":{"colorMode":"custom-colors","categoricalCustomColors":[{"value":"high","comparator":"=","color":"var(--dt-colors-charts-status-critical-default, #c62239)"},{"value":"medium","comparator":"=","color":"var(--dt-colors-charts-status-warning-default, #eea53c)"},{"value":"low","comparator":"=","color":"var(--dt-colors-charts-status-ideal-default, #2f6862)"}]},"legend":{"showLegend":false},"mapView":{"defaultZoom":"world","latitude":0,"longitude":0,"zoom":0}}`
