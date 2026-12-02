# From the Combine to Sundays: Do Combine Drills Predict a Wide Receiver's Game Speed?

An analysis using data from the 2027 NFL Big Data Bowl. It tests whether NFL Scouting Combine drills, measured with shoulder-pad tracking sensors, can predict how fast wide receivers play in NFL games, and whether the sensors predict game speed better than the official 40-yard dash time.

## Key findings

- **Sensor top speed beats the stopwatch.** Peak speed in the 40-yard dash, as measured by the sensors, explains about a third of the differences between receivers in game top speed. The official 40 time explains about a fifth.
- **Best model:** 40 top speed plus go-route top speed. Adding more drills made predictions worse.
- **It works on new players.** Trained only on the 2023–24 draft classes, the model correctly identified Isaiah Bond as the fastest 2025 rookie in games.
- **Role matters.** Receivers who run mostly deep routes look faster in games than predicted.

## Data

The data is **not included** in this repository because the files are too large (about 2.3 GB).

Download it from the Kaggle competition page:
**https://www.kaggle.com/competitions/nfl-big-data-bowl-2027/data**

You need a free Kaggle account, and you must accept the competition rules before downloading. Unzip the files into a folder named `data/` next to the `.qmd` file:

```
Data_Bowl/
├── 09_report_data_bowl.qmd
├── 09_report_data_bowl.html
├── README.md
└── data/
    ├── combine_results.csv
    ├── combine_tracking.csv
    ├── game_tracking_2023.csv
    ├── game_tracking_2024.csv
    ├── game_tracking_2025.csv
    ├── games.csv
    ├── player_career_successes.csv
    ├── player_play.csv
    └── players.csv
```

## Files

| File | Description |
|---|---|
| `09_report_data_bowl.qmd` | Quarto source: all code and written analysis |
| `09_report_data_bowl.html` | Rendered report; open it in any browser |

## How to reproduce

1. Download the data into `data/` as described above.
2. Install the required R packages:
   ```r
   install.packages(c("tidyverse", "data.table", "knitr"))
   ```
3. Open `09_report_data_bowl.qmd` in RStudio and click **Render**.

The first render reads the large game tracking files and may take a few minutes. Later renders reuse cached results.
