# BuildRight Open Data

Open, machine-readable reference tables from [BuildRight Academy](https://buildrightacademy.us) — online safety training for telecom tower and construction crews in the USA. Every table is available as CSV and JSON. Licensed **CC BY 4.0**: reuse freely with attribution.

Live, always-current version with schema.org markup: **https://buildrightacademy.us/open-data**

## Tables

| Table | CSV | JSON | What it contains |
|---|---|---|---|
| Course catalog | [courses.csv](data/courses.csv) | [courses.json](data/courses.json) | Every published course: price (USD, one-time), duration in hours, access months, certificate validity, audience, module topics, URL |
| Rigging plan classes | [rigging-plan-classes.csv](data/rigging-plan-classes.csv) | [json](data/rigging-plan-classes.json) | Classes II / III / IV (ANSI/ASSP A10.48-2023 approach): load limit, scope, who develops the plan, signature lines |
| Class triggers | [rigging-class-triggers.csv](data/rigging-class-triggers.csv) | [json](data/rigging-class-triggers.json) | The thresholds (500 lb, 2,000 lb, 10 deg, 70 deg, gin pole, structural change...) that force a minimum class |
| OSHA 29 CFR 1926 numbers | [osha-requirements.csv](data/osha-requirements.csv) | [json](data/osha-requirements.json) | Fall protection 6 ft / 10 ft, anchorage 5,000 lb, 1,800 lb arresting force, 6 ft free fall, 3.5 ft deceleration, ladders, trenches, crane power-line clearance (Table A), with exact paragraph and eCFR link |
| Tower & telecom severe injuries | [telecom-severe-injuries.csv](data/telecom-severe-injuries.csv) | [json](data/telecom-severe-injuries.json) | 2,441 OSHA severe-injury cases 2015-2025 by event type, year, fall height, heat month, state |

`data/all.json` holds all tables in one file. Column descriptions are inside every JSON file (`columns`).

## Provenance and caveats

- **OSHA table**: each row cites the 29 CFR paragraph and was checked against the eCFR text current as of 2026-12-16. State plans and later amendments may differ. Not legal advice.
- **Rigging classes**: criteria as implemented in the BuildRight [Rigging Plan Generator](https://buildrightacademy.us/rigging-plan-generator), consistent with published summaries of ANSI/ASSP A10.48-2023. A10.48 and ANSI/TIA-322 are paid standards — verify against your edition. Not engineering advice.
- **Severe injuries**: BuildRight analysis of OSHA Severe Injury Reports (federal OSHA jurisdiction), NAICS 517 + 2371, Jan 2015 - Oct 2025. Full write-up: https://buildrightacademy.us/safety-report-2026
- **Courses**: snapshot of the live catalog on the date in `modified`; the website is authoritative for current prices. BuildRight does not issue OSHA 10/30 Outreach (DOL) cards.

## Stable URLs

The same files are served at `https://buildrightacademy.us/open-data/<table>.csv` and `.json` (hourly refresh).

## Cite as

> BuildRight Academy, Open Data (https://buildrightacademy.us/open-data), CC BY 4.0.

## License

[Creative Commons Attribution 4.0 International](LICENSE) — https://creativecommons.org/licenses/by/4.0/

## Update

Regenerated from the BuildRight Academy codebase (`scripts/open-data/export.mts`); static tables are re-verified against eCFR before each change.
