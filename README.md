# Predicting the Beginning of Subduction on Early Earth from Zircon Composition

**STAT 451 Final Project**

## Overview
This project uses machine learning to classify ancient zircon crystals from the Jack Hills region of Western Australia based on their trace element composition. The goal is to determine whether zircons formed before 3800 Ma have a chemically distinct signature that may reflect the onset of subduction tectonics on early Earth.

## Research Question
Do zircons which formed before 3800 Ma have a unique trace element composition? Which trace elements or element ratios are most important in distinguishing these zircons?

## Dataset
- **Source:** Supplementary Table 1 from Valley et al. (2026), *Nature*
- **Raw data:** 2,044 zircon analyses × 62 columns (metadata + elemental concentrations)
- **After filtering:** 177 samples retained after removing altered grains
- **Filtering criteria:** Samples removed if any of the following: `OH/O > 0.0004`, `Al > 100`, `Ca > 100`, `Fe > 100`, `Concordance > 105`, `Concordance < 95`, or `La > 0.25`

## Target Variable
Binary classification:
- `0` — zircon age > 3800 Ma (older, pre-subduction)
- `1` — zircon age ≤ 3800 Ma (younger)

## Features
| Feature | Proxy for |
|---|---|
| Al, P, δ¹⁸O, Th/U | Melted sediment |
| Ce anomaly, Eu anomaly | Redox conditions |
| Hf, Sc/Yb | Magmatic differentiation |
| La/Yb, Gd/Yb | Melt depth |
| Eu anomaly, Gd/Yb | Dissolved water content |
| Nb/Yb, Sc/Yb, U/Nb, U/Yb, Nb/Sc | Subduction vs. plume environment |

## Methods
- **(A) Logistic Regression** — baseline interpretable model
- **(B) Decision Tree** — captures non-linear relationships
- **(C) k-Nearest Neighbors** — distance-based classification

Hyperparameters are tuned using a cross-validation set; final performance is evaluated on a held-out test set.

## Expected Outcome
Pre-3800 Ma zircons are expected to reflect formation in melts with more sediment input, more dissolved water, higher oxidation, greater magmatic differentiation, shallower melt depths, and trace element ratios consistent with subduction environments. Deviations from these expectations may indicate processes unique to the Hadean Earth.

## Usage
```python
import pandas as pd
df = pd.read_csv("https://raw.githubusercontent.com/RowanGregoire/STAT451_FinalProject/main/zircon_data.csv")
```

## Reference
Valley, J.W., Blum, T.B., Kitajima, K. et al. Contemporaneous mobile- and stagnant-lid tectonics on the Hadean Earth. *Nature* 650, 636–641 (2026). https://doi.org/10.1038/s41586-025-10066-2
