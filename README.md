# Water Quality Prediction and Analysis

VOIS AICTE Batch 2 (2026–2027) major project. This repository explores water-quality measurements and trains machine-learning classifiers to predict the dataset's `Potability` label (0 = non-potable, 1 = potable).

> **Important:** This is an educational screening model built from the supplied dataset. A model prediction is not proof that water is safe to drink and must never replace approved laboratory testing.

## Dataset
`data/water_potability.csv` contains 3,276 samples, nine input features and one target:
- `ph`, `Hardness`, `Solids`, `Chloramines`, `Sulfate`
- `Conductivity`, `Organic_carbon`, `Trihalomethanes`, `Turbidity`
- `Potability` (target)

## Repository structure
```text
Water_Quality_Prediction_GitHub/
├── data/
│   └── water_potability.csv
├── notebooks/
│   └── Water_Quality_Prediction_Analysis.ipynb
├── src/
│   └── train_and_evaluate.py
├── models/
│   ├── logistic_regression.joblib
│   ├── decision_tree.joblib
│   └── random_forest.joblib
├── outputs/
│   ├── model_comparison.csv
│   ├── random_forest_feature_importance.csv
│   ├── sample_prediction.csv
│   └── figures/
├── requirements.txt
└── README.md
```

## Run locally
Recommended: Python 3.10 or newer.

```bash
# 1. Create and activate a virtual environment
python -m venv .venv
# Windows:
.venv\Scripts\activate
# macOS/Linux:
source .venv/bin/activate

# 2. Install dependencies
pip install -r requirements.txt

# 3. Run the complete analysis
python src/train_and_evaluate.py
```

The script retrains all three models, prints evaluation metrics, saves fitted pipelines under `models/`, and writes model comparison, feature-importance and sample-prediction outputs under `outputs/`.

Alternatively, open `notebooks/Water_Quality_Prediction_Analysis.ipynb` in Jupyter Notebook or Google Colab and run the cells from top to bottom. In Colab, upload the CSV or update `DATA_PATH` to its location.

## Methodology
1. Inspect dataset shape, data types, missing values, duplicate rows and target counts.
2. Visualise class balance, missing values and feature correlations.
3. Split data into stratified 80% training and 20% testing sets (`random_state=42`).
4. Use median imputation inside each model pipeline. This ensures imputation values are learned from training data only.
5. Standardise features for Logistic Regression; tree-based models use unscaled features.
6. Train Logistic Regression, Decision Tree and Random Forest with balanced class weights.
7. Evaluate accuracy, precision, recall, F1-score and confusion matrices.
8. Inspect Random Forest feature importance and run a sample prediction.

## Reproducibility
- Train/test split: 80:20, stratified, random state 42.
- Logistic Regression: `max_iter=2000`, balanced class weights.
- Decision Tree: `max_depth=8`, `min_samples_leaf=5`, balanced class weights.
- Random Forest: 400 trees, `min_samples_leaf=2`, balanced class weights.

Metrics can vary slightly across library versions. The supplied trained model files correspond to the analysis run used to prepare the presentation.

## Limitations
- The target classes are not perfectly balanced.
- pH, Sulfate and Trihalomethanes contain missing values.
- The dataset may not represent all locations, seasons or water sources.
- Feature importance describes model reliance, not causation.
- External laboratory validation and representative new data are required before any operational use.
