# INFO 4617 — Final Project Proposal

**Mia Rosner**  
**Final project — December 2026**

# Bear Blog: Evaluating the Published Trending Ranking Formula

## 1. Research Question

**To what extent does Bear Blog’s published ranking formula predict the ordering of posts in its Trending RSS feed?**

### Purpose and motivation

Independent blogging platforms offer an alternative to highly centralized social feeds, but they still make editorial and algorithmic choices about which posts receive visibility. Bear Blog’s Discovery area includes a Trending feed that orders posts for readers. I wanted to understand how that ordering works in practice, rather than treating a ranked feed as a black box.

The project began with a related question about how recent the posts in the feed were. During preliminary collection and investigation, I found that the public RSS feed exposed post order and publication timestamps, while public post information also made upvote counts available. Bear Blog published a description of its ranking formula. Those available fields made it possible to move from describing the age of featured posts to testing whether the published formula could reproduce the observed ordering. The final project therefore evaluates the relationship between formula-based predicted ranks and the actual positions in the RSS feed.

### Audience and contribution

The project is relevant to Bear Blog users, independent bloggers, data researchers, and people interested in how discovery systems distribute attention. It offers a small, transparent case study of algorithmic ranking on an independent publishing platform. The goal is not to reverse-engineer private platform infrastructure or claim access to internal ranking code. It is to test the predictive accuracy of the formula Bear Blog makes public.

### Expected result

I expected the published formula to approximate the feed’s ordering, while allowing for some positional discrepancies. I was interested in whether it reproduced exact positions or mainly preserved the broader ordering of posts.

## 2. Data Sources and Methods

### Sources

- Bear Blog Discovery: https://bearblog.dev/discover/
- Bear Blog Trending RSS feed: https://bearblog.dev/discover/feed/
- Public post upvote information, retrieved through the `/upvote-info/` endpoint on individual Bear Blog posts.
- Bear Blog’s published explanation of its ranking formula, available through its Discovery documentation/page.

### Collection

A Python collection script retrieves the public RSS feed, parses its entries, and records the post title, URL, publication timestamp, and observed feed position. It then retrieves the publicly exposed upvote count for each post and calculates a predicted score and rank using the published formula. Each collection is stored as a snapshot in a cumulative CSV file. The final dataset contains **30 snapshots, 600 post observations, and 239 unique post URLs**, collected between November 20 and December 6, 2026. Each snapshot contains 20 posts. Repeated appearances of the same URL are retained because each appearance is a separate observation of the feed at a particular time.

### Ranking reconstruction

The project applies the published formula:

```text
Score = log10(U) + S / (B × 86,400)
```

`U` represents the post’s upvote count; `S` is the number of seconds elapsed since January 1, 2020; `B` is the buoyancy modifier (3 in this analysis); and 86,400 converts days to seconds. Posts are sorted by calculated score to produce predicted positions, which are compared with their observed RSS positions.

### Analysis

The analysis uses exact position agreement, mean absolute rank error (MAE), median absolute rank error, and Spearman’s rank correlation coefficient. Exact agreement measures how often the predicted position equals the observed position. MAE describes the average number of ranking places separating the two positions. The median describes the typical absolute error and is less affected by large discrepancies. Spearman’s rho measures how closely the two rankings move together in relative order. Results are examined across all observations and at the snapshot level.

## 3. Ethics and Feasibility

The project uses publicly accessible RSS and post-level information and does not analyze the content of posts or attempt to identify authors beyond what is already publicly displayed by the platform. The collector uses a descriptive User-Agent, request timeouts, and a short delay between requests. The RSS feed is used as the consistent observable ranking source; the project does not assume that RSS order is necessarily identical to every presentation of the Discovery webpage. Collection is limited to fields needed to compare rankings.

The principal feasibility risk was that the public Discovery webpage did not provide a reliably accessible source for automated collection during preliminary investigation. The RSS feed provided a structured alternative. A second limitation is that the public formula may not describe every implementation detail used by the platform. The analysis can evaluate how well the published formula predicts the observed RSS ordering, but cannot establish that no other factors or implementation choices affect the feed.

## AI Tools Disclosure

ChatGPT was used to help refine the research question, troubleshoot code, organize the analysis, and edit project documentation. The data collection, code execution, calculations, and interpretation are documented in the repository.
