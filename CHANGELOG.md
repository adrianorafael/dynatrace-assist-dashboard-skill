# Changelog

All notable changes to **Real-data Dashboard Builder for Dynatrace** are documented here.

Format: [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).
Versioning: [Semantic Versioning](https://semver.org/). For a skill, "breaking" means a change that alters the
workflow users rely on or the name under which the skill is installed.

## [Unreleased]

## [0.1.2] - 2026-12-11

### Changed
- Example prompts now name the skill (`real-data-dashboard-builder`) so Assist uses it. README and project page updated together.

## [0.1.1] - 2026-12-11

### Added
- **Example prompts** (databases, infrastructure, Kubernetes, logs, frontends, security, overall cockpit) in the README and
  on the project page, with tips on direct creation, plan review and the consumption report.

## [0.1.0] - 2026-12-11

### Added
- First public release: a Dynatrace Knowledge Base skill for Dynatrace Assist that builds one dashboard at a time
  from the real data of the environment (scan → plan → build → deliver).
- Starting question: review the plan first, or create the dashboard directly (plan shown and treated as approved).
- 198 validated visualization variations across 5 catalogs, one real-data DQL example per visualization.
- Two ways to import the result: **Dashboards → Upload**, or a blank dashboard → **Edit JSON**.
- **Consumption report** after the JSON: what the build scanned and what each dashboard refresh is expected to
  scan, measured from `dt.system.query_executions` with neutral query tags.

### Changed
- **Cost:** the dashboard default timeframe is 30 minutes, every tile follows it (no tile-specific timeframe) and
  every test query runs on the same 30-minute window. Variations that used their own timeframe were removed.
- **Read access:** the report needs permission to read `dt.system.query_executions`; without it the report is
  marked partial.
- Released under the MIT license.
- Skill name is `real-data-dashboard-builder` and permanent once created in the Knowledge Base.
