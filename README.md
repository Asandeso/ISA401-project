# How Much Does the First Overall Pick Help NFL Teams?

ISA 401 Final Project, Fall 2026, Team 18, Section A

## Submission

| Item | Link |
|------|------|
| Dashboard (Tableau Public) | https://public.tableau.com/app/profile/luke.thornton/viz/401FinalProject_17965933134370/Story1 |
| Recorded technical presentation (YouTube, unlisted) | https://youtu.be/B8d47BW6lBE |
| This repository | https://github.com/Asandeso/ISA401-project |

## Team

| Member | What they built | Portfolio entry |
|--------|-----------------|-----------------|
| Sebastian Asander | Data acquisition, cleaning, and merging in R | https://asandeso.github.io/portfolio/#nfl-first-pick |
| Luke Thornton | Tableau dashboard | https://lukethornton028.github.io/portfolio/ |

## Research Question

How much does the #1 overall NFL draft pick help the team that makes it? Using the last 40 drafts (1985 to 2024), we track each team's record from 2 years before to 5 years after the pick, compare quarterback and non-quarterback picks, check whether teams that traded for the pick did better than teams that earned it, and count which franchises have picked first most often.

## Data Sources

| Source | Acquisition method | What it provides |
|--------|--------------------|------------------|
| Wikipedia NFL draft pages (1985 to 2024) | Web scraping (`rvest`) | #1 pick, team, position, college, traded pick ("from [team]" in Notes), Pro Bowl flag |
| ESPN standings API (1983 to 2025) | API (`httr`, no key) | Wins, losses, ties, win %, points, playoff seed |
| College Football Data API | API (`httr`, key in `.Renviron`) | Pre-draft ranking and grade, conference, height, weight |

## Workflow

All data work is in `markdowns/nfl_first_pick_pipeline.Rmd`:

1. **Acquisition:** scrapes the Wikipedia draft pages and pulls ESPN and CFBD data through their APIs. Every response is cached in `data/raw/` so re-runs do not hit the sites again.
2. **Cleaning:** removes footnote marks from names, parses traded picks from the Notes column, and fills missing ties with 0.
3. **Merging:** a team crosswalk maps every historical team name (Houston Oilers, St. Louis Rams, Oakland Raiders, Washington Redskins, etc.) to one franchise code. Draft and CFBD data are joined on draft year and pick number, then joined to standings by franchise and season.
4. **Validation:** a validation table flags impossible win %, wrong game counts, wrong team counts per season, duplicates, failed joins, and name or team mismatches between sources.
5. **Summaries:** descriptive tables and exploratory plots (win % before and after the pick, QB vs non-QB, traded vs own pick, #1 picks by team).

## Final Datasets (`data/processed/`)

| File | One row per | Used for |
|------|-------------|----------|
| `team_season_panel.csv` | #1 pick x season (2 years before to 5 years after) | Main dashboard charts |
| `picks_no1.csv` | #1 pick | Player and pick details |
| `no1_by_team.csv` | Franchise | How often each team picked first |
| `validation_table.csv` | Flagged record | Data quality checks |

## Data Issues and Handling

* Browns (1996 to 1998) and Texans (before 2002) did not exist, so those seasons have no standings.
* ESPN's API is missing some 1980s team-seasons (no Buffalo 1983 to 1985, no Tampa Bay 1984 to 1985), so win % change is blank for a few early picks.
* A few seasons have game totals that do not match the schedule (missing ties in ESPN data, 2022 Bills and Bengals cancelled game). Analysis uses win %, so these are kept.
* ESPN has no playoff seeds for older seasons, so playoff status is blank for those years.
* CFBD has no record for two #1 picks (1988, 1996), so their pre-draft grade is blank.
* Pro Football Reference was the original planned source, but it blocks automated requests, so we switched to Wikipedia and ESPN.

## How to Reproduce

1. Clone this repository and open `project.Rproj` in RStudio.
2. Install packages:
   ```r
   install.packages(c("rvest", "httr", "jsonlite", "dplyr", "tidyr", "purrr",
                      "stringr", "readr", "tibble", "ggplot2"))
   ```
3. Get a free key at https://collegefootballdata.com/key, run `usethis::edit_r_environ()`, add `CFBD_API_KEY=your_key`, and restart R.
4. Open `markdowns/nfl_first_pick_pipeline.Rmd` and click Knit. Outputs are written to `data/processed/`.

`.Renviron` is listed in `.gitignore` and is never committed.
