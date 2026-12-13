# Meniscus Injuries in Professional Football

## Research question
What happens to professional football players after a serious meniscal injury in Europe’s top five leagues?

## Who could benefit from this analysis?

The analysis provides football agents with a base-rate view of how players typically recover their playing time and competitive level after a prolonged meniscal injury, supporting better-informed transfer, contract and career-planning decisions.

## Key findings

These findings describe the 158 players of the cohort (see "The
cohort" below), in the order of the questions an agent would ask:
when, at what level, how many minutes. There is no comparison
group, so they show what happened, not what the injury caused.

- **Return.** 153 of the 158 players played a league match after
  returning (96.8%, either table). The median wait for the first
  match was 12 days for the 114 who returned outside June and July
  and 73 days for the 16 who returned in June or July (medians for
  the 130 players with a dated match, `appearances`).
  
- **Level.** After the return, 75 of the 85 regular players (900+
  minutes in the top five in the 12 months before the injury)
  played at least one top-five league match (88%), but only 59
  (69%) play most of their matches there. Of the other 26, 25
  play mainly in a second or third division of a top-five country
  (15) or in a first division elsewhere (10), and for one there
  are no data (`appearances` and `player_performances`, 24 months
  after the return).
  
- **Minutes.** In the first 12 months after the return, the 77
  regular players with a measurable B (their minutes after the
  return as a share of their minutes in the 12 months before the
  injury) got back a median 63% (95% bootstrap interval 48-74%;
  the middle half of the players: 26-93%; `appearances`, 14
  leagues, no cups). 28 players (36%) regained 80% or more, 18
  (23%) reduced it to 50-79% and 31 (40%) lost it (below 50%);
  the intervals overlap, so we do not claim that more players
  lose their role than regain it. Part of the drop happens without
  an injury: the same players (69 with minutes in both years)
  played a median 83% of their baseline-year minutes a year
  earlier and 67% after the return (Q2.9).

How the measures are defined is under "Key decisions"; what the
numbers cannot show is under "Limitations".

## Notebooks

| Notebook | What it does |
|---|---|
| [`notebooks/01_data_audit.ipynb`](notebooks/01_data_audit.ipynb) | Data audit: checks what the Transfermarkt data can and cannot measure (tables, keys, coverage of matches before and after a meniscal injury). Findings are written at the end of each step. |
| [`notebooks/02_cohort.ipynb`](notebooks/02_cohort.ipynb) | Builds the cohort step by step, from 1,863 meniscal injuries to 158 players (one row per player). After every step the numbers are checked against the audit. Saves `data/processed/cohort.csv` (27 columns). |
| [`notebooks/03_data_analysis.ipynb`](notebooks/03_data_analysis.ipynb) | The analysis, in six questions: Q1 how fast players return, Q2 how much of their minutes they get back (with a benchmark from the year before), Q3 at what level they play, Q4 what differs between players (absence length, age, position), Q5 whether the results depend on our choices, Q6 who is missing from the numbers. Every question ends with an "in short" cell. It starts from `data/processed/cohort.csv`, which it never changes; two marked cells (Q2.9 and Q5.1) read the raw tables `appearances`, `games` and `player_injuries` again for a check. |

Run the notebooks in this order. `02_cohort.ipynb` writes `data/processed/cohort.csv`, which `03_data_analysis.ipynb` reads; the file is not stored in the repository.

## Data

The six CSV files (`player_injuries`, `player_performances`, `players`, `appearances`, `games`, `transfers`) are not stored in the repository. Put them in `data/`. They come from two Kaggle datasets with Transfermarkt data, both under the CC0 licence:

- [`xfkzujqjvx97n/football-datasets`](https://www.kaggle.com/datasets/xfkzujqjvx97n/football-datasets)
- [`davidcariboo/player-scores`](https://www.kaggle.com/datasets/davidcariboo/player-scores) (code: [transfermarkt-datasets](https://github.com/dcaribou/transfermarkt-datasets))

## The cohort

A serious injury is an absence of 29 days or more (Fuller et al. 2006). The cohort has one index injury per player, the earliest one.

| Step | Rule | Injuries | Players |
|---|---|---|---|
| 0 | All meniscal injuries (five labels) | 1,863 | 1,657 |
| 1 | Start and end date present | 1,838 | 1,632 |
| 2 | Both windows inside `appearances` (12 months before, 24 months after) | 1,277 | 1,164 |
| 3 | No cruciate ligament injury within 30 days | 1,248 | 1,138 |
| 4 | At least 1 minute in a top-5 league in the 12 months before | 195 | 181 |
| 5 | Absence of 29 days or more | 169 | 158 |
| 6 | One index injury per player | 158 | 158 |

## Key decisions

- **Who counts.** A serious injury is an absence of 29 days or more; one index injury per player (the earliest); injuries with a cruciate ligament injury within 30 days are excluded.
- **Groups by minutes before the injury.** Players are split by their minutes in top-5 leagues in the 12 months before the injury: 1–269, 270–899 and 900+ (about ten full matches, the regular players). The role question (Q2) is asked only for the 900+ group.
- **How "how much he plays" is measured.** B = minutes in the 12 months after the return as a share of the minutes in the 12 months before the injury, counted in the 14 domestic leagues of `appearances` (no cups). Roles by B: regained 80% or more, reduced 50–79%, lost below 50%. These cut-offs are our convention (Q5 shows how the shares change with other cut-offs).
- **Windows run from the return date.** All windows are counted from `end_date` (the end of the absence), not from the first match after it.
- **Level after the return** is the level where the player plays most of his league matches: top 5, a second or third division in a top-5 country, or a first division elsewhere. It combines `appearances` (24 months after the return) and `player_performances` (two seasons after the return season), so it is an approximation; therefore the share who played in the top five at least once is shown next to it.
- **Intervals instead of single numbers.** Shares get Wilson 95% intervals (from Q1.7 on) and the median B gets a bootstrap 95% interval (Q2.6); with groups of 26 to 85 players the notebook states what the data do not allow us to claim.
- **Checks added after the main results.** The benchmark of the year before the baseline year (Q2.9) and the sensitivity analyses (Q5, Q6) were added after the results above them were known, and are labelled that way in the notebook.
- **Players without a B stay visible.** The 8 players of the 900+ group with no league minutes in the 14 leagues are left out of B and reported separately in Q6, together with what happens if they are counted as 0%.

## Limitations

- **There is no comparison group, so the results describe, not explain.** Minutes change from year to year without any injury: the same players played a median 83% of their baseline-year minutes a year earlier and 67% after the return (69 players with minutes in both years, Q2.9). Age, squad rotation and the injury cannot be separated. The data also carry no diagnosis and no type of treatment (for example resection or repair of the meniscus), and the length of the absence is only a stand-in for severity.
- **The data do not show every player and every match.** Dates come from Transfermarkt, not from medical records, and `end_date` does not say whether it is a return to training or to a match. Minutes are counted only in 14 domestic leagues, without cups and lower divisions, and `appearances` has known coverage gaps (see `01_data_audit.ipynb`). The cohort needs a full 24 months after the return, so injuries from mid-2024 on cannot be in it, and only 158 of 1,657 players with a meniscal injury remain. Of the 85 players of the 900+ group, 8 have no league minutes after the return; counted as 0%, they move the median B from 62.8% to 56.4% (Q6). The end of a career is not measured: "no data" means either the end of a career or play outside the covered competitions.
- **The numbers are less exact than they look.** The groups are small (30, 43 and 85 players; 26 players aged 28 or older), so only large differences show. The shares by role depend on our cut-offs, and the median B ranges from 56% to 70% under other definitions (Q5, Q6); the return and the level depend on them much less. Q2.9, Q5 and Q6 were added after the main results were known.




## Environment

Python 3.14, pandas 3.0.6, numpy 2.5.3, matplotlib 3.11.2

## Status

Data audit and cohort are finished (158 players). Notebook 03 covers Q1 to Q6 and was run from top to bottom without errors; each question ends with an "in short" cell.