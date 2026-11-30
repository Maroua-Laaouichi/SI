# SI

Lab 1: Exploratory Data Analysis (EDA), Parameterized Logistic Regression & Explainable AI (SHAP) for Phishing Detection

## 📌 Project Overview

This project focuses on detecting phishing websites using Machine Learning and Explainable AI (XAI). It combines Exploratory Data Analysis (EDA), Logistic Regression, and SHAP to identify suspicious URLs and interpret model predictions.

The objective is to develop an effective and interpretable phishing detection approach suitable for cybersecurity applications and Security Operations Centers (SOC).

## 🎯 Objectives

- Analyze and understand the PhiUSIIL phishing URL dataset.
- Perform data cleaning and Exploratory Data Analysis (EDA).
- Apply preprocessing and feature standardization.
- Train and compare different Logistic Regression configurations.
- Evaluate model performance using classification metrics.
- Interpret predictions using SHAP.
- Analyze decision thresholds for SOC operations.




## 🔬 Laboratory Workflow

**Part 1 – Exploratory Data Analysis (EDA)**
- Dataset inspection and data quality analysis.
- Class distribution and feature analysis.
- Feature selection and correlation analysis.

**Part 2 – Data Preprocessing**
- Stratified train-test splitting (75% / 25%).
- Standardization using StandardScaler.
- Prevention of data leakage.

**Part 3 – Logistic Regression**
- Comparison of five regularization configurations.
- L1 and L2 regularization.
- Feature selection and Odds Ratio interpretation.
- Model performance evaluation.

**Part 4 – Explainable AI (SHAP)**
- Global feature importance.
- Local prediction explanations.
- SHAP waterfall visualizations.
- Decision threshold analysis for SOC operations.

## 📁 Dataset

**Dataset:** PhiUSIIL Phishing URL Dataset.

The dataset contains URL-related and website-based features used to distinguish between legitimate and phishing websites.

## 🔗 Project Links

- **Kaggle Notebook:** [View Project on Kaggle](https://www.kaggle.com/code/marwalaaouichi/notebook85d8537cbe)


*This project was developed as part of a laboratory assignment in Information Systems, focusing on Machine Learning applications in cybersecurity.*


---

## Lab 2 – Static Malware Detection on Windows PE Files

### Objective

Build and compare machine-learning detectors for Windows Portable Executable (PE) files in a fictional case study (**AtlasPay Services**), select a decision threshold under explicit SOC costs, and deliver a defensible recommendation to the CISO. The task is binary classification (positive class = malware), deployed first as **analyst-assisted triage**, not automatic blocking.

### Methodology

1. **Data audit:** removed the identifier (`SHA256_File_ID`) and the post-scan field (`VT_PostScan_Detections`, target leakage); replaced 59 corrupted values (`99999.0`) with `NaN`.
2. **Evaluation protocol:** stratified 80/20 development/test split (lockbox test set), 5-fold stratified cross-validation and leakage-free `Pipeline` preprocessing.
3. **Benchmark:** Logistic Regression, Decision Tree, Random Forest, LightGBM.
4. **Explainability:** error analysis of a verified model disagreement using TreeSHAP.
5. **Cost optimization:** threshold selected on out-of-fold development data (FP = $25, FN = $500), frozen, then evaluated once on the test set.

### Key results

| Model | Validation F1 | Validation PR-AUC | Latency (ms / 1,000 files) |
|---|---|---|---|
| Logistic Regression | 0.9238 | 0.9080 | 6.0 |
| LightGBM | 0.9229 | 0.9080 | 13.1 |
| Random Forest | 0.9237 | 0.9049 | 48.3 |
| Decision Tree | 0.8301 | 0.7330 | – |

Test set at the frozen threshold (Logistic Regression, 0.2873): **10 FP, 34 FN, precision 0.9664, recall 0.8944, cost $17,250**.

### Recommendation

- **Model:** Logistic Regression (competitive PR-AUC, no overfitting, fastest, simplest to deploy); LightGBM kept as a challenger.
- **Threshold:** 0.2873, selected on development data only.
- **Alert volume:** not compatible with the 120-alert/day target (about 2,980 per 12,000 files, indicative only). Real telemetry and calibration are required for a reliable forecast.
- **Inline blocking:** not recommended before validation on real data.

### Limitations

Synthetic data, probably unrepresentative prevalence (26.8%), noisy labels, calibration not verified, and drift and adversarial adaptation not tested.



---

## Lab 3 – KNN, SVM and MLP for Network Intrusion Detection

### Objective
Build, tune and compare three model families (K-Nearest Neighbors, Support Vector Machines and Multilayer Perceptron) for binary network intrusion detection (Normal = 0, Attack = 1) on the UNSW-NB15 dataset. The lab is a focused replication inspired by a paper that uses a nine-model ensemble: KNN and MLP are studied in relation to the paper, and SVM is an extension.

### Dataset
UNSW-NB15 (official training and testing CSV files, 257,673 flows). A stratified sample of 100,000 flows was used for computational reasons (63.9% attacks, 36.1% normal). About 29.5% of the rows are duplicates once the `id` column is ignored, which can slightly inflate test scores.

### Methodology
- **EDA:** class distribution, feature distributions by class (log scale), correlation analysis and skewness. 28 of 39 numeric predictors have |skew| > 2.
- **Leakage-free preprocessing:**
  - `id`, `attack_cat` and `label` were removed from the predictors.
  - Stratified 80/20 split performed before any fitting.
  - Everything learned from the data (median imputation, selective `log1p` on skewed non-negative columns, `StandardScaler`, one-hot encoding) is refitted inside each cross-validation fold.
- **Feature engineering** (custom transformer): `log_dbytes`, `mean_diff`, `bytes_per_source_packet`, `bytes_per_destination_packet` and `byte_asymmetry`. After preprocessing, the 42 raw columns become 197 features.
- **Models and tuning** (5-fold stratified CV, F1 score, training set only):
  - **KNN:** k ∈ {3…25}, uniform/distance weights, Euclidean/Manhattan. Best: Manhattan, k = 25, distance weights.
  - **SVM:** Linear SVM (C tuned) and RBF SVM (C and gamma tuned, training subsample capped). Best RBF: C = 10, gamma = `scale`.
  - **MLP:** ReLU, hidden layers (64,) vs (128, 64), early stopping. Best: (128, 64).
- **Evaluation:** the test set was used once per model (accuracy, precision, recall, F1, ROC-AUC, log-loss, MAE/RMSE on probabilities), plus ROC curves, confusion matrices and exploratory paired t-tests.
- **Bonus:** leakage-free stacking ensemble (calibrated SVM + KNN + MLP, logistic regression meta-learner trained on out-of-fold probabilities).

### Key results (held-out test set)

| Model | Accuracy | Precision | Recall | F1 | AUC-ROC | Inference time (s / 20,000 flows) |
|---|---|---|---|---|---|---|
| KNN | 0.9172 | 0.9343 | 0.9362 | 0.9352 | 0.9789 | 15.53 |
| Linear SVM | 0.9069 | 0.8965 | 0.9658 | 0.9299 | 0.9770 | 0.09 |
| RBF SVM | 0.9104 | 0.9112 | 0.9526 | 0.9314 | 0.9671 | 2.86 |
| **MLP** | **0.9362** | **0.9612** | 0.9380 | **0.9494** | **0.9880** | 0.16 |
| Stacking (bonus) | 0.9234 | 0.9308 | 0.9508 | 0.9407 | 0.9838 | 55.69 |

Confusion matrices:

| Model | False alarms (FP) | Missed attacks (FN) |
|---|---|---|
| KNN | 841 | 816 |
| RBF SVM | 1,187 | 606 |
| MLP | 484 | 793 |

### Main findings
- **Best model:** the MLP is best on F1 (0.9494) and AUC (0.9880). It is slow to train (about 83 s) but fast at inference (0.16 s).
- **KNN** is a lazy learner: almost no training time, but it is the slowest at inference (15.5 s for 20,000 flows).
- **SVM:** the linear and RBF versions perform almost identically, so the data are nearly linearly separable after preprocessing and the kernel adds little. The SVM has the best recall (fewest missed attacks) but the most false alarms.
- **Errors:** KNN and SVM share only part of their errors (Jaccard overlap = 0.46).
- **Statistics:** no paired t-test is significant (p > 0.34). With 5 dependent folds the power is low, so "not significant" does not prove the models are equivalent.
- **Stacking:** it beats KNN and SVM but not the single MLP. The SVM gets a near-zero meta-coefficient, so it adds almost no information beyond KNN and MLP. The 55.7 s inference time does not justify the ensemble here.



### Limitations
- Tuning used subsamples for speed (KNN 3,000 rows, MLP 10,000 rows), so KNN and SVM are disadvantaged compared with the MLP, which was refitted on all 80,000 training rows.
- The MLP grid is very small (2 configurations), so no strong conclusion on depth or regularization can be drawn.
- The probability metrics (log-loss, MAE, RMSE) are not available for the raw SVM without calibration.
