# Bear Blog Trending: Evaluating the Published Ranking Formula

**Mia Rosner**  
**INFO 4617 — Final Research Project**  
**December 2026**

## Abstract

This project tests how closely Bear Blog’s published ranking formula predicts the order of posts in its public Trending RSS feed. The analysis uses 30 collected snapshots containing 20 posts each, for 600 post observations and 239 unique post URLs, collected between November 20 and December 6, 2026. For each post, the collector records its observed feed position, publication timestamp, and public upvote count, then reconstructs the score described by Bear Blog and generates a predicted rank. Predicted and observed positions are compared using exact position agreement, mean absolute rank error, median absolute rank error, and Spearman’s rank correlation. Across the pooled observations, 54.0% of predicted positions match the observed position exactly, mean absolute rank error is 0.81 places, median absolute error is zero, and Spearman’s rho is 0.956. The results indicate a strong association between the reconstructed ranking and the RSS order, although the formula does not reproduce every exact position. Because posts recur across snapshots and the RSS feed is only one observable representation of Trending, the findings are best understood as an evaluation of predictive agreement with the collected feed rather than proof of Bear Blog’s complete internal ranking process.

## 1. Introduction

Online discovery systems influence which writing, ideas, and creators receive attention. Even on independent blogging platforms, readers do not encounter every post in a neutral or chronological list. Discovery features organize posts and make some more visible than others. Understanding how these lists work is useful for readers, bloggers, and researchers interested in the design of smaller publishing communities.

This project examines Bear Blog’s Trending feed. Rather than treating its order as an opaque output, I ask whether the platform’s published ranking formula can predict the order visible in its public RSS feed. The research question is: **To what extent does Bear Blog’s published ranking formula predict the ordering of posts in its Trending RSS feed?**

The project developed from an earlier proposal asking how recent the posts in the Trending feed were. The initial idea was to measure post age over repeated collections. During preliminary research, I investigated the RSS feed, the accessibility of the Discovery page, and the information available on individual posts. The structured RSS feed exposed the observed order and publication timestamps, while publicly accessible post information exposed upvote counts. I also identified Bear Blog’s published description of its ranking formula. Together, these sources made it possible to test a more specific question: whether the published formula could reproduce the observed ranking. The research therefore evolved from describing the age of featured posts to evaluating the formula behind their ordering.

This shift does not mean the original interest in feed recency was irrelevant. Publication time is one of the inputs to the published formula. However, the final project focuses on ranking prediction rather than conducting a separate descriptive study of post age. The central contribution is a reproducible comparison between predicted and observed positions across repeated snapshots.

## 2. Background: The Published Formula

Bear Blog describes its Trending ranking using the following formula:

```text
Score = log10(U) + S / (B × 86,400)
```

In this expression, `U` is the post’s upvote count; `S` is the number of seconds elapsed since January 1, 2020; `B` is a buoyancy modifier; and 86,400 is the number of seconds in a day. The analysis uses a buoyancy value of 3, following the published formula information used for this project. The calculated scores are sorted from highest to lowest to generate predicted positions.

The logarithmic upvote term means that increases in upvotes contribute on a logarithmic scale rather than linearly: a tenfold increase in upvotes adds one to the `log10(U)` component. The time component changes according to elapsed seconds and the buoyancy parameter. Bear Blog’s explanation describes the buoyancy value as modifying the effect of time on the score. This project applies the published expression as documented; it does not independently verify the platform’s internal implementation or establish whether other factors are involved.

The formula provides a testable prediction. If it fully explains the order of the RSS feed and the available inputs are measured at the relevant time, sorting by the reconstructed score should reproduce the observed positions. Differences between the predicted and observed positions indicate where the public formula and collected feed order do not align exactly. Such differences do not, by themselves, identify their cause.

## 3. Data and Methodology

### 3.1 Data sources and collection

The primary source is Bear Blog’s public Trending RSS feed at `https://bearblog.dev/discover/feed/`. The feed supplies post entries, including titles, links, publication timestamps, and their order in the feed. The collector retrieves public upvote information from the `/upvote-info/` endpoint on individual post pages. The formula itself is based on Bear Blog’s published explanation on its Discovery page.

The Python script `collector.py` automates retrieval and stores observations in `ranking_observations.csv`. Each row represents one post in one snapshot. The dataset contains a snapshot identifier, collection timestamp, observed position, title, URL, publication timestamp, upvote count, predicted score, predicted position, signed rank difference, and absolute rank difference. The collector uses a descriptive User-Agent, request timeouts, and a short delay between requests.

The final dataset contains **30 snapshots and 600 post observations**, representing **239 unique post URLs**. Each snapshot contains 20 entries. The first recorded collection is November 20, 2026 19:57 UTC; the last is December 6, 2026 22:47 UTC. The same post can appear in multiple snapshots, so the number of observations is larger than the number of unique posts. These repeated records are retained because the research compares feed order at multiple collection times.

The sampling schedule was not a perfectly regular daily panel. The dataset contains 30 snapshots across 17 calendar dates, with collection times that vary. The analysis therefore treats each recorded snapshot as a separate observation of the feed rather than assuming uniform intervals or one observation per day.

### 3.2 Reconstructing predicted ranks

For each row, the analysis uses the upvote count and the publication timestamp to calculate the formula’s score. The elapsed-time value is measured from January 1, 2020, using the timestamp information available in the dataset. Posts are sorted by predicted score in descending order to produce predicted positions from 1 through 20. These positions are compared with the observed RSS positions recorded by the collector.

The final notebook, `ranking_analysis_final.ipynb`, loads the included CSV rather than relying on a live request to Bear Blog. It validates the data, recalculates the formula and predicted ranks, compares the recalculated values with the collector’s stored values, and computes the evaluation metrics. This design separates reproducing the analysis from collecting new data: a reader can rerun the submitted analysis using the repository’s CSV even if the live feed later changes or becomes unavailable.

### 3.3 Evaluation measures

Four measures describe different aspects of agreement. **Exact position agreement** is the share of observations for which predicted and observed positions are identical. **Mean absolute rank error (MAE)** is the average absolute difference, in places, between predicted and observed positions. **Median absolute rank error** is the median of those absolute differences and describes the middle observation. **Spearman’s rank correlation coefficient** measures the strength and direction of the monotonic association between predicted and observed positions.

These measures are complementary. Exact agreement is strict: a post predicted at position 2 but observed at position 3 is not an exact match. MAE describes the size of positional errors. The median can remain low even when a smaller number of observations have larger errors. Spearman’s rho captures whether the two rankings generally move together, even if individual positions differ. A high rho should not be interpreted as an equivalent percentage of exact matches.

The pooled statistics summarize all 600 post appearances. Snapshot-level measures are also important because ranking performance can vary over time. Since the same URLs can recur and observations within a snapshot belong to the same feed, the pooled rows are not independent observations. The pooled metrics are descriptive summaries of this collected dataset, not estimates based on 600 independent posts.

## 4. Results

Across all 600 observations, **324 positions matched exactly**, producing an exact agreement rate of **54.0%**. The mean absolute rank error was **0.81 positions**, while the median absolute rank error was **0 positions**. The pooled Spearman correlation was **ρ = 0.956**.

Taken together, the results show a strong overall relationship between the formula-based ranking and the observed RSS order. The correlation indicates that posts assigned higher predicted positions generally also appear nearer the top of the feed. The MAE of less than one position indicates that, averaged across all appearances, predicted and observed positions are close. The median absolute error of zero means at least half of the observations have no positional difference. At the same time, only 54.0% of appearances match exactly, so a substantial portion of posts occupy a different position than predicted.

The difference between the correlation and exact-match rate is important. Spearman’s rho can remain high when the overall ordering is similar but some posts are shifted by one or more positions. Exact position agreement is a stricter test. The formula therefore appears more successful at approximating the relative order of the feed than at reproducing every exact position.

Snapshot-level performance varies. Exact position agreement ranges from **10%** in the least exact snapshot to **100%** in the most exact snapshot. The snapshot with the lowest mean absolute error has an MAE of **0.00**, while the highest snapshot-level MAE is **2.40** positions. The range shows that the relationship is not identical at every collection time. Some snapshots closely match the reconstructed ranking, while others show more positional movement. This variation is one reason the longitudinal dataset is more informative than the original single-snapshot comparison.

The largest absolute rank difference in the pooled dataset is 16 positions. Such a large discrepancy is unusual relative to the median of zero, but it demonstrates why reporting only a correlation coefficient would be incomplete. A small number of substantial differences can coexist with a strong overall rank association. The notebook includes snapshot-level summaries and discrepancy-focused outputs so these cases can be examined rather than hidden by an aggregate statistic.

## 5. Discussion

The findings support a qualified conclusion: Bear Blog’s published ranking formula is a strong approximation of the overall ordering in the Trending RSS feed, but it does not consistently reproduce exact positions. The pooled Spearman correlation of 0.956 suggests that the formula captures much of the relative ordering observed in the feed. The exact agreement rate of 54.0%, however, shows that the predicted and observed lists are not identical.

This distinction matters for interpreting algorithmic transparency. A published formula can provide a meaningful explanation of how a ranking is intended to work without necessarily allowing an outside observer to reproduce every displayed position. In this case, the formula provides a strong predictive baseline. It explains much of the broad order, but the remaining differences mean the public description should not be treated as a complete specification of every observed RSS position.

The data do not establish why discrepancies occur. Potential explanations could include timing differences between when upvote counts are retrieved and when the RSS snapshot is collected, details not included in the public formula description, or differences between the RSS feed and other Discovery interfaces. These are possibilities for further investigation, not conclusions demonstrated by the current dataset. The project does not have access to internal platform code or server-side ranking decisions, so it cannot distinguish among these explanations.

The snapshot variation also suggests that one-time validation would provide an incomplete picture. Some collections show near-perfect agreement, while others show more divergence. Repeated observation reveals that predictive accuracy is not constant across the study period. The data support describing this variability, but the irregular collection intervals and finite observation window do not support a claim about a stable long-term pattern beyond the dates studied.

## 6. Limitations

Several limitations shape the interpretation. First, the observed ranking is the order of entries in the public Trending RSS feed. It is not necessarily identical to the ordering, display, or filtering of the Discovery webpage at every moment. Direct automated access to the webpage was not consistently available during preliminary investigation, so the RSS feed became the consistent observable source.

Second, the analysis reconstructs a public formula rather than inspecting Bear Blog’s internal implementation. The public description may omit additional implementation details. The study can test whether the published expression predicts RSS order, but it cannot prove that the expression is the only mechanism used.

Third, the dataset contains repeated observations of posts. The 600 rows represent appearances across snapshots, not 600 unique posts or statistically independent cases. The same post can contribute multiple observations. This is appropriate for tracking feed behavior over time, but it limits interpretations that assume independent sampling.

Fourth, collection times are irregular. Although there are 30 snapshots over the 17-day date range, the observations are not evenly spaced. Snapshot-level comparisons are therefore descriptive and should not be interpreted as a regularly sampled time series.

Fifth, the analysis depends on public upvote information being available and correctly associated with each post at collection time. Changes between retrieval of the RSS feed and retrieval of upvote counts could contribute to differences. The current dataset does not isolate such timing effects.

Finally, the project focuses on ranking positions and does not analyze post content, author characteristics, reader behavior, or the effects of ranking on engagement. It also does not establish causation. The results describe agreement between a reconstructed formula and an observed feed, not the social or editorial consequences of the ranking system.

## 7. Conclusion

This project asked whether Bear Blog’s published ranking formula predicts the ordering of posts in its Trending RSS feed. Across 30 snapshots and 600 post appearances, the reconstructed formula achieved 54.0% exact position agreement, an MAE of 0.81 positions, a median absolute error of zero, and a pooled Spearman correlation of 0.956. These results indicate a strong overall relationship between predicted and observed order, while also showing that exact positions frequently differ.

The most defensible conclusion is that the published formula is a strong approximation of the Trending RSS ranking, but not a complete reproduction of every observed position. The analysis demonstrates both the value and the limits of evaluating a platform’s public algorithm description using external data. A formula can explain much of a ranked feed’s structure without accounting for every detail visible in the final output. Future work could investigate the timing of upvote retrieval, compare RSS order with the webpage when consistently accessible, and extend the collection period. Within the scope of this study, however, the evidence supports a clear answer: the published formula predicts the broad ordering well, but does not consistently predict exact rank placement.

## References and project resources

- Bear Blog. “Discovery.” https://bearblog.dev/discover/
- Bear Blog. “Trending RSS feed.” https://bearblog.dev/discover/feed/
- Bear Blog documentation and published ranking-formula explanation, accessed during project research.
- Rosner, M. (2026). *Bear Blog Trending: Ranking Algorithm Analysis* [project repository]. https://github.com/meezie7/bearblog-ranking-analysis-INFO4617
- Project dashboard: https://meezie7.github.io/bearblog-ranking-analysis-INFO4617/

## AI tools disclosure

ChatGPT assisted with research-question refinement, code troubleshooting, analysis organization, and editorial revision. The dataset, collection script, notebook, and reported calculations are included in the project repository for inspection and reproducibility.
