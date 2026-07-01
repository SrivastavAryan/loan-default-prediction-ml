# Dataset Instructions

This folder is reserved for the LendingClub dataset used in the Loan Default Prediction project.

The raw dataset is not included in this repository because of size and licensing considerations. To reproduce the notebook, download the dataset from its original/public source and place it in the expected folder structure below.

## Expected Folder Structure

```text
data/
|
|-- README.md
|-- raw/
    |-- lending_club_dataset.csv
```

## Expected File Name

The notebook expects the dataset file to be named:

```text
lending_club_dataset.csv
```

Recommended path from the repository root:

```text
data/raw/lending_club_dataset.csv
```

If running the notebook from inside the `notebooks/` folder, the relative path should be:

```text
../data/raw/lending_club_dataset.csv
```

## Dataset Description

The project uses a LendingClub loan dataset for binary credit-risk classification.

The dataset contains historical loan records with borrower, loan, credit-history, and financial attributes such as:

- Loan amount
- Interest rate
- Annual income
- Debt-to-income ratio
- Installment amount
- FICO score range
- Revolving balance
- Revolving utilization
- Total accounts
- Open accounts
- Employment length
- Home ownership
- Loan purpose
- Verification status
- Loan repayment/default status

## Dataset Shape Used in the Project

The executed notebook reports:

| Stage | Shape |
|---|---:|
| Raw dataset | 236,846 rows x 27 columns |
| After feature selection | 236,846 rows x 23 columns |
| After encoding | 236,846 rows x 70 columns |
| Final feature matrix | 69 features |

## Target Variable

The target column is:

```text
loan_status
```

The executed notebook uses the following class interpretation:

```text
loan_status = 1 -> Non-default / fully repaid
loan_status = 0 -> Default
```

Class distribution:

| Class | Meaning | Count |
|---|---|---:|
| 1 | Non-default | 196,959 |
| 0 | Default | 39,887 |

This imbalance is important because a model can achieve high accuracy while still performing weakly on the minority default class.

## Why Raw Data Is Not Uploaded

The raw CSV file is intentionally excluded from GitHub because:

- It may be large
- It may have redistribution restrictions
- It keeps the repository lightweight
- It avoids accidental upload of restricted or sensitive data
- The project can still be reproduced by downloading the dataset separately

## Recommended `.gitignore` Rule

Use the following rule in `.gitignore`:

```text
data/raw/
```

This prevents the raw dataset from being accidentally committed.

## Reproduction Steps

1. Download the LendingClub dataset from the original/public source.
2. Create a folder named `raw` inside `data/`.
3. Place the CSV file inside `data/raw/`.
4. Rename the file to `lending_club_dataset.csv`.
5. Update the notebook path if needed.
6. Run the clean notebook from the beginning.

Expected path:

```text
data/raw/lending_club_dataset.csv
```

## Important Note

Do not upload private, sensitive, company-owned, or personally identifiable data to this repository. Only use public or properly licensed datasets for portfolio projects.
