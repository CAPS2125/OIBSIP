# Task 1 — Iris Flower Classification

**Track:** Data Science — Oasis Infobyte SIP
**Author:** Christopher Argenis Preciado Silva

## Objective
Train a Machine Learning model to classify Iris flowers into 3 species (*Setosa*, *Versicolor*, *Virginica*) based on 4 physical measurements: sepal length, sepal width, petal length, and petal width.

## Tech Stack
- Python
- scikit-learn
- pandas
- matplotlib / seaborn
- Jupyter Notebook

## Dataset
Iris dataset built into `scikit-learn` (`sklearn.datasets.load_iris()`) — no external download required. 150 samples, 50 per species, no null values.

## Notebook Contents
1. Dataset loading
2. Exploratory Data Analysis (EDA): shape, dtypes, null check, descriptive statistics
3. Visualizations: pairplot, box plots per feature, correlation heatmap
4. Feature selection discussion
5. Train/test split (80/20, stratified)
6. Training of 3 classifiers: Logistic Regression, K-Nearest Neighbors, Random Forest
7. Evaluation: accuracy, confusion matrix, classification report (precision, recall, F1)
8. Model comparison and identification of the best-performing model with justification

## Results
*(Fill in after running the notebook: accuracy for each model and the winning model)*

- Logistic Regression: accuracy = ___
- K-Nearest Neighbors: accuracy = ___
- Random Forest: accuracy = ___
- **Best model:** ___

## How to Run
1. Open `Task1_IrisClassification.ipynb` in Google Colab or Jupyter Notebook.
2. Run all cells in order (Run All).
3. No data files need to be uploaded — the dataset loads automatically from scikit-learn.

## Folder Structure
```
OIBSIP/DataScience-Task1-IrisClassification/
├── Task1_IrisClassification.ipynb
├── README.md
└── screenshots/ (add screenshots of the visualizations and final results)
```
