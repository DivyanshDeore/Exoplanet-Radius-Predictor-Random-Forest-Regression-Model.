# Exoplanet-Radius-Predictor-Random-Forest-Regression-Model.

# Exoplanet Radius Predictor

A supervised machine-learning regression model that estimates an exoplanet's radius (`pl_rade`) in Earth radii from selected planetary, orbital, and host-star catalogue measurements.

> **Important:** This is an independently developed exploratory model. It is not an official NASA model and is not endorsed by NASA. It predicts planetary radius only; it does not assess habitability, detect life, or infer atmospheric or surface conditions.

## Repository title

**Exoplanet Radius Predictor – Random Forest Regression Model**

## Suggested repository name

`exoplanet-radius-predictor`

## Overview

This repository contains a trained Scikit-learn regression pipeline, its model card, benchmark metrics, held-out test predictions, and example inference resources. The model was trained using the compiled Exoplanet Catalogue derived from the NASA Exoplanet Archive Planetary Systems Composite Parameters (PSCompPars) table.

## Model summary

| Item | Details |
|---|---|
| Task | Supervised regression |
| Prediction target | `pl_rade` — planetary radius in Earth radii |
| Selected model | Random Forest Regressor |
| Framework | Scikit-learn |
| Training catalogue | 6,470 rows × 703 columns |
| Eligible labelled records | 6,420 |
| Evaluation training records | 5,114 |
| Held-out test records | 1,306 |
| Split | Host-star-grouped 80/20 split |
| Random seed | 42 |
| Missing values | Median imputation with missingness indicators |
| Target transform | `log1p` during training; inverse `expm1` for predictions |

## Input features

The model expects these 15 numeric columns:

- `pl_bmasse` — planet mass in Earth masses
- `pl_orbper` — orbital period
- `pl_orbsmax` — orbital semi-major axis
- `pl_eqt` — catalogue equilibrium temperature
- `pl_insol` — incident stellar flux
- `pl_orbeccen` — orbital eccentricity
- `pl_orbincl` — orbital inclination
- `st_teff` — host-star effective temperature
- `st_mass` — host-star mass
- `st_rad` — host-star radius
- `st_age` — host-star age
- `st_met` — host-star metallicity
- `st_logg` — host-star surface gravity
- `sy_dist` — system distance
- `sy_gaiamag` — Gaia magnitude

The prediction target is `pl_rade`, planetary radius in Earth radii. Do not include the target column among inference inputs.

## Training and model-development methodology

1. The source CSV was read as a tabular dataset.
2. Candidate inputs and target were converted to numeric values. Invalid and infinite values were treated as missing.
3. Rows without a valid positive `pl_rade` target were excluded. Rows with fewer than two available input features were also excluded.
4. The 6,420 eligible labelled records were divided by host star into 5,114 training records and 1,306 held-out test records using an 80/20 grouped split and random seed 42. Grouping by host star reduces leakage between planets belonging to the same host system.
5. A median baseline, Random Forest, and Extra Trees model were compared.
6. Missing input values were handled within the pipeline using median imputation with missingness indicators.
7. The target was transformed with `log1p` during model fitting and predictions were transformed back with `expm1`.
8. Random Forest was selected because it achieved the lowest held-out MAE and RMSE among the compared models.
9. After evaluation, the final published pipeline was refitted using all 6,420 eligible labelled records.

## Held-out evaluation

Metrics below were measured on the held-out host-star-grouped test partition, before final refitting.

| Model | MAE (Earth radii) | MedianAE (Earth radii) | RMSE (Earth radii) | R² |
|---|---:|---:|---:|---:|
| Median baseline | 4.162451 | 1.485000 | 6.244694 | -0.358162 |
| Random Forest | **0.586309** | **0.088889** | **1.428201** | **0.928959** |
| Extra Trees | 0.740124 | 0.158057 | 1.586223 | 0.912369 |

**Interpretation:** MAE is the average absolute error; RMSE penalizes large errors more strongly; MedianAE is the median absolute error; R² measures variance explained relative to a constant-mean baseline. R² is not an accuracy percentage. The model's test R² is approximately 0.929, but this must not be described as “92.9% accuracy.”

## Repository contents

Recommended structure:

```text
exoplanet-radius-predictor/
├── model/
│   └── exoplanet_radius_predictor.joblib
├── benchmark/
│   └── benchmark_metrics.csv
├── examples/
│   └── example_input.json
├── notebooks/
│   ├── 01_Quickstart_Single_Exoplanet_Prediction.ipynb
│   └── 02_Batch_Inference_Exoplanet_Radius_Predictions.ipynb
├── MODEL_CARD.md
├── README.md
├── requirements.txt
└── LICENSE
```

The exact files included should match the repository contents; do not list files that have not been added.

## Installation

```bash
python -m venv .venv
```

Windows PowerShell:

```powershell
.\.venv\Scripts\Activate.ps1
pip install numpy pandas scikit-learn joblib
```

Use compatible package versions for the environment in which the serialized model was created. Scikit-learn joblib files are not guaranteed to load across arbitrary library versions.

## Single-record prediction

The model artifact is expected at `model/exoplanet_radius_predictor.joblib`.

```python
import joblib
import pandas as pd

model = joblib.load("model/exoplanet_radius_predictor.joblib")

features = [
    "pl_bmasse", "pl_orbper", "pl_orbsmax", "pl_eqt", "pl_insol",
    "pl_orbeccen", "pl_orbincl", "st_teff", "st_mass", "st_rad",
    "st_age", "st_met", "st_logg", "sy_dist", "sy_gaiamag"
]

planet = pd.DataFrame([{
    "pl_bmasse": None,
    "pl_orbper": None,
    "pl_orbsmax": None,
    "pl_eqt": None,
    "pl_insol": None,
    "pl_orbeccen": None,
    "pl_orbincl": None,
    "st_teff": None,
    "st_mass": None,
    "st_rad": None,
    "st_age": None,
    "st_met": None,
    "st_logg": None,
    "sy_dist": None,
    "sy_gaiamag": None
}], columns=features)

predicted_radius = model.predict(planet)[0]
print(f"Predicted planetary radius: {predicted_radius:.3f} Earth radii")
```

Replace `None` values with actual numeric measurements where available. The fitted pipeline handles missing input values through its imputer. Predictions are meaningful only when the input columns and units are consistent with the training catalogue.

## Batch prediction

```python
import joblib
import pandas as pd

model = joblib.load("model/exoplanet_radius_predictor.joblib")
data = pd.read_csv("new_planets.csv")

features = [
    "pl_bmasse", "pl_orbper", "pl_orbsmax", "pl_eqt", "pl_insol",
    "pl_orbeccen", "pl_orbincl", "st_teff", "st_mass", "st_rad",
    "st_age", "st_met", "st_logg", "sy_dist", "sy_gaiamag"
]

missing = [column for column in features if column not in data.columns]
if missing:
    raise ValueError(f"Missing required feature columns: {missing}")

data["predicted_pl_rade"] = model.predict(data[features])
data.to_csv("exoplanet_radius_predictions.csv", index=False)
```

## Limitations and responsible use

- The source PSCompPars table is a composite catalogue. Values may originate from different publications and may not form one internally consistent measurement set.
- This is an internal held-out host-star-grouped evaluation, not external validation on a later independent catalogue release.
- Missingness patterns, publication practices, and survey selection effects can influence the learned relationships.
- Predictions for unusual planets or records outside the training distribution may be unreliable.
- RMSE is affected strongly by large errors on extreme-radius objects; interpret it alongside MAE and MedianAE.
- Predictions are estimates, not replacements for published astronomical measurements.
- The model does not predict habitability, life, atmosphere, surface temperature, or the presence of liquid water.

## Data provenance and acknowledgement

Training data were compiled from the **NASA Exoplanet Archive — Planetary Systems Composite Parameters (PSCompPars)** table.

- Archive: https://exoplanetarchive.ipac.caltech.edu/
- PSCompPars DOI: https://doi.org/10.26133/NEA13
- Column documentation: https://exoplanetarchive.ipac.caltech.edu/docs/API_PS_columns.html
- Acknowledgement guidance: https://exoplanetarchive.ipac.caltech.edu/docs/acknowledge.html

This repository is an independent machine-learning project. NASA is the upstream data source and is not the author, publisher, funder, or endorser of this model. Follow the archive's applicable acknowledgement and data-use terms.

## Citation

If you use the model, cite this repository and acknowledge the NASA Exoplanet Archive PSCompPars source. Add a versioned DOI (for example, through Zenodo) if one is minted for a release; do not invent a DOI.

## Maintainer

**Divyansh Deore**  
GitHub: https://github.com/DivyanshDeore
