# BuildRight Open Data

[![mcptry](https://mcptry.com/badge/io.github.raccoontower/buildright)](https://mcptry.com/servers/io.github.raccoontower/buildright)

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

## MCP server for AI agents

Agents can use BuildRight, not only cite it. Public MCP server (Streamable HTTP, no authentication, 60 requests/min per IP). Reading is free; anything a person receives through an agent (a course, a full rigging plan or JSA) goes through payment or a free registration on the site:

    https://buildrightacademy.us/api/mcp

    claude mcp add --transport http buildright https://buildrightacademy.us/api/mcp

| Tool | What it does |
|---|---|
| `search_courses(query?, category?, language?, limit?)` | Live course catalog: price, hours, certificate validity, audience, URL |
| `get_course(slug)` | Course details + the course page link where the user buys (the agent never pays) |
| `rigging_plan_class(load_lb, lift_method, gin_pole?, structural_mod?, load_angle?, tag_angle?)` | Plan class II/III/IV and who signs, by the criteria of the Rigging Plan Generator; the full plan/PDF is built on the site after free registration |
| `osha_requirement(topic)` | 29 CFR 1926 numeric/training requirements with paragraph numbers (same data as `osha-requirements`) |
| `list_free_tools()` | Free tools, calculators, games, the Rigging Plan Generator |
| `create_course_order(items:[{slug, seats}], email?, company?)` | Stripe Checkout link at the live site prices (seats 1-500, up to 10 lines; site volume discounts for team seats). Nothing is charged: the human pays on the link, access/seats are granted after payment |
| `draft_rigging_plan(gross_load_lb, lift_method, ...)` | Plan class + summary and a `claim_url`; after free sign-in the inputs load into the Rigging Plan Generator (diagram, WLL checks, PDF). Draft link valid 30 days |
| `draft_jsa(task_description, site_type?, equipment?, height_ft?, crew_size?)` | Template-based JSA preview (steps, hazards, OSHA refs); full JSA with controls, signatures and PDF at `claim_url` after free sign-in |

Server card: https://buildrightacademy.us/.well-known/mcp/server-card.json (`server.json` in this repo is the MCP Registry manifest, name `io.github.raccoontower/buildright`). Links returned by the tools carry `utm_source=ai-agent&utm_medium=mcp`. Rigging class output is a criteria check, not engineering advice: verify with your edition of ANSI/TIA-322 and ASSP A10.48.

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
