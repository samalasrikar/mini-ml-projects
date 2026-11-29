# Mini ML Projects

This repository contains two Python machine learning projects built with Jupyter notebooks. CreditWise explores loan approval classification. SmartCart uses customer data to explore customer groups through clustering.

## Projects

### CreditWise Loan System

A supervised learning project that compares models for predicting the approval outcome recorded in historical loan applications. The notebook includes data cleaning, exploratory analysis, encoding, scaling, feature engineering, and model evaluation.

Models compared include logistic regression, k-nearest neighbors, and Gaussian naive Bayes.

[Read the CreditWise project details](creditwise-loan-system/README.md)

### SmartCart Segmentation System

An unsupervised learning project that groups retail customers based on household, income, and purchase information. It includes feature engineering, scaling, PCA visualization, and comparisons of clustering methods.

The notebook explores cluster counts with the elbow method and silhouette scores, then compares K-means and agglomerative clustering.

[Read the SmartCart project details](smartcart-segmentation-system/README.md)

## Tools

- Python and Jupyter Notebook
- pandas and NumPy
- Matplotlib and Seaborn
- scikit-learn
- kneed, for the SmartCart elbow analysis

## Install dependencies

```bash
python -m pip install jupyterlab numpy pandas matplotlib seaborn scikit-learn kneed
```

## Datasets

The datasets are excluded from this repository. Obtain each dataset separately and place it in the matching project folder. See the project READMEs for the required filenames.