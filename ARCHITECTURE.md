# CFB Betting System — Architecture Audit

_Last updated: 2026-07-28 (Phase 0 audit + Phase 1 foundation + Phase 2 historical stats)_

> **Phase 1 status: done** (committed `a6463de`). **Phase 2 status: done, pending your
> review.** See §7 for Phase 1 and §8 for Phase 2. Sections 1–6 below are the original
> Phase 0 audit, kept as-is for the historical record of what things looked like before
> the SQLite migration.

## 1. Repo map

```
data/
  fetch_stats.py      # CFBD: games, SP+, EPA, records + Open-Meteo weather
  fetch_odds.py        # The Odds API: spreads, consensus line, line movement
models/
  spread_model.py      # projects a spread, scores confidence signals, sizes units
  generate_report.py    # renders markdown report + dashboard JSON + picks log
  update_results.py     # grades picks, computes CLV, retrains weights
docs/data/              # JSON consumed by a dashboard (dashboard front-end itself is NOT in this repo)
outputs/                # generated markdown reports
.github/workflows/
  weekly_report.yml     # Tue 9am CT: fetch_stats -> fetch_odds -> spread_model -> generate_report -> commit
  results_updater.yml   # Mon 6am CT: update_results -> commit
```

No `requirements.txt`, `Makefile`, `.env.example`, or `tests/` directory exists anywhere in the repo.

## 2. Data sources currently ingested

| Source | Script | What | Auth |
|---|---|---|---|
| CollegeFootballData (CFBD) | `fetch_stats.py` | current-week games/schedule, SP+ ratings, advanced (EPA/success rate) stats, W-L records | `CFBD_API_KEY` env var, Bearer header |
| Open-Meteo | `fetch_stats.py::fetch_weather` | 7-day hourly forecast at venue lat/long, takes hour-0 temp/wind/precip | none (free) |
| The Odds API | `fetch_odds.py` | current spreads across 4 books (DK/FD/BetMGM/Caesars), consensus = simple average | `ODDS_API_KEY` env var, query param |
| CFBD (again) | `update_results.py::fetch_game_results` | final scores for grading | `CFBD_API_KEY` |

**Not yet ingested, despite being in the CLAUDE.md target list:** historical betting lines/closing lines, historical SP+/EPA back to 2019, injuries/roster/transfer portal data. Nothing in the repo fetches anything before "this week."

## 3. Storage — this is the biggest gap

**There is no database.** Everything is flat JSON files written by `json.dump`, and critically:

- `fetch_stats.py` → `data/stats/week_{w}_{y}.json`
- `fetch_odds.py` → `data/spreads/{opening|current}_week_{w}_{y}.json`
- `spread_model.py` → `data/analysis/week_{w}_{y}.json`

**None of `data/` is ever committed.** Both GitHub Actions workflows only `git add docs/data/ outputs/` (and `results_updater.yml` also adds `models/weights.json tracker/`). Since each Action run starts from a fresh `actions/checkout`, everything under `data/` is **built and thrown away in the same job** — there is no persistent history of stats, EPA, SP+, or line movement anywhere. This directly blocks the CLAUDE.md goals of backtesting against closing lines and tracking line movement over time: the raw material for that doesn't survive past a single Tuesday run.

It gets worse for `update_results.py`: `fetch_closing_lines()` reads `data/spreads/current_week_{w}_{y}.json` expecting it to still be on disk from the prior Tuesday's run. On a fresh Monday checkout **that file never exists**, so `closing_lines` is always `{}` and **CLV is silently always `None`**. This isn't a hypothetical — it's guaranteed by how the workflows are wired, and I confirmed it by re-running the pipeline locally (see §4).

Similarly, `generate_report.py::load_performance_log()` reads `tracker/performance_log.csv`, and `results_updater.yml` stages `tracker/` for commit — but **nothing in the codebase ever writes that file**. It's a dead code path on both ends.

What *is* persisted (via `docs/data/`) is only the final derived output per week: the report JSON, the flattened `all_picks.json` log, and `performance_stats.json`. That's presentation data, not raw ingested data — you can't rebuild or re-backtest a model from it.

**One more thing worth flagging directly:** your working tree currently has staged/untracked changes to `docs/data/all_picks.json`, `weeks_index.json`, and a new `week_14_2024.json`, containing what looks like hand-authored or test-generated picks for 2024 weeks 11–14 (narrative-style `key_factors` like "sharp action Tuesday", results already marked `"settled"`, `generated_at: 2024-12-03`). `weeks_index.json` also now references `week_11_2024.json`, `week_12_2024.json`, `week_13_2024.json` — **none of which exist as files**, so the dashboard would 404 on three of the four weeks it lists. I haven't touched or committed any of this — flagging so you can tell me whether it's demo/test data to discard or real work in progress to keep and fix.

### Migration plan → SQLite (Phase 1 proposal)

Single file `data/cfb.db`. Proposed tables:

- `teams` (team_id/name, conference, division)
- `games` (game_id, season, week, home/away team, venue, kickoff, neutral_site)
- `betting_lines` (game_id, book, market, spread, total, moneyline, **captured_at timestamp**, source) — append-only so line movement is just a query, not a bolt-on field
- `team_game_stats` (game_id, team_id, side, epa_off, epa_def, success_rate, havoc_rate, sp_rating, source)
- `weather` (game_id, captured_at, temp_f, wind_mph, precip_pct, is_forecast_or_actual)
- `injuries` (team_id, player, status, report_date, source)
- `picks` (replaces `all_picks.json`: game_id, projected_spread, edge, units, result, clv, settled_at)
- `ingestion_runs` (id, source, started_at, finished_at, rows_added, status, error) — the run-log CLAUDE.md asks for

This also fixes the CI persistence problem for free: SQLite is one file, so `git add data/cfb.db` in the workflow keeps full history across runs the same way `docs/data/*.json` does today, instead of needing a separate "don't lose the raw data" mechanism.

## 4. What runs, what's broken — verified by executing the pipeline

Ran all 5 scripts locally end-to-end (offseason, no API keys set, isolated from your working tree so your uncommitted `docs/data/` changes weren't touched):

| Step | Result |
|---|---|
| `fetch_stats.py` | Runs. CFBD calendar/games calls 401 without a key → caught, falls back to "offseason" placeholder correctly. Graceful. |
| `fetch_odds.py` | Runs. Detects offseason flag from stats file, writes empty opening/current placeholders. Graceful. |
| `spread_model.py` | Runs, 0 qualified bets (expected, no data). |
| `generate_report.py` | **Crashes on Windows**: `UnicodeEncodeError` — the file is opened with the default `cp1252` encoding and the report contains emoji (🏈, 🔥, ⚠️, ❌). Every `open(path, "w")` in this file (and the other scripts) needs `encoding="utf-8"` explicitly. GitHub Actions' `ubuntu-latest` runner defaults to UTF-8 so this hasn't surfaced in CI, but it'll bite anyone testing locally on Windows, which is your environment. |
| `update_results.py` | Exits early ("No picks file found") since no `docs/data/all_picks.json` existed in the isolated test dir — expected given the test setup, not a bug in isolation, but see the CLV issue in §3 which *is* a real bug. |

## 5. Code quality issues

1. **No SQLite, no run logging, no smoke tests, no `.env.example`** — all explicitly required by CLAUDE.md's engineering rules, none present yet.
2. **Windows encoding crash** — every `open(..., "w")` writing JSON/markdown with emoji needs `encoding="utf-8"`. Affects `generate_report.py` today; latent risk anywhere else text is written.
3. **Raw ingested data isn't durable** (§3) — the single biggest issue. Backtesting and line-movement analysis are impossible right now because the inputs vanish after each CI run.
4. **CLV is silently always `None`** in production due to the missing `data/spreads/current_week_*.json` file on Monday runs — no error, no log, just a null field that looks intentional.
5. **Dead code path**: `tracker/performance_log.csv` is read but never written; `results_updater.yml` stages a directory that will never exist.
6. **Fragile team-name join key**: `spread_model.py` and `fetch_odds.py` match games between CFBD and The Odds API by concatenating `home_team + away_team` strings. Any naming mismatch between the two providers (e.g., "Ohio State" vs "Ohio St.") silently drops the odds for that game — `odds_entry` becomes `None`, the game just doesn't qualify, with no warning logged. Worth a canonical team-name mapping table once lines ingestion is built out (Phase 3).
7. **`models/weights.json` has never been committed** — no history in git, meaning the "self-learning" retrain step in `update_results.py` has not yet run to completion in production (or its commit step never fired). Worth confirming whether `update_results.py` has actually executed successfully via Actions yet.
8. **Dangling dashboard file references** — see the `weeks_index.json` note in §3.

## 6. Summary for a non-Python-author owner

Plain-English version: you have three real, working pieces — stat fetching, an odds fetcher, and a projection/report generator — glued together by two scheduled GitHub Actions. They run gracefully in the offseason (i.e., right now) and don't crash the CI job. But the system currently has no memory: every Tuesday it fetches fresh stats, projects spreads, writes a report, and throws away all the raw numbers it used to get there. Only the final picks list survives, as JSON files on the dashboard branch. That's fine for "what did we bet last week" but not enough to ever backtest the model or study line movement, which is explicitly a goal. The fix is Phase 1: move to a single SQLite file that persists in the repo, so every ingestion adds to history instead of overwriting it.

## 7. Phase 1 — what was built

**Discarded first:** the staged 2024 weeks 11–14 demo/test data in `docs/data/` (confirmed synthetic — narrative `key_factors`, pre-settled results, and `weeks_index.json` pointing at 3 files that didn't exist on disk). Reset to the real HEAD state (empty picks, one pending Week 1 2026 summary) before building anything.

### Schema (`db.py`, `data/cfb.db`)

Built the schema proposed in §3 with two additions per your review:
- **`picks.pick_type`** — `'live' | 'backfilled' | 'synthetic'`, defaults to `'live'`. Every insert path in this phase (`generate_report.py`, `migrate_to_sqlite.py`) tags rows `'live'` explicitly, so real production picks can never silently mix with test/backfilled data in a backtest.
- **`source` + `fetched_at`** on `betting_lines` and `team_game_stats` — every row now carries where it came from and when it was captured, in addition to the append-only design (rows are never updated in place, so line movement is a query over `fetched_at`, not a bolt-on field).

`teams` and `injuries` tables exist per the target schema but stay empty — nothing ingests a canonical team list or injury data yet (that's Phase 2/4 work, not invented here).

### Windows encoding bug — fixed

All 22 `open()` calls across the 5 pipeline scripts now pass `encoding="utf-8"` explicitly. Verified by re-running `generate_report.py` locally on Windows — it no longer raises `UnicodeEncodeError` on the emoji in the report.

### Persistence wired into the actual scripts, not just the workflows

- `data/fetch_stats.py` → writes `games` + `team_game_stats` (one row per team per capture) + `weather` into `data/cfb.db`, in addition to its existing `data/stats/*.json` output.
- `data/fetch_odds.py` → writes `betting_lines` (one row per book + a `consensus` row), best-effort joined to `games` by season/week/team name. When the join fails (verified with a deliberate "Ohio St." vs "Ohio State" mismatch — see the fragile-join issue in §5.6), the row is still saved with `game_id = NULL` and a warning is printed, instead of silently dropping data.
- `models/generate_report.py` → inserts newly-created pending picks into `picks` (`pick_type='live'`).
- `models/update_results.py` → **`fetch_closing_lines()` now queries `data/cfb.db` instead of reading `data/spreads/current_week_*.json`.** This is the fix for the CLV-always-`None` bug from §5.4: that JSON file never survived to Monday's run, so CLV always came back `None`; the DB persists across runs, so it now resolves correctly. Verified end-to-end with a fixture: opening line -6.5, simulated closing line -8.0 → CLV computed as `1.5`, and the pick correctly settled as a `win` with `unit_pl = 1.818` in both `picks` and `games`.
- Every ingestion entry point (`cfbd_stats`, `odds_api`, `report_picks`, `results_update`, plus the one-time `migration_json_to_sqlite`) logs a row to `ingestion_runs` — the run-log table CLAUDE.md's engineering rules ask for.

### A second real bug found while wiring the workflow, not just the one asked about

`results_updater.yml` committed `git add docs/data/ models/weights.json tracker/`. Since `tracker/` has never existed (nothing writes it — see §5.5), `git add` with multiple pathspecs where any one doesn't match fails with `fatal: pathspec 'tracker/' did not match any files` (exit 128) — **before `git commit` ever runs**. Verified this directly. This is why `models/weights.json` has no git history despite the retrain logic existing: the commit step has been silently failing every single week. Fixed by dropping `tracker/` from the `git add` line (and removed the now-fully-dead `generate_report.py::load_performance_log()` function that read from it, since nothing ever wrote to it either).

### Workflow changes — explicit diff of intent

- **`weekly_report.yml`**: added `data/cfb.db` to the commit step. This is the actual fix for "stop discarding raw data" — `fetch_stats.py`/`fetch_odds.py` now write into that file during the job, and this is what makes it survive to the next run instead of being scratch.
- **`results_updater.yml`**: added `data/cfb.db` (now also written by `update_results.py` — final scores into `games`, settled picks into `picks`); removed the broken `tracker/` pathspec that was making the commit step fail outright.
- **`.gitignore`**: added `data/stats/`, `data/spreads/`, `data/analysis/` — these remain intentional per-run scratch (the enriched JSON is still written for the current run's own use), now explicitly marked as such instead of just happening to never be committed by omission.

### Migration — row counts

Ran `migrate_to_sqlite.py` against the real (post-demo-data-discard) `docs/data/all_picks.json`:

```
docs/data/all_picks.json picks (before): 0
picks table row count (before migration): 0
picks table row count (after migration):  0
Rows migrated this run: 0
```

There was nothing to migrate — the real production log is genuinely empty right now (offseason, week 1 2026 has 0 picks). The script is idempotent and safe to re-run; it's a no-op today by design, not a shortcut. `ingestion_runs` shows 1 row logging that this migration ran.

### End-to-end verification

Ran all 5 scripts via their real `main()` entry points back-to-back (offseason path, no API keys — the only path testable without live keys), then separately exercised the season-with-real-games code paths (`persist_to_db`, `persist_lines_to_db`, `persist_picks_to_db`, `fetch_closing_lines`, `persist_results_to_db`) directly against fixture data simulating 2 games, since real API keys aren't available in this environment. Both passes completed with exit code 0 and the expected row counts in every table (2 games → 4 `team_game_stats` + 2 `weather` + 8 total from `fetch_stats`; 2 games × up-to-2-books + 1 consensus each → 5 `betting_lines` rows from `fetch_odds`, with the deliberate name-mismatch game correctly landing as `game_id=NULL` plus a warning rather than being dropped).

### New files

- `db.py` (repo root) — schema + connection helper + `log_run()` context manager, imported by the 4 scripts above via a `sys.path` shim (each script's own directory is what Python puts on `sys.path`, not the repo root, since they're invoked as `python data/fetch_stats.py` etc.)
- `migrate_to_sqlite.py` (repo root) — one-time/rerunnable backfill from `docs/data/all_picks.json` into `picks`
- `data/cfb.db` — the actual database, now committed

### ⚠️ Outstanding before Phase 1 is truly closed

Everything in this phase was verified against **synthetic fixtures**, not live APIs — there's no `CFBD_API_KEY` or `ODDS_API_KEY` available in this environment, so the season-with-real-games code paths (`persist_to_db`, `persist_lines_to_db`, `fetch_closing_lines`, `persist_results_to_db`) were exercised directly with hand-built fixture data standing in for CFBD/The Odds API responses, not an actual end-to-end run through `weekly_report.yml` / `results_updater.yml` against the real APIs. The offseason path (no games) *was* verified for real, since that's what actually runs today.

**Before Week 0, run the real pipeline once against live CFBD + Odds API data** (either locally with real keys, or by watching the first live `workflow_dispatch` run in Actions) and check `data/cfb.db` row counts land as expected. Field-name assumptions from the CFBD/Odds API docs (e.g. exact JSON shape of `/stats/season/advanced`) are untested against the real response — a fixture can't catch a wrong key name.

## 8. Phase 2 — historical SP+/EPA/success rate/havoc rate (2019+)

### Does Phase 1's persistence layer give this somewhere to live?

Yes, with one gap that's now closed. `team_game_stats` already had nullable `game_id`/`week` and a required `season` — exactly the shape a season-level snapshot needs (one row per team per season, no game attached). But it was missing success rate and havoc rate entirely. Added via an `ALTER TABLE` migration (`db._migrate_schema()`, runs automatically inside `init_db()` so the already-committed `data/cfb.db` picks up the new columns without a manual step):

- `offense_success_rate`, `defense_success_rate`
- `havoc_rate` — singular, not split offense/defense. CFBD's advanced-stats model only exposes havoc as a defensive stat (havoc *generated*), so an "offense_havoc_rate" column would be fabricating a metric that doesn't exist in the source data.

Also backfilled `offense_success_rate`/`defense_success_rate`/`havoc_rate` into `fetch_stats.py`'s **weekly** in-season write path (`persist_to_db`), not just the historical script — the same CFBD `/stats/season/advanced` call it already makes contains these fields, so leaving them `NULL` for the current season while historical seasons have them would create an inconsistent dataset once modeling starts. This only touches what gets written to `data/cfb.db`; the JSON/report/model-facing `enriched_games` shape that `spread_model.py` and `generate_report.py` read is untouched.

### What was built

- **`data/backfill_historical_stats.py`** — loops seasons (default 2019 through last calendar year; the current season is left to the weekly `fetch_stats.py` run rather than double-ingested), fetching SP+, advanced stats, and records by reusing `fetch_stats.py`'s existing fetch functions (same directory, imported directly — no duplicated request logic). Also fetches `/teams` (FBS only) and upserts into the previously-empty `teams` table.
- **Idempotent**: a season already present with `source='cfbd_historical_backfill'` is skipped with zero API calls unless `--force` is passed; a per-team existence check underneath also protects against a run that got interrupted partway through a season.
- **Incremental**: `--start-year`/`--end-year` mean re-running next year with a wider range only fetches the new season — verified directly (see below).
- Every run logs to `ingestion_runs` (`source='cfbd_historical_backfill'`).

### Smoke tests — new `tests/` directory, `requirements.txt`, `Makefile`, `.env.example`

None of these existed before (flagged as a gap in §5.1 of the original audit). Added:
- `requirements.txt` (`requests`, `pytest`) and `.env.example` (`CFBD_API_KEY`, `ODDS_API_KEY`) — both explicitly called for by CLAUDE.md's engineering rules, neither previously present in any phase.
- `Makefile` with a `test` target. **Note:** this machine has no `make` installed (verified — `make: command not found`), so `pytest -q` is what was actually run here; `make test` will work in CI (`ubuntu-latest` has `make`) or on a dev machine that has it, but wasn't exercised on this box.
- `tests/` — 11 tests, all passing (`pytest -q` → `11 passed in 0.67s`):
  - `test_db_schema.py`: schema creates all 8 tables, `team_game_stats` has the 3 new columns, `picks.pick_type` defaults to `'live'`, `log_run()` records both success and error/re-raise cases correctly.
  - `test_backfill_historical_stats.py`: mocks `requests.get` with fixture CFBD payloads (2 fake teams) and verifies — row values land correctly including the new success/havoc columns; re-running the same season without `--force` doesn't duplicate rows; re-running **does** skip all API calls for an already-ingested season (asserted via call-count, not just row count); `--force` does re-fetch; `teams` upsert is update-not-duplicate under simulated conference realignment.

### End-to-end verification (fixtures, not live API — same caveat as Phase 1)

Ran the actual `backfill_historical_stats.py` CLI (`main()`, not just the internal functions the pytest suite covers) twice against 2 fixture seasons in an isolated copy:

```
First run  (--start-year 2019 --end-year 2020): 7 API calls, 4 rows added (2 teams × 2 seasons)
Second run (same args, no --force):             1 API call (teams list only), 0 rows added
                                                 both seasons correctly report "already ingested, skipping"
```

Final `data/cfb.db` in that test: `teams` = 2, `team_game_stats` = 4, `ingestion_runs` shows both runs logged (`rows_added` 4 and 0 respectively). This confirms idempotency and incrementality end-to-end, not just at the unit level.

**Same outstanding item as Phase 1**: no live `CFBD_API_KEY` in this environment, so field-name assumptions for `/stats/season/advanced` (`successRate`, `havoc.total`) and `/teams` (`classification`, `division`) are best-guess based on the CFBD docs, unverified against a real response. Fold this into the same pre-Week-0 live-API verification pass already flagged in §7 — run `backfill_historical_stats.py --start-year 2019 --end-year 2025` for real and spot-check a few known teams' numbers before trusting the table.

## 9. Live CFBD verification (2026-07-29, `verify_cfbd_fields.py` against 2025 week 10)

Ran `make verify-cfbd`-equivalent against real CFBD data once the owner added `CFBD_API_KEY`/`ODDS_API_KEY` to a local `.env`. Confirmed two things were right, found four things wrong (two more than the two we set out to check), fixed all four in both `fetch_stats.py` and `update_results.py`, and re-verified.

### 1. What CFBD actually returned

**Confirmed correct** (no change needed): `offense.successRate` / `defense.successRate` and `defense.havoc.total` — exactly what `backfill_historical_stats.py` and Phase 2's addition to `fetch_stats.py` assumed. Also confirmed correct: `/records`' `total.wins`/`total.losses`, and every field on `/teams` (`id`, `school`, `conference`, `classification`, `division`).

**Wrong, fixed:**

| Assumed | Actual | Where it was wrong |
|---|---|---|
| `epa_per_play` (under `offense`/`defense`) | `ppa` | `fetch_stats.py` (weekly path) and `backfill_historical_stats.py` (historical path) — both fixed. Verified `ppa == totalPPA / plays` exactly, confirming it's the correct per-play average. |
| `home_team` / `away_team` (and `season_type`, `start_date`, `neutral_site`, `conference_game`) | `homeTeam` / `awayTeam` (`seasonType`, `startDate`, `neutralSite`, `conferenceGame`) | `/games` is camelCase throughout. This bug **predates every phase in this project** — it was in the original `fetch_stats.py` before Phase 0. Its effect: `home`/`away` were always `""` for any real (non-offseason) week, meaning SP+/EPA/record lookups (`sp_ratings.get(home, ...)`) always missed and returned defaults. **The pipeline has never correctly enriched a real game with real stats until this fix.** |
| `"division": "fbs"` param on `/games` | `"classification": "fbs"` | Silently ignored by CFBD — verified: `division=fbs` returned 304 games (FBS+FCS+D-II+D-III mixed) for a week that has 52 actual FBS games; `classification=fbs` returned exactly 52, all `homeClassification`/`awayClassification` = `"fbs"`. Fixed in `fetch_stats.py::fetch_games()` and `update_results.py::fetch_game_results()` (both called `/games` with the same wrong param). |
| `home_points` / `away_points` | `homePoints` / `awayPoints` | `update_results.py` — `determine_ats_result()`'s early-return (`if actual_home_score is None: return "pending"`) means **every pick has always settled as `"pending"` forever**, never actually graded W/L/Push. Found and fixed alongside the `division` bug since both live in the same `/games` response. |

**Confirmed absent, not a bug** — `venue_latitude`/`venue_longitude` genuinely don't exist anywhere in `/games` (only a `venue` name string and `venueId`). Getting coordinates needs a separate `/venues` lookup joined by `venueId` — this was always going to be Phase 4 work ("build a stadium lat/long reference table"), and now we know precisely why weather has never populated: `fetch_weather()`'s guard clause (`if not venue_lat or not venue_lon: return {}`) has been correctly returning empty every time, exactly as designed for missing data, just on a field that was never going to be there without a `/venues` join. Not fixed here — flagged for Phase 4, where it belongs.

### 2. Did it land in `cfb.db` correctly?

Ran a real one-week ingestion (2025 week 10 — a completed week from last season, not the full 2019+ backfill, per instruction) using the fixed code, after cleaning out the one batch written with the pre-fix `division` bug (304 games / 912 rows — deleted `team_game_stats` before `games` to satisfy the FK constraint, then re-ran clean):

```
games:            52   (matches classification=fbs sanity check)
team_game_stats: 104   (2 per game: home + away)
```

Sample row, real data: `Kennesaw State` — `sp_rating=-5.4`, `offense_epa_play=0.170`, `defense_epa_play=0.157`, `offense_success_rate=0.413`, `defense_success_rate=0.421`, `havoc_rate=0.168`. All in plausible ranges. Team names are real (`UTEP @ Kennesaw State`, `Florida @ Georgia`, etc.), not the empty strings the pre-fix code would have produced.

Also separately verified the `update_results.py` write path: fetched real final scores for the same 52 games via the fixed `fetch_game_results()`, ran `persist_results_to_db()` against them (no picks existed for this week to settle — this was plumbing verification, not a real betting week), and confirmed the `games` table updated correctly: e.g. `Arkansas 35 – Mississippi State 38, completed=1`.

`ingestion_runs` now shows the full trail, including the dirty run that got cleaned up (kept as an honest audit log rather than deleted):
```
migration_json_to_sqlite            success    0
cfbd_stats_live_verification        success    912   <- pre-fix, data since deleted
cfbd_stats_live_verification_fixed  success    156   <- post-fix, real data kept (52+104)
results_update_live_verification    success    52
```

### 3. Fixture vs. reality — what Phases 1 and 2's assumptions got wrong

Every fixture used in the Phase 1/2 pytest suite and manual verification used **snake_case field names** (`home_team`, `epa_per_play`, `home_points`, etc.) because that's what the pre-existing code (and my extensions to it) assumed. Fixtures, by construction, can only validate that code does what it's written to do — they can't catch a wrong assumption baked into both the code and the fixture. That's exactly what happened here on four separate fields, and it's why this live check was worth doing before Phase 3 rather than after: Phase 3 (`betting_lines`) will lean on `games.game_id`/`home_team`/`away_team` being correct to join odds to games, which they are now, but silently weren't before.

`verify_cfbd_fields.py`'s own checklist has been updated to check the corrected field names (`ppa`, `homeTeam`, `classification`, `homePoints`, etc.) rather than the original guesses, so re-running `make verify-cfbd` in the future is checking "does the code's current assumption still hold," not "was the original guess right."

All 14 pytest tests still pass (fixtures updated to use `ppa` instead of `epa_per_play` in `test_backfill_historical_stats.py`). Committed as `5cc566e`.

## 10. `division` → `classification`, `homePoints`/`awayPoints`, and the historical backfill (2026-07-29, same session)

Two more real bugs surfaced by the same live-verification exercise, both in the shared `/games` endpoint, both fixed in every file that called it:

- **`"division": "fbs"` is silently ignored by CFBD.** Verified: it returned 304 games (FBS+FCS+D-II+D-III all mixed) for a week that has 52 real FBS games; `"classification": "fbs"` returns exactly 52, all confirmed `homeClassification`/`awayClassification` = `"fbs"`. Fixed in `fetch_stats.py::fetch_games()` and `update_results.py::fetch_game_results()`.
- **`homePoints`/`awayPoints`, not `home_points`/`away_points`.** Effect: `determine_ats_result()`'s null-check on the wrong key name meant **every pick has always settled as `"pending"` forever** — the grading system has never actually graded a single pick. Fixed in `update_results.py` (both the read and the `persist_results_to_db` write path). Verified by fetching real final scores for 2025 week 10 and confirming the `games` table update lands correctly (e.g. `Arkansas 35 – Mississippi State 38, completed=1`).

Also found: every production script (`fetch_stats.py`, `fetch_odds.py`, `update_results.py`, `backfill_historical_stats.py`) reads `CFBD_API_KEY`/`ODDS_API_KEY` from `os.environ` but never loaded `.env` itself — only `verify_cfbd_fields.py` did. Moved a small `.env` loader into `db.py` (every script already does `import db` before reading its own key), so local runs now pick up `.env` automatically; GitHub Actions is unaffected since it sets real env vars and `.env` won't exist there.

### Full 2019–2025 historical backfill — run for real

With field names confirmed, ran `python data/backfill_historical_stats.py --start-year 2019 --end-year 2025` for real (per the owner's Q1: independent of Phase 3, no reason to wait). First pass revealed a data-quality issue: the team universe was built as `sp_ratings ∪ epa_stats ∪ records`, but `records` covers ~668 schools across every division while `sp_ratings`/`epa_stats` are inherently FBS-only (~136 teams) — 74% of the resulting rows (2,877 of 3,912) were non-FBS noise with `sp_rating IS NULL`. Fixed by dropping `records` from the team-universe union (still used as a wins/losses lookup, just not to decide which teams get a row), wiped the bad rows, re-ran clean:

```
teams: 136 (upserted from /teams, classification=fbs)
team_game_stats (source=cfbd_historical_backfill): 931 rows across 2019-2025
  (2019: 131, 2020: 131, 2021: 131, 2022: 132, 2023: 134, 2024: 135, 2025: 137 -- FBS expansion over time)
  0 rows with NULL sp_rating
```

Spot-checked Georgia's row across all 7 seasons against known real history (15-0 in 2022, 14-1 in 2021, 12-2 in 2019, etc.) — all correct.

## 11. Odds path verification and the team-name join fix (2026-07-29, same session)

Owner asked whether `fetch_odds.py`'s field mapping had ever been checked against a live Odds API response, given it carries the same "fixtures share the code's own wrong assumption" risk just found on the CFBD side.

**First attempt blocked at the network level** — `api.the-odds-api.com` returned `ConnectionResetError [WinError 10054]` on every attempt (Python `requests` and raw `curl` alike), even with a garbage API key, while CFBD worked fine from the same machine minutes earlier. 8 retries across two rounds all failed identically. Resolved once the owner switched off their work WiFi — confirms it was a network-level block (firewall/proxy) on that connection, not a code or API problem.

**Field names: all correct, no fix needed.** Unlike CFBD, The Odds API's response matches `fetch_odds.py`'s assumptions exactly: `id`, `home_team`, `away_team`, `commence_time` at the top level; `bookmakers[].key`/`.markets`; `markets[].key` (confirmed `"spreads"`) /`.outcomes`; `outcomes[].name`/`.point`/`.price`. Quota check: 495/500 remaining.

**But the live response surfaced something bigger than a field name: the team-name join was completely broken.** The Odds API includes the mascot in team names (`"TCU Horned Frogs"`, `"NC State Wolfpack"`); CFBD uses bare school names (`"TCU"`, `"NC State"`). Every single one of 126 real games had this mismatch. The existing join (`fetch_odds.py`'s `find_game_id()`, matching on exact `home_team`/`away_team` strings) would have failed for essentially every game in production — this is the "fragile team-name join" flagged as finding #6 in the original Phase 0 audit, now confirmed to be a near-total failure rather than an edge case.

**Fix:** added `resolve_school_name()` to `fetch_odds.py` — longest-known-school-name-prefix match against the `teams` table (populated by the historical backfill above), applied before the `games` lookup and before storing `home_team`/`away_team` on `betting_lines` rows. Handles the general case (`"TCU Horned Frogs"` → `"TCU"`) and disambiguates real collisions correctly by preferring the longer match (`teams` has both `"Ohio"`/`"Ohio State"` and `"Miami"`/`"Miami (OH)"`).

Spot-checking the real 126-game response surfaced further genuine mismatches that pure prefix-matching can't solve:
- **Accent/apostrophe differences** (generic fix, no hardcoding needed): `"Hawai'i"` vs `"Hawaii"`, `"San José State"` vs `"San Jose State"`. Added `_normalize()` (strip accents via `unicodedata`, strip apostrophes) applied to both sides before comparing.
- **Genuinely different abbreviations** (no shared prefix at all, needs an explicit mapping): `"App State"` vs `"Appalachian State"`, `"Massachusetts"` vs `"UMass"`, `"Southern Miss"` vs `"Southern Mississippi"`. Added `KNOWN_TEAM_ALIASES`, checked before prefix-matching. This is an open-ended, long-tail problem — more pairs will likely surface over time as more of the season's games are seen; the dict is meant to grow, not be exhaustive today.

**Verified against the real 126-game response**: 208/252 team slots (82.5%) now resolve. Manually confirmed every one of the remaining 44 unresolved names is a genuine FCS/D-II opponent in a buy game (Abilene Christian, Alcorn State, Citadel, Furman, etc.) — none of them exist in the FBS-only `teams` table, so correctly falling through unresolved is the right behavior, not a bug. 11 new unit tests added in `tests/test_fetch_odds.py` covering the mascot-suffix case, the alias cases, the normalization cases, the Ohio/Miami disambiguation, and the fallback-when-unresolvable case. All 25 tests pass.

Committed as `89e2ef6`.

## 12. Phase 3 — historical lines backfill and the full 2019–2025 run (2026-07-29, same session)

### Live field check on `/lines` before writing the backfill

Checked `/lines` for 2025 week 10 before building anything. Key findings:
- Uses CFBD's own team naming throughout (`homeTeam: "Florida"`, `awayTeam: "Georgia"` — bare school names, matching `games` exactly), and the **same numeric `id`** as `/games` for the same game. Unlike The Odds API, there's no mascot-name mismatch here by construction. The team-name resolver is still applied before every insert per instruction — a no-op (exact match) in the normal case, a safety net if a provider-level name ever disagrees with CFBD's own.
- Spread convention: `spread` is the home team's line (positive = home underdog, negative = home favored) — confirmed via `homeTeam=Florida, awayTeam=Georgia, spread=7, formattedSpread="Georgia -7"`. Matches our existing `home_spread` column with no sign flip needed.
- Coverage confirmed back through 2019 (48/48, 61/61, 118/118 games had at least one provider across three spot-checked years).
- Providers vary by year (`numberfire`/`teamrankings`/`Caesars`/`Bovada` in 2019; `DraftKings`/`ESPN Bet`/`Bovada` in 2023) — CFBD also returns its own pre-computed `"consensus"` line directly, so the historical script stores that rather than re-deriving an average itself.

### The single fully-assembled example (per instruction, before the full run)

Ingested one week (2025 week 10) as a preview and assembled one real game end-to-end — **Georgia @ Florida** (`game_id=401752755`, final Georgia 24–Florida 20): Florida (3.5 SP+, 4-8) vs. Georgia (24.1 SP+, 12-2), opening lines Georgia -7.5 to -8 across books, closing -6.5 to -7. Coherent story: the ~20-point SP+ gap matches Georgia being favored by 7-8, the line moved slightly toward Florida over the week, and the 4-point final margin means Florida covered both the opening and closing numbers. Owner reviewed and confirmed this as sufficient proof before the full run.

This preview also caught a real bug: `/lines`' `classification` param is silently ignored too (same pattern as `/games`' `division` — see §10), returning FCS-vs-FCS games alongside FBS ones. Initial handling (checking whether `game_id` already existed in `games`) crashed with a `FOREIGN KEY constraint failed`, which led to a bigger discovery below.

### Bigger discovery: `games` was never populated for historical weeks

The FK-constraint crash revealed that `games` only had 52 rows total — the one week `fetch_stats.py` had ever been pointed at manually. Nothing had ever backfilled the **schedule/results** themselves for historical weeks; `backfill_historical_stats.py` is season-level only (no `game_id`), and `fetch_stats.py` only ever writes the current week. Fixed by having `backfill_historical_lines.py` upsert into `games` directly from `/lines`' own game-level fields (`id`, `season`, `week`, `seasonType`, `startDate`, `homeTeam`, `awayTeam`, `homeScore`, `awayScore` — note `homeScore`/`awayScore` here, a *third* naming variant for the same concept as `/games`' `homePoints`/`awayPoints`), filtering FBS-vs-FBS client-side since the query param doesn't work. The `ON CONFLICT` only touches `home_points`/`away_points`/`completed`, so a richer row already written by `fetch_stats.py` (venue, lat/long, neutral_site) is never clobbered — verified with a dedicated test.

### Full 2019–2025 × weeks 1–15 run

Ran for real, no `--force` (idempotency handled resuming from the two already-ingested weeks automatically, exactly as intended):

```
25,678 rows in betting_lines (18,413 closing + 7,265 opening)
4,952 rows in games (across all 7 seasons combined)
1,035 rows in team_game_stats (104 live + 931 historical backfill, from Phase 2)
0 rows with a NULL game_id in betting_lines
0 rows with both home_spread AND total NULL (no junk rows)
```

**Team-name resolver match rate: 100% exact match, 9,710/9,710 lookups, 0 fallback needed, 0 unresolved.** Confirms the live-check finding: CFBD's `/lines` genuinely uses consistent naming with `/games`, unlike The Odds API.

**Rate limits:** never triggered. All 105 weekly requests succeeded on the first attempt; the retry/backoff logic (429-aware, exponential, up to 5 attempts) built for this run never had to fire. `empty_weeks`/`failed_weeks` were both empty at the end of the run.

**Anomalies checked and confirmed as real, not bugs:**
- **2020 season is genuinely smaller**: 489 games vs. ~730-760 in every other year; week 1 has only 5 games vs. 45-48 in other years, ramping up gradually through week 8 (44 games) — this is the real COVID-shortened schedule (Big Ten, Pac-12, and others delayed or canceled early games), not a data gap.
- **Week 15 is sparse most years** (1-37 games depending on year) — correctly reflects that week 15 is conference championship week plus a handful of makeup games, not every year having a full slate.
- **Provider name drift across years** (`"DraftKings"` vs `"Draft Kings"`, `"Caesars"` vs `"Caesars (Pennsylvania)"` vs `"Caesars Sportsbook (Colorado)"`) — same real-world sportsbook, different label per year/state license in CFBD's own `provider` field. Not a bug, but worth knowing before doing any "track DraftKings' line over time" analysis — that will need a book-name normalization pass, not built here since it wasn't asked for and doesn't block anything today.

### Tests

8 new tests in `tests/test_backfill_historical_lines.py`: games-row creation from `/lines`' own fields, FCS-vs-FCS client-side filtering, opening/closing row correctness (including the case where a provider has no opening value at all), idempotent rerun (no duplication), the games-upsert non-clobbering behavior, already-ingested skip (no wasted API call), and the 429-retry/give-up-after-max-retries paths. All 33 tests across the whole suite pass.

### Foundation status

With this, `betting_lines` and `team_game_stats` are both archived and joining correctly across all 7 seasons (2019-2025), verified end-to-end with a real assembled example before the full run and comprehensive row-count/anomaly checks after. This closes out the "stats + lines archived and joining correctly" milestone. Feature engineering and the prediction model are the next conversation.

Committed as `6aa1fa9`.

## 13. Point-in-time weekly stats backfill (2026-07-30)

A separate design conversation produced `MODEL_DESIGN.md`, the full spec for the prediction-model phase. Its §1 flagged a critical, session-consistent-style finding: `team_game_stats` stores **season-final** SP+/EPA (one row per team per season) — confirmed via `SELECT COUNT(DISTINCT sp_rating) ... WHERE season=2023 AND team='Georgia'` returning 1. Using Georgia's final 2023 SP+ to predict their week 3 2023 game means the rating already reflects how the whole season turned out — fatal for an honest backtest. Full rationale, the walk-forward harness design, and the rest of the model architecture live in `MODEL_DESIGN.md`; this section covers only the data-layer fix.

### Live verification before building anything

Per the same discipline as every ingestion path this session: checked CFBD's actual behavior before writing code, assuming it was broken until proven otherwise.

**SP+ (`/ratings/sp`) — backfill-blocked, not deferred.** Direct A/B test, Georgia 2023: `week=3` → rating 31.2, `week=8` → 31.2, `week=13` → 31.2, no `week` param at all → 31.2. Identical in every field. Checked for alternates (`/ratings/sp/conferences` — conference-level; `/ratings/srs` — a different rating system, not SP+; `/rankings` — poll rankings, not SP+). **None serve historical point-in-time SP+.** CFBD only retains the season-final SP+ for a completed season — there is nothing to backfill, this isn't a "defer to later."

**EPA/success rate/havoc (`/stats/season/advanced` via `endWeek`) — genuinely point-in-time.** Same team/season, values actually move: `endWeek=3` → offense.ppa 0.311, `endWeek=8` → 0.377, `endWeek=13` → 0.395, full season → 0.400. Success rate and havoc from the same call move too. Confirmed `endWeek` alone (no `startWeek`) correctly defaults to season start (173 plays either way).

This split — SP+ blocked, everything else from `/stats/season/advanced` fine — is different from `MODEL_DESIGN.md` §3's original plan (SP++EPA now, success rate/havoc deferred to save a second verification pass). Since all three non-SP+ metrics come from one already-verified call, deferring them saved nothing; backfilled all three together. Owner reviewed the full comparison and made this call explicitly.

### Built: `data/backfill_point_in_time_stats.py`

One row per team per **week** (not per season) in `team_game_stats`, tagged `source='cfbd_point_in_time'`, `sp_rating` always `NULL`. Idempotent (skips an ingested week with zero API calls unless `--force`) — and `--force` was fixed during review to **replace** rather than duplicate a snapshot, since (unlike `betting_lines`' genuine append-only design) consumers need exactly one canonical row per team/week; caught this before it shipped as a gap. Same 429-aware retry/backoff as the lines backfill. 8 new tests (mirroring the established pattern): row insertion, idempotency, force-replace-not-duplicate, `sp_rating` always null, and the retry/give-up paths. 41 tests passed before the full run.

**Documented explicitly for whoever builds feature engineering next:** a row with `week=N` holds stats cumulative *through* week N's games. Predicting week N's games must join against `week=N-1` (or the latest available prior week), never `week=N` itself.

### Full 2019–2025 × weeks 1–15 run — verified

```
13,290 rows total (source=cfbd_point_in_time)
0 duplicate (season, week, team) combinations
0 rows with non-NULL sp_rating
```

Georgia 2023, weeks 3/6/9/12 — proof the numbers genuinely move, not frozen like SP+ was:

| week | offense_epa_play | defense_epa_play | off_success_rate | def_success_rate | havoc_rate |
|---|---|---|---|---|---|
| 3 | 0.311 | -0.016 | 0.520 | 0.299 | 0.204 |
| 6 | 0.378 | 0.024 | 0.538 | 0.347 | 0.183 |
| 9 | 0.383 | 0.056 | 0.521 | 0.344 | 0.186 |
| 12 | 0.403 | 0.098 | 0.516 | 0.361 | 0.172 |

2020's team-count ramp-up (14 teams at week 1 → 128 by week 15) reflects the same real COVID-delayed schedule already confirmed in §12 — not a new anomaly. No rate limits triggered; 0 empty/failed weeks.

### `MODEL_DESIGN.md` updated to match

§1 and §3 revised to state the actual finding (SP+ blocked, not deferred) rather than the original plan (SP++EPA now, success rate/havoc later). Added an explicit honesty caveat: **the 2019-2025 backtest has no SP+ feature at all; live predictions eventually will, once enough live-forward SP+ history accumulates.** These are not the same feature set and must never be silently compared as if they were — any future "does adding SP+ help" comparison needs its own controlled test. §2 and §6's baseline-definition references to "SP+/EPA only" were also flagged as outdated given SP+'s absence.

Also fixed while opening `MODEL_DESIGN.md`: the committed file had every line wrapped in a spurious leading `# ` (turning every paragraph into an H1 heading) plus backslash-escaped markdown (`\*\*`, `\#`, `\---`) and literal `&#x20;` space entities — an artifact from whatever export process produced it, not intentional formatting. Cleaned mechanically (stripped the artifact prefix, unescaped the backslash sequences, replaced the entities, collapsed doubled blank lines) and diffed the result against a manual read of the original to confirm no content changed, only its renderability.

## 14. Walk-forward backtest harness + EPA baseline (2026-07-30)

MODEL_DESIGN.md §4/§6, built in the order specified: the measuring instrument first, then the dumbest possible model run through it. Before writing either, confirmed the enforcement mechanism back to the owner (not just "the loop is in order" — three structural guarantees, agreed before any code):

1. **Sealed feature package, no DB handle for prediction code.** The harness builds `{home_stats, away_stats, opening_spread, opening_total}` before calling the prediction function; the function never sees a connection, a season, or a week. Whatever isn't in the package can't be used — this is what makes season-wide-aggregate leaks structurally impossible, not just discouraged.
2. **One accessor per concern.** `get_team_stats_as_of(team, season, week)` returns the most recent `cfbd_point_in_time` row strictly before `week`, or `None` — the only sanctioned read path into `team_game_stats` for features. `get_opening_line`/`get_closing_line` are separate functions so opening (model input) and closing (CLV only) can never be swapped by accident.
3. **Point-in-time discipline applies to training data too.** The v1 "retrain once per season" rule fits one slope+intercept per season Y using only games from seasons < Y — and each of *those* training games gets its own as-of-that-game's-week feature via the same accessor, not that game's season-final numbers. One code path serves both training and live prediction, so they can't drift into different (and differently leaky) implementations.

### Adversarial tests, run before the baseline (per instruction)

`tests/test_backtest_harness.py` — 30 tests, each trying to break a guarantee rather than just confirming the happy path:
- Plants a wildly-wrong stats row *at* the target week and confirms the accessor refuses it (only returns week N-1 or earlier).
- Confirms a season-final (`cfbd_historical_backfill`) row never satisfies the point-in-time accessor even as the only row present.
- Plants a "leak" game in the season about to be predicted with an absurd feature value, builds the training set for that season, and asserts the leak value never appears among the training data (`999.0 not in xs`).
- An end-to-end version of the same leak, run through the full `run_walk_forward` loop, not just the unit-level accessor.
- Confirms `get_opening_line` never falls back to a closing line when no opener exists (returns `None`, caller must skip).
- `fit_linear`, `grade_ats`, `unit_pl`, `calculate_clv` checked against known values and edge cases (push, insufficient training points, zero-variance feature).

All 30 passed before the baseline was run, per instruction, plus 4 more for `baseline_epa.py`'s feature logic (sign-correctness of the EPA differential, confirmed a worse defense lowers net team strength rather than raising it). 75 tests total across the whole suite.

### Two real bugs the adversarial tests didn't catch — real data did

Both were caught only once the harness ran against the actual archive, not the synthetic test fixtures — the same lesson as every other phase this session: a test can only be as honest as its assumptions.

1. **Training-set construction incorrectly required an opening line.** `build_feature_package` (designed for the predict step, which does need a line) was reused for training-set construction too, which only needs `(feature, actual_margin)` pairs — no line data at all. This made 2019 (0 opening lines in the archive at all — see next bug) show 0 training games, crashing `fit_linear`. Fixed by splitting out `get_pregame_stats()` (stats only) for training, keeping `build_feature_package()` (stats + line) for prediction. Added `test_training_set_does_not_require_an_opening_line`.

2. **CFBD's historical archive has no consensus opening line, ever, and consensus closing collapses after 2022.** Confirmed live: `SELECT COUNT(*) WHERE line_type='opening' AND book='consensus'` → 0 rows, every season. Individual books do have openers, but only from 2021 on (Bovada first, DraftKings/ESPN Bet added in later years); 2019/2020 have zero opening lines from any book at all. Separately, consensus *closing* coverage collapses too: 2019-2022 fine (700+ rows/season), 2023 drops to 29, 2024/2025 are 0 — while Bovada's closing coverage stays complete throughout. Fixed both accessors to prefer consensus, then fall back to a single book, flagged via a `book` field on the returned line (never silently relabeling a book's number as "consensus") — exactly the "fall back and FLAG it, never silently substitute" instruction already written into MODEL_DESIGN.md §4 before this was found. `get_closing_line` additionally takes the *same* book the opening came from, so CLV compares like-for-like rather than mixing books. 6 new tests cover both fallback chains and the "nothing at all exists" case.

### Full backtest run — usable history is 2021-2025, not 2020-2025

```
Total games considered: 4217
Graded (had both pregame stats and an opening line): 3479
Skipped: 738 (316 missing_pregame_stats, 422 missing_opening_line)
Bet-subset (edge >= 3.0 pts, a placeholder threshold, not yet calibrated): 2427
```

**Known fact, not a bug: 2020 contributes zero gradeable games.** Not partially degraded — literally 0 of 489 games could be predicted, because 2020 has no opening-line data in the archive at all (415 skipped for that reason, the remaining 74 for missing pregame stats, itself partly a COVID-schedule artifact of teams not having played yet). This is a distinct, more specific finding than "2020 is COVID-shortened" — it's a flat data-coverage hole, confirmed via direct query, separate from the schedule oddities COVID caused. **The usable backtest window is 2021-2025 (five seasons), not 2020-2025** — corrected here after initially reporting the wider range.

**Known fact, not a bug: opening-line coverage is thin and single-book-patched, so CLV should be read as noisier/less complete than the win-rate numbers.** CFBD's archive has no true consensus opener at all (0 rows, every season, confirmed live) and consensus closers collapse after 2022 (29 rows in 2023, 0 in 2024/2025). Every CLV figure below rests on a single-book proxy (`get_opening_line`/`get_closing_line`'s fallback), which is real, useful signal but a thinner foundation than the win-rate/ROI numbers, which don't depend on line data beyond the one opening spread used to grade ATS. Treat CLV as directional, not as tight as the ATS%/ROI columns next to it.

| | All predictions (calibration, §5) | Bet-subset only (edge ≥ 3, §5) |
|---|---|---|
| 2020 | n=0 (see above — no opening-line coverage, not scored) | n=0 |
| 2021 | 682, ATS 48.7%, ROI -7.0%, CLV +0.10 | 494, ATS 49.2%, ROI -6.0%, CLV +0.07 |
| 2022 | 674, ATS 53.0%, ROI +1.2%, CLV -0.04 | 478, ATS 52.6%, ROI +0.3%, CLV +0.01 |
| 2023 | 698, ATS 50.7%, ROI -3.2%, CLV +0.36 | 492, ATS 50.5%, ROI -3.5%, CLV +0.52 |
| 2024 | 712, ATS 52.1%, ROI -0.6%, CLV +0.09 | 480, ATS 55.2%, ROI +5.3%, CLV +0.13 |
| 2025 | 713, ATS 50.9%, ROI -2.7%, CLV +0.11 | 483, ATS 49.4%, ROI -5.7%, CLV +0.12 |
| **2021-2025 combined** | **3479, ATS 51.1%, ROI -2.5%, CLV +0.13** | **2427, ATS 51.3%, ROI -2.0%, CLV +0.17** |

**This is the correct, expected result per §6, not a failure.** ATS sits in a 48.7%-55.2% band around 50% across 5 seasons × 2 subsets (10 cells) — exactly the spread of noise expected from a single-feature model with no real edge against an efficient market. Combined ROI is *negative* (-2.0% to -2.5%), consistent with a ~50% true hit rate losing to standard -110 juice, not a profitable result that would need explaining away. Checked per instruction ("a profitable baseline would be suspicious") — nothing here is profitable enough, or consistently enough, to suspect a lookahead leak.

**The edge≥3 filter is not demonstrably adding signal yet — don't read the 2024 cell as proof it works.** 2024's bet-subset (55.2% ATS, +5.3% ROI) is the one green cell in the table, but the same filter runs *cold* in 2021 (49.2%, -6.0%), 2023 (50.5%, -3.5%), and 2025 (49.4%, -5.7%), and roughly flat in 2022 (52.6% vs. 53.0% all-predictions) — four of the five seasons with data show no improvement, one shows a lot. A filter that helped would show up consistently across seasons, not in one out of five. The honest read is the aggregate (~51% ATS both ways, bet-subset barely different from all-predictions), consistent with no real edge from this threshold on this baseline yet. `EDGE_THRESHOLD = 3.0` remains an unvalidated placeholder (§8b already says as much for staking; this extends that caution to the threshold itself).

### New files

`models/backtest_harness.py` (the harness), `models/baseline_epa.py` (the one-feature model), `models/run_backtest.py` (CLI runner + season/subset reporting), `tests/test_backtest_harness.py` (30 tests), `tests/test_baseline_epa.py` (4 tests).

Committed as `3a39812`.

## 15. First one-at-a-time feature test: success rate — REJECTED (2026-07-30)

Per MODEL_DESIGN.md's "features, one at a time, each measured against the baseline" plan (§2 step 4), tested point-in-time success rate (already sitting in `team_game_stats` from the Phase 1 point-in-time backfill, unused until now) as a second feature alongside EPA. Methodology confirmed with the owner *before* writing any code:

1. **McNemar's test on disagreement games** (games where the two models pick opposite sides of the same opening line) — significant at p<0.05, required.
2. **Directional improvement in ≥4 of 5 graded seasons** (2021-2025) — a feature that helps in one lucky season is noise, not signal (same lesson as the edge≥3 threshold finding from the baseline run).
3. **Coefficient sign stability** across every season's walk-forward fit.

All three required, decided before results were seen, so a partial pass couldn't be used to argue the bar down after the fact.

### Harness generalized from one feature to N, verified as a no-op first

Extended `backtest_harness.py` from single-variable OLS (`fit_linear`) to a general `fit_multilinear` (closed-form normal equations, pure Python — a 2-4 feature regression doesn't need numpy). `feature_fn` now returns a tuple (a 1-tuple for the existing EPA-only baseline) rather than a bare scalar, and `run_walk_forward` now also returns `season_fits` (`{season: (intercept, coefs)}`) so coefficient stability can be checked directly. Also added `mcnemar_test(challenger_right, baseline_right)` as a general, reusable utility (stdlib `math.erf` for the chi-square(1 df) p-value — no scipy needed for a single degree of freedom), since every future feature test needs it, not just this one.

**Before trusting any comparison against the 51.1% floor, re-ran the EPA baseline through the refactored (now-multivariate) harness and confirmed it reproduces the exact committed numbers** (51.1% ATS / -2.5% ROI all-predictions, 51.3%/-2.0% bet-subset, identical to the last commit, digit for digit) — the refactor is a verified no-op for the single-feature case, not just an assumed one. Also factored `run_backtest.py`'s reporting (`aggregate`/`fmt_row`/season-table printing) into a new shared `models/backtest_report.py`, since every future feature test needs the same tables.

### The test

`models/feature_success_rate.py`: EPA differential (unchanged) + success-rate differential (`offense_success_rate - defense_success_rate`, home minus away — same subtraction convention as EPA, since `defense_success_rate` is the success rate *opposing offenses* achieve against that defense, confirmed directionally sane against Georgia's known-elite 2023 defense sitting well below the ~42-45% national average). `models/run_feature_test.py` (generic, reusable for every future feature) runs baseline and challenger through the identical harness, confirms both graded the *exact same* 3,479 games (a sanity check that would have caught any NULL-coverage mismatch between EPA and success rate before trusting anything downstream), then applies the three criteria.

### Result: FAIL on 2 of 3 — do not keep

```
McNemar 2x2 table (301 disagreement games, decided both ways):
  Challenger right (baseline wrong): 153
  Baseline right (challenger wrong): 148
  chi2 = 0.053, p = 0.8177                              -> FAIL (need p<0.05)

Per-season ATS, baseline -> challenger:
  2021: 48.7% -> 49.6%  (+0.9pp)  improved
  2022: 53.0% -> 51.2%  (-1.8pp)  regressed
  2023: 50.7% -> 50.2%  (-0.4pp)  regressed
  2024: 52.1% -> 54.1%  (+2.0pp)  improved
  2025: 50.9% -> 50.9%  ( 0.0pp)  no change
  Improved in 2/5 seasons                               -> FAIL (need >=4/5)

Coefficient sign (success-rate term), all 6 season fits: always positive
  (29.0 to 35.9 range)                                  -> PASS
```

**153 vs. 148 on the disagreement games is as close to a coin flip as this sample size gets** — the McNemar p-value of 0.82 says so plainly. Combined ATS moved from 51.1% to 51.2% (essentially unchanged), and that flat aggregate was hiding two seasons up, two down, one flat — exactly what the season-by-season criterion exists to catch, since the aggregate alone would have looked like a shrug rather than a clear miss.

**Plausible reason, not proven, flagged as a hypothesis:** success rate and EPA are both derived from largely the same underlying play-by-play efficiency data and are likely highly correlated at the team level. Added on top of a model that already has EPA, its independent marginal information may simply be small — consistent with (though not proof of) what both criterion 1 and criterion 2 show.

**Verdict: DO NOT KEEP, per the pre-registered bar.** Not rescued by relaxing the threshold or cherry-picking the two improved seasons — the bar was set before results were seen and stays set. Havoc is next, tested independently against the same EPA-only baseline (not stacked on top of the rejected success-rate feature).

### A real performance bug found and fixed along the way

The first run took much longer than expected (single-model baseline runs had taken roughly a minute; this two-model run took over 8 minutes, not the ~2x estimate). Confirmed via CPU-time sampling (growing slowly — 32s to 44s CPU time across several minutes of wall clock) that it was making genuine but very slow progress, not hung. Root cause: `team_game_stats` had no index on `(source, team, season, week)`, so every single `get_team_stats_as_of()` call — tens of thousands of them across a full walk-forward run, and this is called for every training row and every prediction, for every model tested — was a full table scan.

Added `idx_team_game_stats_lookup` (on `source, team, season, week`), plus `idx_betting_lines_lookup` and `idx_games_season_week` for the same reason (both queried in the same hot loop). `CREATE INDEX IF NOT EXISTS` applies cleanly to the already-populated committed database, no migration dance needed. Re-ran the exact same feature test after adding the indexes: **2.4 seconds, down from 8+ minutes — a ~200x speedup** — and confirmed the results are byte-for-byte identical to the pre-index run (see the McNemar table above), so this was purely a performance fix, not a behavior change. This matters beyond just today's run: havoc and every feature tested after it hits the same hot path, so this was worth fixing now rather than paying it on every future comparison.

### New files

`models/backtest_report.py` (shared reporting, extracted from `run_backtest.py`), `models/feature_success_rate.py`, `models/run_feature_test.py` (generic, reusable), `models/run_feature_test_success_rate.py` (entry point), `tests/test_feature_success_rate.py` (4 tests), plus updates to `backtest_harness.py`/`baseline_epa.py`/their tests for the multivariate generalization, and three new indexes in `db.py`. 85 tests pass across the whole suite.

Committed as `59e3bbb`.

## 16. Second one-at-a-time feature test: havoc rate — REJECTED (2026-07-30)

Same three pre-registered criteria as §15, same bar, tested independently against the EPA-only baseline (not stacked on the rejected success-rate feature). Before running: the owner noted havoc measures defensive disruption specifically (TFLs, forced fumbles, PBUs) rather than EPA's general efficiency — a more plausible a-priori mechanism for independent signal than success rate had, explicitly not a prediction and not a change to the bar.

### A real gap the previous feature test never hit

`havoc_rate` is the only stat CFBD exposes as a single (defense-only) value per team, with no offense/defense split the way EPA and success rate have. Building `feature_havoc.py`'s `home_havoc_rate - away_havoc_rate` crashed on the first run: `TypeError: unsupported operand type(s) for -: 'float' and 'NoneType'`. Checked the scope before deciding on a fix: **17 of 13,290 point-in-time rows (0.13%) have `havoc_rate IS NULL` while `offense_epa_play` is populated** — mostly 2020 (13 rows, presumably too few defensive snaps recorded yet in the COVID-disrupted early schedule), 2 each in 2023/2024. Success rate never hit this because its own NULL count (checked at the time) was exactly zero — pure luck of which field was tested first, not evidence the gap didn't exist.

**Fix, not a workaround:** extended the harness's contract rather than special-casing havoc. `feature_fn`/`predict_fn` may now return `None` to signal "cannot compute for this game" (in addition to always being allowed to return a tuple/margin) — `build_training_set` silently excludes such training rows (same treatment as a game with no pregame stats at all), and `run_walk_forward`'s prediction loop records a skip with `skipped_reason='missing_feature_data'` rather than crashing or substituting a default. Added tests for both paths in `test_backtest_harness.py`, plus `feature_havoc.py`'s own None-returning behavior in `test_feature_havoc.py`.

This in turn surfaced a real gap in `run_feature_test.py`'s own sanity check: it originally *required* baseline and challenger to grade the byte-identical game set, which is correct in spirit but too strict in practice — havoc's 3 affected games (out of 3,479) tripped a hard `AssertionError` even though the discrepancy is small, understood, and doesn't threaten the comparison's validity. Changed the check to compute the game-ID intersection, print an explicit note when it's non-empty (count and which side), and proceed comparing both models on the intersection — but still raise if the mismatch exceeds 1% of games, preserving the original protection against a genuine bug silently comparing two different populations. Re-verified the success-rate test still reports the exact same numbers as before this change (0 mismatch there, so the intersection equals the full 3,479-game set) before trusting the havoc run.

### Result

```
McNemar 2x2 table (119 disagreement games, decided both ways):
  Challenger right (baseline wrong): 60
  Baseline right (challenger wrong): 59
  chi2 = 0.000, p = 1.0000                              -> FAIL (need p<0.05)

Per-season ATS, baseline -> challenger (3,476 games, 3 excluded per above):
  2021: 48.7% -> 49.1%  (+0.4pp)  improved
  2022: 53.0% -> 52.7%  (-0.3pp)  regressed
  2023: 50.7% -> 50.8%  (+0.1pp)  improved
  2024: 52.0% -> 52.0%  ( 0.0pp)  no change
  2025: 50.9% -> 50.8%  (-0.1pp)  regressed
  Improved in 2/5 seasons                               -> FAIL (need >=4/5)

Coefficient sign (havoc term), all 6 season fits: always positive
  (16.7 to 24.9 range)                                  -> PASS
```

**60 vs. 59 is as close to an exact coin flip as a paired test gets** — even more decisive a non-result than success rate's 153-vs-148 (p=0.82). Combined ATS barely moved (51.1% either way, rounding), and again the flat aggregate masked a real split: two seasons up marginally, two down marginally, one flat.

**Verdict: DO NOT KEEP, per the same pre-registered bar.** The owner's a-priori case — havoc measuring a mechanism distinct from EPA's general efficiency — did not pan out. Noted explicitly at the time as "no prediction either way, the data will decide," and it decided against it. Two independent candidate features derived from the same CFBD advanced-stats call have now both failed to clear the bar; EPA alone remains the only feature that has survived testing.

### New files

`models/feature_havoc.py`, `models/run_feature_test_havoc.py` (entry point), `tests/test_feature_havoc.py` (7 tests), plus the `None`-contract extension to `backtest_harness.py` (2 new tests) and the intersection-based sanity check in `run_feature_test.py`. 94 tests pass across the whole suite.

Committed as `2616aea`.

## 17. Third one-at-a-time feature test: rest/schedule — REJECTED (2026-07-31)

Owner's framing going in: success rate and havoc both failed because they're on-field performance summaries overlapping what EPA already captures. Rest/schedule is structurally different — EPA cannot see a short week or a bye, since that's not in any performance stat, only in the schedule itself. Same three pre-registered criteria, same bar, tested independently against the EPA-only baseline.

### Verified date reliability before building anything (per instruction)

`games.start_date`: 0 NULLs across all 4,952 games, every season 2019-2025, clean ISO-8601 UTC format (`2024-11-02T19:30:00.000Z`), confirmed parseable with `datetime.fromisoformat` after swapping the trailing `Z` for an explicit offset. Also computed the real rest-day distribution across 8,981 team-game observations before picking a bye threshold, rather than guessing: a clean bimodal split, 6-8 days (normal week, ~7,000 observations) vs. 13-14 days (bye, ~1,418), with only a thin 9-12 day zone between (357). `BYE_THRESHOLD_DAYS=10` cleanly separates the two humps.

### Two situational features, one test

`models/feature_rest.py`: days-of-rest differential (home minus away) and a bye-week-flag differential, both bundled as one "rest/schedule" test per MODEL_DESIGN.md's "Later features" framing (one theme, not two separate one-at-a-time tests). Both computed via a new harness accessor, `get_days_rest(conn, team, season, game_date)` — the most recent prior completed game for that team, strictly before `game_date`, scoped to the same season only (reaching into the previous season's bowl game would call the offseason "rest," not a meaningful in-season comparison). Threaded `start_date` through `list_games`/`get_pregame_stats`/`build_feature_package` to support this, extending (not replacing) the existing point-in-time accessor pattern.

### A structural data gap found and fixed, not worked around

First run: 161 games (4.63%) had no computable rest for one team — well above the 1% threshold that auto-proceeds on the intersection (see §16), so it correctly hard-stopped rather than silently comparing a smaller, differently-composed sample. Investigated the actual case (Georgia vs. UAB, 2021 week 2): **UAB's actual week-1 2021 game (vs. Jacksonville State, an FCS opponent) simply isn't in our `games` table at all**, because `games` is intentionally FBS-only (a Phase 3 design decision, not a bug). This meant `get_days_rest` correctly found no prior FBS game — but the *real* prior game exists, just not in our archive.

This is a fundamentally different kind of gap than havoc's coincidental 0.13% NULL rate: it's systematic (concentrated in weeks 2-3, when FCS buy games cluster) and, as the owner flagged before authorizing any fix, **non-random with respect to what the feature measures** — excluding these games would have biased the test toward "does rest help when it's cleanly computable" rather than the real question. Per instruction, time-boxed a check before deciding how to handle it: confirmed live that CFBD's `/games` endpoint returns FBS-vs-FCS games (with dates) when not filtered by classification — one call, immediate confirmation.

Identified the exact scope before fetching anything: 204 unique `(team, season, week)` gaps, concentrated in just 7 distinct `(season, week)` combinations. Fetched those 7 weeks unfiltered by classification (each returning the full multi-division slate) and resolved 201 of 204 immediately; the remaining 3 (e.g. Purdue 2024 week 3) needed one week further back, since those teams had a **second**, genuine bye immediately after their FCS game — the data for those was already in the same 7 fetches, just needed a "most recent match across all fetched weeks" lookup instead of an exact "week - 1" assumption. All 204 resolved with zero additional API calls.

Built this as a proper, reusable, idempotent script rather than a one-off patch: `data/backfill_rest_dates.py` finds gaps generically (any `(team, season, week)` where both teams have EPA available but rest doesn't compute — not hardcoded to the 204 already found, so it'll pick up new gaps automatically for future seasons), searches back up to 4 weeks per gap with a per-`(season, week)` fetch cache to bound API calls, and stores results in a new `supplemental_game_dates` table — **dates only, not full game rows** (no score, no FK to `games`, no opponent-as-tracked-entity), keeping `games`' FBS-only scope untouched. `get_days_rest` now checks both tables and takes whichever date is more recent. Logged to `ingestion_runs` like every other ingestion script.

Ran it for real: 204/204 gaps resolved, 0 unresolved, 0 API calls beyond the 7 needed. Re-ran the full test suite (110 tests) and the feature test with full coverage confirmed: **3,479 games compared, no exclusion note** — the complete, unbiased sample the owner asked for.

### Result

```
McNemar 2x2 table (87 disagreement games, decided both ways):
  Challenger right (baseline wrong): 50
  Baseline right (challenger wrong): 37
  chi2 = 1.655, p = 0.1983                              -> FAIL (need p<0.05)

Per-season ATS, baseline -> challenger:
  2021: 48.7% -> 49.3%  (+0.6pp)  improved
  2022: 53.0% -> 52.9%  (-0.2pp)  no improvement
  2023: 50.7% -> 51.1%  (+0.4pp)  improved
  2024: 52.1% -> 53.1%  (+1.0pp)  improved
  2025: 50.9% -> 50.9%  ( 0.0pp)  no change
  Improved in 3/5 seasons                               -> FAIL (need >=4/5)

Coefficient signs (rest_diff, bye_diff), all 6 season fits:
  2020: (-0.80, +4.93)   2021: (-0.09, +1.21)   2022: (-0.01, -0.53)
  2023: (+0.02, -0.80)   2024: (-0.03, -0.44)   2025: (-0.07, -0.27)
  Observed sign patterns: {(-1,+1), (+1,-1), (-1,-1)}    -> FAIL (flips)
```

**This is the first feature to fail all three criteria, not two.** Notably, it's also the *closest* on two of them — p=0.20 (vs. 0.82 and 1.00 for success rate/havoc) and 3/5 seasons improved (vs. 2/5 for both prior features) — but "closest to the bar" is not "clears the bar," and the pre-registered bar doesn't move for a plausible-sounding feature that came closer. The coefficient-sign instability is the clearest tell: both `rest_diff` and `bye_diff` flip sign repeatedly across the six season fits, meaning whatever small effect the model finds isn't a consistent, learnable relationship — it's noise the fit is chasing differently each time it's re-estimated on a different training window.

**Verdict: DO NOT KEEP, per the same pre-registered bar as the other two.** Three independent feature candidates now tested, three rejected. EPA alone remains the only feature that has survived testing.

### New files

`models/feature_rest.py`, `models/run_feature_test_rest.py` (entry point), `data/backfill_rest_dates.py` (reusable, idempotent supplemental backfill), `tests/test_feature_rest.py` (10 tests), plus `get_days_rest()` + the `supplemental_game_dates` table + 6 new tests in `test_backtest_harness.py`, and the `start_date` threading through `list_games`/`get_pregame_stats`/`build_feature_package`. 110 tests pass across the whole suite.

## 18. Live in-season path audit + fixes (2026-07-31)

EPA-only is the model (three feature candidates tested and rejected, §15-17). Before building the weekly card generator, audited `data/fetch_stats.py`/`data/fetch_odds.py`'s in-season fetch path — it has only ever run in offseason fallback mode, never against a real in-season API response. Same discipline as every other path this session: don't trust an assumed shape, verify or harden before building on top of it.

### Three real bugs found by code inspection, fixed without needing live season data

1. **`get_current_week()` silently defaulted to week 1 on ANY calendar API failure**, including a mid-season one. Week 1 always has real, completed games once the season starts, so `main()`'s `if not games` guard doesn't catch this case — a mid-season `/calendar` blip would silently persist stale week-1 data as if it were the current week, with only a console print nothing is watching in a scheduled Action. Fixed: removed the try/except around the calendar call entirely, so the exception now propagates through `db.log_run()`, which logs it to `ingestion_runs` with `status='error'` and re-raises, failing the GitHub Actions step visibly. The genuinely-benign case ("no active week matches `now`" — true offseason or between seasons) is unaffected and still defaults to week 1 softly, since that's a different, legitimate branch, not an API failure. Verified live: pointed `CFBD_BASE` at a bad path and confirmed `get_current_week()` raises, and that `fetch_stats.main()` now crashes (instead of completing silently) with the failure logged to `ingestion_runs`.
2. **`fetch_odds.py` picked the wrong week's stats file under multiple candidates.** `sorted(glob.glob("data/stats/week_*.json"))[-1]` sorts filenames lexicographically, and they aren't zero-padded, so `week_10_2026.json` sorts *before* `week_2_2026.json`. Harmless in CI today (fresh checkout → exactly one file per run) but exactly the failure mode manual Week 0/1 testing would hit if `data/stats/` isn't cleared between local runs. Fixed: load every candidate file's own `year`/`week` fields and pick by `max(metas, key=lambda m: (m["year"], m["week"]))` instead of sorting paths.
3. **Opening-line tracking used a file that can't survive a re-run.** `is_opening_pull` was `not os.path.exists("data/spreads/opening_week_{week}_{year}.json")` — but `data/spreads/` is gitignored and GitHub Actions checks out fresh every run, so this was *always* True. Harmless only because the workflow currently runs exactly once per week; a manual `workflow_dispatch` re-run mid-week would have inserted a second, later line into `betting_lines` mislabeled `line_type='opening'`, corrupting the CLV baseline for every game that week. Fixed: added `opening_line_recorded(conn, week, year)`, which checks `betting_lines` (the persistent store) directly for an existing `line_type='opening'` row that season/week, and drives `is_opening_pull` off that instead of the ephemeral file.

### Documented, not fixed — genuinely needs live in-season data

- **`get_current_week()`'s successful-match branch has never executed.** Every run to date has hit either the hardcoded-test-value path or the exception fallback (now removed per fix #1). The loop that matches `firstGameStart <= now <= lastGameStart` against a real live calendar, at a real moment in time, has zero execution history. Field names are confirmed correct (verified live against 2025's `/calendar`, and week windows are contiguous with no gap), but the naive-datetime-vs-`Z`-suffixed-string comparison itself has only ever been checked against one static sample, not exercised at a real day/week boundary. **Action: the first real run of `fetch_stats.py` once Week 0/1 is live should have its `get_current_week()` return value manually checked against the actual calendar**, not just trusted.
- **Bookmaker coverage per game is unconfirmed.** `BOOKMAKERS = "draftkings,fanduel,betmgm,caesars"` is confirmed to return data successfully (~126 games, verified earlier this session), but it's never been confirmed that all four books actually appear *per game* in a live in-season response, versus some being silently absent for certain games. **Action: spot-check a real in-season Odds API response and confirm book coverage, not just that the request succeeds.**

### Tests

110 tests pass (no new tests added — these are hardening fixes to orchestration code that was never exercised as written, not new behavior with its own test surface; the existing `tests/test_fetch_odds.py` suite already covers the functions touched).

## 19. Card generator, and the edge-bucket check that disproved its first confidence design (2026-08-01)

Built `models/card_generator.py`: the shared weekly-card output (every lined game, model-predicted side, edge, confidence) that both eventual contest consumers (SplashSports, pick'em pool) will read from. Reuses the validated EPA-only walk-forward model exactly (`backtest_harness.py` + `baseline_epa.py`) — no new fitting logic. Two departures from the backtest harness, since a card and a backtest answer different questions: games aren't filtered to `completed=1` (a card covers games not yet played), and edge is computed against the latest available line (`current`, falling back to `closing` for the historical archive's vocabulary) rather than the opening line the backtest uses for grading integrity. Verified against 2024 week 10 (48 games, 0 skipped) — this validates card *logic* against known data, not current-season trustworthiness (still gated on §18's Week 0/1 items).

**The first version ranked confidence by raw edge size** (quintiles of the week's own edge distribution, biggest edge = confidence 5). That encodes an assumption — bigger model/market disagreement = stronger pick — that had never actually been tested.

### The check: bucket the bet-subset by edge size, 2021-2025

Reused `run_walk_forward` (same EPA-only fit, same 2021-2025 graded seasons) to bucket the existing `edge >= 3.0` bet-subset (2,427 picks) into 3-6 / 6-10 / 10+ point buckets and compare ATS%:

```
edge 3-6    n=868   W-L-P 437-412-19   ATS 51.5%   ROI -1.7%
edge 6-10   n=723   W-L-P 368-340-15   ATS 52.0%   ROI -0.8%
edge 10+    n=836   W-L-P 419-408-9    ATS 50.7%   ROI -3.2%
```

Aggregate across all three (1224-1160 decided, 51.3%) matches the previously-reported bet-subset number exactly — same data, no new bug. Per-season breakdown, checking for a hidden hot/cold cell (the same trap the `edge>=3` threshold itself fell into originally):

| Season | 3-6 | 6-10 | 10+ |
|---|---|---|---|
| 2021 | 50.6% | 50.7% | 46.6% |
| 2022 | 55.3% | 53.3% | 49.4% |
| 2023 | 46.6% | 52.8% | 52.2% |
| 2024 | 52.5% | 60.7% | 53.3% |
| 2025 | 52.2% | 41.5% | 52.4% |

**Result: no bucket reliably beats the ~52.4% breakeven line, and edge magnitude does not predict hit rate.** The middle bucket (6-10) has the best aggregate number, but it's mostly one hot season (2024, 60.7%) offset by one cold one (2025, 41.5%) — high variance, not a stable edge. The 10+ bucket — the biggest, most eye-catching edges, like the Massachusetts +22 pick that led off the first sample card — is the *worst* of the three in aggregate and sits below 50% in 2 of 5 seasons. Ranking confidence by raw edge was therefore backwards: it surfaced the model's least reliable picks as its most confident ones.

### The fix: no graduated ranking; one negative flag, not five positive tiers

Capping or normalizing edge to rescue a 1-5 ranking was considered and rejected — that would be engineering around a model that hasn't demonstrated an edge signal, not fixing a bug. Since neither remaining distinction (3-6 vs 6-10, 51.5% vs 52.0%) is big enough to trust over season-to-season noise, there's no basis for a positive graduated scale at all. The only thing the data supports is the one negative signal: edge >= 10 is the demonstrably worst bucket. `_assign_confidence()` now assigns exactly two states — `"standard"`, or `"low_confidence_large_edge"` for edge >= 10 (the exact bucket boundary already tested, not a new number) — and does **not** reorder games by edge, since edge size is not a quality ranking. `build_card()`'s `top5` key is gone entirely (it was the same "biggest edge = best" framing in a different field); a `flagged_large_edge` list surfaces which games hit the low-confidence threshold, purely as a transparency flag, not a "top picks" list. Re-verified against 2024 week 10: the Massachusetts @ Mississippi State game (edge 22.0) that led the old top-5 is now correctly flagged `low_confidence_large_edge`, alongside 4 other games; 43 of 48 games are `"standard"`.

### Bottom line on the model itself

Every honest slice of this backtest — all-predictions (51.1%), the edge>=3 bet-subset (51.3%), and now every edge bucket within that subset (51.5% / 52.0% / 50.7%) — sits at or below the 52.4% breakeven line, with no slice showing a stable, season-consistent edge. Three independent candidate features (success rate, havoc rate, rest/schedule — §15-17) were tested against a pre-registered bar specifically to find something EPA doesn't already know, and all three were rejected. **EPA-only has not demonstrated a betting edge over the closing line, and the feature search that came up empty three times running was not optional groundwork — it was the actual test of whether this model has anything real to contribute.** The infrastructure (data pipeline, walk-forward harness, live-path hardening, card generator) is solid and reusable, but the model itself is not validated for use in either contest as of this entry. Running it now would mean staking real contest entries on a model indistinguishable from a coin flip against the market, which is exactly the outcome the backtest discipline in this project exists to catch before it happens, not after.

### Tests

10 new/updated tests in `tests/test_card_generator.py` for the confidence redesign (exact-threshold boundary, flagged-list contents, no reordering). 120 tests pass across the whole suite.

## 20. Three structural fixes for the 10+ edge bucket — all rejected (2026-08-01)

§19 found the demonstrated weakness: the 10+ edge bucket is the worst-performing of the three, not the best, consistent with the linear EPA model extrapolating too aggressively in mismatch games. Rather than another new feature, tested three structural changes to how the EXISTING EPA information is used — one at a time, against a pre-registered bar, locked before any variant ran or its results were seen.

### The bar (locked before running)

Three criteria, ALL required — deliberately different from `run_feature_test.py`'s bar (aggregate ATS improvement + coefficient sign stability), because the question here isn't "does this add signal," it's "does this fix the specific broken bucket":

1. **McNemar's test on disagreement games vs. the EPA-only baseline, p < 0.05.** Same sharp instrument as every feature test — only the games a variant actually changes the pick on are informative.
2. **The variant's own 10+ bucket must not be the worst of its own three buckets** (ATS% >= both the 3-6 and 6-10 buckets, aggregate 2021-2025). Recomputed using the variant's *own* edge values, since edge depends on predicted_margin, which every variant here changes — a game can shift buckets between models.
3. **The variant's 10+ bucket ATS% must beat the baseline's 10+ bucket ATS% in at least 4 of 5 graded seasons** — a fix that only works in one lucky season doesn't count, the same lesson the edge-bucket check itself just taught (§19's 6-10 bucket: 60.7%/41.5% hot/cold swing hiding inside a decent aggregate).

Two design choices confirmed live before locking numbers, not guessed: the full training archive's `|epa_diff|` percentiles (p50=0.151, p75=0.269, p90=0.414, p95=0.532, n=4,590) set the magnitude thresholds below; and `games.conference_game` was checked as a candidate split for variant 2 and found unusable — only 49 of 4,952 games are flagged `conference_game=1`, clearly broken/near-empty for a sport where most games are conference games. That's why variant 2 splits on `|epa_diff|` magnitude instead, and it's a new, previously-undocumented data quality gap in that column, noted here rather than silently relied on.

### Three variants tested

1. **Damped output** (`models/variant_damped_output.py`): same fit as the baseline (identical feature, identical training rows), but any raw prediction beyond ±10 points has its excess beyond the cap halved (30 → 20). Locked: cap=10.0, shrink=0.5.
2. **Mismatch interaction term** (`models/variant_mismatch_interaction.py`): a single 2-feature OLS fit — `(epa_diff, epa_diff × indicator[|epa_diff| > 0.30])` — giving mismatch games (top ~20% by EPA gap) a different effective slope (`epa_coef + interaction_coef`) than normal games, fit in one pass via the existing multivariate harness. Locked: threshold=0.30.
3. **Clipped input** (`models/variant_clipped_input.py`): `epa_diff` itself is clipped to ±0.40 (≈90th percentile) before it ever reaches the OLS fit, at both training and prediction time — the fit never learns from (or extrapolates into) differences beyond the cap. Different mechanism from #1: damping changes what an unchanged fit outputs; clipping changes what the fit is allowed to learn from in the first place.

### Results

```
                    BASELINE            DAMPED OUTPUT        INTERACTION TERM      CLIPPED INPUT
edge 3-6     51.5%  (n=868)      51.8%  (n=852)       50.9%  (n=871)        51.0%  (n=873)
edge 6-10    52.0%  (n=723)      52.5%  (n=736)       50.7%  (n=703)        49.6%  (n=707)
edge 10+     50.7%  (n=836)      51.1%  (n=859)       52.1%  (n=819)        52.4%  (n=772)
```

| Criterion | Damped output | Interaction term | Clipped input |
|---|---|---|---|
| 1. McNemar p<0.05 | p=0.909 — **FAIL** | p=0.499 — **FAIL** | p=0.260 — **FAIL** |
| 2. 10+ not the worst bucket | 51.1% < 51.8%/52.5% — **FAIL** | 52.1% ≥ 50.9%/50.7% — **PASS** | 52.4% ≥ 51.0%/49.6% — **PASS** |
| 3. 10+ beats baseline, ≥4/5 seasons | 3/5 (2023, 2025 no) — **FAIL** | 4/5 (2023 no) — **PASS** | 3/5 (2023, 2024 no) — **FAIL** |
| **Verdict** | **DO NOT KEEP** | **DO NOT KEEP** | **DO NOT KEEP** |

**Damped output** barely moves anything: only 76 disagreement games total (damping compresses magnitude, not sign, so it rarely flips a pick), split exactly 38-38 — indistinguishable from a coin flip. It fails all three criteria outright.

**Mismatch interaction term is the most interesting failure.** Its bucket table looks like a real fix — 10+ becomes the *best* bucket (52.1%), and it beats the baseline's 10+ number in 4 of 5 seasons. If the bar had been buckets-only, this would look like a win. But McNemar on the 315 disagreement games it actually produces is a near coin flip (151-164, p=0.499) — meaning the games where this variant disagrees with the baseline aren't won at a rate distinguishable from noise. The aggregate bucket improvement is consistent with games shifting between buckets (edge changes when predicted_margin changes) as much as with better picks. This is exactly why all three criteria were required together: the bucket table alone would have been misleading.

**Clipped input** shows the same pattern — bucket table looks fixed (10+ becomes best at 52.4%), but McNemar (p=0.260) and season-consistency (3/5, not 4/5) both fail.

### Verdict: none of the three fixes the demonstrated weakness

All three rejected against the pre-registered bar, per the same discipline as §15-17 — no criterion relaxed, no bar renegotiated after seeing results. This doesn't just fail to improve the model; it specifically fails to answer the question this round of testing was built to answer (is the 10+ bucket fixable with a structural change to EPA usage, without new data). The honest answer, for these three candidates, is no.

Combined with §19's finding (no edge bucket in the unmodified baseline beats breakeven either) and §15-17's three rejected feature candidates, EPA-only — in every variant tested so far, including these three structural fixes — has not demonstrated a betting edge over the market in any slice examined. That conclusion has not changed; if anything it's more load-bearing now that a plausible, mechanistically-motivated class of fixes has also come up empty.

### Tests

18 new unit tests (`tests/test_variant_damped_output.py`, `tests/test_variant_mismatch_interaction.py`, `tests/test_variant_clipped_input.py`) verifying each variant's feature/predict functions in isolation (boundary behavior at the cap/threshold, sign preservation, effective-slope arithmetic). `models/run_mismatch_variant_test.py` is the shared bucket-focused test runner (analogous to `run_feature_test.py` but with this round's different bar); `backtest_report.bucket_by_edge()` is the new shared bucketing helper. 138 tests pass across the whole suite.

Model search closed as of this entry: three rejected features (§15-17) plus three rejected structural fixes for the one demonstrated weakness (this section) is six honest rejections. EPA-only stands as the floor for forced contest picks — nothing more is being attempted on the model itself.

## 21. Line-drift tooling: gambling view + pool view (2026-08-01)

Two separate consumers need line movement, with different baselines: the user's own gambling (separate from the pick'em pool) wants opening-vs-latest market movement; the pick'em pool wants live-vs-the-number-they-actually-entered, since picks can still be edited after the pool's own sheet locks a number. Built both as thin, model-free reporting views over the same underlying line data — explicitly NOT surfacing the EPA-only model here, since it has no demonstrated edge (§19-20): these views report what the *market* has done, not what the model recommends.

### Same-book verification, before wiring anything further

The whole design depends on comparing a game's opener to a LATER number from the *same* book (`line_utils.get_latest_line(..., prefer_book=...)`) — comparing across books would show apparent "drift" that's really just two books disagreeing, not real movement. Checked live before wiring the rest: ran the gambling view's opening/latest matching across every graded season (2021-2025, 3,721 games total). **`same_book_match` was `True` in every single case — 0% fallback.** Whichever book has a game's opener also has its closer, with no exceptions in the historical archive. Cross-book noise is not a real risk here; no extra handling (dropping fallback games, etc.) was needed.

### Shared infrastructure

`line_utils.py`: `list_all_games()`/`get_latest_line()` moved out of `card_generator.py` (which now imports them unchanged) once a second and third consumer needed the identical logic — same pattern as `backtest_report.py`. `get_latest_line()` gained an optional `prefer_book` parameter: tries that exact book across `current`/`closing` first, only falling back to consensus/any-book if that book has nothing later.

### Gambling view (`models/gambling_view.py`)

For every lined game in a (season, week): opening line vs. latest line from the same book, `movement`/`direction`/`magnitude`, plus `same_book_match` shown explicitly (even though it's never `False` in the historical data, a live-season fallback is still possible and must stay visible, not silently substituted). Sorted by magnitude, descending. No `predicted_margin`/`side`/`edge`/`confidence` field anywhere in the module — enforced by a test that greps the source for those keys.

### Pool view (`models/pool_view.py`)

Takes a list of `{game_id, home_team, away_team, pool_home_spread, picked_side}` dicts (or loads them from a CSV via `load_pool_entries()` — columns: `game_id,home_team,away_team,pool_home_spread,picked_side`, no team-name resolution needed since the user enters the CFBD `game_id` directly rather than free-text names). Reports live line vs. pool line, drift reframed relative to the picked side (`toward_pick`/`away_from_pick`/`flat`, not raw home/away), and `favorite_flipped` (the market's implied favorite differs from the pool line's). Sorted worst-for-the-pick first. Same no-model-fields guarantee as the gambling view.

### Wired: Thursday/Saturday odds pulls

New `.github/workflows/midweek_line_pull.yml`: Thursday ~noon CT and Saturday ~10am CT (in addition to the existing Tuesday pull in `weekly_report.yml`), `workflow_dispatch` for manual runs. Deliberately does NOT re-run `fetch_stats.py` — this week's games are already in the committed `data/cfb.db` from Tuesday's run, and `fetch_odds.py` no longer needs fetch_stats's output file (see next).

### Fixed: `fetch_odds.py`'s ephemeral-file dependency

Previously `main()` determined week/year by reading the latest `data/stats/week_*.json` file `fetch_stats.py` had just written — fine for a single Tuesday run in the same job, but that directory is gitignored and never survives a GitHub Actions checkout, so a Thursday/Saturday-only run (no `fetch_stats.py` step) would have failed immediately with "No stats files found." Now calls `fetch_stats.get_current_week()` directly and checks `games` in the DB for `has_games_this_week()` instead of reading `meta.get("offseason")` — both come from the persistent, already-committed `data/cfb.db`, so the script has no dependency on what ran earlier in the same job. The midweek workflow does need `CFBD_API_KEY` now too (get_current_week() calls CFBD's `/calendar`), not just `ODDS_API_KEY`.

### Tests

25 new tests (`tests/test_line_utils.py`, `tests/test_gambling_view.py`, `tests/test_pool_view.py` — 22 collectively, including the CSV-loading tests — plus 3 added to `tests/test_fetch_odds.py` for `has_games_this_week`). 163 tests pass across the whole suite.

## 22. Dashboard + full automation wiring (2026-08-01)

Built the GitHub Pages dashboard (`docs/index.html`, generated by `models/build_dashboard.py`) and wired the full weekly cycle: Tuesday (fetch + card), Thursday/Saturday (market movement + pool drift), Monday (post-game audit). Layout was reviewed and approved as an artifact mockup first (real 2024/backtest sample data, a stale-state toggle) before any of this was wired — two changes came out of that review: the Season Ledger shows only the honest empty state until real 2026 picks grade (no backtest numbers standing in, since a losing backtest record displayed under "Season Ledger" reads as this system's live track record on a page that gets shared), and the Model Picks section was checked with the full 48-game slate to confirm the no-edge disclaimer still dominates visually above a large table, not just a 5-row sample.

### docs/ scaffold: dead weight, replaced

`docs/data/*.json` (checked first, per instruction) was empty/stale test output from March 2026, shaped for the abandoned pre-EPA-only weighted model (`units`, `confidence_signals`, `risk_flags`), with **no HTML anywhere in the repo to consume it** — `generate_report.py`'s comments described JSON "for the web dashboard" but no dashboard was ever built. Deleted `docs/data/*.json`, and deleted the three scripts that produced/consumed that scaffold (`models/spread_model.py`, `models/generate_report.py`, `models/update_results.py`) — none had test coverage, `models/weights.json` never existed, and nothing else in the codebase referenced them once the workflows were rewritten.

### A real bug, found by actually wiring this

`fetch_stats.get_current_week()` calls CFBD's `/calendar` **without a `year` parameter** — and CFBD requires one: omitting it isn't "give me every year," it's an outright `400 {"message":"Validation Failed","details":{"year":{"message":"year"}}}`. This function had never actually been called without an explicit year anywhere in the project (every manual `/calendar` check this session, including the one that "confirmed" the field names in §18, passed `year=2025`/`2026` directly) — so `get_current_week()` had silently never worked at all, undetected until `build_dashboard.py` called it for real against the live API. This is exactly the gap §18 flagged as still open ("the successful-match branch has never executed") — now caught, not by inspection, but by trying to actually run it. Fixed: `params={"year": datetime.utcnow().year}` added to the request. Confirmed live: now returns 200 and correctly reports "no active week" for today's pre-season date.

### Pending picks: card_generator.py now persists them

`card_generator.persist_picks_to_db()` inserts a pending `picks` row per card game (idempotent -- skips a game_id that already has a `pick_type='live'` row), reusing the existing `picks` table pragmatically: `consensus_spread`/`projected_spread`/`recommended_side` hold the card's market spread/predicted margin/side, and the new confidence flag is stored in `confidence_signals` (declared as a JSON list) as a 1-item list. `units`/`key_factors`/`weather`/`risk_flags`/`qualifies` are left at inapplicable defaults rather than populated with invented values -- those concepts belong to the deleted weighted model, not this one.

### Monday: `models/post_game_audit.py`

Fetches final scores for the current week (same camelCase CFBD mapping already verified elsewhere), writes them into `games`, then grades every pending live pick using **`backtest_harness.py`'s own grading primitives directly** (`grade_ats`, `unit_pl`, `calculate_clv`) — not a second implementation with its own sign-convention risk, the way the deleted `update_results.py` was. CLV is computed against `line_utils.get_latest_line()`, not `backtest_harness.get_closing_line()`: the live path never writes `line_type='closing'` (only `'opening'`/`'current'` — that vocabulary is specific to the historical backfill), so `get_closing_line()` would always return `None` here. Flags **hooks** (a pick decided by exactly half a point on a half-point line) — computed purely from the final score and the pick's own line, no new data needed. Does **not** attempt backdoor-cover detection (a garbage-time score flipping an otherwise-decided cover) — that needs play-by-play/scoring-drive timestamps CFBD exposes via a separate endpoint this project hasn't ingested; noted as an explicit gap rather than faked with a heuristic that isn't actually measuring it.

### `models/build_dashboard.py`

Renders `docs/index.html` from the current DB state, always computed fresh from `card_generator.build_card()`/`gambling_view.build_gambling_view()`/`pool_view.build_pool_view()` directly (never from their intermediate JSON files). Two things make "no step silently publishes from stale or partial data" real rather than aspirational:

1. **Per-checkpoint freshness**, not just content. `get_source_health()` checks `ingestion_runs`' latest row for each of the 4 cadence sources: `status='error'` → stale (with the actual error message shown); no run at all → pending; last *successful* run older than a per-source window (8 days for the weekly checkpoints, 4 for the twice-weekly ones) → stale ("hasn't run recently enough") even without an explicit error, catching a silently-broken cron a pure status check would miss. Every headline section renders its own stale banner inline when its source is stale — not one global indicator, since a Thursday failure shouldn't imply Saturday's status too.
2. **Every workflow's `build_dashboard.py` and commit steps run with `if: always()`.** A GitHub Actions job normally stops at the first failed step, which would mean the dashboard never gets rebuilt to reflect a failure — silently leaving last week's numbers looking current with no visible sign anything broke. `if: always()` lets the dashboard step run regardless, read the just-logged `error` row from the *same local checkout's* `data/cfb.db`, and publish the honest stale state; the job itself still shows failed in GitHub's UI, which is correct.

One section's build failing to even compute (not just its data being stale) is caught by `_try_build()`'s blanket exception handler, so one broken section can't take down the whole page. Genuine hard failures (can't determine the current week at all, can't open the DB) are deliberately NOT caught and are expected to crash the script, same fail-loudly discipline as the calendar hard-fail.

### Verified end-to-end

Rendered a real page from 2024 week 10 data (published as an artifact for visual review, then discarded) and separately ran the actual pipeline against today's real, empty, pre-season DB state — `docs/index.html` as committed shows Week 1/2026 with all four health chips `pending` and honest empty states for Model Picks, Pool Drift, and the Season Ledger, not fabricated content standing in for data that doesn't exist yet.

### Tests

38 new tests: `tests/test_post_game_audit.py` (13 — hook boundary cases, score persistence, grading, CLV, week-scoping), `tests/test_build_dashboard.py` (12 — health-state classification, ledger aggregation, HTML-shape smoke tests including "no backtest numbers leak into the real page"), plus 3 for `card_generator.persist_picks_to_db` (insert, field mapping, idempotency) and updates across the touched modules for the `fetch_stats` import path. 191 tests pass across the whole suite.

## 23. Week 1 fallback: prior-season final EPA (2026-08-01)

Implemented MODEL_DESIGN.md §6's deferred week 1 decision. Week 1 has no in-season EPA to predict from — `get_team_stats_as_of()` structurally always returns `None` for week 1 (no week-0 row can ever satisfy `week < 1`, for any team, any season), so every week 1 game was previously skipped outright (`missing_pregame_stats`). Per the option §6 already leaned toward: use the team's final `cfbd_point_in_time` snapshot from the *prior* season as a rough prior, with confidence heavily capped — roster turnover and the transfer portal make it a meaningfully weaker input than real in-season data, not an equivalent substitute.

### `backtest_harness.get_prior_season_final_stats(conn, team, season)`

Returns the latest `cfbd_point_in_time` row from `season - 1`, or `None` if the team has no data that season (a genuine gap — e.g. a team's first FBS season — left as a skip, not papered over). No lookahead risk: season-1 ended in full before season's week 1 kicked off, so this is strictly historical information, just a *weaker* one on relevance than real in-season data. `get_team_stats_as_of()`'s own return dict gained `is_prior_season_fallback`/`as_of_season` fields (always `False`/the current season) so both paths share one shape and callers can tell them apart without a second lookup.

`get_pregame_stats()` — the single shared accessor `build_training_set()` (training) and `build_feature_package()`/`card_generator.build_card()` (prediction) all go through — now falls back to this for week 1 only, per side, independently. This means the fallback applies identically whether the game is being trained on, backtested, or live-carded: no separate live-only code path to drift out of sync with what was actually validated.

### Card output: explicit, not silent (per the user's requirement)

`card_generator.build_card()`: each game gets `uses_prior_season_data` (true if either team's stats came from the fallback), and `_assign_confidence()` now has a third state — `"low_confidence_prior_season_data"` — that takes priority over the existing edge-based check. A week 1 fallback game can never read as `"standard"`, regardless of how small its edge looks, because the *input* feeding that edge is already known-weak, not because the edge itself is large (a different, orthogonal reason for caution than `"low_confidence_large_edge"`, §19-20). A new `flagged_prior_season_data` list mirrors the existing `flagged_large_edge` pattern.

`build_dashboard.py`: a dedicated banner (`_prior_season_banner_html()`) appears in the Model Picks section — separate from the per-row pill (relabeled `"prior-season data"` instead of the generic `"low confidence"` for this state, plus a `"week 1"` tag on the affected rows) — whenever any game is flagged, stating the count and citing §6 directly. Says nothing when nothing is flagged (no permanent clutter the other 15 weeks of the season).

### Re-ran the full backtest rather than assuming this was neutral

This changes both the training set (week 1 games are now includable) and the walk-forward prediction set (week 1 games of every predicted season are now gradeable), so the previously-committed baseline numbers needed re-verification, not an assumption that adding ~235 more games washes out:

| | Before (skip week 1) | After (prior-season fallback) |
|---|---|---|
| All-predictions | n=3479, ATS 51.1%, ROI −2.5%, CLV +0.13 | n=3714, ATS 51.1%, ROI −2.4%, CLV +0.11 |
| Bet-subset (edge≥3) | n=2427, ATS 51.3%, ROI −2.0%, CLV +0.17 | n=2618, ATS 51.1%, ROI −2.4%, CLV +0.14 |

All-predictions ATS is unchanged to one decimal place. The bet-subset number moves down slightly (51.3% → 51.1%), landing closer to the all-predictions figure rather than further from it — if anything this shrinks the illusory gap between the two that §6/§14 already cautioned wasn't real signal. **The conclusion does not change**: every slice still sits at or below the 52.4% breakeven line. This is the honest floor with one more real betting week folded in, not a different result.

### Tests

13 new tests: 7 in `tests/test_backtest_harness.py` (`get_prior_season_final_stats` behavior, `get_pregame_stats`'s week-1-only fallback wiring, week-2 games confirmed NOT to get the fallback), 4 in `tests/test_card_generator.py` (confidence capped even at small edge, skip-not-fabricate when no prior-season data exists either, non-week-1 games never flagged), and 2 in `tests/test_build_dashboard.py` (the banner appears/doesn't appear correctly). 204 tests pass across the whole suite.

## 24. Three bugs found by querying the real Week 1 data (2026-08-04)

The real automated run in §22/§23 gave the first real `betting_lines` data to actually inspect. Doing so surfaced three issues, none visible from synthetic tests alone.

### Bug 1: `fetch_odds.py` was writing other weeks' games into this week

The Odds API returns every CFB game it currently has a line for, including marquee matchups books price months early (Ohio State–Michigan, Texas–Oklahoma, etc., already listed in August). `fetch_current_lines()` never filtered by date, and `persist_lines_to_db()` stamped everything with the CALLER's `week`/`year` regardless of when the game actually happens. Confirmed: **334 of 720 rows written for "week 1, 2026" were actually other weeks' games** — none joined to a real `game_id` (`find_game_id()` correctly scopes to the target week), so they sat as harmless-looking `game_id IS NULL` noise rather than corrupting anything visible, but they were real pollution in the persistent store.

Fixed: `fetch_stats.get_calendar(year)` / `get_week_date_range(year, week)` (factored out of `get_current_week()`, which now calls the shared helper) give the target week's actual `firstGameStart`/`lastGameStart`. `fetch_odds.filter_by_week(games, first, last)` keeps only games whose `commence_time` falls inside that range; wired into `main()` right after the fetch, with a hard-fail if the date range can't be determined (writing everything unfiltered is exactly the bug this prevents, so silently skipping the filter isn't an option). Verified live against the real API: 126 games returned, 98 correctly kept for week 1, 28 correctly dropped (week 2 games already listed).

**Cleanup of the 334 already-written rows was proposed, not run automatically** (see chat) — retroactively distinguishing "wrong week" from "genuine week-1 FCS buy game with an unresolvable opponent" needed a heuristic (`betting_lines` doesn't store `commence_time`, so it can't be re-derived directly): both sides of the pair already resolving to a real school in `teams` (158 rows, 35 matchups — cross-checked two against the real `games` table to confirm they're not a home/away-swap bug, e.g. Arkansas's real week-1 opponent is North Alabama, not Missouri) means wrong week; at least one side unresolved (176 rows) means a real week-1 FCS opponent, kept as-is.

### Bug 2: The gambling view's "same book" was always the synthetic consensus row

`fetch_odds.py` writes a `book='consensus'` row (an average across whichever books had a price) alongside real per-book rows. `backtest_harness.get_opening_line()` — which `gambling_view.py` was using to pick the "same book" to match — prefers `consensus` first when available, and it's always available for live-fetched games. So the carefully-built same-book discipline (§21) was, in practice, always comparing consensus-vs-consensus: correct in that it applies the same averaging method both times, but consensus's contributing basket of books can change between the opening pull and a later one (a book joins or drops out), which can look like real movement when it's really just a different set of books being averaged.

Fixed: `line_utils.get_opening_line_real_book()` — same shape as `backtest_harness.get_opening_line()`, but tries `REAL_BOOK_PREFERENCE = ["draftkings", "fanduel", "betmgm"]` and never falls back to consensus. `gambling_view.py` now uses this instead of `backtest_harness.get_opening_line()`. Deliberately **not** a change to `backtest_harness.get_opening_line()` itself (that function's consensus-first behavior is load-bearing for the already-reported backtest numbers) or to `line_utils.get_latest_line()`'s default (still consensus-first, correct for `card_generator.py`/`pool_view.py`, which want the single best available number, not a same-book match) — consensus stays available where it's the right input, it just can't win the gambling view's same-book comparison anymore.

### Bug 3: Caesars configured but never present

Confirmed twice now (§18's live check, and this week's real full pull) — `caesars` never appears in any game's book listing despite being in `BOOKMAKERS`. Dropped it: `BOOKMAKERS = "draftkings,fanduel,betmgm"`, matching `REAL_BOOK_PREFERENCE` exactly. The config now states what's actually available instead of implying four-book coverage that doesn't exist.

### Tests

31 new tests: 6 in `tests/test_fetch_odds.py` (`filter_by_week` — inside range, months out, before range, exact boundaries, missing `commence_time`, mixed slate), 4 in `tests/test_line_utils.py` (`get_opening_line_real_book` — ignores consensus, preference order, falls back within real books, `None` when only consensus/historical books exist), and the existing `tests/test_gambling_view.py` suite rewritten around real book names with 3 new cases (prefers a real book over consensus, preference order, skip when only consensus/historical books exist). 217 tests pass across the whole suite.

### Note: 2026 preseason SP+ not yet published (checked 2026-08-04)

Live call, `GET /ratings/sp?year=2026` — `200`, empty list (0 entries). Not a candidate week 1-3 input right now; §6's fallback (prior-season final EPA) stands as-is. If SP+ appears before Week 1, it becomes a candidate replacement/supplement for the week 1-3 fallback (option (b) in §6's original list, "preseason / returning-production estimate if available") — worth rechecking closer to kickoff, not assumed to still be empty.

## 25. Suppressing week 1's nonsense tail edges (2026-08-04)

Re-running the real card after §23's fallback landed showed the shape of the problem plainly: of 49 lined week 1 games, several carried edges past 25-30+ points (Indiana @ North Texas 33.8, Texas @ Texas State 29.7, Oklahoma @ UTEP 29.1...) — the prior-season-fallback input stacked under the model's already-worst-performing edge bucket (§19-20: edge>=10 is the demonstrably worst slice, 50.7% ATS, below 50% in 2 of 5 seasons on REAL in-season data). A 29-point "pick" here isn't a confident read, it's two unreliable things compounding.

### `_assign_confidence()`: a fourth state that isn't a confidence tier

`"no_pick_extrapolation"` fires when `uses_prior_season_data` AND `edge > 10` (the exact §19-20 bucket boundary, strict `>` per the instruction). Takes priority over `"low_confidence_prior_season_data"` for the same game — this isn't "extra-low confidence," it's a decision to stop presenting a number at all. Small-edge (≤10) prior-season picks are untouched, still capped at `"low_confidence_prior_season_data"` as before. `NO_PICK_EXTRAPOLATION_THRESHOLD = 10.0`, same value as the existing large-edge threshold, kept as a separate named constant since the two now govern genuinely different decisions (low-confidence vs. no-pick-at-all) even though the number happens to match.

New `flagged_no_pick_extrapolation` list mirrors the existing `flagged_*` pattern. `card_generator.py`'s data still carries the raw computed `side`/`edge`/`predicted_home_margin` for these games (nothing is deleted from the record) — only the PRESENTATION suppresses them, per "show them as no pick, not hide them."

### Dashboard: the row shows "No pick," not the number

`build_dashboard.py`'s Model Picks table special-cases `"no_pick_extrapolation"` rows: the matchup still shows (so you know which game), but Side/Edge/Confidence collapse into a single muted, italic message — "No pick — extrapolation beyond model's reliable range" — with the raw edge value only in a hover tooltip for anyone auditing, never presented as a number that means something. The existing prior-season banner gained a second sentence naming how many of its games go further to no-pick, so the distinction between "capped confidence" and "no pick at all" is visible without reading every row.

### A real correctness gap, found by re-running against real data, not assumed away

`card_generator.py` had already persisted 49 pending `picks` rows in an earlier run (§23), before this suppression rule existed — including the large-edge games that now classify as `no_pick_extrapolation`. Re-running the card with the new rule only stops NEW rows from being added for them; it doesn't retroactively fix rows already sitting in the table, which would otherwise get graded by `post_game_audit.py` on Monday as if they were real recommendations, silently contradicting "no pick." Fixed: `persist_picks_to_db()` now DELETEs any existing `status='pending'` row for a game that classifies as `no_pick_extrapolation` on this run (never touches `status='settled'` rows — a genuine past result is never retroactively erased), and returns `(rows_added, rows_retracted)` instead of a single count. This isn't just a one-time migration fix — an edge can cross the threshold between runs as the line moves, so the retraction has to be a standing part of every run, not a cleanup script.

Verified against the real week 1 data: re-running `card_generator.py` retracted exactly 27 stale pending rows (matching `flagged_no_pick_extrapolation`'s count precisely), leaving 22 pending picks, all `low_confidence_prior_season_data`. Rebuilt the dashboard: 27 "No pick" rows render correctly, the banner reads "49 picks this week use prior-season EPA... 27 of those go further."

### Tests

8 new tests: 6 in `tests/test_card_generator.py` (large edge suppressed to no-pick, exact boundary at edge==10 stays low-confidence not suppressed since the threshold is strict `>`, a non-week-1 large edge is unaffected, no-pick games excluded from new persisted picks, a stale pending row from an earlier run gets retracted, a settled result is never retracted), and 2 in `tests/test_build_dashboard.py` (no-pick rows hide side/edge and show the message, no no-pick markup at all when nothing is flagged). 225 tests pass across the whole suite.

## 26. External review, disposition (2026-08-04)

An outside review of the system produced a list of proposed changes, ranging from operational hardening to a modeling roadmap. Each item was evaluated independently rather than accepted or rejected as a package. **Accepted: items 1-6 below**, all implemented and tested this session. **Declined**, with reasoning: the modeling roadmap, a Postgres/Parquet migration, a package restructure, byte-for-byte card reproducibility, and a 12-code failure taxonomy — see "Declined" below. One item (a pool-ranking gap) was accepted in substance but implemented this project's own way rather than as proposed.

### Accepted and implemented

**1. Raw API response archival.** New `raw_payloads` table (`db.py`): every CFBD and Odds API request now archives its raw response body (gzip-compressed, sha256-checksummed) before parsing, tagged with `provider`, `endpoint`, redacted `request_params`, `http_status`, `parser_version`, and `rows_accepted`/`rows_rejected` (filled in after parsing succeeds). Wired into all 5 of `fetch_stats.py`'s CFBD calls, `fetch_odds.py`'s Odds API call, and — beyond the two files named in the request, since "every API request" is the literal scope — `post_game_audit.py`'s own direct `/games` call for final scores. Purpose: when the next parser bug surfaces (every historical ingestion path in this project has had one — §24's three bugs, found only by inspecting real data after the fact), the stored response can be replayed through a fixed parser instead of re-spending API calls (the Odds API's free tier is capped at 500/month) and guessing which rows a bad parse polluted.

Secret redaction (`db._redact_params`) is a property of `archive_raw_payload()` itself, not something every call site has to remember: any params key matching `key`/`token`/`secret`/`password`/`authorization` (case-insensitive) is replaced with `<redacted>` before storage. Verified live against the real Odds API call, where `apiKey` genuinely lives in query params (CFBD's key lives in a header, so there's nothing to redact there, but the mechanism doesn't need to know that case by case).

**Weekly `cfb.db` growth estimate**, from real, live-measured gzip byte sizes (not the artificially-empty 2026 preseason SP+/EPA/records — those were measured against the real, populated 2025 season instead, since using today's empty preseason numbers would understate the honest cost):

| Endpoint | gzip size | Called by |
|---|---|---|
| `/calendar` | 396 B | every `get_current_week()`/`get_week_date_range()` call |
| `/games` (weekly slate, ~99 games) | 5,665 B | `fetch_stats.py`, `post_game_audit.py` |
| `/ratings/sp` (full season, 137 teams) | 4,226 B | `fetch_stats.py` |
| `/stats/season/advanced` (full season, 136 teams) | 85,128 B | `fetch_stats.py` |
| `/records` (668 rows) | 25,129 B | `fetch_stats.py` |
| Odds API `/odds` (126 games) | 9,491 B | `fetch_odds.py` |

Per-run totals: **Tuesday** (`weekly_report.yml`: `fetch_stats.py`'s 5 calls + `fetch_odds.py`'s 3 calls) ≈ 130.8 KB; **Thursday** and **Saturday** (`midweek_line_pull.yml`: `fetch_odds.py`'s 3 calls each) ≈ 10.3 KB each; **Monday** (`post_game_audit.py`'s 2 calls) ≈ 6.1 KB. **Weekly total ≈ 157 KB**, plus roughly 4 KB of per-row overhead (checksums, params, timestamps) across the week's ~16 archived calls — call it **~160 KB/week**. Over a 15-week regular season, that's **~2.4 MB added to `cfb.db`** — a small, cheap addition relative to the DB's existing size, dominated almost entirely by `/stats/season/advanced`'s 85 KB (the full-season EPA/success-rate/havoc-rate table, refetched in full every Tuesday).

**2. Immutable locked contest lines.** New `contest_entries` table: the source of truth for pool lines, `UNIQUE(contest, season, week, game_id)`, inserted once via `pool_view.ingest_contest_csv()` (`INSERT OR IGNORE` — re-ingesting the same CSV is idempotent, never a silent overwrite). The weekly CSV (`data/pool_picks/week_{week}_{season}.csv`) stays the entry mechanism, but it now ingests INTO this table rather than being read directly; `build_pool_view()` reads FROM `contest_entries` via `load_pool_entries_from_db()`, both in `pool_view.main()` and `build_dashboard.py`. Raw team names are stored exactly as typed; normalized names resolve via `fetch_odds.resolve_school_name()` (the same resolution the live odds feed already uses), including `picked_side`.

The only sanctioned way to change an already-locked row is `pool_view.correct_contest_entry(conn, entry_id, reason, new_locked_home_spread=None, new_picked_side=None)`: it writes the ORIGINAL `locked_home_spread`/`picked_side` to a new `contest_entry_corrections` ledger row BEFORE updating `contest_entries` in place, and requires a non-empty `reason` and at least one actual new value. `tests/test_pool_view.py::test_correct_contest_entry_preserves_original_values` is the explicitly required proof: it asserts the correction ledger row carries the pre-correction values, not the post-correction ones. Re-ingesting a CSV for an already-locked `(contest, season, week, game_id)` is verified live to refuse the new value outright, not overwrite: `test_reingesting_a_changed_csv_does_not_alter_the_locked_spread` proves the row's spread/side/`corrected_at` are untouched even when the CSV now disagrees with them. `ingest_contest_csv()` returns `{"inserted": N, "skipped": [...]}` rather than a bare count (follow-up, accepted 2026-08-05) — `pool_view.main()` prints the skipped games by name ("N row(s) already locked, not modified — use correct_contest_entry() to change a locked line: ..."), so a re-run after fixing a CSV typo makes it obvious the fix didn't silently apply, rather than reporting an unremarkable `inserted=0`.

**3. Test gate.** All three workflows (`weekly_report.yml`, `midweek_line_pull.yml`, `post_game_audit.yml`) now run `python -m pytest -q` (step id `tests`) immediately after `pip install -r requirements.txt` — before any fetch/generate/commit step. Every step that touches `data/cfb.db` explicitly checks `steps.tests.outcome == 'success'` in its own `if:` condition, including steps that also carry `if: always()` for their own, separate resilience reasons (so a test failure can't be masked by that `always()`). `requirements.txt` already listed `pytest`; the workflows previously only ran `pip install requests`, so pytest was never actually available in CI before this.

**4. Concurrency.** All three workflows share one `concurrency: { group: cfb-betting-system-db, cancel-in-progress: false }` block — identical group name across all three files, so they serialize against EACH OTHER (not just against themselves), queuing a second trigger instead of running two mutations of the same committed DB file at once, which is what caused the push races this closes.

**5. SQLite hardening (git-as-DB kept, Postgres declined — see below).** `db.integrity_check()` runs `PRAGMA integrity_check` and hard-fails (`sys.exit(1)`, no `|| true`) if the result isn't exactly `['ok']`; wired into every workflow as its own step (id `integrity`), positioned after the generate/build steps and before the commit step, which additionally requires `steps.integrity.outcome == 'success'`. A pre-mutation backup of `data/cfb.db` uploads as a workflow artifact (`actions/upload-artifact@v4`, 14-day retention) immediately after checkout, before any fetch step can touch the file. The commit step does a bounded `git pull --rebase origin main` / `git push` retry loop (5 attempts) instead of a bare push.

**6. Pool ranking helper.** `pool_view.rank_pool_picks(pool_view, card=None)`: ranks the pool's own locked picks (not model recommendations) by drift confirmation — `signed_drift_vs_pick` from `build_pool_view()`, i.e. has the market moved toward this pick since it was locked — as the PRIMARY sort key, with model edge from `card_generator.build_card()` as a TIEBREAKER ONLY when drift ties. A pool pick whose matching card game is flagged `low_confidence_large_edge`, `low_confidence_prior_season_data`, or `no_pick_extrapolation` is excluded entirely, not just denied its tiebreaker — those are exactly the model's least-reliable slices (§19-20/§25). A pool pick with no matching card game at all stays eligible, ranked on drift alone. Returns up to 5 entries. Surfaced in `build_dashboard.py` as a new "Ranked Pool Picks" panel, right under Pool Drift.

### The one accepted-but-not-as-proposed item

The review's pool-ranking suggestion was accepted in substance — surfacing which locked pool picks are strongest is a legitimate gap — but implemented this project's own way rather than as proposed: drift confirmation (an observed market signal) as the primary ranking input, with the EPA-only model's edge admitted only as a tiebreaker behind it, never as a co-equal or primary signal. This follows directly from §19-20's finding that the model has no demonstrated standalone edge over the market.

### Declined

**GBM/ensemble/state-space modeling roadmap, paired with a softened acceptance bar.** The review proposed both more model flexibility (gradient-boosted trees, ensembling, state-space formulations) AND a lower bar for accepting a candidate feature/model, at the same time. On 5 seasons of data (~3.5k graded games), more tunable knobs plus a lower acceptance bar is a textbook overfitting setup — it would make it easier to publish a result that looks like an edge and is actually noise fit to the exact backtest window, which is the one failure mode §6/§14/§19-20's entire testing discipline exists to prevent. Declined as a package. Two narrower pieces of it are kept as candidates for FUTURE modeling work, contingent on clearing the SAME pre-registered acceptance bar as every other feature tested so far, not a relaxed one:
- A market-residual target formulation (predicting the deviation from the closing line rather than the raw margin) — plausible in principle, untested here.
- A lockbox holdout (a slice of games never touched during any iteration of model development, reserved for a single final check) — good practice in general, but not a substitute for the pre-registered bar itself, and not implemented this session.

**Postgres/Parquet migration.** Declined — git-as-DB (`cfb.db` committed directly) stays. Item 5's SQLite hardening (integrity check, pre-mutation backup artifact, rebase-retry push) addresses the actual failure modes a migration would have solved (corruption risk, push races, no rollback point) without taking on a hosted database, a second piece of infrastructure to maintain, or a rewrite of every script's `db.get_connection()` call. This project's budget and owner-context (personal decision-support tool, ~$10-30/month, single maintainer) don't support the added operational surface.

**Package restructure.** Declined — no functional problem identified that a restructure would fix; the flat `data/`/`models/` layout with `sys.path.insert` has worked without incident across 25+ implementation phases.

**Byte-for-byte card reproducibility.** Declined — `card_generator.py`'s output already depends on the live betting line at generation time by design (that's the whole point of comparing against a "consensus" or "current" line); byte-for-byte reproducibility would require freezing that input too, which conflicts with the tool's actual purpose (a live decision-support read, not a deterministic report generator).

**12-code failure taxonomy.** Declined — the existing `confidence` taxonomy (`standard` / `low_confidence_large_edge` / `low_confidence_prior_season_data` / `no_pick_extrapolation`, §25) already covers every distinction that's mattered in practice across three real ingestion bugs found by inspecting live data (§24). Twelve codes for failure modes not yet observed is speculative categorization ahead of a demonstrated need — this project's engineering rules explicitly discourage building for hypothetical future requirements.

### Tests

27 new tests: 12 in `tests/test_pool_view.py` (contest_entries insert/idempotency/name-normalization, `load_pool_entries_from_db`, the required correction-preserves-original-values proof, correction validation, `rank_pool_picks` drift-primary/edge-tiebreak/low-confidence-exclusion/no-card-match/cap-at-5), 2 in `tests/test_build_dashboard.py` (ranked-picks empty state, rendered row), 6 in `tests/test_db_schema.py` (new tables exist, `integrity_check()` on a healthy DB, `archive_raw_payload` round-trip + checksum, `update_raw_payload_counts`, secret redaction, `contest_entries` UNIQUE constraint), and 7 in `tests/test_workflows.py` (shared concurrency group across all three workflow files, test gate precedes every mutation step, mutation steps gated on test+integrity outcome, integrity check precedes commit, backup artifact precedes every mutation step, bounded rebase-retry present, `requirements.txt`-based install). 252 tests pass across the whole suite.

## 27. NFL scope, Phase 1: data ingestion (2026-08-24)

New architecture decision: **two separate models, not one shared one.** College and NFL get separate stats tables (`nfl_` prefix) and separate future backtest/model code, but share plumbing that's genuinely sport-agnostic (drift views, the post-game audit, the dashboard). This section is data ingestion only — backfilling schedules, historical lines, and point-in-time stats. The backtest harness itself is explicitly next session's work (§ near the end of this entry), not started here.

### Feasibility gate, checked before writing anything

An NFL backtest needs genuine opening-line coverage the way the college side did (§14: 2020 was a total loss there, zero opening lines archived at all). Checked three things live before committing to build:

1. **nflverse/nfldata's `games.csv`** has a `spread_line` column with 100% coverage 1999-2025 — but nflverse's own data dictionary doesn't say whether it's opening or closing. Empirically resolved (not guessed): cross-referenced it against nflverse's own labeled 2021 openers (`initial_lines.csv`, the only season that file covers) for real games -- every one differed from `spread_line` by a realistic in-week movement amount. `spread_line` is a closing line.
2. **sportsbookreviewsonline.com's NFL archive** genuinely has real, independently-verifiable opening lines — confirmed by cross-checking its `Open` column against the same 2021 nflverse openers (both track the same real market, from different vendors, expected small book-to-book differences, never matching the close instead). Discontinued January 16, 2023 (confirmed from the site's own text, via a Wayback snapshot), last season 2022-23.
3. **nflverse's play-by-play** is raw, not a vendor rating — confirmed `epa`/`success` are 100% populated even in the earliest (1999) season file. This is NOT the SP+ problem (§13: CFBD's SP+ has zero historical granularity, nothing to backfill). Any cumulative-through-week-N cut is an aggregation this project computes itself from raw plays.

Verdict: feasible, with one real constraint (below).

### What was built

- **`data/nfl_teams.py`** — nflverse's 35 real team codes (32 current + 3 retired: STL/SD/OAK for the Rams/Chargers/Raiders relocations during this window) and two name-resolution tables: SBR's archive (season-aware for the 3 relocated franchises; the archive itself spells team names two different ways across its own history — "Kansas City" in one era's files, "KansasCity" in another — resolved by normalizing spaces/periods out of both sides before matching, not by listing every spelling twice) and the Odds API's standard "City Nickname" convention (unverified for NFL specifically — see the flag below).
- **`db.py`** — `nfl_games` (TEXT primary key; nflverse's own string ids like `2024_01_ARI_BUF` can't share `games`' INTEGER primary key, which is CFBD's numeric id space — this alone would force a separate table even without the two-model decision) and `nfl_team_stats` (mirrors `team_game_stats`' point-in-time shape). `betting_lines` gets a `league` column (`'cfb'` default, migrated onto the real production table) instead of a separate table — the row shape is genuinely sport-agnostic and this is where "shared plumbing" actually applies. `test_no_mixed_league_rows` plus a second test proving `games`/`nfl_games` can't cross-resolve even by accident (different id types, not just different tables).
- **`data/backfill_nfl_games.py`** — nflverse's `games.csv`, one small public file (no auth, no rate limit), populates `nfl_games` and writes closing-line rows for completed games only (a not-yet-played game's `spread_line` is just the current number, not a genuine close). **A real sign bug found and fixed here**: nflverse's own convention is positive=home-favored, the opposite of this project's `home_spread` convention (negative=home-favored) used everywhere else. Caught by the exact opener/closer verification requested — the real Dallas @ Tampa Bay 2021 game showed `+10.0` from this path and `-10.0` from the SBR path for the same real closing number before the fix.
- **`data/backfill_nfl_historical_lines.py`** — ingests the 15 committed archive files. The real parsing problem, found by testing against actual data instead of assuming a format: each game is two rows (one per team), and which row's `Open`/`Close` cell holds the spread vs. the total is **not** fixed per row — it can flip between Open and Close within the same game, because it's really tracking which team is favored, and the favorite itself can flip mid-week. A per-row model failed on ~8% of real games; the corrected per-cell model (classify Open and Close independently, exactly one of the two rows must be spread-shaped and the other total-shaped) resolves 4,018 of 4,025 real games (99.83%). The 7 that don't are reported by name and reason, not guessed. A second real bug caught during this build: the two classification thresholds were set to overlap instead of leaving a genuine gap, which (due to if/elif order) silently made one of them dead code — fixed to a real gap, re-validated against all 4,025 games, cost exactly one previously-resolved game.
- **`data/backfill_nfl_pbp_stats.py`** — nflverse's play-by-play (`nflverse-data` GitHub Releases, `.csv.gz`, stdlib `gzip`+`csv`, no new dependency), aggregated locally into cumulative-through-week-N EPA/success rate per team, same lookahead discipline as `get_team_stats_as_of()`. Verified against Detroit's real 2024 season: offense EPA/play climbs from +0.106 (week 1) to +0.180 (week 17), defense improves through midseason then fades late, and weeks 4/5 are identical — their real bye week, correctly carried forward rather than silently skipped.
- **`data/fetch_nfl_odds.py`** — live NFL odds via the existing Odds API key (`americanfootball_nfl`), written into `betting_lines` with `league='nfl'`. Built and unit-tested; **not live-verified** — see the flag below.
- **`openpyxl`** added to `requirements.txt` — the committed archive is real `.xlsx`, not CSV; a stdlib-only path means hand-writing an OOXML zip+XML reader (shared-strings table, cell-ref parsing, type coercion), a well-known undertaking this small, stable, pure-Python library already solves. Read-only usage here, no write-back.

### Recorded, not fixed (per instruction)

**1. The NFL backtest window is 2007-2021 (15 seasons), not 2007-2022.** sportsbookreviewsonline.com's own final season (2022-23) was never crawled by the Wayback Machine — confirmed via its CDX API returning zero snapshots for that specific file, while every other season's file and the index page itself were captured. The index page linking to the 2022-23 file was crawled; the file wasn't. This is permanent and unrecoverable — the source site is dead (discontinued Jan 16, 2023), so no later crawl will ever happen. 15 seasons still clears the "5+ seasons of verified real openers" bar from a wide margin.

**2. `fetch_nfl_odds.py` is unverified against a live response and must be gated before NFL data is trusted.** `api.the-odds-api.com` was unreachable from the build environment (TLS connection reset) while CFBD worked fine from the same machine moments apart — the same network-level block already documented for the CFB side (§11), not something fixable from inside the build. The script's team-name mapping (`nfl_teams.ODDS_API_NFL_TEAM_TO_CODE`) is built on the Odds API's standard "City Nickname" convention, confirmed correct for every other sport this project integrates, but not confirmed for NFL specifically. This matters more than it might otherwise: team-name resolution has already produced two real, live-data-only-discovered bugs on the CFB side (§11's mascot-suffix mismatch, §24's consensus-masking bug) — assumed-correct name mapping has a real track record of being wrong in exactly this system. **Required before any NFL live-odds data is trusted**: run `fetch_nfl_odds.py` for real once network access allows it, and check the actual response's team-name strings against the mapping before relying on a single row it writes.

### Next session: the NFL backtest harness

Same standard as the college side, not a looser one: walk-forward (train on seasons < Y, test season Y), opening-line input only (never substitute a later line), point-in-time stats enforced structurally (a sealed feature package, no database handle inside the prediction function — the three guarantees from §14, unchanged). Adversarial tests (planting a leak, confirming the harness refuses it) before any baseline model runs, per the same discipline §14 used.

**Reuse `backtest_harness.py`'s machinery where the shape is genuinely the same, rather than forking a parallel copy that can drift out of sync.** `fit_linear`/`fit_multilinear`, `grade_ats`, `unit_pl`, `calculate_clv`, and `mcnemar_test` are pure math with no CFB-specific assumption baked in — these should take an NFL feature package and work unmodified. What's genuinely sport-specific and needs an NFL-side counterpart: `get_team_stats_as_of()` (reads `team_game_stats`; NFL needs the same function shape reading `nfl_team_stats`), `get_opening_line()`/`get_closing_line()` (reads `betting_lines` unscoped by league right now — needs a `league='nfl'` filter added, a decision for next session on whether that's a parameter on the existing functions or separate ones), and `list_games()`/`get_pregame_stats()` (reads `games`; NFL needs `nfl_games`). Decide explicitly next session whether the shared functions take a `league` parameter or whether NFL gets its own thin wrapper module calling into the same core math — don't default to copy-pasting the whole file.

## 28. Week 1 close-out: alias gap, pool-ranking gap, straggler-week gap (2026-09-03 to 2026-09-08)

Three real bugs found and fixed while running the system against real Week 1 2026 data end-to-end (a SplashSports pool slate ingestion, a live dashboard screenshot, and the season's first post-game audit) — none guessed, all confirmed against real data or real production code before fixing.

**1. Missing team-name alias: "Louisiana-Monroe" → "UL Monroe".** Ingesting the user's real 43-game Week 1 pool slate, 1 of 43 games failed to resolve against `games` — CFBD's real name is "UL Monroe," not the pool sheet's "Louisiana-Monroe." Same alias-gap class as the existing App State/UMass/Southern Miss entries in `fetch_odds.KNOWN_TEAM_ALIASES` (§11) — added `Louisiana-Monroe`/`Louisiana Monroe`/`UL-Monroe` → `UL Monroe`, regression-tested.

**2. `card_generator.py`'s presentation-only suppression was being mis-copied into ad hoc reports as if it meant "the model has no pick here."** Per §25, `no_pick_extrapolation` only suppresses the PRESENTED number — `side`/`edge` are always computed and retained. A first pass at the pool slate's model-read CSV left `model_side`/`model_edge` blank for those 26 games, incorrectly implying the model produced no opinion. Corrected to show every game's actual pick, labeled `recommended_low_confidence` / `not_recommended_extrapolation` instead of omitted.

**3. `pool_view.rank_pool_picks()` excluded `low_confidence_prior_season_data` outright — the same flag every Week 1 game carries by construction — so the Ranked Pool Picks dashboard board could never show anything for the entirety of Week 1, every season.** This was inconsistent with #2's own fix and with how the Model Picks board already treats the same flag (a real, displayed pick, not a suppression state). `POOL_RANKING_LOW_CONFIDENCE_FLAGS` renamed to `POOL_RANKING_EXCLUDED_FLAGS`, now only the two genuine no-signal states (`low_confidence_large_edge`, `no_pick_extrapolation`). Verified against real data: the Auburn/Baylor pool entry (edge 0.73) now surfaces on the live dashboard, badged "low conf.," where it was previously excluded.

**4. `post_game_audit.py`'s `main()` trusted `get_current_week()` alone to decide what to grade — a real gap for any week whose last kickoff lands after the Monday 11:00 UTC audit cron.** Confirmed live: Week 1's Florida State @ SMU game kicked off Monday 23:30 UTC, well after that week's audit had already run (16:18 UTC, itself a few hours late per the cron-is-best-effort finding in §22). By the time the audit could run again, `get_current_week()` had already rolled over to Week 2, and a "grade whatever week is current" run would have looked for Week 2 picks (none existed yet) and silently never come back for the Week 1 straggler — it would have sat `pending` forever without manual intervention. Fixed: new `find_weeks_with_pending_picks(conn, season)` returns every week with an outstanding pending pick; `main()` unions that with the current week and grades each, rather than grading only the current week. Verified live: this caught and correctly graded the dangling FSU/SMU pick (Florida State favored by 1.5, SMU won outright 27-24 — a loss, CLV -1.3) that a plain current-week-only run would have missed entirely.

**5. `card_generator.persist_picks_to_db()` never persisted a `picks` row at all for `no_pick_extrapolation` games — meaning their real-world outcome was tracked nowhere, ever, contradicting the explicit design goal that the model picks every game (so it can be checked over time), only the PRESENTATION calls a suppressed game "not recommended."** Confirmed live: only 21 of 49 real Week 1 2026 lined games had a trackable `picks` row before this fix. Fixed: every game now gets a persisted row; `qualifies` (an INTEGER column inherited from the old pre-EPA-only weighted model, previously always hardcoded 0 and otherwise unused) now marks a genuine recommendation (1) vs. a suppressed no-pick (0). `post_game_audit.py` grades every row regardless of `qualifies`; `build_season_ledger()` filters to `qualifies = 1` so the headline ATS/ROI record is exactly what it always was. A `persist_picks_to_db()` re-run now UPDATEs an existing PENDING row in place if its numbers or qualifies changed (generalizing the old "retract on becoming no_pick_extrapolation" special case to every game), rather than ever deleting a row — a settled row is still never touched. One-time data correction for the 21 pre-existing rows (all real recommendations under the old code, since a no_pick_extrapolation game never had a row before this fix) via a new, permanently-idempotent `db._backfill_qualifies_column()`, keyed structurally (a `qualifies=0` row with no `"no_pick_extrapolation"` in `confidence_signals` must predate this fix) rather than a point-in-time cutoff, so it's safe to leave running on every `init_db()` call rather than a one-shot script. Verified live: backfilling Week 1 added 28 more graded rows (27 no-picks + 1 previously-missed qualifying game); the qualifying Ledger stayed at its correct 22-pick record (8-14-0, -30.6% ROI) while the newly-tracked no-pick bucket went 13-14 on its first tracked week — a first real data point for whether the suppression rule holds up going forward, not a conclusion from n=27.

All five fixed and tested (regression tests added in `test_fetch_odds.py`, `test_pool_view.py`, `test_build_dashboard.py`, `test_post_game_audit.py`, `test_card_generator.py`, `test_db_schema.py`); full suite green (347 tests) before commit.

## 29. Week 2 card came back empty: point-in-time stats had no live-automation caller at all (2026-09-09)

Ingesting the user's real Week 2 2026 SplashSports slate (49 games, plain CSV this time, not xlsx) and running the card against it surfaced a severe gap: `card_generator.build_card(conn, 2026, 2)` returned **0 of 49 games lined — 100% `missing_pregame_stats`**.

**Root cause, confirmed live, not guessed:** `backtest_harness.get_team_stats_as_of()` strictly requires `source = 'cfbd_point_in_time'` rows in `team_game_stats`. Those rows come from `data/backfill_point_in_time_stats.py`, which calls CFBD's `/stats/season/advanced?endWeek=N` directly — but that script had **no caller anywhere in the live weekly automation** (`weekly_report.yml`, `midweek_line_pull.yml`, `post_game_audit.yml` all confirmed via grep — none reference it). It was built and has only ever been run as a manual, one-time historical backfill (2019 through last season, per its own default `--end-year`). Week 1 never hit this because week 1 always uses `get_prior_season_final_stats()` (season-1 data, which the historical backfill DID cover) — Week 2 was the first week that actually needed a real in-season point-in-time snapshot, and none existed for 2026 at all. Without a fix, **every future week of the season would have silently returned an empty card** the same way.

**Immediate unblock**: ran `python data/backfill_point_in_time_stats.py --start-year 2026 --end-year 2026 --start-week 1 --end-week 1` manually — 138 teams' Week 1 cumulative stats fetched. Card re-run: 47 of 49 lined (the other 2 have no live betting line yet — `no_line`, unrelated), all real in-season predictions, zero prior-season-fallback games, confidence split 15 `standard` / 32 `low_confidence_large_edge`, none `no_pick_extrapolation` (that flag only ever fires on prior-season-fallback input, which Week 2 correctly has none of).

**Permanent fix**: new `post_game_audit.refresh_point_in_time_stats_if_week_complete(conn, season, week)`, called from `main()`'s per-week loop right after grading each week. Gated on **zero pending live picks remaining for that week** before calling `backfill_week()` — calling it while a game is still unplayed would lock in an incomplete "through week N" snapshot, since `backfill_week()` is idempotent-by-design (skips an already-ingested week even if it was written incomplete, short of `--force`) and never re-checked automatically afterward. This ties the point-in-time refresh to the same "a week has genuinely, fully finished" moment the audit itself already has to determine (reusing §28 item 4's straggler-week machinery), so a future week's stats get fetched automatically the same run that finishes grading it — no more manual intervention required.

**Known residual limitation, recorded not fixed**: the "zero pending picks" gate is a good proxy for "the week is done," not a mathematical guarantee — a week with games CFBD itself hasn't finalized yet, but that also happen not to have a lined `picks` row (e.g. `no_line`/`missing_pregame_stats` skips), wouldn't block the gate. Low risk in practice (the vast majority of a week's real games do get a `picks` row), but worth knowing if a future week's point-in-time snapshot looks off — the fix is `--force` re-running that one week, not distrusting the mechanism generally.

Regression tests added in `test_post_game_audit.py` (gate blocks on a pending pick; runs once fully graded; runs even for a week with zero picks ever recorded, which is not the same as "incomplete"). Full suite green (350 tests).

## 30. Watchdog: self-healing for late crons and silently-failed Pages deploys (2026-10-06)

**What broke, observed live, not hypothetical.** The Monday Post-Game Audit's GitHub cron (target 11:00 UTC) has drifted later every week since early September: +0.8h in August, +5.3h on Sep 7, +8.5h on Oct 5. Separately, the auto-generated GitHub Pages deployment for the Oct 5 commit failed (`deploy` cancelled), and nothing re-triggered it, so the public site stayed on Oct 3's build while the repo was current. From the outside, "Monday audit didn't happen." It had: the audit graded all 55 pending Week 5 picks and committed correctly.

**Fix: `models/watchdog.py` + `.github/workflows/watchdog.yml`.** Runs every 3 hours and does two read-then-act checks:
1. **Audit cadence.** If no successful Post-Game Audit has run since the most recent Monday 11:00 UTC slot, and 10 hours have passed since that slot (margin over the worst observed 8.5h drift), it dispatches the audit via `workflow_dispatch`. It never dispatches while a run is already queued or in progress.
2. **Pages.** If the most recent `pages-build-deployment` run failed or was cancelled, it re-runs that run. An older failure is ignored once a newer success exists; an in-progress deploy is left alone.

**Why this is safe to run redundantly.** The audit is idempotent: it grades only pending picks and skips weeks whose point-in-time stats are already ingested. A manual dispatch racing a late cron produces a no-op second run, not double-grading.

**Why not just move the cron earlier.** The drift is GitHub's scheduler being late, not our schedule being wrong. Changing the target time would only move the failure, so the watchdog is the actual fix. Adding a second, later cron was considered and rejected: it adds a second run that still depends on the same scheduler.

**Decision logic is pure and tested** (`tests/test_watchdog.py`, 14 tests covering slot computation, grace window, already-succeeded, already-active, and the Pages rerun rules). The workflow needs `actions: write`; it uses only the built-in `GITHUB_TOKEN`, no new secret. Without a token, `python models/watchdog.py` runs as a read-only dry run against the public API.

**Revised 2026-10-14 after eight days of live data.** Two measurements changed the tuning:
- The watchdog's own cron does not fire every 3h. Over Oct 6-14, 26 runs landed at a **median gap of 7.5h (max 10.5h)** against the 3h schedule: it rides the same scheduler it is watching. The audit cron kept drifting too (+9.1h on Oct 12, up from +8.5h).
- With a 10h grace and ~7.5h polling, a genuinely dropped audit could sit ~17h+ before rescue. So grace is now **5h** (`AUDIT_GRACE_HOURS`), and the workflow has a **second staggered cron** (`47 1,4,7,...`) so at least one poll is more likely to land. Erring early is cheap (a preempting dispatch is a no-op second run because the audit is idempotent); erring late is a stale dashboard.
- Expect the watchdog to *preempt* the cron most weeks now. That is intended; the late cron then runs as a harmless no-op.
- **Not solved:** both the audit and the watchdog ride GitHub's scheduler, so this narrows the window rather than removing the dependency. A true fix is an external trigger calling `workflow_dispatch`, which needs a stored token.

**Closed 2026-10-14: the point-in-time refresh now logs.** `refresh_point_in_time_stats_if_week_complete()` writes an `ingestion_runs` row (`source='cfbd_point_in_time'`, the name the manual CLI already used) when it actually fetches: `ok` -> success, `empty`/`failed` -> error. `skipped` (already ingested, the steady state) is deliberately not logged. Weeks 1-7 were already populated; only the visibility was missing.

**Observed, recorded not fixed (same review).** NFL tables are empty in the committed DB (`nfl_games`, `nfl_team_stats`, NFL `betting_lines` all 0 rows, including at older commits): Phase 1 shipped code and source files, but the backfills were never loaded into the production DB, and live NFL odds are unscheduled and still unverified (§27). The pool feature remains dormant (3 demo rows, no slate ingested since Week 2) and totals are unbuilt (`MARKETS = "spreads"`). Both await a direction decision.

## 31. NFL parked; pool workflow resumed with Week 7 (2026-10-14)

**NFL: parked by decision, not abandoned.** Verified before parking that nothing NFL is on the scheduled or runtime path: no workflow references it, and the only NFL footprint in runtime modules is `db.py`'s schema (`nfl_games`, `nfl_team_stats`, and the `betting_lines.league` column, all empty or defaulted to `'cfb'`). So there is no code to remove and nothing to keep from breaking.

What is left in place, deliberately: `data/nfl_*.py` ingestion scripts, the 15 committed SBR archive files (`data/nfl_historical_odds/`, ~700 KB), and §27's design. Not deleted, since deleting is harder to undo than leaving inert files.

**State to know if NFL is resumed** (so it isn't rediscovered the hard way): (1) the production DB holds **0 NFL rows** — the Phase 1 backfills were verified in scratch but never loaded into the committed `cfb.db`; (2) `fetch_nfl_odds.py` is still unverified against a live Odds API response (§27's required gate); (3) the backtest harness was never built. Resuming means running the backfills, passing that live gate, then the harness, in that order.

**Pool workflow resumed: Week 7 slate (59 games, xlsx, spreads + totals, no picks).**
- 3 of 59 games initially failed to resolve: the sheet used **FIU / FAU / ULM**. Same alias-gap class as §28 item 1; added to `KNOWN_TEAM_ALIASES`, regression-tested. 59/59 resolve after.
- The card lined 57/59; 2 have no live line yet (Nevada @ North Dakota State, Ohio @ Sacramento State). Confidence split 45 `standard` / 9 `low_confidence_large_edge` (the latter reported but not recommended, same rule as always).
- Games already kicked off at ingest time (Tue Oct 13) are flagged `recommended_but_already_started` in the model-read CSV and excluded from the top 5, since a recommendation after kickoff isn't one.
- Not ingested into `contest_entries`: the file carries no picks (its name says so), and `picked_side` is NOT NULL. Totals are present in the sheet and stored in the CSV (`pool_total`) but still not a modeled/first-class market (`MARKETS = "spreads"`).
- The 3 Week 1 demo rows in `contest_entries` are still there; unchanged.

## 32. Totals into the market read; two lanes (frozen pool vs. live learning); the in-play contamination bug (2026-10-14)

Step 1 of the totals plan (market read only; no totals model yet), plus a data-integrity bug found while building it that mattered more than the feature.

### The two lanes, stated explicitly

The pool and the learning record have *opposite* relationships to the market, and conflating them was the main design risk:

| | Pool lane | Learning lane |
|---|---|---|
| Table | `contest_entries` | `picks` |
| Numbers | **Frozen** at the pool's Tuesday-noon line lock; immutable (audited `correct_contest_entry()` only) | **Follow the market** until kickoff, then freeze |
| Compared to | The live market (drift) | Graded against the line it followed; CLV measured from the first line it was made at |
| Why | The pool's printed number *is* the bet; picks are submitted after the freeze | A model read should reflect the best available pre-game number |

Pool mechanics recorded here (stated by the user 2026-10-14): lines freeze Tuesday noon; picks are submitted after the freeze; the top 5 are rank-weighted, 5 = highest confidence, 15 points/week total. The ranker therefore emits `suggested_points` (5 for the strongest board position down to 1). The capturable edge is the move from Tuesday noon to the pick time, which is why picking late matters.

### Found and fixed: in-play prices were being stored as `current` lines

Investigating "why does the learning record look stale" surfaced a worse problem. The Odds API's `/odds` endpoint returns games already in progress with live prices, and `persist_lines_to_db()` stored them as ordinary `current` rows. Stanford @ Wake Forest read -12.5 -> -13.5 -> **-33.5** (an in-game blowout line); Memphis @ Charlotte +20.5 -> **+49.5**.

Impact, measured on a copy of production before touching anything:
- 268 stored rows (68 games, 31 archived pulls) were in-play prices.
- 17% of graded picks had CLV computed against one. The headline **average CLV of +0.30 was an artifact**: corrected it is **+0.03** (mean |CLV| 1.71 -> 0.58, worst case 29.5 -> 5.7). The earlier note that CLV was "encouraging" should be disregarded; there is no evidence of beating the closing line.
- ATS record and ROI were **not** affected (they grade the stored pick line, not the latest line): 150-140-1, -1.3% before and after.
- The dashboard's "Market Movement" showed fake 20-30 point moves.

Fixes, belt and suspenders because each layer fails differently:
1. **Write side (primary):** skip any game whose Odds API `commence_time` is at or before the pull (`is_in_play`). Uses the feed's own kickoff, which is authoritative at pull time.
2. **Read side (backstop):** `line_utils.get_latest_line()` / `get_latest_total()` exclude `current` rows fetched at or after the game's `start_date`. Only `current` is filtered: backfilled `closing`/`opening` rows carry the backfill run's timestamp and are not in-play.
3. **Why both:** the read-side check depends on our CFBD `start_date`, refreshed only on Tuesdays. The Charlotte game's stored kickoff was 19:30 UTC; the Odds API reported 15:02. A schedule change after Tuesday defeats the read-side filter, not the write-side one.
4. **History repair:** `data/repair_in_play_lines.py` identifies in-play rows *exactly* from the archived raw payloads (each event's own `commence_time` vs. the pull time) and **relabels** them `current` -> `in_play`. Append-only history is preserved; nothing deleted; idempotent.
5. **CLV self-heal:** `post_game_audit.recompute_settled_clv()` runs every audit (CLV is a pure function of stored lines + the pick's first line), so a future correction of this kind needs no manual step. Only `clv` is ever modified, never result/status/P&L.

### Learning lane now follows the market

Previously only Tuesday's report re-ran the card, so by Saturday up to 65% of a week's tracked picks were stale (week 5: 36 of 55 differed from the latest line by >= 0.5 pt, mean 3.35 pt). Now:
- `midweek_line_pull.yml` re-runs `card_generator.py` after each pull (non-fatal step).
- `persist_picks_to_db()` UPDATEs pending picks only while `start_date` is in the future, and freezes them at kickoff.
- The pick's **first-seen line** is stored in `picks.line_movement` (`{"first_spread": ...}`, a column that was always NULL) and is the CLV baseline. Without this, a pick that follows the market would show CLV ~ 0 by construction. Pre-existing rows are backfilled on their first update from their frozen `consensus_spread`.

### Totals (market read only)

- `fetch_odds.MARKETS = "spreads,totals"` (2 credits/pull; ~26/month at 3 pulls/week against 500 free). Totals are parsed by a separate pure `parse_totals()` so a malformed totals block cannot break the spread path; a spread-only payload still persists (tested). Total-only books get a row with `home_spread` NULL, which every spread reader already excludes. `PARSER_VERSION` -> `fetch_odds.v2`.
- `gambling_view.build_totals_view()`: first-seen -> latest pre-kickoff total, same book. **"First seen", not "opener":** collection began 2026-10-14, so for games already in-week the baseline is the first snapshot we have. The view labels it so.
- `contest_entries` rebuilt (SQLite cannot drop NOT NULL / change UNIQUE in place): `market_type` ('spread'|'total'), nullable `locked_home_spread`, new `locked_total`, uniqueness now includes `market_type` so one game can carry a spread and a total entry. `contest_entry_corrections` rebuilt to match. Rows copied with ids preserved; rehearsed against a copy of production (3 rows intact, FK check clean, idempotent) and covered by a test that builds the *old* schema by hand.
- CSV: optional `market_type` and `locked_total` columns (old CSVs still load). A total row sets `picked_side` to `over`/`under`; malformed rows raise instead of guessing.
- Drift: total drift = live total - locked total (positive = toward Over). Grading uses the **frozen** `locked_total`, never a later line; exactly on the number is a push.
- Ranking: spread and total drift are put on one scale by dividing by each market's measured outcome noise (1,482 games 2021-2025: sigma 15.41 spread, 15.63 total), so a heavily-moved total can outrank a flat spread. A total entry never borrows its game's *spread* edge or card confidence flag.

### What this deliberately is not

No totals **model** and no totals-based recommendation yet. Totals appear only as market movement and as pool drift/grading. The model-edge side is Phase 2 and must clear a pre-registered walk-forward bar on 2022-2025 openers (~3,700 games) before it may rank anything. Known gaps for that phase: no pace/tempo feature (likely available in a CFBD call already made and discarded; unverified) and an empty `weather` table.

### Honest limits

- The totals feed is **unverified against a live Odds API response from this machine** (the host is blocked locally); the first real test is the next Actions pull. The parser is covered by fixtures, and the spread path is isolated from it.
- The market-move signal tested on 2021-2025 (betting the direction a line moved, graded against the stale opening number: 56-61% on moves >= 2 pts) is real, but pool lines are rarely stale: only 0-4 games/week differ from our market by >= 2 pts. It can fill a slot or two, not a top 5.
- Pulls happen Tue/Thu/Sat, so "follows the market" means three refreshes a week, not continuous.

## 33. Pace data (plays and drives); pace alone carries no information the market hasn't priced; CFBD's EPA is not a fixed vintage (2026-10-14)

### What was done

CFBD's `/stats/season/advanced` returns `plays` and `drives` for offense and defense in the same response that already supplied EPA/success/havoc. The weekly path and the historical backfill had been discarding them. They are now stored, and per-game pace is derivable.

- **Columns** on `team_game_stats` (`_ADDED_COLUMNS`, auto-migrated): `offense_plays`, `defense_plays`, `offense_drives`, `defense_drives`, `games_played`. Raw cumulative-through-week counts; never a pre-divided rate.
- **`games_played` comes from CFBD `/games`, not our `games` table.** Verified live (2025): CFBD has 888 completed FBS games, our table 761, because the local table only holds games that had betting lines and FBS-vs-FCS games mostly don't (Alabama: 13 vs 12). Normalizing by our count would have inflated pace for every team that plays an FCS opponent.
- **Backfill:** `python data/backfill_point_in_time_stats.py --pace --start-year 2019 --end-year 2026`. Fills only the five new columns on existing rows; EPA/success/havoc are never touched. Idempotent, zero API calls for complete weeks. Ran for 2019-2026: 14,256 rows, 8 minutes, no rate limiting.
- **Live path:** `backfill_week()` captures plays/drives at insert; `post_game_audit.refresh_point_in_time_stats_if_week_complete()` then calls `fill_games_played()` (one `/games` request). A failure there leaves `games_played` NULL and never blocks the EPA snapshot.
- **Accessor:** `backtest_harness.get_pace_as_of(conn, team, season, week)`: strictly-before-week (same lookahead rule as `get_team_stats_as_of`), returns `plays_per_game`, `game_plays_per_game`, `drives_per_game`, `plays_per_drive`, or None. None when `games_played` is missing; never a guess.
- **Tests:** a conftest autouse fixture makes `fetch_season_games` return None in every test so none can reach the live endpoint by accident.

### Validation

- Coverage 100% of `cfbd_point_in_time` rows (2020 is 99%: 13 New Mexico State rows, a partial pandemic-year season CFBD's `/games` doesn't list, correctly left NULL).
- Plausibility: 60-63 offensive plays/game and ~11 drives/game at week 15, stable 2019-2025 (garbage time excluded, so below raw ~70).
- Cumulative plays never decrease week over week (0 violations); no row has plays without drives.
- 239 rows have `games_played > week`. Correct, not a bug: CFBD labels Week-0 games as week 1 (Charlotte 2022 played Aug 27 and Sep 2, both "week 1"). Numerator and denominator use the same label; checked: mean plays/game is 58.2 for these rows and 58.2 for the rest (a mismatch would show ~half).

### The result that matters: pace alone has no incremental signal

2021-2025, week >= 4, both teams >= 3 games, opening total available, n = 4,462; pace = home + away offensive plays/game as of the prior week, centered within season:

| | correlation |
|---|---|
| pace vs actual total | +0.095 |
| pace vs **opening** total | +0.223 |
| pace vs (actual - opening) | **-0.000** (t = -0.02) |

The market already prices pace in full. A one-sd pace gap (9.2 plays/game) is worth -0.00 points against 15.9 points of outcome noise. Stable by season (t between -0.6 and +1.4). **Raw tempo is not an edge**; if a totals model finds one it has to come from somewhere else (efficiency interacting with tempo, defense, weather, or the line-movement signal in section 32). This does not say pace is useless inside a model; it says it cannot be the reason a model beats the opening total.

### Flagged, not fixed: CFBD's EPA is not a fixed vintage

Found as a side effect of the backfill (it re-fetches each week and compares EPA to what is stored; it printed hundreds of mismatches). Measured, same (season, endWeek) call today vs. our stored snapshot:

| snapshot | stored | median abs diff | share of teams differing >0.001 |
|---|---|---|---|
| 2019 wk 8 | 2026-07-30 | 0.054 | 100% |
| 2023 wk 8 | 2026-07-30 | 0.059 | 100% |
| 2025 wk 8 | 2026-07-30 | 0.052 | 100% |
| 2026 wk 3 | 2026-09-14 | 0.088 | 100% |
| 2026 wk 6 | 2026-10-05 | 0.022 | 81% |
| 2026 wk 7 | 2026-10-12 | ~0 | 4 teams |

What was ruled out: the garbage-time parameter (no variant matches stored), a week-indexing shift (no `endWeek` aligns), and non-determinism (two identical calls today are identical). The signal is the same (correlation across teams 0.983), but the level moved (mean -0.06) and dispersion grew ~13% (sd 0.107 -> 0.121).

Inference, **not verified**: CFBD's PPA expected-points model is re-fit or recalibrated as data accrues, so snapshots are vintage-dependent: the most recently stored match today's output and older ones drift more.

Implications:
1. The regression is fit on the 2026-07-30 vintage while live inputs come from whatever vintage is current each week. A uniform level shift cancels in the home-minus-away differential the model uses; the ~13% scale difference does not, so live predicted margins are mildly over-scaled.
2. Historical "as of week N" EPA was computed by a model that had already seen later data: a mild lookahead in the historical features. The backtests concluded "no edge", so this cannot have manufactured one, but it is a caveat on the precision of those numbers.
3. Pace counts are play counts, not modeled values, so they should not drift like this. Unverified: no earlier vintage of pace exists to compare.

Options if it needs resolving (decision deferred): re-snapshot all history under one vintage (`--force`, ~105 requests) and re-fit; and/or store a vintage tag with each snapshot. The `fetched_at` column already records when each was taken.

### Resolved 2026-10-15: all history re-snapshotted under one vintage

Done: `--force` re-snapshot of 2019-2025 (weeks 1-15) and 2026 (weeks 1-7 only; weeks 8-15 deliberately excluded, since a forced run would otherwise insert *future* snapshots duplicating week 7 that the audit would later skip as "already ingested"), then `--pace` to refill `games_played`. Verified afterward: identical row structure, 0 duplicates, no future weeks, and today's API output now matches stored EPA exactly (max abs diff 0.00). The old vintage is preserved in git history (commit 4f7c6ee).

Walk-forward EPA-differential baseline, same harness and games, old vs new vintage (n = 3,714 graded games, 2021-2025):

| | old vintage | new vintage |
|---|---|---|
| ATS | 51.1% | **50.5%** |
| ROI (-110) | -2.4% | **-3.6%** |
| EPA-diff coefficient (by test season) | 34.5 - 38.9 | 30.7 - 34.5 |
| mean abs edge | 7.33 | 7.18 |
| edge < 10 | 51.4% (1401-1325-58) | 50.3% (1384-1369-57) |
| edge >= 10 | 50.2% (462-458-10) | 51.1% (456-437-11) |
| pick sides that flipped | | 274 / 3,714 (7.4%) |

**This did not improve the model, and should not be described as if it did.** ATS and ROI are marginally lower on the new vintage in all five seasons; the 0.6-point difference is inside noise for this sample, and the conclusion in sections 19-20 ("no demonstrated edge; every bucket at or below ~52.4% break-even") is unchanged. What the refresh bought is **consistency**, not accuracy:

- The fitted coefficient fell ~10%, tracking the ~13% wider dispersion of the current vintage, so training and live inputs are now on the same scale. Before, live predicted margins were over-scaled.
- Live effect on the Week 7 card: mean abs edge 5.69 -> 4.81, `low_confidence_large_edge` games 9 -> 6, and 8 of 57 sides flip (14%), mostly near-zero-edge games.
- The first-seen/stored numbers no longer depend on which Wednesday a snapshot was taken.

**What this does NOT fix, stated plainly:** the lookahead caveat in implication 2 above. A re-snapshot cannot make historical "as of week N" EPA free of an expected-points model that has seen later data; today's vintage has seen *more* of it (including 2026), not less. Nor does it freeze the vintage going forward: each new weekly snapshot is taken under whatever CFBD's model is that day, so drift between old and new weeks will re-accumulate. If the next re-fit looks off, check this first. The sound long-run mitigation is to compare each new snapshot against a re-fetch of an older week (the `--pace` backfill already prints this mismatch) and re-snapshot when it exceeds a tolerance, rather than assume stability.

## 34. The stale-number tracker (2026-10-15)

### What it is

The pool freezes its lines Tuesday noon and picks are submitted afterward; the market keeps moving. When the market's number drifts from the pool's frozen number, the pool's number is mispriced by the gap, and the side the market moved toward is worth more than its price. No model is involved.

- **Why this signal.** The 2021-2025 open->close test (section 32) graded against the stale opening number: 49-54% under 1pt, ~52% at 1-2, 56-57% at 2-3, 60-61% at 3+. That matches theory: outcomes scatter ~15.5 points around the market number (measured sd: spread 15.41, total 15.63), so a g-point gap is worth about Phi(g/15.5), ~57.6% at 3 points. Raw pace, the other candidate, was already fully priced (section 33).
- **`pool_lines`** (new table, `data/ingest_pool_slate.py`): the pool's **full** slate of frozen spread and total for every game it lists, not just your picks. `contest_entries` only ever held picks, but the interesting games are the ones not yet picked. Immutable like `contest_entries`: a re-ingest with identical numbers is skipped; one with *different* numbers is reported as a conflict and **not applied** (a silent overwrite would corrupt every signal graded against it).
- **Parser** detects the header row by name across the three real layouts (Week 1 xlsx with banner rows and extra columns, Week 7 xlsx, Week 2 csv). It asserts away spread == -home spread when both columns exist, so a sign-flipped sheet fails loudly instead of inverting every signal. Files are discovered by name `week_{N}_{season}_splashsports_slate.{csv|xlsx}` in `data/pool_picks/raw/`.
- **`models/move_signal.py`**: for each slate game and market, the gap between the pool number and the latest **pre-kickoff** market number (the same kickoff-aware lookups as section 32, so an in-play price can't manufacture a gap), the side it favors, an estimated win probability, and a tier (`watch` >= 1.0, `strong` >= 2.0). Graded signals are scored against the **pool's** number, never the market's: a team can cover the pool's -3.5 and lose against the market's -6.0, and only the first is what the pool pays on.
- **Derived, not stored:** signals are computed on demand from `pool_lines` + `betting_lines` snapshots. There is no observations table to drift out of sync with the in-play repair or the kickoff filter.
- **Wiring:** a midweek-workflow step ingests any new slate file, then writes `data/line_views/move_signal_week_{N}_{season}.json`; the dashboard gains a "Stale Pool Numbers" panel (this week's candidates with the take at the pool number, status upcoming/started) and a graded table with Wilson 95% intervals.

### Pre-registered reading rules (fixed before any live data)

- **Primary:** `|gap| >= 2.0`, spread and total pooled, last pre-kickoff observation, one observation per (game, market).
- **Do not act on the live record until n >= 60 decided AND the lower 95% bound exceeds 50%.** Enforced in code (`primary()["actionable_threshold_met"]`) and tested: 10-for-10 is *not* declared actionable; 45-25 over 70 is; 36-34 is not. The dashboard states "Not yet evidence" until then.

### Honest expectations

- **It will not reach decision-grade n this season.** Gaps >= 2 occur on roughly 1-4 games a week (weeks 1-2: 5 of 92; week 7 so far: none strong). At that rate the live record is ~20 signals by season end, far short of 60. The weekly list is therefore "backed by the 2021-2025 historical test", not "proven live". Its value this season is the actionable list and the slow accumulation, not a verdict.
- **First readout (weeks 1-2 spreads, retrospective, n = 64 decided):** gap <1: 20-20; 1-2: 7-11 (39%, CI 20-61%); 2-3: 4-2. Nothing here distinguishes the signal from noise in either direction: the 1-2 bucket sits below the historical ~52% but well inside its interval.
- **Week 7 now:** nothing strong and upcoming. The pool froze Tuesday noon and our last pull was Tuesday 9am CT, so gaps are near zero by construction; the first meaningful read is the Thursday pull. Two `watch` items (Rutgers @ Maryland, Washington State @ Oregon State; gap 1.0).
- **Totals have no signals yet**: live totals began only with the 2026-10-14 feed change and none have landed. `totals_collected` in the report says so explicitly.
- **Observation timing:** "latest pre-kickoff" is the last pull before the game (Tue/Thu/Sat), which is at or after the moment you pick; the gap you could actually *see* is whichever pull preceded your submission. The measured gap is therefore an upper-ish bound on what was capturable.
- **Estimate, not promise:** `p_win_est` = Phi(|gap|/sigma). It ignores pushes and vig and assumes the market number is unbiased.

## 35. The blended top 5 (2026-10-15)

### What it does

One ranked top 5 across **both** markets, built the way the pool scores: five picks, rank-weighted (5 points for the most confident down to 1; 15 available per week). Every upcoming game's spread and total becomes a candidate with one number attached, its estimated probability of beating the **pool's** frozen line; the five best are taken and the highest probability goes in the 5-point slot. For a rank-weighted pool that assignment provably maximizes expected points (rearrangement inequality; tested by brute force over permutations).

`models/blended_ranker.py`; midweek workflow step; dashboard "Blended Top 5" panel above the stale-number list.

### Where each probability comes from, and why they are not treated equally

| source | probability | evidence |
|---|---|---|
| **market gap** (spread or total) | Phi(abs gap / sigma), sigma ~15.5 | 2021-2025 open->close test: 56-57% at 2-3pt, ~60% at 3+pt (section 32) |
| **spread model** | one pooled 50.47% | walk-forward 1840-1806; see below |

**The model gets one number on purpose.** The edge-bucket calibration run (3,646 decided, 2021-2025, current vintage) gave 46.3 / 50.1 / 48.5 / 53.0 / 53.9 / 47.6 / 51.1% for |edge| 0-1, 1-2, 2-3, 3-5, 5-7, 7-10, 10+ (n = 389-904 each, standard error ~2-2.5 points). That is non-monotonic noise: a chi-square test that all buckets share one rate gives p ~ 0.17. Using the raw buckets would have let a 5-7pt model pick (53.9%) outrank a genuine 1.0pt market gap (52.6%) purely through sampling noise. Shrinking every bucket to the pooled rate is the statistically honest calibration, and it means **model picks never outrank a market-gap signal**. Tested.

### Hard rules (each has a test)

- **The model cannot override a market gap.** If both exist for a game's spread the gap decides side and probability; the model's side is carried as `model_agrees` for information only.
- Model picks flagged `low_confidence_large_edge` / `no_pick_extrapolation` are never candidates (standing doctrine).
- Only games that have not kicked off are candidates.
- One candidate per (game, market); at most 2 per game. Spread/total correlation is **not** modeled.
- Everything is graded against the pool's number, never the market's.
- A candidate whose gap rests on a **single market snapshot** is flagged, because one snapshot cannot distinguish "the market moved since the Tuesday freeze" from "the pool's source differs from our three books". The panel's wording reflects this ("market's number differs from the pool's"), not "moved".

### Honest numbers it prints

Assuming independence and correct estimates: expected correct, expected points of 15, P(5/5), P(>=4), P(>=3), always next to the coin-flip baseline (7.5). First live run (week 7): five totals at 53.3-55.1% -> expected 2.7 correct, **8.2 of 15 points (vs 7.5 for coin flips), P(perfect) 4.8%, P(>=4) 25%**. All five rest on one snapshot. That is a modest, honest edge over chance, not a path to a perfect card.

### The suggestion file cannot become a locked pick

`pool_view.py` auto-ingests `data/pool_picks/week_{N}_{season}.csv` as **locked** `contest_entries`. The blend therefore writes `week_{N}_{season}_suggested_top5.csv` (same column format, so it can be reviewed and renamed deliberately). A test asserts the two paths cannot collide. Suggestions are never locked automatically.

### Learning: logged and graded, not reconstructed

A suggestion is not reproducible later (the market keeps moving), so each run appends its picks to `blend_log` when they are made. `grade_blend()` grades, per (week, game, market), the **last suggestion logged before that game's kickoff** (what the blend was saying at the last moment a pick could still be made), against the pool's number, and reports the hit rate next to the mean estimated probability. If the estimates are honest those track each other; the dashboard states the sample is too small to say until it reaches the dozens.

### What it is not

Not a totals *model*: totals candidates exist only through market gaps, and raw pace was shown to carry no incremental information (section 33). Nothing here predicts a game; it ranks mispriced numbers. At the observed rate of ~1-4 gaps >= 2 points per week, most weeks' slots 3-5 will be marginal (53-54%) or model fillers (50.5%), and the printed summary will say so.

## 36. Live point-in-time snapshots were one week stale from week 7 on (2026-11-10)

### What was wrong

Found while loading the Week 11 slate: point-in-time team stats existed for **week 11**, which had not been played. Checked against hard evidence rather than assumed: a correct "through week W" snapshot has about W games played per team. Labels 1-6 did. From label 7 on, each label held the **previous** week's data (Georgia at label 11: 9 games and 451 plays, which is "through week 10"; the table also showed fetch times of Monday, before the labeled week's games).

**Cause.** `refresh_point_in_time_stats_if_week_complete()` (added in section 29) was gated only on "zero pending picks for the week". The Monday audit grades the week just finished, but its week list also includes `get_current_week()`, which on Monday is already the *next* week: no picks yet (the card is built Tuesday) and no games loaded yet (fetch_stats loads them Tuesday). Zero pending picks is trivially true for an unplayed week, so the gate passed and a "through week N+1" snapshot was fetched before week N+1 existed. Idempotency then locked the stale copy in, and the correct snapshot for that label was never taken. The function's own docstring described the gate as sufficient; two tests asserted the buggy behavior ("a week with no picks still runs").

**My part.** Label 7 is also partly mine: the Oct 14 re-snapshot (section 33) forced 2026 weeks 1-7, but week 7 was still in progress (games Oct 13-17), so it re-fetched an incomplete week.

### Effect

`get_team_stats_as_of(week W)` reads the latest snapshot with label < W, so from week 8 on every live card used team stats one full week stale (this week's card used data through week 9 instead of week 10). Measured on Week 11, stale-input card vs corrected card: **4 of 65 sides differ (6%)**, mean abs edge 4.50 -> 4.19, one game moves out of `low_confidence_large_edge`. Modest, but systematic and silent. ATS/ROI of already-graded weeks were produced from the stale inputs and are not retroactively changed; they are not invalidated either (the model has no demonstrated edge on correct inputs, so a 6% side flip rate cannot have been hiding one). The historical 2019-2025 snapshots are unaffected (they came from the backfill, which fetches completed seasons).

### Fix

1. **`week_is_complete(conn, season, week)`**: true only if the week has games loaded and every one is final or kicked off more than 48 hours ago (a postponed game must not block a week forever). No games loaded means NOT complete, which is exactly the unplayed-upcoming-week case. The refresh now requires this *and* zero pending picks.
2. **`purge_premature_snapshots()`**: runs at the start of every audit; deletes point-in-time rows for any week of the current season that is not complete, so a premature snapshot can never survive idempotency again. Scoped to one season and to `cfbd_point_in_time` only.
3. **Weekly workflow** now runs the (idempotent) audit after `fetch_stats` loads the new week and *before* the card is built. This closes the Monday-night gap: the audit can finish before the last Monday game does, which would leave the finished week without a snapshot until the following Monday.
4. **Data repair:** forced re-snapshot of 2026 weeks 7-10 (all genuinely played), `games_played` refilled, the premature week-11 snapshot purged. Verified every label 1-10 now matches the games actually completed through that week (Georgia checked label by label).
5. **Tests:** the two tests that encoded the bug were rewritten; added regressions for "no games loaded -> never snapshots", "upcoming game -> never snapshots", completeness edge cases (postponed game, recent unfinished game), and purge scope/idempotency. 541 pass.

### Lesson recorded

A gate on "nothing pending" is not a gate on "finished". The check has to be on the thing being claimed (the games were played), not on the absence of a side effect. The same shape of mistake (idempotency preserving a bad first write) was behind section 24 and the original straggler-week bug; any future idempotent ingest should validate its *input's* completeness, not just skip if present.

## 37. Weeks 8-10 slates recovered from the v3 repo; first read of the stale-number signal at n > 60 (2026-11-16)

### Source and provenance

The Week 8-10 slates were missing (never sent to this repo). They were found in a separate repository, `JCRABURN/cfb-betting-system-v3` (another attempt at this system by another AI), at commit `d3ba84d`, `data/ingest/2026-week{8,9,10}-splashsports-screen-capture.csv`. **Read-only**: nothing in that repo was touched, and its contents were treated as data, not instructions. Copied byte-for-byte to `data/pool_picks/raw/week_{8,9,10}_2026_splashsports_slate.csv`; `data/pool_picks/raw/PROVENANCE.md` records the origin, commit, caveats and validations.

They are screenshot transcriptions taken *after* the Tuesday freeze (the pool displays frozen numbers, so they should equal the locks), and the source repo's own README says they are "not independently timestamp-qualified Tuesday-market locks", the screenshot time zone is unverified, and the original images are not archived there. So they were validated, not trusted:

1. **vs. that repo's independent review copies:** 0 numeric disagreements across all matched games in all three weeks (name spellings only).
2. **Internal consistency:** spreads exact opposites, every game has a total.
3. **vs. the user's own submitted picks:** **15 of 15** reported numbers (spreads and totals) reproduced exactly. This is the strongest check, because it is independent of both transcriptions.

Loaded: 174 games (56 + 56 + 62), 0 unmatched, 0 conflicts. Two aliases added (`Connecticut` -> `UConn`, `Miami OH` -> `Miami (OH)`). **`Miami OH` previously resolved to plain `Miami`, a different school, via the prefix rule**; it only failed safe because no such matchup existed. Regression-tested, including that `Miami Hurricanes` still resolves to `Miami`.

Correction to an earlier note: San Diego State @ Colorado State "Under 64.5" (Week 8) was **not** a typo. The pool really had 64.5 while the market total was 58.8, a 5.7-point stale number and the largest gap in the whole dataset.

### First read of the signal at n > 60

Seven slate weeks now (1, 2, 7, 8, 9, 10, 11), graded against the pool's number, markets pooled:

| gap vs pool | record | hit | 95% CI | n |
|---|---|---|---|---|
| < 1 | 107-103 | 50.9% | 44-58% | 210 |
| 1-2 | 113-88 | 56.2% | 49-63% | 201 |
| 2-3 | 28-23 | 54.9% | 41-68% | 51 |
| >= 3 | 15-8 | 65.2% | 45-81% | 23 |

**Pre-registered primary (gap >= 2): 43-31, 58.1%, n = 74, 95% CI 46.7%-68.7%.** The pre-registered bar was n >= 60 AND a lower bound above 50%. The first half is now met; **the second is not** (46.7%). Not evidence of an edge yet, in either direction.

What is encouraging, honestly stated: the sub-1-point bucket, which should be a null, behaves as one (50.9% on n = 210), and the hit rate rises with gap size in the direction theory predicts (50.9 -> 56.2 -> ~55 -> 65). What is not established: any single bucket's interval still includes 50%, and spreads (55.2%) outperform totals (52.8%) by an amount well inside noise.

Caveats that all push the same way (toward overstating): the "latest pre-kickoff" market number is the last pull before the game, at or after the moment a pick could be made, so the observed gap is an upper-ish bound on what was capturable; and the slates were loaded after the fact (though they are immutable captures made at the time, and the market lines were collected prospectively).

## 38. Week 1 demo entries removed, as an audited act (2026-11-16)

Three `contest_entries` rows (ids 1-3: Alabama/East Carolina, Auburn/Baylor, Florida/Florida Atlantic, source `csv:data/pool_picks/week_1_2026.csv`) were test data from the original pool-flow testing, never real picks, and had been skewing every pool report since Week 1. Removed at the user's request.

Locked entries are immutable by design, so removal is deliberately a recorded act rather than a quiet `DELETE`: `pool_view.remove_contest_entries(conn, ids, reason)` archives each row's complete contents as JSON, with the reason and timestamp, into the new `contest_entries_removed` table *before* deleting, all in one transaction. It requires a reason, refuses unknown ids, and refuses any entry that has `contest_entry_corrections` on file (removing it would orphan the audit trail); a refusal removes nothing at all (tested, including that a bad id does not remove the valid ones). It is for rows that were never real picks, not for editing history; a mistyped real pick still goes through `correct_contest_entry()`.

The caller guarded on *content*, not assumption (asserted the exact three ids/source before removing). The demo CSV `data/pool_picks/week_1_2026.csv` was removed from the repo (still in git history) so it cannot be re-ingested.

Pool report afterward (real picks only, weeks 8-11): 20 entries, 10-10; spreads 4-5, totals 6-5. 548 tests pass.

Gotcha found while doing it: a new table only exists in the production DB after `init_db()` runs (every `log_run`-wrapped script does this; an ad hoc script using `get_connection()` does not). The removal failed *safely* (before any delete) for exactly this reason; the script now calls `init_db()` first.

## 39. Splash pick-page PDFs: authoritative slates and every pick, weeks 1-11 (2026-11-16)

### What arrived and how it was read

The user supplied `Splash.zip`: one print-to-PDF of the SplashSports pick page per week (Weeks 1-11). Each page carries BOTH the pool's full slate of frozen spreads/totals and the user's own picks. Games, lines and points have a text layer; the *selection* is purely visual (a dark outline on the chosen button, the confidence points in the Pts box on that row). So `tools/splash_pdf/` reads text positions with pdfjs and measures button-outline darkness from the rendered page. It is saved in the repo with its validation method; its Node dependencies are deliberately not in `requirements.txt` (ad hoc tool, installed by hand).

Validation, all before anything was loaded:
- Exactly 5 points digits per week, outline contrast 17 vs ~209 (no ambiguous selection).
- Parsed slates equal the independently loaded slates for Weeks 7-11: **300 of 300 games, 0 disagreements** (this validates the parser, the PDFs, and the v3-sourced and user-supplied slates at once).
- The 20 picks for Weeks 8-11 equal the picks the user typed in chat: **20 of 20**.
- Visually confirmed on rendered pages (Week 3 Miami -20.5; Week 6 Vanderbilt +10.5 and San Diego State/Oregon State Under 55.5).

### It corrected earlier data

The Week 1 and Week 2 slates had been **hand-transcribed from screenshots**, and they were wrong where the PDFs are right:
- **Week 1: 12 spreads and 16 totals wrong** (22 of 43 games affected), typically by 1-2 points. Spot-check against our own market data confirmed the PDF values: e.g. Louisville @ Ole Miss pool -6.5 per Splash vs market -6.8, where the transcription had -8.5. The "stale pool numbers" noted in Week 1 were transcription errors.
- **Week 2: one flipped spread sign** (Mississippi State @ Minnesota: Splash shows Mississippi State -1.5; the file had it as Minnesota -1.5).

`pool_lines` is immutable (a differing re-ingest is a reported conflict, never applied), so these were fixed through a new audited path, `ingest_pool_slate.correct_slate()` / `--correct --reason`: it only changes games *already stored* (never inserts), requires a reason, archives each original in `pool_lines_corrections`, and is all-or-nothing. 23 lines corrected, 69 unchanged. The corrected slates are in `raw/*_FROM_PDF.csv` (named so they are not auto-discovered as new slates). The Week 1 "model read" and Week 2 recommendations were produced from the uncorrected slates and are superseded.

New slates loaded from the PDFs: Weeks 3, 4, 5, 6 (229 games, 0 unmatched). Eleven slate weeks now exist.

### The user's picks, graded (weeks 1-11, against the frozen Splash numbers)

Weekly scores: 6, 6, 1, 8, 8, 0, 7, 9, 10, 0, 10 = **65 of 165 points** (coin-flip expectation 82.5). **23-32 on 55 picks (41.8%)**; spreads 13-20, totals 10-12. By confidence: 5: 7-4, 4: 2-9, 3: 2-9, 2: 4-7, 1: 8-3.

How to read it: the chance of 23 or fewer wins from 55 fair coin flips is exactly 14% (about 1 in 7), so this is **not distinguishable from luck**; the 95% interval on 41.8% is 29-55%, and the spreads' 13-20 is likewise a 15% tail. The confidence-slot pattern (7-4 at 5 and 8-3 at 1, but 2-9 at 4 and 3) has ~11 picks per cell and is noise-sized. Two zero-point weeks (6 and 10) account for much of the gap. For context the model's own tracked picks run ~50% over 580+ games, i.e. the user's picks have run below both the model and a coin.

### Stale-number signal after the corrections

Eleven slate weeks, graded against the pool number: gap < 1: 152-163 (48.2%, n=315); 1-2: 133-100 (57.1%, 95% CI 51-63%, n=233); 2-3: 34-24 (58.6%); >=3: 17-12 (58.6%). **Pre-registered primary (gap >= 2): 51-36, 58.6%, n=87, 95% CI 48.1%-68.4%.** Bar (n >= 60 AND lower bound > 50%): sample size met, lower bound still short (48.1%, up from 46.7%). Spreads 53.0% (n=438), totals 52.8% (n=197).

Caution: the gap 1-2 interval clears 50% but that is one of four buckets examined after the fact, not the pre-registered test, so it should not be quoted as confirmation. The null bucket (< 1) landing slightly *below* 50% (48.2%) is a reminder these intervals are wide. The retrospective gaps use the last pre-kickoff pull (at or after the moment a pick could be made), which biases them upward. Weeks 3-6 contribute spread signals only (totals were not collected before 2026-10-14).

## 40. Week 12 slate from a blank Splash print (2026-11-17)

The user sent the Week 12 pick page as a PDF with no picks on it. 66 games, spreads and totals. This print lays
out and splits its text differently from the Weeks 1-11 prints, so the existing parser read 0 games; a small
slate-only parser (`tools/splash_pdf/parse_blank_slate.py`) joins the fragments back together. Checks before
committing: spreads exact opposites, Over/Under agree, every team name resolves, rows compared by eye with the
PDF. Provenance in `data/pool_picks/raw/PROVENANCE.md`.

Only the CSV is committed, not a `cfb.db` change: Week 12 games aren't loaded until the Tuesday workflow runs
`fetch_stats`, so an ingest now would match nothing. The midweek workflow's slate step picks the file up
automatically once it is on `main`, then computes the stale-number signal and blended top 5. Keeping `cfb.db`
out of this branch also avoids a binary merge conflict with the bot's own `cfb.db` commits.

## 41. Week 13 slate from a blank Splash print (2026-11-25)

Same blank layout as Week 12: 69 games. The Node packages `extract.js` expects were not installed, so the text
was read with a text-only script using pdfjs 5 already on the machine (same item shape; a blank print has no
pick outlines to measure) and then parsed by the unchanged `parse_blank_slate.py`. Checks: 0 parse problems;
on a scratch copy of the repo all 69 games matched CFBD games.

Known gap found in that scratch run: the odds feed's names for North Dakota State @ San José State and
Sacramento State @ Hawai'i did not join to a `game_id`, so those two games get no stale-number signal.

As in section 40, only the CSV and docs change here; the workflows ingest the slate into `cfb.db`.

## 42. New FBS schools did not join to odds (2026-11-25)

Cause of the gap in section 41: odds names are matched against the `teams` table, which only the historical
backfill refreshes. North Dakota State and Sacramento State moved to FBS in 2026 and were never in it, so all
season their odds rows were stored with a NULL `game_id`.

Fix: `fetch_odds.load_school_names()` now also includes schools in the `cfbd_point_in_time` stats snapshots
(today that adds exactly those two). Other sources were rejected because they carry FCS schools. A school new
to FBS next season is picked up only once its first snapshot exists.

Verified on a scratch copy by replaying an archived odds response: of 238 odds team names only those two
resolve differently, both week 13 games joined, and the week 13 top 5 did not change.

**Not repaired:** earlier rows keep their NULL `game_id`, so past pool games involving these two schools
(17 in weeks 2-12) are still missing from the stale-number record. Backfilling them would change that record.

## 43. Neutral-site games did not join to odds; Week 14 slate (2026-12-02)

**The gap.** The Odds API and CFBD can disagree on which team is "home" at a neutral site. Week 14's Indiana vs
UCLA (Lucas Oil Stadium): the Odds API listed Indiana home, CFBD listed UCLA. `find_game_id()` only matched the
exact home/away pair, so every odds row for that game was stored with a NULL `game_id`. The game then had no
market line: no model pick (card: `no_line`), no stale-number signal, no top-5 candidate. Conference
championship week is mostly neutral-site games, so this matters most exactly when it happened.

**Fix.** `fetch_odds.match_game_either_orientation()` tries the feed's order, then the reverse. On a reversed
match, the row is stored in CFBD's orientation: `home_team`/`away_team` follow CFBD, `home_spread` is CFBD's
home team's spread (that team's own outcome from each book, or the sign-flipped other side if a book listed only
one), the consensus spread is negated, and totals are unchanged. In plain terms: "Indiana -14.2 at home" and
"UCLA +14.2 at home" are the same bet, and the database now always writes it the second way because the rest of
the project keys off CFBD's home team. The run prints how many games were joined this way.

`find_game_id()` itself is unchanged and still exact: the pool-slate and pool-pick ingesters use it, and a pool
sheet with home/away reversed is a data error to surface, not to absorb silently.

Verified by replaying the saved Week 14 odds response on a scratch copy: 0 NULL `game_id` rows (was 1 game), and
the Indiana/UCLA rows equal what had been attached by hand for the Week 14 report (UCLA +14.2 consensus; 14.0,
14.0, 14.5 by book; total 38.5). Three tests cover the match, the sign flip and the one-sided book.

**Not repaired:** rows already stored with a NULL `game_id` stay that way. For Week 14 that is harmless: the
next midweek pull writes joined rows and every reader takes the latest line.

**Week 14 slate.** `data/pool_picks/raw/week_14_2026_splashsports_slate.csv`, 11 games, read from the blank
Splash print (provenance in `PROVENANCE.md`). Alabama A&M @ Prairie View A&M is FCS and will not match a CFBD
game (the ingester reports it as unmatched and stores the other 10).
