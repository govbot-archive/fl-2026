# Florida legislature: 2026 Regular Session (2026)

**A finished legislative session, archived.** 2026-01-13 to 2026-03-13.
Part of [Govbot](https://github.com/chihacknight/govbot), open, version-controlled
U.S. legislation data built from OpenStates scrapes (Chi Hack Night).

## What this repo is
One session's bills, copied unchanged out of Govbot's older repos, when Govbot moved to one repo per session
(Nov 2026). Nothing here is scraped again. Corrections are made as visible commits until the repo
is locked read-only.

| | |
|---|---|
| This session's data | this repo |
| Its full git history | [govbot-history/fl-legislation-data](https://github.com/govbot-history/fl-legislation-data) |
| The raw scrapes it was built from | [govbot-history/fl-legislation-scraper](https://github.com/govbot-history/fl-legislation-scraper) |
| Current sessions | [govbot-data](https://github.com/govbot-data) |
| Every jurisdiction and repo | [catalog.json](https://chihacknight.github.io/govbot/catalog.json) · [llms.txt](https://chihacknight.github.io/govbot/llms.txt) |
| Where this copy came from | [PROVENANCE.md](PROVENANCE.md) |

## Known gaps
- Some bills that OpenStates stopped returning partway through the session are included here, copied from the July 2026 archive ([govbot-history/fl-legislation](https://github.com/govbot-history/fl-legislation)). Each one stops where OpenStates dropped it: anything that happened to it later is missing.
- Govbot's scrapes did not collect this session between 2026-02-12 and 2026-02-24 (it adjourned on 2026-03-13): actions from those days carry a later `first_seen`, and a step that changed again before the next scrape is missing.
- 49 roll-call votes on 33 House bills are missing, every one a House committee vote dated February 2026. OpenStates has them, but no Govbot scrape ever collected them: they cluster in and around the gap above.
- When this copy was made, OpenStates listed more bills for this session than it holds (the counts are in PROVENANCE.md).

## Layout
`country:us/state:fl/sessions/2026/bills/{bill id}/`
- `metadata.json`: the bill (title, sponsors, actions, versions, sources)
- `action_logs.jsonl`: one line per action. `first_seen` is the date of the first scrape that had it.
- `vote_event_logs.jsonl`: one line per roll call. A vote can appear more than once; the last line per `id` is the current one.
- `files/`: bill text (PDFs and web pages) and its extracted text, for the bills that have them

## Licence
Data: CC BY 4.0. Credit "Govbot (Chi Hack Night)".
