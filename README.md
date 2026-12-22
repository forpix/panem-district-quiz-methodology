# Hunger Games Quiz · Panem district methodology

[Hunger Games Quiz](https://hungergamesquiz.com/) is an independent, unofficial fan project. This is the project's public repository for the scoring method and anonymous results. Suzanne Collins and Lionsgate have no role in the quiz and do not endorse it.

**District 11 was the most common result in both samples.** It accounted for 148 of 672 visitors who started and finished within two days, and 6,279 of 29,645 assignments in an earlier archive. One sample counts visitors and the other counts assignments, so keep their totals separate.

[Take the quiz](https://hungergamesquiz.com/) · [Scoring](#how-the-quiz-chooses-a-district) · [Visitor counts](#visitors-who-started-and-finished) · [Assignment counts](#archived-assignments) · [Corrections](#corrections-and-reuse)

## Files

| Reference | JSON | CSV |
|---|---|---|
| Six traits, mode settings, weights and display rules | [Scoring parameters](data/scoring.json) | — |
| December 19–20, 2026 · 672 visitors | [Visitor data](data/finishers-2026-12-19-to-20.json) | [Visitor table](data/finishers-2026-12-19-to-20.csv) |
| Version 20 archive · 29,645 assignments | [Archive data](data/assignments-v20.json) | [Archive table](data/assignments-v20.csv) |

The JSON files describe the inclusion and grouping rules. Each CSV row carries the inclusive dates, counting unit and denominator. To reproduce `share_pct`, divide `count` by `denominator`, multiply by 100 and round to one decimal place. Rounded shares may add up to slightly more or less than 100%.

## How the quiz chooses a district

The browser scores 15 scenarios in Standard mode or eight in Quick mode. The classic pool includes Districts 1–12. The extended pool adds District 13 and the Capitol. Each answer can add points to several traits.

| Axis, in scoring order | What a choice can signal |
|---|---|
| Ambition | Seeking influence or recognition |
| Discipline | Preparing carefully and sticking to a plan |
| Systems | Reading patterns, terrain and constraints |
| Grit | Persevering through setbacks |
| Empathy | Recognizing and protecting someone in need |
| Subversion | Questioning rules or finding a way around them |

For example, facing the cameras in the opening scenario adds three points to Ambition and two to Discipline. Studying the exits adds three to Systems and one each to Discipline, Grit and Subversion. The whole set of answers determines the winner.

### 1. Normalize the six totals

For each axis, add the highest points available on that axis in each question played. Divide the player's total for that axis by this maximum, using 1 if the maximum is zero. Call the resulting six fractions `r`.

```text
spread = max(0.18, max(r) - min(r))
u[i]   = 0.12 + 0.84 × (r[i] - min(r)) / spread
```

This puts the player's six values on a common scale. The minimum spread of 0.18 keeps small differences between nearly equal traits from stretching across the full scale.

### 2. Compare the player with each eligible profile

Let `u` be the player's six values and `d` a district's six profile values. **60% of the score measures similarity in direction** and **40% measures closeness in individual values**.

```text
direction = dot(u, d) / (length(u) × length(d))
closeness = 1 - sqrt(sum((u[i] - d[i])²) / 6)
score     = 0.60 × direction + 0.40 × closeness
```

The sums run over all six traits. Length is the Euclidean length of a vector. The first term rewards a similar pattern of strengths. The second penalizes gaps even when the two profiles point in the same direction. The highest unrounded score wins.

### 3. Read the percentage on the result card

The card rescales a score relative to the highest and lowest eligible scores for that play.

```text
range   = max(0.12, highest - lowest)
display = round(52 + 44 × (score - lowest) / range)
```

The winning display value is then bounded between 84 and 97. A match percentage describes a game result. It has no statistical interpretation as a probability. The separate survival estimate is fictional. Neither number enters the tables below.

## Where the books end and the quiz begins

In *The Hunger Games*, Suzanne Collins places District 12 in the former Appalachian region. The precise borders drawn on the [schematic map](https://hungergamesquiz.com/panem-district-map) are an interpretation. We distinguish clues in the novels from details in adaptations and exhibits. The six axes, profiles, scoring weights and ally pairings are choices made for this game. See the [district guide](https://hungergamesquiz.com/all-districts-guide) for the settings behind the profiles.

## Visitors who started and finished

**December 19–20, 2026 · UTC+8 · 672 visitors.** The site's aggregate analytics recorded 805 visitors starting a quiz during these two full calendar days. Of those, 672 subsequently completed one within the same window. The ordered report applies its clean-traffic filter and counts each qualifying visitor once, even after repeat plays.

| Outcome | Visitors | Share |
|---|---:|---:|
| District 11 | 148 | 22.0% |
| District 6 | 110 | 16.4% |
| District 12 | 104 | 15.5% |
| District 13 | 55 | 8.2% |
| District 4 | 33 | 4.9% |
| District 7 | 33 | 4.9% |
| District 1 | 32 | 4.8% |
| Capitol | 30 | 4.5% |
| District 5 | 28 | 4.2% |
| District 10 | 26 | 3.9% |
| District 9 | 22 | 3.3% |
| Other results | 51 | 7.6% |
| **Total** | **672** | **100%** |

The 11 individually reported outcomes account for 621 visitors. **Other results** combines the remaining 51 across Districts 2, 3 and 8. The visitor breakdown does not give separate counts for those three districts. A missing row cannot be read as zero.

Districts 11, 6 and 12 together accounted for 362 of the 672 finishers (53.9%). Each row describes a result among qualifying finishers. Downloads, shares and guide clicks are excluded from the count.

## Archived assignments

**Saved window from November 12 through December 11, 2026 · 29,645 assignments.** This table comes from the [version 20 results archive](https://hungergamesquiz.com/district-quiz-results). The saved date range begins before this edition of the site launched on November 28. It therefore covers fewer active days than the range suggests. Repeat plays can contribute more than one assignment.

| Outcome | Assignments | Share |
|---|---:|---:|
| District 11 | 6,279 | 21.2% |
| District 12 | 6,019 | 20.3% |
| District 6 | 4,704 | 15.9% |
| District 13 | 1,839 | 6.2% |
| District 5 | 1,541 | 5.2% |
| District 7 | 1,447 | 4.9% |
| District 10 | 1,293 | 4.4% |
| District 1 | 1,238 | 4.2% |
| District 9 | 1,175 | 4.0% |
| District 4 | 1,047 | 3.5% |
| District 3 | 841 | 2.8% |
| District 2 | 831 | 2.8% |
| Capitol | 785 | 2.6% |
| District 8 | 606 | 2.0% |
| **Total** | **29,645** | **100%** |

## Limits of the data

Players chose whether to visit, finish, replay and include the extra outcomes. The samples combine quiz modes and result pools. District 13 and the Capitol cannot appear in the classic pool. The scoring design also affects the frequencies. These self-selected samples do not represent all readers, and differences in the two tables cannot establish a change in fan preferences.

## Companion pages

These pages are planned for the next website update and may return 404 until it goes live. The method and both datasets are available above.

- [About the quiz and editorial approach](https://hungergamesquiz.com/about)
- [Panem district distribution report](https://hungergamesquiz.com/panem-district-distribution-report)
- [Quiz updates](https://hungergamesquiz.com/changelog)

## Corrections and reuse

[Open an issue](https://github.com/forpix/panem-district-quiz-methodology/issues) or email [contact@hungergamesquiz.com](mailto:contact@hungergamesquiz.com). For a data correction, include the file, date window, row and calculation. For a book detail, include the title and chapter. Please leave out personal information and play histories.

The original documentation and data files in this repository are available under the [MIT License](LICENSE). The license does not extend to third-party books, films, artwork or trademarks.
