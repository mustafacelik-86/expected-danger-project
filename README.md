# Expected Danger Model (Action-Based Passing Value)

This project implements an **Expected Danger (xD)** model using Wyscout event data.
The goal is to quantify how much danger a pass creates, not based on its final
location alone, but on its short-term contribution to scoring opportunities.

Unlike position-based Expected Threat (xT) models, this approach evaluates
**actions** by estimating:
1. The probability that a pass is followed by a shot within 15 seconds
2. The probability that such a shot results in a goal

The product of these probabilities defines the Expected Danger of a pass.

---

## Methodology

- Event-level data from the English Premier League (Wyscout)
- Logistic regression to model the probability of a shot within 15 seconds
- Linear regression to model the probability of a goal given a shot
- Non-linear feature engineering using start/end pass coordinates
- Player-level aggregation and per-90 normalization
- Role-based comparisons (Defenders, Midfielders, Forwards)

Raw Wyscout data is excluded due to licensing restrictions.

---

## Key Findings

- Creative defenders such as **Trent Alexander-Arnold** generate Expected Danger
  levels comparable to midfield creators.
- **Rúben Dias** ranks extremely high in Expected Danger despite a relatively
  low volume of danger passes, highlighting efficiency over volume.
- Among midfielders, **Mateo Kovačić** stands out by ranking second in Expected
  Danger per 90 while remaining mid-ranked in danger pass volume.
- Traditional finishers (e.g. pure strikers) tend to show lower Expected Danger
  from passing, reflecting role specialization rather than underperformance.

---

## Contents

- `notebook/` – full modelling pipeline (data processing → modelling → evaluation)
- `report/` – short analytical report with visualizations and interpretations
- `figures/` – key plots used in the analysis

---

## Why This Matters

Expected Danger complements xT by capturing:
- Backward and lateral passes that shift defensive structures
- Contextual value of actions rather than static field positions
- Differences between volume-based and efficiency-based creators

This makes it particularly useful for player profiling and recruitment analysis.

---

## Disclaimer

This project is for educational and analytical purposes.
Wyscout data is not included.
