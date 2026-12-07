# open-basketball
**Free, open basketball data — NBA, NCAA Division I, NBL and EuroLeague — as clean CSV files.**

Match results, fixtures, quarter and half linescores, final and regulation scores, team box-score totals, and (NBA) per-player box scores. One fixed schema across every league. No API key, no signup — plain UTF-8 CSV you can `curl`, load with pandas/DuckDB/R, or commit into your own project.

```
curl -O https://raw.githubusercontent.com/<you>/open-basketball/master/data/USA_1_nba/results_2627.csv
```

## What you get
|  |  |
| **Competitions** | 4 (see [LEAGUE_INDEX.md](LEAGUE_INDEX.md)) |
| **Finished matches** | grows daily |
| **Format** | UTF-8 CSV, one folder per competition, fixed header |
| **Update cadence** | Daily at 00:10 UTC |
| **Access** | ZIP download, git clone, raw GitHub, jsDelivr CDN |
| **Cost** | Free for informational, non-commercial use |

Every competition folder contains:
```
data/USA_1_nba/
    results_2627.csv    finished matches — score, quarter lines, regulation/OT split, team stats
    fixtures_2627.csv   upcoming matches — date, time, home, away
    players_2627.csv    per-player box scores (NBA)
```

## Why this schema
The columns are chosen to line up with the markets bookmakers actually price
(quarter 1X2/handicap/totals, half totals, race-to, winning margin, player props):
`home_q1..home_q4`, `home_ot`, `reg_home`, `ft_home`, `ft_result`, plus team
totals (`2p`, `3p`, `ft`, `reb`, `ast`, `blk`, `to`, `pf`) and per-player
`pts/ast/reb/tpm`. Full field-by-field docs in [DATA_DICTIONARY.md](DATA_DICTIONARY.md).

## Coverage
| League | Source | Quarter lines | Team stats | Player box |
| NBA | ESPN | yes (4 + OT) | yes | yes |
| NCAA Division I | ESPN | yes | yes | yes |
| NBL | ESPN | yes | yes | yes |
| EuroLeague | EuroLeague API | yes (4 + OT) | yes | yes |

## Limitations
- **Not live.** Scores refresh once a day.
- **Nulls are real.** Blank means "no source provided it", never zero.
- **No odds.** This is league data only; odds are a separate concern.
- **No xG / tracking.** NBA tracking (speed, touches) is available from
  stats.nba.com but is not cloud-fetchable, so it is not in this dataset.
- **Quarter lines are cumulative on EuroLeague** (converted to per-quarter here).

## License and attribution
Free for informational, non-commercial use, with attribution. Provider rights
remain with ESPN and EuroLeague Basketball. See [DISCLAIMER.md](DISCLAIMER.md).

## Need more?
Open an issue on the collector repository for new competitions or schema changes.
