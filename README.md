# **nfl-ngs-raw** <a href='https://py.sportsdataverse.org'><img alt="sportsdataverse-py logo" src='https://raw.githubusercontent.com/sportsdataverse/sportsdataverse-py/main/docs/static/img/sdv-py-logo.png' align="right" width="20%" min-width="100px"/></a>

**Raw NFL Next Gen Stats JSON from nextgenstats.nfl.com, saved season by season, 2009 to the current season.**

<!-- badges: start -->

[![tests](https://img.shields.io/github/actions/workflow/status/sportsdataverse/nfl-ngs-raw/tests.yml?branch=main&label=tests&logo=github&style=for-the-badge)](https://github.com/sportsdataverse/nfl-ngs-raw/actions/workflows/tests.yml?query=branch%3Amain)
[![orphan scripts](https://img.shields.io/github/actions/workflow/status/sportsdataverse/nfl-ngs-raw/orphan_scripts.yml?branch=main&label=orphan%20scripts&logo=github&style=for-the-badge)](https://github.com/sportsdataverse/nfl-ngs-raw/actions/workflows/orphan_scripts.yml?query=branch%3Amain)
[![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-blue.svg?style=for-the-badge)](https://github.com/sportsdataverse/nfl-ngs-raw/blob/main/LICENSE)
[![Contributors](https://img.shields.io/github/contributors/sportsdataverse/nfl-ngs-raw?style=for-the-badge)](https://github.com/sportsdataverse/nfl-ngs-raw/graphs/contributors)
[![GitHub stars](https://img.shields.io/github/stars/sportsdataverse/nfl-ngs-raw?logo=github&style=for-the-badge)](https://github.com/sportsdataverse/nfl-ngs-raw)
[![X Follow](https://img.shields.io/twitter/follow/SportsDataverse?color=blue&label=%40SportsDataverse&logo=x&style=for-the-badge)](https://x.com/SportsDataverse)

<!-- badges: end -->

This repository only saves what the public Next Gen Stats web API answers. The cleaned tables are built in
[`nfl-ngs-data`](https://github.com/sportsdataverse/nfl-ngs-data) and published as
[release files](https://github.com/sportsdataverse/sportsdataverse-data/releases). To load data, start there or
with [`sportsdataverse-py`](https://py.sportsdataverse.org).

Next Gen Stats is the NFL's player-tracking product. This is an unofficial copy: the API is undocumented and can
change without notice.

## **Pipeline diagram**

```mermaid
flowchart LR
  A[nextgenstats.nfl.com/api] -->|python/ngs_0N_*_scrape.py| B[nfl-ngs-raw<br/>ngs/ JSON tree]
  B -->|raw.githubusercontent.com| C[nfl-ngs-data]
  C -->|release upload| D[sportsdataverse-data<br/>nfl_ngs_* releases]
  D --> E[sportsdataverse-py<br/>load_nfl_ngs]
```

Every push to `main` tells `nfl-ngs-data` to rebuild (`nfl_ngs_data_trigger.yml`). It passes the commit message
along, and the data side reads the seasons from its `NGS Raw Update (Start: YYYY End: YYYY)` subject, so don't
reword that subject.

## **What it produces**

| Stage | What it saves | Path under `ngs/` | First season saved |
|---|---|---|---|
| `ngs_01_schedules_scrape.py` | Season schedule | `schedules/json/{season}.json`, `schedules/parquet/ngs_schedule_{season}.parquet`, `ngs_schedule_master.parquet` | 2009 |
| `ngs_02_teams_scrape.py` | Teams | `teams/json/{season}.json` | 2013 |
| `ngs_03_statboard_scrape.py` | Weekly passing, rushing and receiving stats, and season leaders | `statboard/{stat}/{season}/{TYPE}_{week}.json` | 2016 |
| `ngs_04_leaders_scrape.py` | Leaderboards: completion, expected rushing yards and yards after catch over expected, distance, speed, time to sack | `leaders/{family}/{season}/{TYPE}_{week}.json` | 2016 |
| `ngs_05_gamecenter_scrape.py` | Game summary for each finished game | `gamecenter/{season}/{gameId}.json` | 2009 |
| `ngs_06_highlights_scrape.py` | Weekly highlight lists, then player tracking and participation for each highlight play | `highlights/list/{season}/{TYPE}_{week}.json`, `highlights/tracking/{season}/{gameId}_{playId}.json.gz`, `highlights/participation/{season}/{gameId}_{playId}.json.gz` | 2018 |

- `TYPE` is `PRE`, `REG` or `POST`. Weeks use the API's own numbers, and a file that covers a whole season uses
  `all` in place of the week.
- Seasons are the starting year: 2025 is the 2025-26 season.
- Tracking and participation exist only for plays Next Gen Stats tags as highlights. The API refuses every other play.

## **Usage**

### **Read a file without cloning**

```python
import requests

url = (
    "https://raw.githubusercontent.com/sportsdataverse/nfl-ngs-raw/main/"
    "ngs/statboard/passing/2025/REG_1.json"
)
week_one = requests.get(url, timeout=30).json()
```

For cleaned tables, use `load_nfl_ngs()` from `sportsdataverse-py` instead.

### **Run the capture**

```sh
uv sync                                                      # once
bash scripts/daily_ngs_scraper.sh                            # current season, all six stages
bash scripts/daily_ngs_scraper.sh -s 2016 -e 2025 -r false   # past seasons, skipping what is already complete
```

The script commits and **pushes** after each season. To run one stage without touching git:

```sh
PYTHONPATH=python .venv/bin/python python/ngs_03_statboard_scrape.py -s 2024 -e 2024 -r false
```

| Setting | Default | What it does |
|---|---|---|
| `NGS_RAW_SLEEP` | `0.25` | Seconds to wait after every request |
| `NGS_RAW_TIMEOUT` | `30` | Seconds before a request gives up |
| `NGS_RAW_RETRIES` | `4` | Tries per request |
| `NGS_HIGHLIGHT_SETTLE_DAYS` | `7` | Days after a week's last kickoff during which its highlight list is fetched again |

### **What is fetched again, and what is trusted**

- A week is requested only once its first game has kicked off.
- A week whose games are not all `FINAL` in the schedule is fetched again on every run.
- `-r false` trusts a file only if its week is complete and the file parses and has rows. That is what makes a long
  run safe to restart. The default is `-r true`, which fetches everything in the range again, apart from finished
  games' summaries, highlight plays already saved, and highlight lists of weeks that have settled. To fetch those
  again, run the stage by itself: `uv run python python/ngs_06_highlights_scrape.py -s 2025 -e 2025 -r true`.
- An empty answer is counted and never saved.
- If a listed highlight play is refused, the run fails, because that means access changed.

## **Repository layout**

<!-- BEGIN GENERATED: layout -->

```
nfl-ngs-raw/
├── logs/   # per-run logs (gitignored where large)
├── ngs/
│   ├── gamecenter/
│   ├── highlights/
│   ├── leaders/
│   ├── schedules/
│   ├── statboard/
│   └── teams/
├── python/   # Python pipeline stages, numbered in build order
│   ├── ngs_raw/
│   ├── ngs_01_schedules_scrape.py
│   ├── ngs_02_teams_scrape.py
│   ├── ngs_03_statboard_scrape.py
│   ├── ngs_04_leaders_scrape.py
│   ├── ngs_05_gamecenter_scrape.py
│   └── ngs_06_highlights_scrape.py
├── scripts/   # bash drivers (the daily/weekly entry points)
│   ├── _venv.sh
│   └── daily_ngs_scraper.sh
└── tests/   # test suite
    ├── test_ngs_highlights.py
    └── test_ngs_raw.py
```

<!-- END GENERATED: layout -->

## **Reports & explainers**

<!-- BEGIN GENERATED: reports -->

| Report | What it is | Last updated |
|---|---|---|
| _none yet_ | — | — |

<!-- END GENERATED: reports -->

## **Automation & status**

The capture runs once a day in season (August to February) from a SportsDataverse server. The API refuses some
networks, GitHub's hosted runners among them, so `scrape_ngs_raw.yml` runs only by hand.

<!-- BEGIN GENERATED: status -->

| workflow | schedule | last run |
|---|---|---|
| [![nfl_ngs_data_trigger.yml](https://github.com/sportsdataverse/nfl-ngs-raw/actions/workflows/nfl_ngs_data_trigger.yml/badge.svg)](https://github.com/sportsdataverse/nfl-ngs-raw/actions/workflows/nfl_ngs_data_trigger.yml) | on push / dispatch | 2026-12-25 |
| [![orphan_scripts.yml](https://github.com/sportsdataverse/nfl-ngs-raw/actions/workflows/orphan_scripts.yml/badge.svg)](https://github.com/sportsdataverse/nfl-ngs-raw/actions/workflows/orphan_scripts.yml) | on push / PR / dispatch | 2026-12-11 |
| [![scrape_ngs_raw.yml](https://github.com/sportsdataverse/nfl-ngs-raw/actions/workflows/scrape_ngs_raw.yml/badge.svg)](https://github.com/sportsdataverse/nfl-ngs-raw/actions/workflows/scrape_ngs_raw.yml) | on dispatch | never run |
| [![tests.yml](https://github.com/sportsdataverse/nfl-ngs-raw/actions/workflows/tests.yml/badge.svg)](https://github.com/sportsdataverse/nfl-ngs-raw/actions/workflows/tests.yml) | on push / PR / dispatch | 2026-12-25 |

<!-- END GENERATED: status -->

## **Consumers**

[`nfl-ngs-data`](https://github.com/sportsdataverse/nfl-ngs-data) reads this tree one file at a time over
`raw.githubusercontent.com` and publishes the `nfl_ngs_*` releases.

Related repositories:

- [nfl-ngs-data (builds and publishes the datasets)](https://github.com/sportsdataverse/nfl-ngs-data)
- [sportsdataverse-data (holds the release files)](https://github.com/sportsdataverse/sportsdataverse-data)
- [sportsdataverse-py (Python package that loads them)](https://github.com/sportsdataverse/sportsdataverse-py)

## **Stage inventory**

Every numbered stage in `python/`, in the order `scripts/daily_ngs_scraper.sh` runs them:

- `python/ngs_01_schedules_scrape.py`
- `python/ngs_02_teams_scrape.py`
- `python/ngs_03_statboard_scrape.py`
- `python/ngs_04_leaders_scrape.py`
- `python/ngs_05_gamecenter_scrape.py`
- `python/ngs_06_highlights_scrape.py`

## **Maintainer setup**

```sh
uv sync --dev
uv run pytest -q                 # offline: no test calls the API
uv run ruff check python tests
(for f in scripts/*.sh; do bash -n "$f" || exit 1; done)
```

- Don't add a schedule to `scrape_ngs_raw.yml`: two schedulers writing one tree would diverge.
- Keep `NGS Raw Update (Start: YYYY End: YYYY)` as the season commit subject.
- Each run writes `logs/nfl_ngs_raw_logfile_{season}.log` and commits it.

## **The SportsDataverse**

`nfl-ngs-raw` is part of the [SportsDataverse](https://sportsdataverse.org/), a set of
open-source packages for sports data. It holds the raw files behind the `nfl_ngs_*` datasets that the Python package loads.

| Package | Sport / Scope |
|---|---|
| [**cfbfastR**](https://cfbfastR.sportsdataverse.org/) | College football |
| [**hoopR**](https://hoopR.sportsdataverse.org/) | Men's basketball (NBA and NCAA) |
| [**wehoop**](https://wehoop.sportsdataverse.org/) | Women's basketball (WNBA and NCAA) |
| [**fastRhockey**](https://fastRhockey.sportsdataverse.org/) | Hockey (NHL and PWHL) |
| [**baseballr**](https://billpetti.github.io/baseballr/) | Baseball (MLB, MiLB, NCAA) |
| [**softballR**](https://github.com/sportsdataverse/softballR) | College softball |
| [**oddsapiR**](https://oddsapiR.sportsdataverse.org/) | Sports betting odds |
| [**recruitR**](https://recruitR.sportsdataverse.org/) | College football recruiting |
| [**usfootballR**](https://usfootballR.sportsdataverse.org/) | US soccer |
| [**cfbseedR**](https://cfbseedR.sportsdataverse.org/) · [**cfb4th**](https://cfb4th.sportsdataverse.org/) | CFB playoff simulation · fourth-down decisions |
| [**cfbplotR**](https://cfbplotR.sportsdataverse.org/) · [**sdvplotR**](https://sdvplotR.sportsdataverse.org/) · [**sportyR**](https://sportyR.sportsdataverse.org/) | Logos, colors, tables · playing surfaces |
| [**sportsdataverse-R**](https://r.sportsdataverse.org/) | Umbrella R metapackage |
| [**sportsdataverse-py**](https://py.sportsdataverse.org/) · [**sportsdataverse.js**](https://js.sportsdataverse.org/) | Python and Node.js |

See the full ecosystem at [sportsdataverse.org](https://sportsdataverse.org/).

## **Follow the [SportsDataverse](https://x.com/SportsDataverse) on X and star this repo**

[![X Follow](https://img.shields.io/twitter/follow/SportsDataverse?color=blue&label=%40SportsDataverse&logo=x&style=for-the-badge)](https://x.com/SportsDataverse)

[![GitHub stars](https://img.shields.io/github/stars/sportsdataverse/nfl-ngs-raw.svg?color=eee&logo=github&style=for-the-badge&label=Star%20nfl--ngs--raw&maxAge=2592000)](https://github.com/sportsdataverse/nfl-ngs-raw)

## **Our Authors**

- [Saiem Gilani](https://x.com/saiemgilani)
  <a href="https://x.com/saiemgilani" target="blank"><img src="https://img.shields.io/twitter/follow/saiemgilani?color=blue&label=%40saiemgilani&logo=x&style=for-the-badge" alt="@saiemgilani" /></a>
  <a href="https://github.com/saiemgilani" target="blank"><img src="https://img.shields.io/github/followers/saiemgilani?color=eee&logo=Github&style=for-the-badge" alt="@saiemgilani" /></a>

## **Citations**

To cite this data in publications, please use:

```bibtex
@misc{nfl_ngs_raw,
  author = {Gilani, Saiem},
  title = {nfl-ngs-raw: raw NFL Next Gen Stats JSON for the SportsDataverse},
  url = {https://github.com/sportsdataverse/nfl-ngs-raw},
  year = {2026}
}
```

## **License**

The data in this repository and its releases is licensed under the [Creative Commons Attribution 4.0 International license (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/); see [LICENSE](LICENSE). You may share and adapt SportsDataverse's part of it for any purpose, including commercially, as long as you give credit. Suggested credit: "Data: SportsDataverse (sportsdataverse.org), CC BY 4.0."

The license covers SportsDataverse's rights in the data: how it was collected, cleaned, joined and modeled. It doesn't grant rights a source holds itself, such as league or team names and logos or a provider's own terms, and it doesn't cover betting lines or odds that appear in the data.

How this applies to private research, commercial use and upstream providers' terms: see [DATA-USE.md](https://github.com/sportsdataverse/sportsdataverse-data/blob/main/DATA-USE.md).
