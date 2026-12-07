# Data dictionary — open-basketball

Season code in file names: `2627` = 2026/27. Calendar-year leagues (none here)
otherwise use the same convention.

## `results_<season>.csv`
| Column | Type | Meaning |
| `gw` | int | Gameweek/round — source round for EuroLeague, otherwise a Mon–Sun week index from the season start |
| `date` | `YYYY-MM-DD` | Match date (UTC) |
| `time_utc` | `HH:MM` | Tip-off, UTC; blank when unknown |
| `season` | text | Season label, e.g. `2026/27` |
| `comp` | text | Competition key (`nba`, `ncaa`, `nbl`, `euroleague`) |
| `game_id` | text | Source game id |
| `home_id` / `away_id` | text | Source team id |
| `home` / `away` | text | Team names in provider spelling |
| `home_abbr` / `away_abbr` | text | Team abbreviation |
| `home_q1` … `home_q4` | int | Points scored by home in each quarter |
| `home_ot` | int | Points scored by home in overtime (sum of all OT periods; `0` when none) |
| `away_q1` … `away_q4` / `away_ot` | int | Same for away |
| `reg_home` / `reg_away` | int | Points in regulation (sum of Q1–Q4) |
| `reg_result` | `H` / `D` / `A` | Regulation result (draws are possible after 40/48 minutes) |
| `ft_home` / `ft_away` | int | Final points including overtime |
| `ft_result` | `H` / `A` | Final result (no draws) |
| `ot_periods` | int | Number of overtime periods played |
| `home_2p` … `home_pf` | int | Home team box-score totals: 2-point makes, 2-point attempts, 3-point makes, 3-point attempts, free throws made, free-throw attempts, rebounds, offensive rebounds, assists, steals, blocks, turnovers, fouls |
| `away_*` | int | Same for away |
| `venue` | text | Arena |
| `source` | text | `espn` or `euroleague` |
| `updated_at` | ISO-8601 | Build timestamp |

Validation: `home_q1+…+home_q4+home_ot == ft_home` and `reg_home + home_ot == ft_home`.

## `fixtures_<season>.csv`
`gw, date, time_utc, season, comp, game_id, home_id, home, home_abbr, away_id, away, away_abbr, venue, source, updated_at`

## `players_<season>.csv` (NBA only)
Per-player box score. Key columns: `date, season, comp, game_id, team, team_abbr, opponent, home_away, player_id, player, starter, min, pts, fgm, fga, tpm, tpa, ftm, fta, reb, oreb, dreb, ast, stl, blk, to, pf, plus_minus, source, updated_at`.
`min` is minutes as a decimal (e.g. `34.20` = 34:12). `starter` is 1/0.
`fgm`/`fga` include 2-point and 3-point field goals.

## Notes
- Nulls are real: a blank cell means no free source provided it.
- Team names follow the winning source's spelling.
- Kickoff times use a fixed UTC offset.
