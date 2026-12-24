# Bank Customer Exit Prediction | IIT Madras MLP Assignment 2

A supervised machine learning classification project that predicts whether a customer of a financial institution will exit, using customer profile, account, and financial features.

Completed as **Assignment 2** for the IIT Madras Machine Learning Practice (MLP) Kaggle coursework.

## 🎬 Demo Video

[Watch the project walkthrough](https://youtu.be/pUUVIcMFuWA)

*Replace the placeholder with your Google Drive or YouTube video link. If using Google Drive, set General Access to “Anyone with the link – Viewer”.*

## 📌 Problem Statement

The objective is to predict whether a customer will leave a financial institution.

This is a **binary classification** problem:

- `0` — Customer stays.
- `1` — Customer exits.

The model is trained using labelled customer records and then used to predict the target for the competition's test dataset.

**Target variable:** `exit_status`  
**Competition evaluation metric:** F1-score

## 🏅 Final Results

| Evaluation | Achievement |
|---|---:|
| Kaggle Leaderboard Score | **0.6468** |
| IIT Madras Assignment Marks | **90/100** |

## 📊 Dataset

The assignment provides three files:

| File | Description |
|---|---|
| `train.csv` | Training records containing customer features and `exit_status` |
| `test.csv` | Customer records for which `exit_status` is hidden |
| `sample_submission.csv` | Example of the required Kaggle submission format |

The training dataset contains 90,000 labelled records and the test dataset contains 30,000 records.

### Features

| Feature | Description |
|---|---|
| `id` | Row identifier |
| `customer_id` | Customer identifier |
| `last_name` | Customer's last name |
| `credit_score` | Customer credit score |
| `country` | Country of residence |
| `gender` | Customer gender |
| `age` | Customer age |
| `tenure` | Years associated with the institution |
| `acc_balance` | Account balance |
| `prod_count` | Number of institution products used |
| `has_card` | Credit-card ownership indicator |
| `is_active` | Recent activity indicator |
| `estimated_salary` | Estimated salary |
| `exit_status` | Whether the customer exited (target) |

## 🔍 Project Workflow

### 1. Exploratory Data Analysis

- Inspected dataset dimensions, column names, data types, and descriptive statistics.
- Analysed the target distribution and class imbalance.
- Examined missing values in training and test data.
- Checked exact duplicates and repeated feature records.
- Investigated numerical outliers using the Interquartile Range (IQR) rule.
- Visualised exit-rate patterns across country and gender, age distributions, and product-count groups.

### 2. Data Cleaning and Feature Engineering

- Excluded identifier-like columns (`id`, `customer_id`, and `last_name`) from the baseline feature set.
- Created `age_group` to represent broad customer age ranges.
- Created `balance_to_salary` to compare account balance with estimated salary.
- Created `zero_balance_flag` to identify customers with zero account balance.
- Preserved potentially genuine extreme values instead of automatically deleting all outliers.

### 3. Train-Validation Split

- Split the labelled dataset into training and validation subsets.
- Used an 80/20 split.
- Used stratification to preserve the approximate class distribution in both subsets.
- Used the held-out validation set to compare models and select a probability threshold.

### 4. Preprocessing

Used Scikit-learn pipelines and a `ColumnTransformer` to keep preprocessing consistent and reduce data leakage.

- Numerical features: median imputation and standardisation.
- Categorical features: imputation with a missing-value category and encoding.
- Applied preprocessing as part of each model pipeline.

### 5. Model Development

Compared seven classification algorithms:

1. Logistic Regression
2. Decision Tree Classifier
3. Random Forest Classifier
4. Extra Trees Classifier
5. Gradient Boosting Classifier
6. HistGradientBoosting Classifier
7. AdaBoost Classifier

Models were compared using validation metrics including F1-score, precision, recall, accuracy, ROC-AUC, and PR-AUC.

### 6. Hyperparameter Tuning

Performed hyperparameter tuning for three models:

- Logistic Regression
- Decision Tree
- HistGradientBoosting

Used `RandomizedSearchCV` with stratified 3-fold cross-validation. Tuning was performed on a capped stratified subset to manage computation time, and tuned candidates were evaluated on the held-out validation set.

### 7. Model Selection and Threshold Optimisation

- Compared the baseline and tuned models using validation F1-score.
- Selected the best candidate based on validation performance.
- Tested probability thresholds from 0.10 to 0.90.
- Selected the threshold that produced the highest validation F1-score.
- Evaluated the selected model with a confusion matrix and classification report.

### 8. Final Training and Prediction

- Refit the selected model using all labelled training records.
- Predicted exit probabilities for the test dataset.
- Converted probabilities into binary labels using the selected threshold.
- Generated and validated the Kaggle submission file.

## 📈 Evaluation

The competition uses **F1-score** as its evaluation metric. F1-score combines precision and recall and is useful when the target classes are imbalanced.

The notebook also reports:

- Precision
- Recall
- Accuracy
- ROC-AUC
- PR-AUC
- Confusion matrix and classification report


## 🛠️ Technology Stack

- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- Jupyter Notebook
- Kaggle

## 🚀 Running the Notebook

1. Clone this repository.
2. Open the notebook using Kaggle or Jupyter Notebook.
3. Attach the Assignment 2 competition dataset.
4. If running locally, update the CSV input paths in the data-loading section.
5. Execute the notebook cells in order.
6. Review the model comparison, tuning results, selected threshold, and validation report.
7. Generate `submission.csv`.
8. Submit `submission.csv` to the Kaggle competition.

**Submission format:** `submission.csv` contains two columns, `id` and `exit_status`. The `exit_status` column contains binary labels (`0` or `1`) because the competition's F1-score evaluator expects class predictions. A separate probability file is generated for analysis and should not be uploaded unless the competition instructions change.

## 👨‍💻 Author

**Shrijal Gupta**  

---

*Completed as part of the IIT Madras Machine Learning Practice (MLP) coursework.*
