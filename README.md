# The Impact of NIL Spending on College Football Performance

ISA 401 Final Project | Fall 2026 | Team [number] | Section B

Miami University — Farmer School of Business

**Project status:** Data acquisition and analysis in development. The acquisition script is committed; live execution and validation are pending.

## Submission

| Item | Link |
|---|---|
| Dashboard (Tableau Public or Power BI) | Pending |
| Recorded technical presentation (YouTube, unlisted) | Pending |
| This repository | [GitHub](https://github.com/ethan1205-w/ISA-401-FInal) |

## Team

| Member | What I built | Portfolio project entry |
|---|---|---|
| Ethan Williams | To be documented | Pending |
| [Team member] | To be documented | Pending |
| [Team member] | To be documented | Pending |

Each member will add the project to their own portfolio, link to this repository and dashboard, and update their portfolio and business_intelligence README skills sections.

## The Question

To what extent is Name, Image, and Likeness (NIL) spending associated with college football team performance, and which programs achieve the greatest on-field success relative to their NIL investment?

College football programs increasingly compete for talent through athlete compensation. Understanding whether greater financial investment is associated with winning can help athletic departments and stakeholders evaluate resource allocation. Rather than using a prepackaged dataset, our team plans to integrate financial estimates, football results, and recruiting or roster data.

We will examine winning percentage, spending efficiency, and differences across conferences, with additional context from roster talent and schedule strength where available. The initial scope is the 2025 completed season, restricted to the 25 schools in the historical collective funding ranking. 2024 game results provide prior-season context. Estimated collective funding potential is a proxy, not actual football NIL spending.

## Data Sources

At least three real-world sources and two acquisition methods will be used. The following are candidate sources, not yet confirmed as successfully collected.

| Source | Link | Method | One row is | Code |
|---|---|---|---|---|
| 247Sports (historical NIL-NCAA estimates) | [2025 article](https://247sports.com/longformarticle/college-football-nil-collective-leaders-for-2025-ncaa-estimates-nations-top-25-spenders-241949240/) | Web scraping | Ranked school and estimated collective funding potential | `markdowns/01_acquire.Rmd` |
| CollegeFootballData | [API](https://collegefootballdata.com/) | API | Team-season record or game, depending on endpoint | `markdowns/01_acquire.Rmd` |
| CFBTrack | [2025 recruiting rankings](https://cfbtrack.com/recruiting/rankings/2025) | Web scraping | School recruiting class | `markdowns/01_acquire.Rmd` |

We will verify coverage, definitions, access restrictions, and comparability before finalizing sources. Player NIL valuations will not be treated as actual payments.

## Pipeline

| Step | File | What it does (planned) |
|---|---|---|
| 1. Acquire | `markdowns/01_acquire.Rmd` | Collect spending estimates, football results, recruiting and contextual data |
| 2. Clean and transform | `markdowns/02_clean.Rmd` | Standardize school names, seasons, monetary units and compensation definitions |
| 3. Merge | `markdowns/03_merge.Rmd` | Join sources at the team-season level and calculate performance metrics |
| 4. Validate and summarize | `markdowns/04_validate.Rmd` | Check data quality, unmatched records and descriptive relationships |

Raw files go in `data/raw/`; cleaned and merged files go in `data/processed/`. All core data work will be completed in R.

## How to Reproduce

Planned instructions; exact package versions and credentials will be confirmed once the pipeline is implemented.

1. Clone this repository and open `project.Rproj` in RStudio.
2. Install the packages used by the R Markdown setup chunks (anticipated: tidyverse, rvest, httr2, jsonlite, janitor).
3. Obtain a CollegeFootballData API key and store it in the local, git-ignored `.Renviron` file. Variable name: `CFBD_API_KEY`.
4. Knit the four R Markdown files in order, 01 through 04.
5. Import the final validated CSV into Tableau or Power BI.

Never commit API keys or other credentials.

## The Final Dataset

- Proposed file: `data/processed/football_final.csv`
- One row is: one college football team in one completed season.
- Rows and columns: pending acquisition and validation.

| Column | Type | Description | Source |
|---|---|---|---|
| team | Character | Standardized school name | Multiple |
| season | Integer | Football season | Multiple |
| conference | Character | Conference in that season | CollegeFootballData |
| nil_spend | Numeric | Estimated collective funding potential in dollars (proxy; not actual payments) | Spending reports |
| spending_type | Character | Estimated collective funding potential; retain definition | Spending reports |
| spending_source | Character | Source URL or citation | Spending reports |
| wins | Integer | Regular-season wins | CollegeFootballData |
| losses | Integer | Regular-season losses | CollegeFootballData |
| win_pct | Numeric | Wins divided by games played | Calculated |
| prior_win_pct | Numeric | Previous season winning percentage | CollegeFootballData |
| team_talent | Numeric | Roster talent score, where available | CollegeFootballData |
| recruiting_rank | Integer | Recruiting ranking, where available | CollegeFootballData |
| strength_of_schedule | Numeric | Schedule difficulty, where available | Football data |
| cost_per_win | Numeric | Comparable spending divided by wins; missing for zero wins | Calculated |
| wins_per_million | Numeric | Wins per million dollars of comparable spending | Calculated |

## Data Issues and How We Handled Them

Planned checks include inconsistent school names, conference realignment, missing financial estimates, duplicate team-season records, inconsistent spending definitions and failed joins. Missing spending will not be replaced with zero. We will retain source links and reporting periods and document exclusions. Actual issues and resolutions will be added after processing.

## Validation Table

The validation table will be produced in `markdowns/04_validate.Rmd`. Counts are pending execution.

| Rule | Rows that break it | What we did |
|---|---|---|
| Team-season key is unique | Pending | Investigate duplicates before merging |
| Winning percentage is between 0 and 1 | Pending | Check game totals and calculations |
| Spending is nonnegative when reported | Pending | Review source and units |
| Spending definitions and periods are comparable | Pending | Separate or exclude incompatible estimates |
| Team-season joins match expected records | Pending | Review unmatched schools and seasons |
| Cost per win is undefined for zero wins | Pending | Record as missing rather than divide by zero |

## Limitations

Actual NIL payments are not comprehensively public. Estimates may differ by methodology, reporting period and whether they include direct university revenue sharing. We will distinguish NIL spending from combined roster compensation and player market valuations. The initial financial sample covers only 25 high-ranked schools and may not represent all FBS teams. The funding estimates are based on historical booster support and need not equal actual football spending.

Winning also depends on factors such as coaching, roster talent, prior performance and schedule difficulty. Observational associations do not establish that NIL spending causes winning. Spending efficiency measures are descriptive and should not be interpreted as financial returns or proof of incremental wins.

Final findings will be added after the dataset has been validated and the dashboard completed.
