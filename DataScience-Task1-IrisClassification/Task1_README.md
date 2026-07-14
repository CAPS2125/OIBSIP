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
Model: Logistic Regression
Accuracy: 0.9333

Ranking report:
              precision    recall  f1-score   support

      setosa       1.00      1.00      1.00        10 
      versicolor   0.90      0.90      0.90        10 
      virginica    0.90      0.90      0.90        10

    accuracy                           0.93        30
    macro avg      0.93      0.93      0.93        30
    weighted avg   0.93      0.93      0.93        30


Model: K-Nearest Neighbors
Accuracy: 0.9333

Ranking report:
              precision    recall  f1-score   support

      setosa       1.00      1.00      1.00        10 
      versicolor   0.83      1.00      0.91        10
      virginica    1.00      0.80      0.89        10

    accuracy                           0.93        30
    macro avg      0.94      0.93      0.93        30
    weighted avg   0.94      0.93      0.93        30


Model: Random Forest
Accuracy: 0.9000

Ranking report:
              precision    recall  f1-score   support

      setosa       1.00      1.00      1.00        10
      versicolor   0.82      0.90      0.86        10 
      virginica    0.89      0.80      0.84        10

    accuracy                           0.90        30
    macro avg      0.90      0.90      0.90        30
    weighted avg   0.90      0.90      0.90        30

- Logistic Regression: accuracy = 0.9333
- K-Nearest Neighbors: accuracy = 0.9333
- Random Forest: accuracy = 0.90
- **Best model:** Logistic Regression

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
