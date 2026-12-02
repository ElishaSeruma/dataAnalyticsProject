# Data Provenance

## What sources did I use?

This project uses two Kaggle files for the analysis and two nflverse files to help identify players. All concern American football prospects or NFL players, primarily linked to the US college-to-NFL pathway. The reference files do not replace the yearly CSV as the source for production.

| Local file in data/ | Publisher and source | Coverage and purpose |
|---|---|---|
| NFL_Combine_Since_2000.csv | Isaak Sipple, [NFL Combine 2000–2026](https://www.kaggle.com/datasets/isaaksipple/nfl-combine-2000-2025) | 8,968 prospect records and 17 columns, covering 2000–2026. Supplies names, schools, positions, athletic results, DNP entries and draft information. |
| yearly_player_stats_offense.csv | Philip Hyde, [NFL Stats 2012–2025](https://www.kaggle.com/datasets/philiphyde1/nfl-stats-1999-2022) | 10,856 player-team-season-type records and 591 columns in the project snapshot, covering 2012–2025. Supplies regular-season rushing and receiving production. |
| nflverse_combine.csv | nflverse contributors, [Combine release](https://github.com/nflverse/nflverse-data/releases/tag/combine) | 8,968 records and 18 columns in the downloaded snapshot. Supplies reference prospect details and PFR IDs where available. |
| nflverse_players.csv | nflverse contributors, [Players release](https://github.com/nflverse/nflverse-data/releases/tag/players) | 24,869 rows and 39 columns in the downloaded snapshot. Provides player identity information and links between PFR and NFL GSIS IDs. It is an identity registry, not a five-season production table. |


## How did I collect the data?

I downloaded the original Combine and NFL statistics files from Kaggle. I did not collect the measurements myself. I used the publishers' descriptions to understand where the data came from and what it covered.

The Combine publisher says the dataset brings together player details, athletic test results and draft information. I could not find a full explanation of how every value was collected and cleaned, so I cannot confirm the original source of every measurement.

I also found that **the 2021 test results came from pro days because the standard Combine did not take place that year**. I included 2021 in my study, but I need to acknowledge that these players were not all tested in the same setting as the other years. I have kept those records rather than assume they are incorrect. I also cannot describe every DNP entry as someone skipping a drill at the central Combine.

The NFL Stats publisher says the data was obtained through nfl_data_py, which uses sources including nflfastR, nfldata, DynastyProcess and Draft Scout. I used the yearly file for production, but this description does not tell me exactly how each column was collected or calculated.

When I had difficulty matching players, I downloaded two reference files from nflverse. The [Combine documentation](https://nflreadr.nflverse.com/reference/load_combine.html) identifies Pro Football Reference as its source. The [player registry documentation](https://nflreadr.nflverse.com/reference/load_players.html) explains that it brings together player IDs and details from different sources, including GSIS and Pro Football Reference.

I used these files to help connect Combine records to NFL player IDs. I still used the original yearly CSV for yards and touchdowns. The reference links helped with matching, but I have not manually verified every accepted identity. Some of these datasets may also use the same original sources.

## When did I download the files?

- I downloaded the **Kaggle files on 9 October 2026**.
- I downloaded the **nflverse player registry and Combine reference on 15 November 2026**.
- I checked the current source descriptions and licence information again on **2 December 2026**.

I confirmed the download dates from my project records and file information. The screenshot shows creation dates of 9 October for the weekly Kaggle files and 15 November for the two nflverse files. The Kaggle download date also comes from my own record of downloading the datasets, rather than assuming that a file's last-modified date is its download date.

I used these links for the nflverse downloads:

- [nflverse Combine CSV](https://github.com/nflverse/nflverse-data/releases/download/combine/combine.csv)
- [nflverse Players CSV](https://github.com/nflverse/nflverse-data/releases/download/players/players.csv)

When I checked Kaggle on 2 December, it listed version 4 for the Combine dataset and version 19 for NFL Stats. I did not record the version numbers when I downloaded them, so I cannot confirm that these were the versions I originally used.

I kept the project copies in Git LFS because the source links can be updated. During preparation, I created filtered tables and new columns without overwriting the raw CSVs. One earlier Colab run used a smaller yearly file, so I kept those results separate from the later run using the full file.

## Licence and access

On 2 December 2026, Kaggle's dataset metadata displayed **CC0: Public Domain** for both datasets. This is the licence declared by the publishers, not an independent determination of rights over every upstream source.

The nflverse release repository provides public download access. A dataset-specific redistribution licence for these two downloaded release files was not confirmed in this provenance check. Public availability alone does not establish unrestricted reuse, and the licence of a loader package should not be assumed to license every upstream dataset. The release and upstream terms need confirmation before asserting redistribution permission for those files. This is an unresolved provenance item.

The data consists of public player and sports records. Public personal identifiers are used for matching, not as prediction features. Medical examinations and private interview records are not included. The analysis does not infer a medical reason for DNP.

## What population does the project represent?

The original Combine file is a selected prospect population, not every college player or everyone who entered the NFL. The project keeps RBs, WRs and TEs in the 2012–2021 Combine-year window and uses qualifying regular-season production from the first five seasons for NFL rookie cohorts 2012–2021.

The linked table has 985 prospects. The production sample has 651 accepted identities with observed qualifying totals. Unresolved identities and confirmed identities without qualifying production remain missing, not zero. Drafted prospects are represented more fully than undrafted prospects. This restricts generalisation to players outside the observed sample.

The full weekly player and team CSVs originally acquired are not inputs to the final analysis. Athletic test results come from the original Kaggle Combine file; nflverse is used to bridge identities. Field definitions and derived formulas belong in the separate data dictionary.
