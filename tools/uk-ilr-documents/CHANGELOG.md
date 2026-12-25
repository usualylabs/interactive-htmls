# Changelog – ILR Documents and Letters
Format: [Keep a Changelog](https://keepachangelog.com/), versions: [SemVer](https://semver.org/).

## [1.7.0] – 2026-12-25
### Added
- A new colour theme, Money (green): a deep green header on a pale page, as in the OpenBaya app's Money. Eleven themes plus Auto, and the choice still applies to every Usualy Labs page.
### Fixed
- Blossom and Meadow: small print, links and green labels are darker, so they are easier to read.

## [1.6.0] – 2026-12-24
### Added
- Four more colour themes: Emerald (light), Graphite, Editorial (light) and Editorial night, as in the OpenBaya app. That makes ten plus Auto, and the choice still applies to every Usualy Labs page.

## [1.5.0] – 2026-12-12
### Changed
- Same screen sizes as every other tool: phone layout under 700px wide, tablet from 700px, laptop from 1024px. The page also knows whether it is used by touch or mouse, phones no longer zoom in when you tap a text box, and shared buttons are bigger on touch screens.

## [1.4.1] – 2026-12-12
### Changed
- The label above the title now reads **UK Visas & Related**, matching the renamed theme on the home page.

## [1.4.0] – 2026-12-12
### Added
- **Intra-Company Transfer (Tier 2 ICT) or Senior or Specialist Worker** in the visa list. It counts as lawful residence for 10-year long residence, but not towards 5-year Skilled Worker settlement (it is not a route to settlement and is not listed in Appendix Skilled Worker SW 21.2). A warning explains this when it is entered.
- A check for a missing first visa: if the oldest visa was granted inside the UK, the tool asks for the visa you first came in on.
### Changed
- Each visa asks where it was granted first, then asks for the date that applies: **Vignette valid from** for entry clearance from outside the UK, **Permission granted on** (the decision email or letter) for a switch or extension inside the UK.
- Good to know explains which date to use: a BRP collected after arriving from abroad has a later, administrative issue date, while for an in-UK grant with no vignette the BRP issue date is usually within days of the decision and is the closest record if the email is lost. Grants since November 2024 are eVisas with no BRP.

## [1.3.0] – 2026-12-12
### Added
- **Start over** button at the top of the page, next to the theme menu: clears every answer and goes back to the first step, after a confirmation. The menu's "Clear everything" is now also called Start over.

## [1.2.0] – 2026-12-12
### Changed
- Simpler steps: the fields and buttons come first, and the explanations for each step are under "Good to know" at the bottom. Shorter introduction and disclaimer line (the full disclaimer is in About).
- No more "Leave site?" prompt when closing the page. Answers are still never sent anywhere; use Save answers to a file to keep them.
- Each visa and trip is a card with more room for the fields.
### Fixed
- Bold words in the privacy note no longer break onto their own lines.

## [1.1.0] – 2026-12-12
### Added
- Six colour themes shared across all Usualy Labs pages: Forest, Ocean, Sunset, Blossom (light), Meadow (light) and Midnight, plus Auto (Meadow on a light device, Forest on a dark one). Pick one from the Theme menu; the choice is remembered in this browser and applies to every tool.

## [1.0.0] – 2026-12-12
First public release, split out of Indefinite Leave to Remain 1.0.0 (now the ILR Eligibility Calculator).
### Added
- Two paths. Full: your details, visas, trips, employer and job details fill in the letters, the absence tables and the checklist. Lite: a short outline (route, visa switch, gaps, job title change, remote working, HR leave records, trips to list, exceptional absence, airside transit, bank statement, joint documents, public funds, driving licence), with every personal detail left as a highlighted placeholder.
- Lite letters and checklist are built from the outline choices only, so details typed in the full path never appear in them.
- Cover letter, employer support letter and employer absence letter, downloadable as Word (.docx).
- Document checklist grouped under the upload service headings, with tax years and council tax years worked out in the full path.
- Loads answers saved from the ILR Eligibility Calculator, and its own saved answers.
