# Beyond the Box Score: Soccer Feature Engineering Hackathon

A feature engineering project developed for the **Soccer Feature Engineering Hackathon**, focused on designing interpretable tactical attributes from SkillCorner Open Data.

## Overview

Traditional football statistics such as possession, shots, and pass counts provide only a limited understanding of team performance. This project engineers **raw aggregated match-level features** that capture tactical behavior, spatial occupation, progression, defensive activity, and phase-of-play characteristics.

The objective is to transform event-level data into meaningful attributes that describe **how a team plays**, rather than simply summarizing match outcomes.

## Dataset

This project uses **SkillCorner Open Data** released under the MIT License.

Repository structure:

```
opendata/
└── data/
    └── matches/
        ├── <match_id>/
        │   ├── <match_id>_dynamic_events.csv
        │   └── <match_id>_phases_of_play.csv
        └── ...
```

The notebook automatically scans every match directory and processes all available matches without hardcoding match IDs.

## Feature Categories

The engineered features describe several tactical dimensions:

### Ball Progression

* Progressive actions
* Long progressions
* Final-third entries
* Penalty-area entries
* Forward and backward movement distance

### Spatial Occupation

* Channel usage
* Final, middle and defensive third occupation
* Attacking-half events
* Lateral movement

### Passing Structure

* Successful passes
* Quick passes
* High passes
* Carries
* One-touch actions

### Tactical Creativity

* Line-breaking actions
* Passing options
* Off-ball runs
* Give-and-go actions
* Runs behind the defensive line

### Defensive Behaviour

* Pressing chains
* Defensive shape
* Forced backward actions
* Possession danger reduction

### Phase-of-Play Features

* Build-up duration
* Transition duration
* Progression duration
* Final-third phase duration
* Team width and length

## Output

The notebook generates:

```
features.csv
```

Required columns:

```
match_id
team_id
feature_1
feature_2
...
```

For the provided dataset:

* 10 matches
* 2 teams per match
* 20 total rows

An additional file is also generated:

```
feature_dictionary.csv
```

which documents every engineered feature and its interpretation.

## Methodology

The pipeline performs the following steps:

1. Reads every match dynamically from the repository.
2. Loads event and phase-of-play data.
3. Groups events by team.
4. Computes raw aggregated tactical attributes.
5. Exports the final feature table.

Only **raw aggregated metrics** are used, including:

* Counts
* Totals
* Distances
* Durations
* Volumes

No machine learning models, percentages, ratios, normalized values, or embeddings are used.

## Repository Structure

```
.
├── notebook.ipynb
├── README.md
├── features.csv
├── feature_dictionary.csv
└── opendata/
```

## Future Improvements

Future work could include:

* Tactical sequence mining
* Passing network features
* Press-resistance metrics
* Team compactness measures
* Possession chain analysis
* Validation on larger multi-season datasets

## License

This project uses **SkillCorner Open Data**, distributed under the MIT License. Please refer to the original repository for licensing details.

## Author

**Trisha Rawat**

B.Tech Computer Science Engineering

Machine Learning & Data Science Enthusiast
