# Pro-Wrestling-Match-Analytics

**How Do We Measure Wrestling Excellence? A Data-Driven Analysis of 40 Years of Professional Wrestling.**

Source data: `data/raw/matchratings.csv` — 500 curated top matches, 1982–2023,
with rating, date, event, promotion, match type, and winners/losers.

**Status: all 10 phases complete.**

```
Pro-Wrestling-Match-Analytics/
├── README.md
├── requirements.txt
├── data/
│   ├── raw/matchratings.csv        original, untouched
│   ├── matches.csv                 500 rows — one per match, engineered features
│   ├── wrestlers.csv               389 rows — one per wrestler, career aggregates
│   └── match_participants.csv      1,414 rows — one per match×wrestler appearance
├── results/                        every phase's output tables (CSV)
├── notebooks/
│   ├── 01_cleaning.ipynb
│   ├── 02_historical_eda.ipynb
│   ├── 03_promotion_analysis.ipynb
│   ├── 04_wrestler_analysis.ipynb
│   ├── 05_network_analysis.ipynb
│   ├── 06_greatness_index.ipynb
│   ├── 07_match_type_analysis.ipynb
│   ├── 08_era_analysis.ipynb
│   └── 09_match_prediction.ipynb
├── src/                            standalone .py version of each phase
└── dashboard/
    └── index.html                  interactive Match/Wrestler/Promotion/Era explorer
```

All notebooks execute cleanly end-to-end (verified via `jupyter nbconvert --execute`).

## Known data limitations (read before trusting any headline claim)

1. **This is a curated "best matches" list, not a random sample.** Every
   rating is ≥4.75. Every finding here describes *variation within
   excellence*, not what separates a good match from a bad one.
2. **`is_title_match` is unknown for every row, by design.** The source has
   no championship field; `card_name` mentions of "championship" are almost
   always tournament names (AJPW Champion Carnival, NWA Clash of the
   Champions), not title-match indicators.
3. **Coverage ends July 2023.** No claims about 2024–2026 are made anywhere
   in this project.
4. **PQI and WEI are one defensible weighting each**, not the only valid
   one — both are labeled as such everywhere they appear, per the original
   brief's instruction not to oversell a single scoring methodology.

## Phase-by-phase findings

**Phase 1–2 (Cleaning & Historical EDA):** Average rating is flat by decade
(4.83–5.04), but the **top 20 matches per decade average ~5.66 in the 2010s
and ~5.63 in the 2020s vs. ~5.0 in the 80s/90s** — the ceiling of "great" is
rising even where the mean of this curated list isn't. Elite-match rate
(≥5.25) goes from ~0% in the 90s/2000s to ~10–13% in the 2010s/2020s.

**Phase 3 (Promotion Quality Index):** NJPW dominates by volume (209/500
matches, 42%) but lands mid-pack on PQI (≈39/100). **NWA (82.1) and AJW
(73.3)** top the index — every match either promotion has in this list rated
≥5.0 — though both have small sample sizes (11 and 19 matches) worth reading
alongside the score, not instead of it.

**Phase 4–5 (Wrestler Analytics & Wrestling Excellence Index):** Kenny Omega
ranks #1 on WEI — a 5.13 average across 46 matches plus 12 elite-rated
matches, the highest elite-match count in the dataset — followed by Will
Ospreay and Kazuchika Okada. Small-sample standouts (Ricky Steamboat, MJF)
score well on raw average but fall in the full ranking once elite-count and
longevity are weighted in, which is by design: WEI rewards sustained
excellence, not a single great match.

**Phase 6 (Match Type Analysis):** Singles matches are 74% of the list by
volume but don't top the quality leaderboard — 2-out-of-3-falls matches
(5.45 avg, 40% elite rate) and G1 Climax finals (5.20 avg, 40% elite rate)
clearly overperform, even after controlling for participant count (+0.53
and +0.28 lift vs. baseline respectively).

**Phase 7 (Network Analysis):** The Young Bucks and Will Ospreay lead raw
"most unique opponents." The real **connectors** — high betweenness
centrality relative to average rating — are veterans like Kenta Kobashi,
Samoa Joe, Stan Hansen, Terry Funk, and Ric Flair, plus A.J. Styles and
Ricochet as the clearest "bridge, not just star" cases. Greedy modularity
found 13 communities that map onto real wrestling scenes (NJPW junior-heavy
cluster, AEW-adjacent cluster, 90s All Japan/NOAH cluster, WWE cluster,
lucha/indie cluster).

**Phase 8 (Data-Driven Eras):** PELT changepoint detection on the yearly
signal finds a genuine structural break at **2017** — elite-match rate jumps
from ~0% (2002–2016) to ~14% (2017–2023) — plus two softer, earlier breaks
(1987, 2002). Several conventional wrestling-history eras (e.g. "Ruthless
Aggression Era") do **not** show up as statistically distinct in match-quality
terms in this dataset — a genuinely useful negative finding, not just a
data-processing quirk.

**Phase 9 (Elite-Match Prediction):** Logistic Regression (AUC ≈0.86) edges
out Random Forest (≈0.84) and XGBoost (≈0.74) on this small, imbalanced
dataset (500 rows, 9% positive class) — treat all AUCs as directional. SHAP
on the XGBoost model ranks `year` and a wrestler's prior track record
(`max_prior_appearances`) as the strongest predictors, ahead of promotion
and match structure — consistent with the Phase 8 finding that the ceiling
has risen since 2017, and with elite matches disproportionately featuring
already-established performers rather than surprise breakouts.

**Phase 10 (Dashboard):** `dashboard/index.html` — a self-contained,
no-build interactive explorer (open directly in any browser) with four tabs:
Match Card (filterable fight-card view), Roster (searchable wrestler
profiles with click-through detail), Promotions (PQI bar chart + table),
and Eras (toggle between data-driven and historical-label eras).

## Reproducing

```bash
pip install -r requirements.txt
python3 src/clean.py                                # Phase 1
python3 src/phase2_historical_eda.py                # Phase 2
python3 src/phase3_promotion_quality_index.py       # Phase 3
python3 src/phase4_wrestler_analytics.py            # Phase 4
python3 src/phase7_network_analysis.py              # Phase 7 (before 5 — WEI needs it)
python3 src/phase5_wrestling_excellence_index.py    # Phase 5
python3 src/phase6_match_type_analysis.py           # Phase 6
python3 src/phase8_data_driven_eras.py              # Phase 8
python3 src/phase9_elite_match_prediction.py        # Phase 9
open dashboard/index.html                           # Phase 10
```

Or run the notebooks in `notebooks/` in numeric order (01→09); each writes
its outputs to `../results/`.
