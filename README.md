# NFL Combine and Early-Career Production

## Research question

Among running backs, wide receivers and tight ends listed in the NFL Combine dataset, how are drill results and drill participation associated with regular-season offensive production over the first five seasons after entering the NFL?

The project follows CRISP-DM. It examines scrimmage yards (rushing plus receiving yards) and offensive touchdowns (rushing plus receiving touchdowns), separately by position, for players entering the NFL between 2012 and 2021.

## Current findings

- The linked table retains 985 Combine records. The production sample contains 651 players with accepted identities and qualifying outcomes.
- Drill associations were generally weak for RBs and WRs. Some TE drills showed clearer associations, including dash time and broad jump.
- The random forest improved test RMSE over the mean baseline for RB outcomes, but not WR or TE outcomes. It did not consistently generalise beyond its strong training fit.
- DNP group differences varied by drill and position. DNP does not identify why a player did not participate.

These are exploratory findings for the selected sample, not causal effects or a reliable individual career prediction tool. Coverage is substantially lower for undrafted prospects. Full results and limitations are in the notebook and Evaluation folder.

## Main files

| File or folder | Purpose |
|---|---|
| [Data_Analytics_Project.ipynb](Data_Analytics_Project.ipynb) | Integrated CRISP-DM notebook, code, saved Colab outputs and interpretation |
| [Methodology.md](Methodology.md) | Decisions, lecturer feedback and methods |
| [01_business_understanding/](01_business_understanding/) | Question, context and scope |
| [02_data_understanding/](02_data_understanding/) | Data inspection and findings |
| [03_data_preparation/](03_data_preparation/) | Matching decisions and preparation log |
| [04_modelling/](04_modelling/) | Regression, baseline and forest approach |
| [05_evaluation/](05_evaluation/) | Results, comparisons and limitations |
| [06_deployment/](06_deployment/) | Intended use and recommendations |
| data/ | Source CSVs, tracked through Git LFS |

The analysis and evaluation are written up. Final paper preparation, personal reflection, AI declaration and a fresh top-to-bottom Colab verification remain part of submission preparation.

## Data used by the notebook

| Filename | Role |
|---|---|
| NFL_Combine_Since_2000.csv | Original prospect details, drill scores and DNP entries |
| yearly_player_stats_offense.csv | NFL production and rookie-season window |
| nflverse_combine.csv | Reference Combine identities and PFR IDs |
| nflverse_players.csv | PFR-to-GSIS player identity links |

The original Combine and yearly offense files come from [Isaak Sipple's Combine dataset](https://www.kaggle.com/datasets/isaaksipple/nfl-combine-2000-2025) and [Philip Hyde's NFL Stats dataset](https://www.kaggle.com/datasets/philiphyde1/nfl-stats-1999-2022). The reference files come from [nflverse Combine releases](https://github.com/nflverse/nflverse-data/releases/tag/combine) and [nflverse player releases](https://github.com/nflverse/nflverse-data/releases/tag/players).

Reference data confirms identities only; yards and touchdowns remain sourced from the yearly offense CSV. Other CSVs in data/ are not used by the final notebook. Source terms should be checked before further redistribution; inclusion here does not grant additional rights.

## Run in Google Colab

[Open the main notebook in Colab](https://colab.research.google.com/github/ElishaSeruma/dataAnalyticsProject/blob/main/Data_Analytics_Project.ipynb).

The notebook reads four actual CSVs from /content/data. Git LFS pointers are not usable data. In the **Colab terminal**, run:

```bash
apt-get update && apt-get install -y git-lfs

cd /content
if [ ! -d dataAnalyticsProject/.git ]; then
  GIT_LFS_SKIP_SMUDGE=1 git clone https://github.com/ElishaSeruma/dataAnalyticsProject.git
fi

cd /content/dataAnalyticsProject
git lfs install --local

git switch main &&
git pull --ff-only origin main &&
git lfs pull --include="data/NFL_Combine_Since_2000.csv,data/yearly_player_stats_offense.csv,data/nflverse_combine.csv,data/nflverse_players.csv" &&
mkdir -p /content/data &&
cp -v data/{NFL_Combine_Since_2000,yearly_player_stats_offense,nflverse_combine,nflverse_players}.csv /content/data/
```

The copy replaces same-named inputs in /content/data. Preserve any different local datasets before replacing them. If Git reports uncommitted changes or branch divergence, preserve the work rather than forcing a reset.

Reopen the notebook from GitHub after pulling: Git updates the clone on disk, not an already-open Colab notebook tab. Run the notebook from the top in a fresh runtime. The Drive mount cell is retained, but the analysis CSVs are read from /content/data rather than Drive.

## Software and reproducibility

The saved modelling run used Python 3.13.18, pandas 2.2.3, NumPy 2.4.6, scikit-learn 1.6.1, matplotlib 3.10.0 and seaborn 0.13.2. The notebook prints runtime versions so later runs can be compared.

Models use an 80/20 player split within each position and random seed 42. The forest uses 40 trees. Multiple regression, forest and the baseline are compared on the same complete-case players. DNP is not imputed, and missing production is not treated as zero. The earlier direct matching approach remains commented out as development evidence.
