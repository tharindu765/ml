# AuraCart ML Project — ITS 2140 Machine Learning

## Project Structure
```
/notebooks
  1_eda_and_preprocessing.ipynb   — EDA, feature engineering, preprocessing pipeline
  2_supervised_modeling.ipynb     — Regression + Classification + MLflow tracking
  3_unsupervised_clustering.ipynb — K-Means clustering, elbow method, business insights
  4_mlops_deployment.ipynb        — GCS upload + Vertex AI deployment

/artifacts
  requirements.txt                — Python dependencies
  (model.joblib generated at runtime after running notebook 2)
```

## How to Run
1. Run notebooks in order: 1 → 2 → 3 → 4
2. For Notebook 4, update GCP_PROJECT_ID and GCS_BUCKET_NAME variables
3. Ensure Google Cloud SDK is authenticated: `gcloud auth application-default login`

## Dataset
https://huggingface.co/datasets/millat/e-commerce-orders
