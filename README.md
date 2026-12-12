# Chess Opening Scores: monthly opening report data, September 2026

**What it is.** The frozen numbers behind the report
[Opening Report: What Moved on Lichess in September 2026](https://chessopeningscores.com/reports/2026-09/), published on
14 October 2026. It shows how often 60 chess openings were reached, and how the side that chose each one scored, in
Lichess games of September 2026 compared with August 2026, at five Lichess rating levels.

| | |
| --- | --- |
| Data file | <https://chessopeningscores.com/data/reports/2026-09.json> (JSON, `"schema": 1`) |
| Report page | <https://chessopeningscores.com/reports/2026-09/> |
| All reports | <https://chessopeningscores.com/reports/> (Atom feed: <https://chessopeningscores.com/reports/feed.xml>) |
| Games played | August 2026 and September 2026 (two separate monthly samples) |
| Published | 14 October 2026. The file is frozen: its numbers never change after publication. |
| Licence | CC0 1.0, a public-domain dedication: <https://creativecommons.org/publicdomain/zero/1.0/> |

## Files here

| File | What it is |
| --- | --- |
| `2026-09.json` | A byte-for-byte copy of <https://chessopeningscores.com/data/reports/2026-09.json> (SHA-256 `100bf5871e8e20f26b79d9535bee71a99f89ce0788ce994655d7af4f3a89c227`). |
| `LICENSE` | The CC0 1.0 Universal text. |
| `README.md` | This guide. |

## Licence and credit

- **This file:** CC0 1.0. The report page says it is "CC0, like the Lichess data it comes from". You may copy, change
  and publish it, including commercially, without asking.
- **The games it comes from:** the [Lichess open database](https://database.lichess.org/), whose standard rated games
  are "released under the Creative Commons CC0 license" (read on 12 December 2026).
- **Credit is not required.** It is welcome, because it lets readers find the method. A suggested credit is at the end.
- Chess Opening Scores is independent and not affiliated with or endorsed by Lichess.

## Where the games come from

- **Files:** the Lichess monthly files of standard rated games, `lichess_db_standard_rated_2026-08.pgn.zst` and
  `lichess_db_standard_rated_2026-09.pgn.zst` from <https://database.lichess.org/standard/>. The JSON records each
  file's size and ETag (`inputs.<month>.file_identity`), so you can confirm that you have the same file.
- **Sample, not every game:** 90 slices of 4,194,304 bytes (4 MiB) from each monthly file, at fixed offsets spread
  evenly through the file: offset k = (k + 0.5) / 90 × file size, rounded down to a whole byte, for k = 0 to 89. Each
  slice is decoded from its first complete compressed block. The same month and the same settings give the same games.
- **Games used:** rated bullet, blitz, rapid and classical games, with players within 200 rating points of each other.
  Games ending as "Abandoned" or "Rules infraction" are left out.
- **Rating level:** the average Lichess rating of both players, in five levels: Under 1200, 1200–1499, 1500–1799,
  1800–2099 and 2100+. Each level runs from its lower limit up to, but not including, the next one. Lichess ratings are
  not interchangeable with FIDE or Chess.com ratings.
- **Opening:** a game counts for an opening when it reached the opening's position after the same number of moves,
  including by a different move order.

## Sample sizes

| Games used | August 2026 | September 2026 |
| --- | ---: | ---: |
| Under 1200 | 68,513 | 65,378 |
| 1200–1499 | 102,992 | 98,621 |
| 1500–1799 | 137,729 | 131,165 |
| 1800–2099 | 113,656 | 107,645 |
| 2100+ | 57,771 | 53,278 |
| **All levels** | **480,661** | **456,087** |

The file has 300 rows: 60 openings at 5 levels. 232 rows had at least 300 games in both months and were compared. The
other 68 rows keep their game counts but have no comparison.

## What the fields mean

| Field | Meaning |
| --- | --- |
| `month`, `compared_with` | The report month (`2026-09`) and the month before it (`2026-08`). |
| `published`, `updated` | The day the report was first published (UTC). The report is frozen, so the two are equal. |
| `quiet` | `true` when no change passed the rules. |
| `rules` | The fixed rules in words, exactly as the report applied them. |
| `inputs.<month>` | `games_used`: games in that month's sample after the filters. `slices`: 90. `file_identity`: the Lichess file's `size` in bytes and its `etag`. `sha256`: fingerprints of our own monthly summary files that the numbers were computed from (those files are not published). |
| `level_games.<month>.<level>` | All used games at that rating level: the base of every share. |
| `rows[]` | One opening at one rating level: |
| `id`, `slug`, `name`, `path` | The row's id, the opening's id and name, and its page on chessopeningscores.com. |
| `band` | The rating level. |
| `side` | The side whose move completes the opening. Scores are from this side's point of view. |
| `previous`, `current` | August and September: `games` (games that reached the opening at that level), `level_games` (all games at that level) and `results` (**[White wins, draws, Black wins]**, whichever side chose the opening). |
| `eligible` | `true` when both months have at least 300 games. Only then are `share` and `score` given. |
| `share` | `previous` and `current`: games that reached the opening as a percentage of all games at the level. `change`: the difference in percentage points. `relative`: the change divided by the August share. `z`: the change divided by its standard error. |
| `score` | `previous` and `current`: the side's wins plus half the draws, as a percentage of its games. `change` in percentage points, and `z`. |
| `movers[]` | The changes that passed the rules, up or down. A share change counts at 3 standard errors or more AND a relative change of at least 10%. A score change counts at 3 standard errors or more AND at least 0.5 points. `row` names the row, and `measure` says which number moved. |
| `id`, `schema`, `frozen_with_release` | The report's id, the file format's version, and a fingerprint of the site code that froze it. |

## Read it with care

- These are observed changes in a sample. They say nothing about why a change happened.
- Each month's sample is made of blocks of consecutive games, not a random draw. So the standard errors are
  optimistic, and the real uncertainty is larger.
- A row without `share` is not a zero. It had fewer than 300 games at that level in at least one month.
- The CSV files on the opening pages, such as <https://chessopeningscores.com/data/all-openings-2026-09.csv>, are a
  different dataset. They cover the site's rolling 12-month window, and each file's first line states its period.

## One example you can reproduce

September 2026 had one change that passed the rules. This Python code (standard library only) recomputes it from
the downloaded file `2026-09.json`:

```python
import json, math

r = json.load(open("2026-09.json", encoding="utf-8"))
m = r["movers"][0]                                    # the one change that passed the rules
row = next(x for x in r["rows"] if x["id"] == m["row"])

def share(month):                                     # % of all games at the level, and its standard error
    n, total = row[month]["games"], row[month]["level_games"]
    p = n / total
    return 100 * p, 100 * math.sqrt(p * (1 - p) / total)

(a, se_a), (b, se_b) = share("previous"), share("current")
print(f"{row['name']}, {row['band']}: share {a:.2f}% -> {b:.2f}% "
      f"({row['previous']['games']:,} and {row['current']['games']:,} games)")
print(f"change {b - a:+.3f} points, relative {(b - a) / a:+.1%}, z = {(b - a) / math.hypot(se_a, se_b):.2f}")
```

It prints:

```text
Italian Game: Giuoco Piano, 1500–1799: share 1.28% -> 1.43% (1,769 and 1,879 games)
change +0.148 points, relative +11.5%, z = 3.31
```

The same numbers are on the report page: "In Lichess games of September 2026 compared with August 2026, the largest
change outside the margin was the Italian Game: Giuoco Piano at 1500–1799 (Lichess rating): its share moved from 1.28%
to 1.43% (1,769 and 1,879 games)." It is an observed change, not a cause.

## Suggested credit

> Chess Opening Scores, "Opening Report: What Moved on Lichess in September 2026", published 14 October 2026,
> https://chessopeningscores.com/reports/2026-09/. Data: https://chessopeningscores.com/data/reports/2026-09.json
> (CC0 1.0). Source games: Lichess open database (CC0).
