# SmartCart Segmentation System

## Project overview

SmartCart is an unsupervised machine learning project that explores customer groups using household, income, purchase, and campaign response information. Clustering helps reveal groups with similar profiles. The notebook then compares characteristics such as income and total spending.

The dataset has no predefined customer segment labels, so this project focuses on discovering and examining groups.

## Project goals

- Handle missing income values.
- Create age, customer tenure, household, and total spending features.
- Explore and filter extreme age and income values.
- Encode categories and standardize features.
- Reduce the data to three principal components for visualization.
- Compare K-means and agglomerative clustering.
- Summarize and visualize the resulting groups.

## Workflow

1. Load the customer data and inspect its columns, categories, and missing values.
2. Fill missing income values with the median.
3. Create age, tenure, total children, living arrangement, and total spending features.
4. Remove identifier and date fields after creating useful features.
5. Filter customers aged 90 or older and customers with income of 600,000 or more.
6. Encode education and living arrangement, then scale the features.
7. Use PCA to represent the data in three dimensions.
8. Explore cluster counts using the elbow method and silhouette scores.
9. Fit K-means and agglomerative clustering with four clusters and compare their results.

## Saved results

The notebook filtered the dataset from 2,240 to 2,236 customers. The elbow method suggested four clusters. The notebook visualizes both clustering methods and uses the agglomerative groups for the final customer summaries.

## Files

- `smart kart .ipynb` — feature preparation, clustering, plots, and customer summaries
- `smartcart_customers.csv` — required dataset, excluded from Git

## Get the dataset

Obtain the dataset separately and place it in this folder as `smartcart_customers.csv`.

In the notebook, load it with this relative path:

```python
df = pd.read_csv("smartcart_customers.csv")
```

## Run

From this project folder, install the dependencies and launch the notebook:

```bash
python -m pip install jupyterlab numpy pandas matplotlib seaborn scikit-learn kneed
python -m jupyterlab "smart kart .ipynb"
```