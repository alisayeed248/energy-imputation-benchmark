# Gap-Aware Imputation of Building Energy Data

A benchmark of 14 imputation methods on 15-minute electricity data from five Queens College (CUNY) buildings. Interns built it at Queens College in 2025. The main finding is that the best method depends on gap length. Simple methods win on short gaps. Statistical and ML methods win on long outages.

The write-up is in `paper/`, along with extra method notes for CMA, MICE and Iterative RF.

## Data

The data is not included in this repo. Each notebook expects these folders next to it:

```
ground_truth/   # complete series, one CSV per building
iterations/     # iter_001 ... iter_050, masked CSVs per building
masks/          # iter_001 ... iter_050, boolean .npy masks per building
```

The buildings are Rosenthal Library, Queens Hall, Summit Dorm, Powdermaker, and Science Building. The target column is `Value Consumed (KWH)`.

## Methods

| Tier | Method | Notebook |
|---|---|---|
| Baseline | Linear Interpolation | [linear_interpolation.ipynb](notebooks/baselines/linear_interpolation.ipynb) |
| Baseline | Cubic Spline | [cubic_spline/](notebooks/baselines/cubic_spline/) (PDF export only) |
| Baseline | Centered Moving Average | [cma/](notebooks/baselines/cma/) |
| Baseline | LOCF | [locf.ipynb](notebooks/baselines/locf.ipynb) |
| Baseline | K Nearest Neighbors | [knn.ipynb](notebooks/baselines/knn.ipynb) |
| Baseline | Mean Imputation | [mean/](notebooks/baselines/mean/) |
| Statistical / ML | Kalman Smoothing | [kalman/](notebooks/statistical_ml/kalman/) |
| Statistical / ML | STL Decomposition | [stl/](notebooks/statistical_ml/stl/) |
| Statistical / ML | MICE ExtraTrees (n=50, n=100) | [mice_extratrees/](notebooks/statistical_ml/mice_extratrees/) (one notebook runs both) |
| Statistical / ML | Iterative Random Forest | [iterative_rf/](notebooks/statistical_ml/iterative_rf/) |
| Statistical / ML | Decision Tree | [decision_tree.ipynb](notebooks/statistical_ml/decision_tree.ipynb) |
| Neural | BRITS | [brits/](notebooks/neural/brits/) |
| Neural | SAITS | [saits/](notebooks/neural/saits/) (results only) |

`notebooks/neural/saits_lobo_experiment/` holds the separate SAITS experiment from Section 5.3 (leave-one-building-out pretraining plus an hour-of-week residual target). It is not part of the main comparison.

Some methods have one notebook per building.

`results/` holds the aggregator notebook and summary CSVs combining all methods.

## Running

```
pip install -r requirements.txt
```

Put the data folders next to a notebook and run it top to bottom. Each notebook prints per-building and per-gap-length MAE.

## Known issues

This was an intern project and hasn't been cleaned up.

- The SAITS notebook used for the paper (v2) is missing. Only its result CSVs are here, and they match Tables 1 and 2.
- Cubic spline exists only as a PDF export of its notebook. The code is readable in the PDF.

- The code defines the long-gap bucket as 96+ steps. The paper says 17+.
- Gap-bucket MAE is averaged per gap, not per timestamp. Check that all notebooks do it the same way before comparing them.
- Some notebooks don't save per-iteration results to disk. Mean, CMA, Kalman, STL, MICE, Iterative RF and BRITS do.
- The paper names two Kalman libraries. The notebooks use pykalman, so Section 3.2's mention of statsmodels is wrong.
- Each notebook repeats the same evaluation code. Pulling it into one shared module would make fixes easier.
