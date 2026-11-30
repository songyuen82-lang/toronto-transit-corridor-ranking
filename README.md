# TRUST-Line: Drawing Toronto's Line of Best Fit

**Team S06 · Statistical Sciences Division · UTSRI × NRCI Undergraduate Case Competition (UGCC) 2026**

Zhuo Chen · Yue Tang · Yuen Song (Rain) · Zihan Cao (Dalton)

> **Recommendation:** Build **Bus Rapid Transit (BRT) on Finch Avenue East** (Yonge St → Victoria Park Ave, 7.1 km), assumed capital cost **CAD 350M** (2.1% of the CAD 16.657B ceiling). Protect space and clearances so the corridor can be converted to LRT later if demand justifies it.

📄 [Slides (PDF)](docs/S06_Presentation.pdf) · 📝 [Abstract (PDF)](docs/S06_Abstract.pdf) · 🔧 [Data transformations](docs/TRANSFORMATIONS.md) · 📚 [References](docs/REFERENCES.md)

---

## The problem

The City has 24 candidate higher-order transit corridors and has to make two decisions:

1. **Corridor selection.** Rank the candidates by need, without looking at construction cost.
2. **Technology selection.** Choose BRT, LRT or subway for the chosen corridor, within a CAD 16.657B capital ceiling and an opening deadline of 31 December 2035.

## Approach

### Part 1: Corridor ranking (multi-criteria scoring with sensitivity analysis)

- **Comparable baselines only.** 16 corridors share a common baseline and are ranked directly. The other 8 are extensions that depend on another corridor being built first, so they are scored in context and never pooled into one ranking.
- **Five need indicators** (none of them cost):
  - current speed
  - forecast load
  - current maximum load
  - competitiveness with driving
  - an **equity** proxy
- **Equity proxy built from the 2021 Census.** It is the share of low-income residents within a 500 m road catchment. Census-tract counts are split by area, then z-scored against the 16 main corridors:

  $$q_i = \frac{\sum_k a_{ik} L_k}{\sum_k a_{ik} P_k}, \qquad z_{i,\mathrm{eq}} = \frac{q_i - \bar q}{\sigma_q}$$

- **Weighted-sum score.** $S_i = \sum_j w_j z_{ij}$ is computed for 2 missing-data policies (column-minimum or column-mean) × 3 weight profiles (equal, demand, equity), giving 6 cases. The 6 cases are resampled 10,000 times with seed `20261121`.
- **Data audit.** The section lengths reported for Jane St conflict with the map. We kept the source data unchanged, dropped the length-scaled ridership indicator, and stress-tested the ranking without it.

| Correlation screen | Rank stress test |
|---|---|
| ![correlation](figures/correlation.png) | ![rank stress](figures/rank_stress.png) |

**Result:** Finch East (corridor 23) ranks **1st or 2nd in all 6 cases**. It is in the top five in 100% of paired draws, 81.8% under a broad Dirichlet weight prior, and 97.6% under balanced weights.

![weight sensitivity](figures/weight_sensitivity.png)

### Part 2: Technology selection (weighted utility with a break-even analysis)

Subway was excluded as a policy screen: no credible nine-year delivery plan or depot was established. BRT and LRT were compared on three criteria, each normalized to the best value:

$$\max_{t \in \lbrace \mathrm{BRT}, \mathrm{LRT} \rbrace} U_t = w_E E_t + w_R R_t + w_T T_t$$

where $E$ is ridership per unit of capital cost, $R$ is relative ridership and $T$ is travel-time savings.

| Policy | $(w_E, w_R, w_T)$ | BRT | LRT | Preferred |
|---|---|---|---|---|
| Equal | (1/3, 1/3, 1/3) | **0.849** | 0.814 | BRT |
| Capital efficiency | (.50, .25, .25) | **0.887** | 0.721 | BRT |
| Service benefit | (.20, .40, .40) | 0.819 | **0.888** | LRT |

The decision **switches at a capital-efficiency weight of 28.85%**. The choice is also sensitive to the normalization method: min–max scaling favours LRT.

![BRT vs LRT switch](figures/brt_lrt_switch.png)

## Reproducing the results

This replay has been tested with Python 3.12 and NumPy 2.2.6 only. It recomputes the corridor scores, the hierarchical ranking, the technology scores and the weight-sensitivity results, then checks each one against the delivered reference outputs.

```bash
python -m pip install -r requirements.txt "numpy==2.2.6"
python -X utf8 project/code/replay_final_models_v1_0.py
```

The results are written to `project/outputs/final_replay_v1.0/`. The replay uses the Census equity estimates already computed. Rebuilding the spatial overlay from scratch needs the large raw source archive, which is not included here.

## Repository layout

```
docs/          Slides, abstract, data-transformation notes, references
figures/       Key charts used in this README
datasets/      Summary tables: 24-corridor scores, technology comparison, weight sensitivity
project/
  code/        Model scripts (tiered ranking, stress tests, technology screen, final replay)
  data/        Model inputs and declared policies (weights, assumptions, constraints)
  evidence/    Census / geometry acquisition manifests and processed source tables
  outputs/     Versioned model outputs (v0.3 → v1.0)
```

The third-party source documents (City of Toronto, Metrolinx, TTC and YRRTC PDFs and web pages) are **not redistributed** in this repository. The links are in [docs/REFERENCES.md](docs/REFERENCES.md). The competition's case brief and resource package are confidential and are not included either.

## Limitations

- **Need model:** housing, growth and jobs are omitted or incomplete.
- **Capital costs:** these are partial historical references (Viva, Finch West LRT, Eglinton West). They are not a full capital estimate.
- **Delivery timeline:** route fit, utilities, fleet and commissioning are not verified, and the nine-year case has no delay buffer.
- **Future LRT conversion:** this would need its own design, approvals, funding and depot.
- **Interpreting the percentages:** the reported support values are frequencies under the stated scenarios. They are not statistical confidence levels or probabilities that the project succeeds.

## My contribution

I worked on the statistical side of the Part 1 corridor model:

- **Exploratory data analysis.** I profiled the five need indicators: coverage, means and population standard deviations, and the pattern of missing values across the 24 corridors. I also ran the Pearson correlation screen with pair-specific *n* (no off-diagonal |r| ≥ 0.7; the largest is |r| = 0.56).
- **Missing-data sensitivity.** I set up the column-minimum and column-mean substitution scenarios for the 22 blank City scores, then compared how the ranks shift under each one.
- **Robustness testing.** I ran the 10,000-draw Dirichlet weight-sensitivity analysis behind the top-five inclusion rates: 81.8% under the broad prior and 97.6% in the balanced subset. I also helped read the results as scenario frequencies rather than confidence levels.
- **Communication.** I turned the results into the ranking, correlation and robustness slides, and presented part of the analysis at the competition.

## Acknowledgements

This project was completed as a team by Team S06 (Zhuo Chen, Yue Tang, Yuen Song, Zihan Cao) for the UTSRI × NRCI Undergraduate Case Competition 2026.
