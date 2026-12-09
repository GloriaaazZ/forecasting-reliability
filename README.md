
# Forecasting Reliability under Distribution Shift

**An empirical study of multi-horizon physiological time-series forecasting, predictive reliability, and uncertainty calibration.**

## Overview

Accurate time-series forecasting does not necessarily imply reliable forecasting, particularly when models are applied to populations or environments that differ from their training data.

This project investigates the reliability of physiological time-series forecasting under cross-cohort distribution shift using real-world intensive care unit (ICU) data.

Beyond conventional point forecasting accuracy, the study examines how missing observations, physiological variability, temporal dynamics, and distribution shift affect predictive errors and uncertainty calibration.

## Research Questions

- How well do baseline forecasting models generalize across different patient cohorts?
- Does aggregate forecasting accuracy conceal heterogeneous prediction errors?
- How do missingness, physiological variability, and temporal dynamics influence forecasting reliability?
- Can adaptive prediction intervals improve uncertainty estimation across heterogeneous physiological conditions?
- To what extent can target-cohort recalibration improve calibration and interval efficiency under distribution shift?

## Dataset

The study uses the publicly available PhysioNet/Computing in Cardiology Challenge 2019 dataset.

[PhysioNet Challenge 2019 Dataset](https://physionet.org/content/challenge-2019/1.0.0/)

The forecasting task is constructed using five physiological variables:

| Variable | Description |
|---|---|
| HR | Heart Rate |
| Resp | Respiratory Rate |
| MAP | Mean Arterial Pressure |
| O2Sat | Oxygen Saturation |
| SBP | Systolic Blood Pressure |

Heart rate is selected as the forecasting target.

### Forecasting Configuration

| Parameter | Configuration |
|---|---|
| Lookback Window | 12 hours |
| Forecast Horizon | 6 hours |
| Sliding Window Stride | 1 hour |
| Forecasting Strategy | Multi-horizon forecasting |
| Data Partitioning | Patient-level separation |

### Processed Dataset

| Dataset | Patients | Forecasting Windows |
|---|---:|---:|
| Training | 12,321 | 248,838 |
| Validation | 2,654 | 54,954 |
| Internal Test | 2,640 | 53,615 |
| External Test | 15,838 | 304,908 |
| **Total** | **33,453** | **662,315** |

The source and external cohorts are derived from the two training sets provided by PhysioNet.

## Methodology

### Baseline Forecasting

Four forecasting approaches are evaluated:

- Persistence
- Historical Mean
- Linear Regression
- Gradient Boosting

Model performance is assessed using Mean Absolute Error (MAE), Root Mean Squared Error (RMSE), and horizon-specific forecasting errors.

### Distribution Shift and Reliability

Forecasting reliability is investigated through:

- Cross-cohort distribution comparisons
- Feature and target distribution shift
- Missingness analysis
- Residual distribution analysis
- Physiological variability stratification
- Temporal dynamics stratification
- Patient-level robustness analysis
- Extreme forecasting error analysis

These analyses examine whether aggregate performance metrics adequately represent reliability across heterogeneous physiological conditions.

### Uncertainty Quantification and Calibration

The uncertainty analysis investigates:

- Empirical residual-based prediction intervals
- Conformal prediction approaches
- Patient-sampled calibration
- Adaptive error-scale modeling
- Conditional coverage analysis
- Target-cohort recalibration
- Coverage-efficiency trade-offs

Patient-level separation is maintained between model development, calibration, and evaluation partitions.

## Key Findings

### Baseline Forecasting Performance

| Model | Internal MAE | External MAE | Internal RMSE | External RMSE |
|---|---:|---:|---:|---:|
| Persistence | 6.8035 | 6.7749 | 9.9577 | 10.1188 |
| Historical Mean | 7.4458 | 7.4974 | 10.2639 | 10.5198 |
| Linear Regression | 6.3363 | 6.4262 | 8.9467 | 9.1784 |
| Gradient Boosting | 6.3012 | 6.3943 | 8.8981 | 9.1521 |

Gradient Boosting achieves the lowest aggregate forecasting errors among the evaluated models.

However, relatively small changes in aggregate performance do not necessarily imply consistent reliability across physiological conditions.

### Heterogeneous Forecasting Reliability

Forecasting errors increase substantially under higher physiological variability and more challenging temporal conditions.

Missingness, physiological variability, and temporal dynamics reveal reliability differences that are not fully captured by aggregate MAE and RMSE.

These findings highlight the importance of evaluating forecasting performance beyond population-level averages.

### Adaptive Uncertainty Estimation

Adaptive prediction intervals improve the allocation of uncertainty across heterogeneous forecasting conditions.

For Gradient Boosting at the nominal 90% coverage level, external evaluation results show:

| Method | Empirical Coverage | Mean Interval Width (bpm) |
|---|---:|---:|
| Source Fixed | 90.22% | 27.8355 |
| Source Adaptive | 90.36% | 27.1358 |
| Target Fixed | 89.98% | 27.5724 |
| Target Adaptive | 90.01% | 26.7878 |

Target-adaptive calibration achieves empirical coverage close to the nominal level while reducing mean prediction interval width by approximately 3.76% relative to source-fixed calibration.

### Conditional Coverage

For Gradient Boosting, adaptive calibration substantially reduces coverage disparities across physiological variability groups.

| HR Variability Group | Fixed Coverage | Adaptive Coverage |
|---|---:|---:|
| Lowest Quartile | 95.78% | 91.15% |
| Highest Quartile | 81.13% | 89.54% |

Adaptive intervals allocate narrower prediction intervals to relatively stable physiological conditions and wider intervals to more challenging conditions.

These results demonstrate that satisfactory marginal coverage can coexist with substantial conditional miscalibration.

## Repository Structure

```text
forecasting-reliability/
├── notebooks/
│   ├── 01_data_exploration.ipynb
│   ├── 02_data_preprocessing.ipynb
│   ├── 03_baseline_models.ipynb
│   ├── 04_distribution_shift.ipynb
│   └── 05_uncertainty_calibration.ipynb
├── results/
│   ├── baselines/
│   ├── distribution_shift/
│   └── uncertainty_calibration/
├── requirements.txt
├── .gitignore
└── README.md
```

## Research Workflow

| Notebook | Research Component |
|---|---|
| 01 — Data Exploration | Dataset characterization and exploratory analysis |
| 02 — Data Preprocessing | Patient-level partitioning, imputation, normalization, and forecasting window construction |
| 03 — Baseline Models | Model development and multi-horizon forecasting evaluation |
| 04 — Distribution Shift | Cross-cohort generalization and heterogeneous reliability analysis |
| 05 — Uncertainty Calibration | Prediction intervals, adaptive calibration, conditional coverage, and recalibration |

Detailed experimental analyses, visualizations, and methodological discussions are provided throughout the notebooks.

## Reproducibility

### Environment

The original experiments were conducted using:

- Python 3.13.14
- Windows
- Jupyter Notebook
- NumPy
- Pandas
- SciPy
- Scikit-learn
- Matplotlib
- Seaborn

The complete original Python environment specification is provided in `requirements.txt`.

Install the dependencies using:

```bash
python -m pip install -r requirements.txt
```

The environment specification includes platform-specific dependencies. Adjustments may be necessary when reproducing the experiments on other operating systems.

### Data Preparation

Download the original dataset from PhysioNet and organize the raw files as follows:

```text
data/
└── raw/
    ├── training_setA/
    └── training_setB/
```

Execute the notebooks sequentially from Notebook 01 to Notebook 05.

Processed datasets, trained models, and experimental results are generated locally during execution.

Raw data, processed patient-level datasets, individual prediction records, and trained model artifacts are excluded from the repository.

## Methodological Limitations

- The study is retrospective and exploratory rather than a prospective clinical validation.
- Overlapping forecasting windows introduce statistical dependence between observations.
- Cross-cohort evaluation does not establish generalization to all clinical environments.
- Empirical subgroup coverage does not establish formal conditional coverage guarantees.
- Marginal per-horizon coverage does not imply simultaneous coverage across the entire forecasting horizon.
- Target-cohort recalibration requires labeled observations from the target distribution.
- The analysis does not establish clinical utility or suitability for clinical deployment.

## Conclusion

Forecasting reliability extends beyond point prediction accuracy.

This study demonstrates the importance of investigating heterogeneous forecasting errors, physiological conditions, and uncertainty calibration when evaluating time-series models under distribution shift.

Adaptive uncertainty estimation and target-cohort recalibration provide complementary approaches to improving predictive reliability, while also revealing the limitations of relying exclusively on aggregate accuracy and marginal coverage metrics.

## Research Areas

`Time Series Forecasting` · `Applied Statistics` · `Machine Learning` · `Distribution Shift` · `Uncertainty Quantification` · `Conformal Prediction` · `Health Data Science`

## Data Attribution and References

The dataset used in this project is licensed under
[Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/).

All preprocessing, forecasting analyses, statistical evaluations,
and visualizations are derived from the original dataset.

- Reyna et al. (2019). Early Prediction of Sepsis from Clinical Data:
  The PhysioNet/Computing in Cardiology Challenge 2019 (v1.0.0).
  PhysioNet. https://doi.org/10.13026/v64v-d857

- Reyna et al. Early Prediction of Sepsis From Clinical Data:
  The PhysioNet/Computing in Cardiology Challenge.
  Critical Care Medicine, 48(2), 210–217.
  https://doi.org/10.1097/CCM.0000000000004145
