# Naive Bayes Classification – NBA Player Longevity Prediction

## Project Overview

This project builds a **Gaussian Naive Bayes classifier** to predict whether an NBA rookie will have a career lasting at least 5 years based on their first-season performance metrics. The model applies Bayes' Theorem with the "naive" assumption of feature independence — an assumption critically examined in the context of basketball statistics where inter-feature correlations are pervasive.

**Key Finding:** The model achieves **80.00% Precision** (minimizing draft busts) but only **55.42% Recall** (missing nearly half of true long-career players). It is best used as a **confirmatory tool** rather than a primary screening filter.

---

## Dataset Description

**File:** `extracted_nba_players_data.csv`

| Column | Type | Description |
|---|---|---|
| fg | Float | Field goal percentage |
| 3p | Float | Three-point percentage |
| ft | Float | Free throw percentage |
| reb | Float | Rebounds per game |
| ast | Float | Assists per game |
| stl | Float | Steals per game |
| blk | Float | Blocks per game |
| tov | Float | Turnovers per game |
| total_points | Float | Total season points |
| efficiency | Float | Player efficiency metric |
| target_5yrs | Integer (0/1) | Career >= 5 years (TARGET) |

- **Observations:** 1,340 NBA rookie seasons
- **Missing values:** None
- **Class balance:** 62.0% positive (career ≥ 5 years), 38.0% negative

---

## Environment Setup

### Requirements

- Python 3.9+
- pandas
- numpy
- scikit-learn
- seaborn
- matplotlib

### Install

```bash
pip install pandas numpy scikit-learn seaborn matplotlib
```

### Run the Notebook

```bash
jupyter notebook naive_bayes_nba.ipynb
```

---

## Classification Metrics Summary

### Final Model Performance

| Metric | Value | Scouting Interpretation |
|---|---|---|
| **Accuracy** | **63.81%** | Overall correct prediction rate |
| **Precision** | **80.00%** | 80% of predicted "hits" are actual hits — low bust rate |
| **Recall** | **55.42%** | Catches only 55% of true long-career players — many missed |
| **F1-Score** | **65.48%** | Balance between precision and recall |

### Confusion Matrix

|  | Predicted < 5yr (Bust) | Predicted >= 5yr (Hit) |
|---|---|---|
| **Actual < 5yr** | TN = 79 | FP = 23 (Draft Busts) |
| **Actual >= 5yr** | FN = 74 (Missed Talent) | TP = 92 |

### Key Feature Drivers

| Rank | Feature | Mean Difference (Δ) | Interpretation |
|---|---|---|---|
| 1 | total_points | +277.85 | Dominant signal — scoring volume drives predictions |
| 2 | fg | +2.77 | Shooting accuracy from the field |
| 3 | ft | +2.24 | Free throw accuracy |
| 4 | reb | +1.32 | Rebounding separates long-career players |
| 5 | ast | +0.56 | Playmaking contribution |

---

## Independence Assumption Violations

The Naive Bayes model assumes features are conditionally independent given the class. This assumption is **significantly violated** in our dataset:

| Feature Pair | Correlation | Severity | Why Correlated |
|---|---|---|---|
| tov ↔ total_points | 0.84 | HIGH | High-usage players both score and turnover more |
| ast ↔ stl | 0.75 | HIGH | Guards excel at both playmaking and defensive anticipation |
| ast ↔ tov | 0.75 | HIGH | Ball-handlers who create plays also take more risks |
| stl ↔ tov | 0.74 | HIGH | Active, high-involvement players do both |
| reb ↔ blk | 0.70 | MODERATE | Interior players both rebound and block shots |

**Impact:** The model double-counts shared information from correlated features, making its probability estimates overconfident while maintaining useful classification rankings.

---

## Scouting Workflow Recommendations

### When to TRUST the Model
- **As a confirmatory tool** for high-confidence draft picks (80% precision)
- **To identify high-volume producers** who are most likely to succeed
- **To flag potential busts** efficiently (77% bust-class specificity)

### When to QUESTION the Model
- **Do NOT use as sole gate** — it misses 45% of true long-career players
- **Be cautious with low-volume, high-efficiency players** — the model undervalues efficiency
- **Recognize correlation bias** — specialists may be undervalued vs. well-rounded players

### Recommended Decision Matrix

| Decision Point | Model Role | Human Override? |
|---|---|---|
| First-round draft picks | Confirmatory — validate scout impressions | Always — combine with film & character eval |
| Second-round / undrafted | Discovery — flag overlooked talent | Yes — model misses 45% of true hits |
| Trade target evaluation | Supporting — compare career probability | Yes — consider team context, coaching fit |
| Contract extension decisions | Not recommended — use career-to-date data | N/A — model uses only rookie-year stats |

---

## Repository Structure

```
3MTT-NBA-Longevity-Naive-Bayes/
├── naive_bayes_nba.ipynb              # Complete Jupyter Notebook
├── extracted_nba_players_data.csv     # Source dataset
├── README.md                          # This file
└── nb_confusion_matrix.png            # Confusion matrix heatmap
```

---

## License

This project is provided for educational and analytical purposes. No warranty is expressed or implied.
