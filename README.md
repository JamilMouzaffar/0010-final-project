# Best Neighborhood in Pittsburgh

**Team name:** B.A.G (books, affordable, and green)
**Canvas group number:** Group 31

## Project overview

We ranked Pittsburgh neighborhoods by combining park coverage, housing affordability and growth, and library proximity into one equally weighted rank-based score, and found that **Bedford Dwellings** comes out on top among the 75 neighborhoods with data for all three metrics.

## Team members and notebook ownership

| Member | Email | Submetric | Notebook |
|---|---|---|---|
| Jiashu Zhang | jiz502@pitt.edu | Parks | `Jiashu_Zhang_Parks.ipynb` |
| Jamil Mouzaffar | jam1292@pitt.edu | Housing + final report | `housing_submetric.ipynb`, combined report |
| Gage Arcaro | gra53@pitt.edu | Library proximity | `gra53_libraries.ipynb` |

**Open for the presentation:** [combined_ranking_verified.ipynb](combined_ranking_verified.ipynb). This is the combined report with runnable code, plots, and all three personal conclusions.

**Offline reading / presentation:** download and open [Presentation.html](Presentation.html) in a browser.

**Suggested speaking order:** [Presentation_Run_Order.txt](Presentation_Run_Order.txt).

**Full ranking:** [combined_neighborhood_ranking.csv](combined_neighborhood_ranking.csv).
Final report: [finalReport.md](finalReport.md)

## Datasets

| Dataset | Publisher | Used for | Link |
|---|---|---|---|
| Parks (215 features) | City of Pittsburgh | Park footprint area per neighborhood | https://data.wprdc.org/dataset/parks1 |
| Neighborhoods (90 features) | City of Pittsburgh | Neighborhood boundaries and names | https://data.wprdc.org/dataset/neighborhoods2 |
| Library Locations (19 rows, June 2017 snapshot) | Carnegie Library of Pittsburgh | Library proximity | https://data.wprdc.org/dataset/libraries |
| Housing Indicators: median 1–2 unit home sale prices by tract, 2012–2021, not inflation-adjusted | WPRDC | Housing affordability and growth | https://data.wprdc.org/dataset/housing-indicators |

Download details and file hashes are recorded in `data_sources.json`.

## How to run

1. Use the existing `parks_requirements.txt` environment.
2. Run, in any order: the parks, housing, and libraries notebooks. Each exports a `*_scores.csv`.
3. Run [combined_ranking_verified.ipynb](combined_ranking_verified.ipynb). It needs `parks_scores.csv`, `housing_scores.csv`, and `libraries_scores.csv` in the same folder.

The original Census boundary file `tl_2010_42003_tract10.zip` is included for offline housing reproduction. If it is absent, the housing notebook downloads the original Census URL.

Executed outputs are stored in all four notebooks, so GitHub can show the report and figures without running Python. Source data are frozen local snapshots; the historical dates are described in the notebooks.

## Method summary

Rank each metric over the same 75 neighborhoods (average ranks for ties), convert to `100 × (75 − rank) / 74`, and average the three scores at 1/3 each. Full details and limitations are in [finalReport.md](finalReport.md).
