# Intelligent Soft Sensor for CO and NOx Emission Estimation in Gas Turbines

A machine-learning soft sensor (predictive emission monitoring system, PEMS) that estimates carbon monoxide (CO) and nitrogen oxides (NOx) emissions of a gas turbine from its operating and ambient measurements, so that continuous reliance on physical emission analyzers can be reduced.

> **Status:** work in progress.

## Motivation

Gas-fired power plants must monitor CO and NOx continuously to meet environmental regulations. Physical emission analyzers (CEMS) are costly to buy, calibrate and maintain. A software sensor trained on historical plant data can serve as a complementary tool: it can validate analyzer readings, flag drift or failures, and act as a backup during maintenance.

## Dataset

[Gas Turbine CO and NOx Emission Data Set](https://archive.ics.uci.edu/dataset/551/gas+turbine+co+and+nox+emission+data+set), UCI Machine Learning Repository (CC BY 4.0).

- 36,733 hourly averaged records from one gas turbine in Turkey, 2011 to 2015
- 9 input variables and 2 targets

| Variable | Description | Unit |
|---|---|---|
| AT | Ambient temperature | °C |
| AP | Ambient pressure | mbar |
| AH | Ambient humidity | % |
| AFDP | Air filter difference pressure | mbar |
| GTEP | Gas turbine exhaust pressure | mbar |
| TIT | Turbine inlet temperature | °C |
| TAT | Turbine after temperature | °C |
| CDP | Compressor discharge pressure | mbar |
| TEY | Turbine energy yield | MWh |
| **CO** | Carbon monoxide (target) | mg/m³ |
| **NOX** | Nitrogen oxides (target) | mg/m³ |

The `year` column is used only to split the data chronologically and is not a model input.

## Method

1. **Data analysis:** target distributions, correlations and year-to-year drift.
2. **Chronological split:** earlier years for training, later years for evaluation, following the protocol of the dataset paper (2011 to 2012 training, 2013 validation, 2014 to 2015 test). Hyperparameters are tuned on the validation year only; the test years are used once for reporting.
3. **Models**, trained separately for CO and NOx:
   - Linear Regression
   - Support Vector Regression (SVR)
   - Random Forest
   - XGBoost
   - CatBoost
4. **Evaluation:** MAE, RMSE and R². Results are also broken down by turbine load (TEY) and ambient temperature (AT).
5. **Interpretability:** SHAP values for the best model, compared against combustion physics (for example, lower turbine inlet temperature leads to more incomplete combustion and higher CO).

## Results

_To be added._

| Model | CO MAE | CO R² | NOx MAE | NOx R² |
|---|---|---|---|---|
| Linear Regression | | | | |
| SVR | | | | |
| Random Forest | | | | |
| XGBoost | | | | |
| CatBoost | | | | |

## Repository Structure

```text
.
├── README.md
├── requirements.txt
├── notebooks/        # one notebook per model plus shared analysis
├── outputs/          # predictions, metrics and figures
└── data/             # raw data is not committed
```

The structure above is the planned layout and may change as the project evolves.

## Getting Started

```bash
conda create -n gasturbine python=3.11 -y
conda activate gasturbine
pip install pandas numpy matplotlib scikit-learn xgboost catboost shap ucimlrepo jupyter
jupyter notebook
```

The dataset is downloaded automatically with `ucimlrepo`:

```python
from ucimlrepo import fetch_ucirepo

df = fetch_ucirepo(id=551).data.original
```

## References

- Kaya, H., Tüfekci, P., Uzun, E. (2019). *Predicting CO and NOx emissions from gas turbines: novel data and a benchmark PEMS.* Turkish Journal of Electrical Engineering and Computer Sciences, 27(6), 4783-4796. https://doi.org/10.3906/elk-1807-87
- *An Emission Predictive System for CO and NOx from Gas Turbine Based on Ensemble Machine Learning Approach.* Fuel (2024). https://doi.org/10.1016/j.fuel.2024.131421
- Gas Turbine CO and NOx Emission Data Set [Dataset] (2019). UCI Machine Learning Repository. https://doi.org/10.24432/C5WC95

## Authors

<team member names>
