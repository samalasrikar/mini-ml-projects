# CreditWise Loan System

## Project overview

CreditWise is a supervised machine learning project that uses applicant and loan information to predict the approval outcome recorded in a dataset. The target column is `Loan_Approved`.

The notebook demonstrates a classification workflow, from checking data quality through comparing models on a held-out test set. Its predictions are an educational analysis and should not be used to make real lending decisions.

## Project goals

- Explore loan approval outcomes and applicant information.
- Handle missing numerical and categorical values.
- Examine relationships between approval, income, credit score, loan amount, and other fields.
- Encode categories and scale model inputs.
- Compare classifiers using accuracy, precision, recall, and F1 score.
- Check whether squared credit score and debt-to-income ratio features affect the results.

## Workflow

1. Load the loan application data and inspect its columns and missing values.
2. Fill missing numeric values with the mean and missing categories with the most frequent value.
3. Explore approval outcomes and selected applicant features with charts.
4. Remove the applicant ID and encode categorical fields.
5. Split the data into training and test sets, then scale the model inputs.
6. Train logistic regression, k-nearest neighbors, and Gaussian naive Bayes models.
7. Add squared credit score and debt-to-income ratio features, then compare the models again.

## Saved results

In the final saved experiment, evaluated on 200 test applications:

| Model | Accuracy | Precision | Recall | F1 score |
| --- | ---: | ---: | ---: | ---: |
| Logistic regression | 87.5% | 79.0% | 80.3% | 79.7% |
| K-nearest neighbors (7 neighbors) | 75.5% | 63.0% | 47.5% | 54.2% |
| Gaussian naive Bayes | 86.5% | 78.3% | 77.0% | 77.7% |

Logistic regression had the highest accuracy in that saved run. These results come from one train-test split.

## Files

- `loan approval system.ipynb` — analysis, feature preparation, model training, and evaluation
- `loan_approval_data.csv` — required dataset, excluded from Git

## Get the dataset

Obtain the dataset separately and place it in this folder as `loan_approval_data.csv`.

In the notebook, load it with this relative path:

```python
df = pd.read_csv("loan_approval_data.csv")
```

## Run

From this project folder, install the dependencies and launch the notebook:

```bash
python -m pip install jupyterlab numpy pandas matplotlib seaborn scikit-learn
python -m jupyterlab "loan approval system.ipynb"
```