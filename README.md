[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/SrivastavAryan/loan-default-prediction-ml/blob/main/notebooks/loan_default_prediction_clean.ipynb)
# Loan Default Prediction - Credit Risk Classification

A machine learning project that predicts loan repayment/default status using borrower, loan, credit-history, and financial features from a LendingClub loan dataset. The project compares a baseline Logistic Regression model and a Multi-Layer Perceptron (MLP), both implemented from scratch, with emphasis on model evaluation under class imbalance.

## Project Objective

The goal of this project is to build a binary classification system that can distinguish between borrowers who are likely to fully repay a loan and borrowers who are likely to default.

The project focuses on:

- Credit-risk classification
- Exploratory data analysis
- Feature preprocessing and encoding
- Model implementation from scratch
- Hyperparameter tuning
- Evaluation beyond accuracy
- Class imbalance analysis
- Business interpretation of model results

## Repository Structure

```text
loan-default-prediction-ml/
|
|-- README.md
|-- requirements.txt
|
|-- notebooks/
|   |-- loan_default_prediction_clean.ipynb
|   |-- loan_default_prediction_executed.ipynb
|
|-- reports/
|   |-- figures/
|   |   |-- confusion_matrix.png
|   |   |-- class_distribution.png
|   |   |-- model_comparison.png
|   |
|   |-- Analysis/
|       |-- model_analysis.md
|
|-- data/
    |-- README.md
```

## Dataset

The project uses a LendingClub loan dataset containing historical loan records and borrower attributes.

Dataset details from the executed notebook:

- Raw dataset shape: `236,846 rows x 27 columns`
- Shape after feature selection: `236,846 rows x 23 columns`
- Shape after one-hot encoding: `236,846 rows x 70 columns`
- Final model input: `69 features`
- Train/test split: `80% / 20%`
- Training set: `189,476 rows x 69 features`
- Test set: `47,370 rows x 69 features`

The raw dataset is not included in this repository due to size and licensing considerations. See [`data/README.md`](data/README.md) for setup instructions.

## Target Variable

The target variable is:

```text
loan_status
```

In the executed notebook, the target is used as:

```text
loan_status = 1 -> Non-default / fully repaid
loan_status = 0 -> Default
```

Class distribution:

| Class | Meaning | Count | Approx. Share |
|---|---|---:|---:|
| 1 | Non-default | 196,959 | 83.2% |
| 0 | Default | 39,887 | 16.8% |

Because the dataset is imbalanced, accuracy alone is not enough to evaluate the model. Specificity and default-class recall are important for understanding how well the model identifies actual defaulters.

## Features Used

The model uses loan, credit, income, and borrower-related features such as:

- Loan amount
- Annual income
- Interest rate
- Debt-to-income ratio
- Installment amount
- FICO score
- Revolving utilization
- Revolving balance
- Total accounts
- Open accounts
- Mortgage accounts
- Public records
- Employment length
- Loan term
- Home ownership
- Loan purpose
- Application type
- Verification status
- Initial listing status

Categorical features were encoded using one-hot encoding.

## Workflow

1. Loaded the LendingClub dataset
2. Created a consolidated `fico_score` feature from FICO score range columns
3. Removed unnecessary identifier/date/location columns
4. Selected relevant numerical and categorical features
5. Handled missing values
6. One-hot encoded categorical variables
7. Split the data into training and test sets
8. Standardized features using training-set statistics
9. Implemented Logistic Regression from scratch
10. Implemented a single-hidden-layer MLP from scratch
11. Tuned learning rate, epochs, hidden-layer size, batch size, and decision threshold
12. Compared model performance using classification metrics
13. Analyzed class imbalance and model limitations
14. Visualized FICO score distribution by loan status

## Models Implemented

### 1. Logistic Regression from Scratch

The Logistic Regression model was implemented without high-level ML model APIs.

Key implementation details:

- Sigmoid activation
- Binary cross-entropy / log loss
- Gradient-based optimization
- Manual learning-rate tuning
- Decision threshold testing

Hyperparameters used in the executed notebook:

```text
learning_rate = 0.5
epochs = 100
decision_threshold = 0.5
```

### 2. Multi-Layer Perceptron from Scratch

The MLP was implemented manually using NumPy.

Architecture:

```text
Input layer: 69 features
Hidden layer: 128 neurons
Hidden activation: ReLU
Output layer: 1 neuron
Output activation: Sigmoid
Loss: Binary Cross-Entropy
Optimizer: Manual gradient descent with mini-batches
```

Hyperparameters used in the executed notebook:

```text
hidden_size = 128
epochs = 40
learning_rate = 0.01
batch_size = 2048
decision_threshold = 0.5
```

## Model Results

The metrics below follow the notebook's encoding, where class `1` represents non-default / fully repaid loans.

| Model | Accuracy | Precision for Class 1 | Recall for Class 1 | F1 for Class 1 | Specificity / Default Recall |
|---|---:|---:|---:|---:|---:|
| Logistic Regression | 84.55% | 86.21% | 96.93% | 91.26% | 23.14% |
| MLP | 84.06% | 85.22% | 97.81% | 91.08% | 15.88% |

## Confusion Matrix Results

### Logistic Regression

| Metric | Value |
|---|---:|
| True Positives | 38,210 |
| False Positives | 6,111 |
| False Negatives | 1,209 |
| True Negatives | 1,840 |

### MLP

| Metric | Value |
|---|---:|
| True Positives | 38,554 |
| False Positives | 6,688 |
| False Negatives | 865 |
| True Negatives | 1,263 |

## Key Findings

- Logistic Regression slightly outperformed the MLP on accuracy, F1 score, and specificity.
- The MLP achieved slightly higher recall for the majority class but did not improve default detection.
- The dataset is highly imbalanced, with non-default loans forming the majority class.
- The models performed well on the majority class but had limited recall for the minority default class.
- FICO score showed a meaningful relationship with repayment behavior, but it was not sufficient as a standalone predictor.
- Simpler linear models can perform strongly on structured tabular financial datasets when features are informative and mostly linearly separable.

## Visual Outputs

Recommended figures to include in `reports/figures/`:

```text
reports/figures/class_distribution.png
reports/figures/confusion_matrix.png
reports/figures/model_comparison.png
```

Optional additional figures:

```text
reports/figures/training_loss_comparison.png
reports/figures/fico_score_by_loan_status.png
```

## How to Run

Clone the repository:

```bash
git clone https://github.com/<your-github-username>/loan-default-prediction-ml.git
cd loan-default-prediction-ml
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Open the clean notebook:

```bash
jupyter notebook notebooks/loan_default_prediction_clean.ipynb
```

To view the completed notebook with outputs, open:

```text
notebooks/loan_default_prediction_executed.ipynb
```

## Data Setup

Place the dataset at:

```text
data/raw/lending_club_dataset.csv
```

If running the notebook from the `notebooks/` folder, use:

```python
df = pd.read_csv("../data/raw/lending_club_dataset.csv")
```

If running the notebook from the repository root, use:

```python
df = pd.read_csv("data/raw/lending_club_dataset.csv")
```

## Tech Stack

- Python
- NumPy
- Pandas
- Matplotlib
- Scikit-learn only for train/test split
- Jupyter Notebook

## Skills Demonstrated

- Machine learning from scratch
- Binary classification
- Credit-risk modeling
- Exploratory data analysis
- Feature engineering
- One-hot encoding
- Standardization
- Manual model training
- Hyperparameter tuning
- Classification metric evaluation
- Class imbalance analysis
- Business interpretation of ML results

## Limitations and Future Improvements

The current project is a strong baseline implementation. The following improvements can make it more robust:

- Use `stratify=y` in the train/test split to preserve class distribution
- Fit imputation values only on the training set to avoid data leakage
- Avoid converting all continuous features to integer type, as this can remove useful decimal-level information
- Add ROC-AUC and Precision-Recall AUC
- Report default-class precision, recall, and F1 explicitly
- Try class weighting, oversampling, undersampling, or SMOTE
- Tune the decision threshold based on the cost of false positives and false negatives
- Compare with tree-based models such as Random Forest, XGBoost, or LightGBM
- Package the best model into a Streamlit app for interactive credit-risk prediction

## Disclaimer

This project is for educational and portfolio purposes only. It is not intended for real lending, credit approval, underwriting, or financial decision-making.
