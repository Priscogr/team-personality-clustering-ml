# Dataset Instructions (IPIP-FFM Big Five)

The raw dataset (`~416 MB`) is not tracked in this repository due to GitHub file size limits.

## Source & Attribution
* **Dataset:** Big Five Personality Test (`IPIP-FFM-data-8Nov2018`)
* **Provider:** [Open-Source Psychometrics Project](https://openpsychometrics.org/_rawdata/)
* **Scale:** 50 items from the International Personality Item Pool (Goldberg, 1992), rated on a 1–5 Likert scale, alongside response latencies and technical metadata (`1,015,341` records, `110` features).

## Setup
1. Download `IPIP-FFM-data-8Nov2018.zip` from Open-Source Psychometrics Project.
2. Extract the CSV file into this `data/` directory as `data.csv`.
3. Run `notebooks/01_eda_and_personality_clustering.ipynb`.