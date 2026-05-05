# Healthcare MLOps Risk Predictor

Production-style machine learning project for predicting patient risk using structured clinical features. This project is designed for public/de-identified datasets only and does not include private patient data.

## Why this project fits my background
It connects data engineering, ML, explainability, and healthcare analytics—matching my Biological Data Science and cloud/data engineering experience.

## Architecture
```mermaid
flowchart LR
    A[Public Clinical Dataset] --> B[Feature Engineering]
    B --> C[Model Training]
    C --> D[MLflow Tracking]
    D --> E[Model Registry]
    E --> F[FastAPI Prediction Service]
    F --> G[Monitoring + Drift Report]
    C --> H[SHAP Explainability]
```

## Tech Stack
Python, scikit-learn, XGBoost/LightGBM, MLflow, FastAPI, Docker, SHAP, Evidently, Pytest, GitHub Actions.

## Key Features
- Clean training pipeline with reproducible config files.
- Model comparison using ROC-AUC, F1, precision, recall, and calibration.
- SHAP explanations for model transparency.
- FastAPI endpoint for batch and single predictions.
- Model monitoring design for data drift and performance drift.

## Resume Bullet
Built an end-to-end healthcare MLOps risk prediction system with feature engineering, MLflow experiment tracking, SHAP explainability, FastAPI deployment, Docker packaging, and CI-tested model validation.
