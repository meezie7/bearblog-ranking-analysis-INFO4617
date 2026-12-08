# Bear Blog Trending: Ranking Algorithm Analysis

**INFO 4617 — Final Research Project**  
**Author:** Mia Rosner  
**Research period:** November 20–December 6, 2026

## Research Question

**To what extent does Bear Blog’s published ranking formula predict the ordering of posts in its Trending RSS feed?**

## Project Overview

This project investigates whether Bear Blog’s published ranking algorithm can accurately predict the order of posts appearing in its public Trending RSS feed.

Using Python, I collected repeated snapshots of the feed, retrieved publicly available upvote counts, reconstructed the published scoring formula, and compared the rankings predicted by that formula against the actual order of posts in the RSS feed.

The project began with an interest in the recency of posts featured in Bear Blog’s Trending feed. During preliminary research, I investigated the available data sources and the practical limitations of collecting information from the platform. The discovery of publicly accessible upvote information and a published ranking formula provided an opportunity to investigate a more specific question: how closely does the formula reproduce the observed ranking?

The final project therefore focuses on ranking accuracy rather than treating post age as a separate research question.

## Main Findings

The final dataset contains **600 observations across 30 snapshots**, representing **239 unique post URLs**. Data collection ran from November 20 through December 6, 2026.

| Measure | Result |
|---|---:|
| Exact position agreement | 54.0% (324 of 600) |
| Mean absolute rank error | 0.81 positions |
| Median absolute rank error | 0 positions |
| Pooled Spearman rank correlation | 0.956 |

The findings indicate a strong overall relationship between the predicted and observed rankings. However, the formula does not consistently reproduce every post's exact position.

The observations include repeated appearances of posts across multiple snapshots. Therefore, the 600 observations should not be interpreted as 600 independent posts.

## Published Ranking Formula

Bear Blog's published ranking formula is:

```text
Score = log10(U) + S / (B × 86,400)
```

Where:

- `U` = number of upvotes.
- `S` = seconds elapsed since January 1, 2020.
- `B` = buoyancy modifier. This analysis uses `B = 3`.
- `86,400` = number of seconds in one day.

The formula produces a score for each post. Posts are then ordered by their calculated scores to generate predicted rankings. These predicted positions are compared against the actual positions recorded in the Trending RSS feed.

## Data Sources

The project uses the following publicly accessible sources:

- [Bear Blog Discovery page](https://bearblog.dev/discover/)
- [Bear Blog Trending RSS feed](https://bearblog.dev/discover/feed/)
- Public upvote information retrieved through the `/upvote-info/` endpoint available on individual post pages.
- Bear Blog's published explanation of its ranking formula.

The primary dataset is `ranking_observations.csv`. It contains one record for each post observed during each collection snapshot, including the observed position, publication timestamp, upvote count, calculated score, predicted position, and ranking difference.

The same post may appear in multiple snapshots. These repeated observations are intentionally retained to examine ranking performance over time.

`ranking_data.csv` contains an earlier exploratory snapshot and is not the primary dataset used for the final longitudinal analysis.

## Repository Contents

| File | Description |
|---|---|
| `README.md` | Project overview and reproduction instructions |
| `proposal.md` | Research proposal for the ranking-algorithm investigation |
| `report.md` | Final written research report |
| `ranking_analysis_final.ipynb` | Final notebook containing the reproducible longitudinal analysis |
| `ranking_analysis.ipynb` | Earlier exploratory notebook retained for project history |
| `ranking_observations.csv` | Primary dataset used in the final analysis |
| `ranking_data.csv` | Earlier exploratory dataset |
| `collector.py` | Collects RSS snapshots and public upvote information and calculates predicted rankings |
| `daily_analysis.py` | Produces daily and cumulative performance summaries |
| `build_dashboard.py` | Generates the dashboard HTML |
| `ranking_comparison.png` | Exploratory ranking comparison visualization |
| `.github/workflows/` | GitHub Actions workflows for automated collection and dashboard publishing |
| `docs/` | Dashboard files published through GitHub Pages |

## Requirements

The final analysis notebook uses Python and the following packages:

```bash
pip install pandas numpy matplotlib scipy
```

The collection script additionally requires:

```bash
pip install requests feedparser beautifulsoup4
```

## Reproducing the Analysis

1. Clone or download this repository.
2. Make sure `ranking_analysis_final.ipynb` and `ranking_observations.csv` are available in the project directory.
3. Install the required notebook dependencies.
4. Open the notebook using JupyterLab, Jupyter Notebook, or VS Code.
5. Run all cells from beginning to end.

The notebook uses the included CSV dataset and does not require live requests to Bear Blog to reproduce the final analysis.

It performs data validation, recalculates predicted rankings, evaluates overall and snapshot-level performance, and generates visualizations. The original dataset is preserved.

## Running the Collector

The collection script can be run independently to retrieve additional snapshots:

```bash
python collector.py
```

This requires an internet connection and the collection dependencies listed above.

The completed study covers November 20–December 6, 2026. Running the collector again will add new observations and may change the analysis results. Additional collection is not necessary to reproduce the submitted project.

## Interactive Dashboard

A companion dashboard presents the project's ranking analysis, performance metrics, and visualizations.

**[View the Bear Blog Ranking Analysis Dashboard](https://meezie7.github.io/bearblog-ranking-analysis-INFO4617/)**

The dashboard is generated by `build_dashboard.py`, which creates `docs/index.html`. GitHub Actions automates the build and publication process through GitHub Pages.

## Methodological Notes and Limitations

- The observed ranking represents the order of entries in Bear Blog's Trending RSS feed. It is not necessarily identical to every version of the Discovery webpage.
- The published formula is reconstructed from publicly available documentation. The study does not have access to Bear Blog's internal ranking implementation.
- Repeated appearances of the same post across snapshots are retained because the study examines ranking behavior over time.
- The 600 observations are not statistically independent.
- Spearman's rank correlation measures the strength of the relationship between two rankings; it does not represent the percentage of exact position matches.
- The study is observational and cannot establish whether the published formula is the only factor affecting the feed's ordering.
- Results describe the collection period and should not be assumed to represent all future behavior of the platform.

## AI Tools Disclosure

ChatGPT was used for research-question refinement, code troubleshooting, and editorial assistance. The data collection, analysis, and findings are documented in the repository so that the work can be inspected and reproduced.
