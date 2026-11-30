# The Price of Winning: Exploring NIL Funding, Talent, and Performance in College Football

ISA 401 Final Project | Fall 2026 | Team 20 | Section B  
Miami University — Farmer School of Business

**Status:** R data pipeline completed and programmed validation passed. Tableau Story published to Tableau Public (link supplied by the team); recorded presentation and individual portfolio entries remain to be finalized. Source verification remains pending.

## Submission

| Item | Link |
|---|---|
| Dashboard (Tableau Public) | [The Price of Winning — Tableau Public](https://public.tableau.com/app/profile/ethan.williams2180/viz/NIL_Football_Final/ThePriceofWinning) |
| Recorded technical presentation (YouTube, unlisted) | Pending |
| Editable Tableau workbook (local copy) | [Final packaged Story workbook](tableau/NIL_Football_Final.twbx) · [Development workbook](tableau/NIL_Football.twb) |
| This repository | [GitHub](https://github.com/ethan1205-w/ISA-401-FInal) |

## Team

| Member | What I built | Portfolio project entry |
|---|---|---|
| Ethan Williams | [Confirm individual contributions] | [Add portfolio link] |
| Ryan Chaney | [Confirm individual contributions] | [Add portfolio link] |

Each member must add an individual project entry in their own words, link the repository and dashboard, and update their portfolio Skills section and business_intelligence README.

## The Question

How is estimated NIL collective funding potential associated with college football performance, and which programs produce the most wins relative to their estimated financial resources?

Athletic departments and donors want to understand whether greater resources are associated with better recruiting and on-field results. We built a team-season dataset by integrating financial estimates, game results, roster talent and recruiting information from three real-world sources rather than analyzing a prepackaged dataset. The sample consists of 25 programs ranked by estimated collective funding for the completed 2025 season. Results from 2024 provide prior-season context.

The financial variable measures estimated collective funding potential, not audited NIL expenditures or athlete payments.

## Data Sources

| Source | Link | Method | One row is | Code |
|---|---|---|---|---|
| 247Sports (NIL-NCAA estimates) | [2025 article](https://247sports.com/longformarticle/college-football-nil-collective-leaders-for-2025-ncaa-estimates-nations-top-25-spenders-241949240/) | Web scraping | Ranked program and funding estimate | [01](markdowns/01_acquire.Rmd) |
| CollegeFootballData | [API](https://collegefootballdata.com/) | API | Game, FBS team, or team-year roster talent record, depending on endpoint | [01](markdowns/01_acquire.Rmd) |
| CFBTrack | [2025 recruiting rankings](https://cfbtrack.com/recruiting/rankings/2025) | Web scraping | School recruiting class | [01](markdowns/01_acquire.Rmd) |

The supplied validation report records 25 NIL observations with acquisition_method = web_scraping. The script also contains a documented transcription fallback; if used on a future run, verify it against the original source and report the actual acquisition method. Financial estimates should be independently checked against the historical article before publication.

## Pipeline

| Step | File | What it does |
|---|---|---|
| 1. Acquire | [01_acquire.Rmd](markdowns/01_acquire.Rmd) | Scrapes financial and recruiting rankings; requests 2024–2025 game results, FBS teams and 2025 roster talent from the API |
| 2. Clean and transform | [02_clean.Rmd](markdowns/02_clean.Rmd) | Standardizes school names, matches team IDs, cleans formats, checks duplicates, filters scored games and calculates team-season statistics |
| 3. Merge | [03_merge.Rmd](markdowns/03_merge.Rmd) | Left joins the cleaned sources on team_id and season; checks row counts; calculates funding efficiency and performance changes |
| 4. Validate and summarize | [04_validate.Rmd](markdowns/04_validate.Rmd) | Checks data quality, exports validation tables, descriptive summaries, correlations, exploratory charts and regressions |

Raw files are generated in data/raw/; cleaned, merged and validation outputs are generated in data/processed/. Core data acquisition, cleaning, merging, transformation and validation are implemented in R.

## How to Reproduce

1. Clone the repository and open project.Rproj in RStudio.
2. Install the packages used in the notebooks: tidyverse, rvest, httr2, janitor, jsonlite, rmarkdown and knitr. Record the exact R and package versions used by the team with sessionInfo() before final submission.
3. Obtain a [CollegeFootballData API key](https://collegefootballdata.com/key). In the project-root .Renviron file, set CFBD_API_KEY to your own key and restart RStudio. Never commit credentials.
4. Knit the four R Markdown notebooks in numerical order, 01 through 04. Review the unmatched-school, duplicate-key, join and game-count audits.
5. After validation and independent source checks, open tableau/NIL_Football.twbx (includes the data) or import data/processed/football_final.csv into Tableau. The unpackaged workbook uses tableau/Data/football_final.csv. Use the team-season file for the main visuals. Publish the completed Story to Tableau Public and add the link under Submission.
6. The source websites can change. If acquisition fails, review the diagnostic output rather than bypassing validation.

## The Final Dataset

- Generated file: data/processed/football_final.csv
- Grain: one sampled college football program in the 2025 season.
- Shape: 25 rows, 33 columns; no missing values in the supplied CSV.
- Key: team_id and season.

| Column | Type | Description | Source |
|---|---|---|---|
| team_id | Identifier | Standardized CFBD team ID | CFBD |
| team | Character | School name | CFBD |
| conference | Character | 2025 conference | CFBD |
| season | Integer | Football season | Multiple |
| funding_rank | Integer | Rank in source financial estimate | 247Sports |
| estimated_collective_funding | Numeric | Estimated collective funding potential, USD | 247Sports |
| funding_millions | Numeric | Funding in millions of dollars | Calculated |
| spending_type | Character | Definition of financial estimate | 247Sports |
| spending_source | Character | Financial source URL | 247Sports |
| games_played | Integer | Completed games included in season | CFBD |
| wins | Integer | Games won | CFBD |
| losses | Integer | Games lost | CFBD |
| ties | Integer | Tied games | CFBD |
| win_pct | Numeric | Wins divided by games played | Calculated |
| prior_win_pct | Numeric | 2024 winning proportion | Calculated |
| win_pct_change | Numeric | 2025 minus 2024 winning proportion | Calculated |
| prior_wins | Integer | 2024 wins | CFBD |
| prior_losses | Integer | 2024 losses | CFBD |
| prior_games_played | Integer | 2024 games included | CFBD |
| win_change | Integer | 2025 minus 2024 wins | Calculated |
| points_per_game | Numeric | Mean points scored | Calculated from CFBD |
| points_allowed_per_game | Numeric | Mean points conceded | Calculated from CFBD |
| point_differential | Numeric | Mean scoring margin | Calculated from CFBD |
| team_talent | Numeric | Roster talent score | CFBD |
| recruiting_rank | Integer | Recruiting class rank | CFBTrack |
| recruiting_score | Numeric | Recruiting class score | CFBTrack |
| recruits | Integer | Recruiting class size | CFBTrack |
| cost_per_win | Numeric | Estimated funding divided by wins; undefined for zero wins | Calculated |
| wins_per_million | Numeric | Wins divided by funding in millions | Calculated |
| performance_rank | Integer | Winning percentage rank within sample; ties share rank | Calculated |
| funding_rank_minus_performance_rank | Integer | Positive values indicate better performance rank than funding rank | Calculated |
| school_label | Character | Original financial source school label | 247Sports |
| mascot | Character | Team mascot | CFBD |

## Data Issues and How We Handled Them

- Financial ranking HTML uses inconsistent formatting. The acquisition script handles grouped entries and different dollar formats, checks ranks 1–25 and reports the acquisition method.
- The roster talent API uses team rather than school in its current schema. The cleaning script supports either field.
- School names vary across sources. We normalize names and mascots, use explicit aliases and map to CFBD team IDs; unmatched and ambiguous names are audited.
- We filter completed, scored games and check season lengths. The final report shows 12 games per team in both years with no flagged counts.
- Missing contextual values are retained rather than imputed as zero. Duplicate team-season keys are checked before joining. Left joins preserve the funding sample; all five joins retained 25 rows with zero unmatched records.
- Raw inputs are preserved; the final supplied CSV has no missing values.

## Validation Table

The following results come from the supplied knitted 04_validate.html report. The reproducible checks are implemented in 04_validate.Rmd and generate validation_table.csv, validation_details.csv and validation_sample_checks.csv.

| Rule | Rows that break it | What we did |
|---|---:|---|
| Missing team-season identifier | 0 | Checked required keys |
| Duplicate team-season identifier | 0 | Checked uniqueness |
| Season is not 2025 | 0 | Checked season |
| Missing or nonpositive funding estimate | 0 | Checked financial values |
| Invalid funding rank | 0 | Checked unique ranks 1–25 |
| Unexpected financial measure | 0 | Checked definition |
| Missing source URL | 0 | Checked provenance |
| Invalid game totals | 0 | Checked wins, losses, ties and games played |
| Invalid winning percentage | 0 | Checked range and formula |
| Invalid funding per win | 0 | Checked formula |
| Invalid wins per million | 0 | Checked formula |
| Review 2025 game count | 0 | Checked 12 games |
| Review 2024 game count | 0 | Checked 12 games |
| Review tied games | 0 | Checked ties |
| Missing conference | 0 | Checked conference |
| Missing prior winning percentage | 0 | Checked historical data |
| Missing roster talent | 0 | Checked contextual data |
| Missing recruiting rank or score | 0 | Checked recruiting data |

All four dataset-level checks passed: 25 rows, complete funding ranks, preserved join row counts, and all required row-level checks passing. Internal consistency does not independently establish source accuracy.

## Findings

- Total estimated collective funding in the sample: $342.72 million; average: $13.71 million. Average 2025 winning percentage: 64.7%.
- Funding has a stronger Pearson correlation with roster talent (0.677) and recruiting score (0.644) than winning percentage (0.384) or year-over-year winning percentage change (0.093).
- Oregon leads the sample with approximately 1.038 wins per $1 million of estimated funding; Indiana follows at 0.882.
- Sampled SEC programs average $14.97 million in estimated funding and a 59.7% win rate; sampled Big Ten programs average $12.86 million and a 72.2% win rate. Sampled ACC programs average $11.84 million and a 62.5% win rate.
- The simple funding regression explains approximately 14.8% of variation in winning percentage. These are exploratory associations, not causal estimates.

## Limitations

The funding variable is a proxy for estimated collective funding potential, not actual NIL expenditures, direct revenue sharing, or individual athlete valuations. The 25-program sample is selected on funding rank and does not represent all FBS programs or entire conferences. The analysis covers one completed season, with 2024 as context only. Coaching, schedule strength and other omitted factors can influence performance. Efficiency ratios are descriptive, not financial returns or evidence of incremental wins. The source estimates and season records require independent verification before final publication.

## Final Submission Checklist

- [x] Public team repository created from course template
- [x] R acquisition, cleaning, merge and validation notebooks
- [x] Three real-world sources and two acquisition methods in the supplied run
- [x] Validation table and descriptive summaries
- [ ] Verify historical source estimates and season records
- [ ] Confirm individual contributions and add both portfolio project links
- [ ] Record R/package versions
- [x] Complete Tableau Story with team names and Team 20 on first story point; publish to Tableau Public (team-reported; public rendering still to be checked)
- [ ] Record 8–12 minute technical presentation and add unlisted YouTube link
- [ ] Each member updates portfolio project and Skills sections and business_intelligence README
- [ ] Verify dashboard/video/repository links and submit repository URL to Canvas by December 4, 2026, 11:59 PM
- [ ] Prepare 8–9 minute in-class presentation (Section B: December 9, 10:15 AM–12:15 PM, FSB 2050)
