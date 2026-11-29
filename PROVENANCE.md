# Provenance: Oklahoma 2025 Regular Session

This repo is the archive of one finished legislative session: **Oklahoma 2025 Regular Session**
(OpenStates session id `2025`, 2025-02-03 to 2025-05-30). It holds only that session's folder:

    country:us/state:ok/sessions/2025/

| | |
|---|---|
| Bills | 3,257 |
| Files | 7,714 |
| Bills with roll-call votes | 1,203 |
| OpenStates' count when copied | 3,258 (API 2026-11-28) |
| Source | the raw history: [`govbot-history/ok-legislation-scraper`](https://github.com/govbot-history/ok-legislation-scraper) |
| Source commit | [`632217b7dd74176965093a137f27ac8527ccbdee`](https://github.com/govbot-history/ok-legislation-scraper/tree/632217b7dd74176965093a137f27ac8527ccbdee) (2025-12-04T21:34:15+00:00) |
| Built on | 2026-11-29 |

**How it was built**

- The source commit above is the last scrape that held this session. Its `_data/ok/` was formatted
  by Govbot's formatter (`actions/format/main.py`, govbot main at [`27ee8a42253c2d55c18ce97b36779dc29caac2fa`](https://github.com/chihacknight/govbot/tree/27ee8a42253c2d55c18ce97b36779dc29caac2fa)) into an empty repo.
- `backfill_logs.py` then replayed every scrape in the source repo (278 scrapes), so
  **`first_seen` = the date of the first scrape that had the item**.

Data license: CC BY 4.0 (credit Govbot, Chi Hack Night). Made by
[chihacknight/govbot](https://github.com/chihacknight/govbot).
