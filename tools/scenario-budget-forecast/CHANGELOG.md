# Changelog – Scenario Budget & Forecast
Format: [Keep a Changelog](https://keepachangelog.com/), versions: [SemVer](https://semver.org/).

## [1.5.0] – 2026-12-25
### Added
- A new colour theme, Money (green): a deep green header on a pale page, as in the OpenBaya app's Money. Eleven themes plus Auto, and the choice still applies to every Usualy Labs page.
### Fixed
- Blossom and Meadow: small print, links and green labels are darker, so they are easier to read.

## [1.4.0] – 2026-12-24
### Added
- Four more colour themes: Emerald (light), Graphite, Editorial (light) and Editorial night, as in the OpenBaya app. That makes ten plus Auto, and the choice still applies to every Usualy Labs page.
### Fixed
- The field tags in table headings are readable in every theme.

## [1.3.0] – 2026-12-12
### Changed
- Same screen sizes as every other tool: phone layout under 700px wide, tablet from 700px, laptop from 1024px. The page also knows whether it is used by touch or mouse, phones no longer zoom in when you tap a text box, and shared buttons are bigger on touch screens.

## [1.2.0] – 2026-12-12
### Added
- **Start over** button next to the theme menu: after a confirmation it clears this tool's saved answers in this browser and any inputs held in the page address, then reloads the tool fresh. The theme choice and other tools' data are kept.

## [1.1.0] – 2026-12-12
### Added
- Six colour themes shared across all Usualy Labs pages: Forest, Ocean, Sunset, Blossom (light), Meadow (light) and Midnight, plus Auto (Meadow on a light device, Forest on a dark one). Pick one from the Theme menu; the choice is remembered in this browser and applies to every tool.

## [1.0.3] – 2026-11-30
### Changed
- "More from Usualy Labs" menu no longer links to the Weekly Diet Planner (withdrawn).

## [1.0.2] – 2026-11-30
### Changed
- "More from Usualy Labs" menu now links to the Weekly Diet Planner.

## [1.0.1] – 2026-11-25
### Changed
- "More from Usualy Labs" menu now links to SDD to User Stories.

## [1.0.0] – 2026-11-18
First public release (tested in the private sandbox as 0.1.0).
### Added
- Data: entity master, account master, monthly actuals and optional budget from paste, file or a connected folder; column mapping with automatic guesses; data checks.
- Structure: P&L line order and type, revenue sign convention, date order, currency, analysis fields.
- Baseline: full-year budget or rolling forecast; seven forecast methods, per P&L line.
- Scenarios: chained scenarios with ordered rules (% change, add, set, ramp, volume × rate, one-off) targeted by any field combination and month range.
- P&L: monthly P&L against prior-year actuals, existing budget, baseline or another scenario; filter by field; chart; result by entity field.
- Export: long-format upload file with master IDs (Excel or CSV, sign convention and period format options); P&L pack with summary, scenario sheets and assumptions; settings file.
- Invented sample data, theme switcher, About & sources.
