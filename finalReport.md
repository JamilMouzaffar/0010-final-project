# Final Report: Best Neighborhood in Pittsburgh

**Team B.A.G (books, affordable, and green), Group 31**

**Runnable combined report and presentation:** [Open the notebook](combined_ranking_verified.ipynb).

---

## 1. Introduction

Our group set out to answer one question: **what is the best neighborhood in Pittsburgh?** Because "best" is subjective, each member chose one measurable submetric using public data from the Western Pennsylvania Regional Data Center (WPRDC):

- **Parks (Jiashu Zhang):** the share of each neighborhood's area covered by mapped park footprint.
- **Housing (Jamil Mouzaffar):** a 50/50 composite of affordability and price growth, based on 2012–2021 median sale prices of 1–2 unit homes by census tract.
- **Libraries (Gage Arcaro):** area-weighted access to Carnegie Library locations within 1 straight-line mile.

## 2. How we combined the metrics

We used one explicit rule so the result can be reproduced. Equal weights alone do not define how metrics with different units are combined, so the normalization is stated here:

1. **Common set.** Inner-join the three datasets by neighborhood so every metric is ranked over the same **75 neighborhoods**.
2. **Direction.** Higher park coverage, higher housing composite, and higher library proximity each score better.
3. **Ranking.** Rank each metric over the 75 neighborhoods, using average ranks for ties.
4. **Normalization.** Convert each rank to a 0–100 score: `score = 100 × (75 − rank) / 74`. Rank 1 earns 100 and rank 75 earns 0.
5. **Weights.** Average the three normalized scores with weight **1/3 each**.
6. **Rounding.** Round composites to ten decimal places only to stop floating-point noise from breaking true ties.

Overall scores are **rank-based points, not an absolute measure of quality**.

*Sensitivity check:* averaging the three originally exported 0–100 scores (a different scale) also picks Bedford Dwellings, with 80.82. That number comes from a different method, so it should not be mixed with the 84.01 main result.

## 3. Results

**Bedford Dwellings ranks first with 84.01 out of 100.**

| Rank | Neighborhood | Score | Park coverage | Housing composite | Library proximity | Park rank | Housing rank | Library rank |
|---|---|---|---|---|---|---|---|---|
| 1 | Bedford Dwellings | 84.01 | 26.63% | 80.67 | 1.33 | 9 | 6.5 | 23 |
| 2 | Bon Air | 83.33 | 12.76% | 82.00 | 1.40 | 15 | 5 | 20 |
| 3 | Allentown | 82.66 | 19.67% | 73.33 | 1.41 | 10 | 12.5 | 19 |
| 4 | Upper Hill | 82.43 | 6.14% | 72.00 | 2.62 | 26 | 15 | 1 |
| 5 | Polish Hill | 78.60 | 13.50% | 58.00 | 1.81 | 14 | 27.5 | 9 |
| 6 | Allegheny Center | 73.87 | 42.42% | 46.00 | 1.66 | 5 | 43 | 13 |
| 7 | South Side Slopes | 73.65 | 16.50% | 50.67 | 1.62 | 11 | 35.5 | 15 |
| 8 | Glen Hazel | 70.50 | 16.13% | 79.33 | 0.86 | 12 | 8.5 | 48 |
| 9 | Sheraden | 69.82 | 10.28% | 70.67 | 1.03 | 17 | 16 | 37 |
| 10 | Mount Washington | 69.37 | 14.38% | 59.33 | 1.19 | 13 | 26 | 32 |

*Library proximity = area-weighted nearby locations within 1 straight-line mile.*

![Combined top 10 ranking](combined_results/combined_top10.png)

**Why Bedford Dwellings wins.** It does not win any single submetric. It ranks 9th for parks, 6.5th for housing, and 23rd for library proximity, all among the top third of 75 neighborhoods. Its strength is balance. The individual winners are different places:

- Parks: **Hays** (56.17% coverage)
- Housing: **Homewood West** (about 95.33)
- Libraries: **Upper Hill** (about 2.62)

The top four scores (84.01, 83.33, 82.66, 82.43) are within about 1.6 points of each other, so the ordering among them depends on the chosen method and Bedford Dwellings' lead should not be overstated.

## 4. Coverage and limitations

- **Only 75 of 90 neighborhoods are compared.** The 15 excluded neighborhoods have no housing estimate under the representative-point tract assignment. They were excluded, **never scored as zero**: Allegheny West, Arlington Heights, Beltzhoover, Central Business District, Chartiers City, Chateau, Esplen, Hazelwood, Mt. Oliver, North Shore, Oakwood, South Shore, West End, Westwood, Windgap.
- **Housing** is an affordability-plus-growth composite, not a simple "high price is good" score. It uses nominal (not inflation-adjusted) 2012–2021 sale prices and an approximate tract-to-neighborhood assignment.
- **Libraries** use straight-line circles around a June 2017 snapshot of locations. Hills, bridges, walking routes, hours, services, and eligibility at specialized libraries are not included.
- **Parks** measure mapped park footprint, not tree canopy, vegetation, or accessibility.
- The result reflects these datasets, not a real-time quality-of-life ranking.

## 5. Synthesis

Each metric rewards something different. Park coverage favors neighborhoods with large green spaces, housing favors affordable places with strong growth, and library proximity favors places near several library locations. No neighborhood leads all three, so the combined ranking favors neighborhoods that do reasonably well on every dimension. Under our rule, that is **Bedford Dwellings**. A different normalization, different weights, or a different third metric could change the order, which shows that "best" depends on what a group chooses to value.

## 6. Personal conclusions

### Jamil Mouzaffar (housing)

Personally, my favorite neighborhood in the city of Pittsburgh is a split between Shady Side and North Oakland. Overall I chose my metric because one of my favorite weekend activities is taking a walk through these neighborhoods and looking at some of the impressive architecture that sprawls across the entire area, but I thought only incorporating the price of houses does a disservice to so many neighborhoods I grew up around in the city of Pittsburgh. Places like Mt Oliver and Brookline were always favorites of mine to go to as a kid so I wanted a metric that incorporated growth into the equation. Overall my opinion on the best neighborhood in Pittsburgh doesn't match the results of our findings. Overall I think if I was to attempt this again I would want to include more metrics for my findings. It is so hard to judge something solely off of 3 metrics and if want to include way more so that each neighborhood gets a fair shot at being 1.

### Jiashu Zhang (parks)

My personal preference is Downtown, especially the large park with a fountain that I visited with my teammate Jamil. I liked its greenery, spaciousness, and distinctive character. This experience influenced my decision to measure park area instead of simply counting parks. However, my data-based winner is Hays, so it differs from my personal preference. A memorable park can make a neighborhood appealing to me without that neighborhood having the highest overall park coverage. This comparison shows that my metric captures the proportion of space devoted to parks, while my personal judgment also values a park's individual features and the experience of visiting it. In a future analysis, I would consider park features and accessibility alongside area coverage.

### Gage Arcaro (libraries)

My personal favorite neighborhood is Oakland, because I live here! It didn't win by my metric, which shows that what makes me love a neighborhood isn't the same thing my numbers measure. The data can tell me where knowledge is easiest to reach, but Pitt has the Hillman library on top of being my home, which can't be beat. That gap between the numbers and my own experience is a good reminder that "best" will always be a little bit personal.
