# Network Intrusion Detection System (IDS) using Machine Learning

A machine learning project that looks at network connections and decides if each one is **normal** or an **attack**. It also tests how well the models handle **new attacks they have never seen before** (zero-day attacks).

## What this project does

1. Cleans and prepares the NSL-KDD network traffic dataset.
2. Trains a **Random Forest** and an **XGBoost** model to classify traffic as normal or attack.
3. Finds the attack types that appear **only in the test data** (zero-day attacks).
4. Tests how many of these new attacks the Random Forest can catch.
5. Trains an **Isolation Forest** (an anomaly detector) on normal traffic only, and checks if it catches more new attacks.
6. Saves the trained model so it can be used later in a dashboard.

## Dataset

- **NSL-KDD**, an improved version of the older KDD Cup 1999 dataset (it removes many duplicate rows).
- Training set: 125,973 rows. Test set: 22,544 rows.
- Each row is one network connection with features like `duration`, `protocol_type`, `service`, `flag`, `src_bytes`, `dst_bytes` and several host-based rate features.
- The model uses connection details (metadata), not the contents of the packets. So it can work even on encrypted traffic.
- The test set contains **17 attack types that are not in the training set**. This is what makes it good for testing zero-day detection.

## Steps in the notebook

1. **Load data** from the `.parquet` files with pandas.
2. **Create the label**: `normal` becomes 0, every attack type becomes 1.
3. **Encode text columns** (`protocol_type`, `service`, `flag`) using one-hot encoding. Train and test columns are aligned so both have the same 117 features.
4. **Train models**: Random Forest (100 trees) and XGBoost (100 trees, max depth 6).
5. **Evaluate** with accuracy, precision, recall, F1-score and a confusion matrix.
6. **Zero-day test**: check detection rate for each of the 17 unseen attack types.
7. **Isolation Forest**: train only on normal traffic and flag anything unusual as an attack.
8. **Save** the model and column list with `joblib`.

## Results

| Model | Accuracy on test set |
|---|---|
| Random Forest | 78.49% |
| XGBoost | 79.28% |
| Tuned model | 79.78% |

Zero-day attack detection (the 17 attack types not seen in training):

| Model | Zero-day detection rate |
|---|---|
| Random Forest (supervised) | 30.51% |
| Isolation Forest (trained on normal traffic only) | 43.95% |

### What the results tell us

- The models are very good at spotting normal traffic (recall about 0.97) and when they say "attack" they are almost always right (precision about 0.97).
- But they miss about one third of real attacks (attack recall about 0.64 to 0.67). In security, a missed attack is costly, so this is the main weakness.
- The supervised model struggles with brand new attack types. The Isolation Forest does better here because it learns what normal looks like instead of what known attacks look like.
- Some very rare or subtle attacks were still not caught by either model.

## Project files

```
.
├── ids_project.ipynb        # Main notebook with all the code
├── KDDTrain.parquet         # Training data
├── KDDTest.parquet          # Test data
├── sample_traffic.csv       # Small sample of preprocessed rows for demo use
├── ids_model.pkl            # Saved Random Forest model (created by the notebook)
├── model_columns.pkl        # Saved list of feature columns (created by the notebook)
└── README.md
```

## How to run

1. Clone the repository:
   ```bash
   git clone <your-repo-link>
   cd <your-repo-folder>
   ```
2. Install the libraries:
   ```bash
   pip install pandas pyarrow scikit-learn xgboost seaborn matplotlib joblib
   ```
3. Open the notebook and run the cells from top to bottom:
   ```bash
   jupyter notebook ids_project.ipynb
   ```
   Keep the `.parquet` files in the same folder as the notebook.

## Tools used

Python, pandas, scikit-learn, XGBoost, Isolation Forest, seaborn, matplotlib, joblib, Jupyter Notebook.

## Limitations

- Only default or lightly tuned settings were used. No full hyperparameter search or cross-validation yet.
- The task is binary (normal vs attack). It does not say which type of attack it is.
- Zero-day results measure how many attacks were caught, but the false alarm rate of the Isolation Forest was not measured.
- NSL-KDD is based on 1999 data, so real-world traffic today looks different.

## Future work

- Combine the supervised model and the Isolation Forest into one hybrid system.
- Tune the decision threshold to catch more attacks (using ROC and precision-recall curves).
- Use cross-validation and grid search to tune the models.
- Handle rare attack types with class weights or oversampling.
- Predict the attack category (DoS, Probe, R2L, U2R), not just attack or normal.
- Build a Streamlit dashboard that loads the saved model and predicts on uploaded traffic.
