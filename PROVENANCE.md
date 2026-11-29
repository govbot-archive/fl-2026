# Provenance: Florida 2026 Regular Session

This repo is the archive of one finished legislative session: **Florida 2026 Regular Session**
(OpenStates session id `2026`, 2026-01-13 to 2026-03-13). It holds only that session's folder:

    country:us/state:fl/sessions/2026/

| | |
|---|---|
| Bills | 1,916: 1,897 from the source commit below + 19 from the July 2026 archive |
| Files | 10,972 |
| Bills with roll-call votes | 877 |
| OpenStates' count when copied | 1,931 (API 2026-11-27 (FL pull)) |
| Added from the July 2026 archive | 19 bills OpenStates stopped returning mid-session, from [`govbot-history/fl-legislation`](https://github.com/govbot-history/fl-legislation/tree/6f916f2cf807498a89c8a9e60ac7cb8b8be503c2) @ `6f916f2c` (2026-07-15): SPB7010, SPB7012, SPB7014, SPB7016, SPB7018, SPB7020, SPB7022, SPB7024, SPB7026, SPB7028, SPB7030, SPB7032, SPB7034, SPB7036, SPB7038, SPB7040, SPB7044, SPB7046, SPB7048 |
| Copied from | [`govbot-history/fl-legislation-data`](https://github.com/govbot-history/fl-legislation-data) (until 2026-11-27: `govbot-data/fl-legislation`) |
| Source commit | [`3587b0ece00a753f262ae1f5730581cb12e3a65b`](https://github.com/govbot-history/fl-legislation-data/tree/3587b0ece00a753f262ae1f5730581cb12e3a65b) (2026-11-25T02:05:06-06:00) |
| Copied on | 2026-11-29 |

**Full git history** (when each bill, action and vote was first seen) is in the source repo above, not here.
The raw OpenStates scrapes it was built from are in [`govbot-history/fl-legislation-scraper`](https://github.com/govbot-history/fl-legislation-scraper).

To check this copy against its source:

    git clone https://github.com/govbot-history/fl-legislation-data.git src
    git -C src checkout 3587b0ece00a753f262ae1f5730581cb12e3a65b
    diff -r src/country:us/state:fl/sessions/2026 country:us/state:fl/sessions/2026   # no output: identical; "Only in" lines for the 19 July-archive bills

**The 19 July-archive bills** were in the old one-file-per-entry layout. They were converted
the way every live repo was on 2026-11-25: `backfill_logs.py` replayed the raw scrapes in
`govbot-history/fl-legislation-scraper`, so **`first_seen` = the date of the first scrape that had the item**,
then `convert_logs.py` folded the old log files into `action_logs.jsonl` / `vote_event_logs.jsonl`.

Data license: CC BY 4.0 (credit Govbot, Chi Hack Night). Made by
[chihacknight/govbot](https://github.com/chihacknight/govbot).
