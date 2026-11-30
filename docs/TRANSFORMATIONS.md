# Data Transformations

Data and policy filenames below refer to `outputs/project/data/`.

## Part 1

- **Sources:** `corridors.csv` keeps the original report's definitions, route lengths, and other metadata for the 24 corridors have been retained. The five published City columns contain 98 standardized scores and 22 blanks. The scores are not physical speeds or passenger counts. Archived Census CSVs identify `STC_CP:DF_CT(1.3)`, retrieved on 21 November 2026. Their population values carry a 9 February 2022 release date; the income variables carry a 13 July 2022 release date. Neither is the 2021 Census reference year or a verified release date for SDMX Version 1.3. The reference therefore uses `n.d.` with the observed version and retrieval date.
- **Active indicators:** `current_speed`, `unimproved_load`, `current_max_load`, `competitiveness` and `low_income_population_share_500m`. The length-scaled `current_ridership` is excluded because its score interpretation is uncertain under the unresolved Jane length assignments; no official error or corrected score is established. `part1_comparison_policy.json` only defines six paired comparison metrics.
- **Missing values:** The source cells remain unchanged. Minimum and mean scenarios are generated in memory from `city_source_scores.csv`, replacing blank cells with the corresponding column statistic. These replacements are neither observed values nor theoretical lower bounds.
- **Equity:** `q = sum(f_it * L_t) / sum(f_it * P_t)`, where `f_it = corridor/tract intersection area / tract area`, `L_t` is the LIM count used in the analysis, and `P_t` is the total population. This formula assumes that the population density is uniformly homogeneous within each Census Tract (CT) and references 2020 income and 2021 population/geographic data. The denominator is the total population, therefore this is a custom proxy rather than the official LIM prevalence rate. Suppressed counts are summed using complete same-tract Dissemination Area (DA) counts when available; otherwise, estimates are provided using the median of the eligible city-wide CT ratio, with the mean further tested. Estimates are marked in `equity_estimates.csv`.
- **Scaling:** City scores are retained. Equity uses `z = (q - 0.13716878222779566) / 0.02473132688714528`, fixed on the 16 main corridors.
- **Evaluation:**Regardless of cost, 16 common baseline corridors were ranked; the remaining 8 were evaluated separately, with weights and metrics in `part1_policy.json`. Two missing value methods and three schemes were summed into six weighted sums. 10,000 samples were then taken using PCG64 seed 20261121. When occurrences and rankings were made, our tolerance was `1e-12`, and the worst-case position was taken. The frequency describes the previously stated specific scenario, not the statistical confidence level.

## Part 2
Corridor 23 is fixed. BRT/LRT are conditional options (see README.md and slides).

| Scenario input | BRT | LRT |
| --- | ---: | ---: |
| Cost (CAD million) | 350 | 950 |
| Relative ridership | 1.0 | 1.2 |
| One-way saving (minutes) | 2.5 | 3.5 |

- **Score:** `E = R/C` This is our capital efficiency formula, with costs in billions of Canadian dollars; each criterion is normalized to its maximum value before weighting, and the demand needs to appear in both E and R. The fixed input is `Dirichlet(1,1,1)`. The weights are sampled 10,000 times using PCG64 with a seed of 20261122. Note that the support here is not the probability of project success.
- **Cost composition:** The share allocated in Option 1 of ECWE Table 19 is within the assumed total amount and is not a verification of the full cost of capital or the exact expense classification. The case requires an evidence-based capital estimate for each evaluated technology; the assumed totals are not verified full capital estimates.
- **Milestones:** assumed phases of 1-2, 1-2, 3-4 and 1 year total 6-9 years. The nine-year case runs January 2027 to December 2035 without extra delay buffer.

