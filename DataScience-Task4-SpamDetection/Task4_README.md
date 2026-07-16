# Task 4 — Email Spam Detection with Machine Learning

**Track:** Data Science — Oasis Infobyte SIP
**Author:** Christopher Argenis Preciado Silva

## Objective
Build a Natural Language Processing (NLP) binary classifier that distinguishes spam messages from legitimate (ham) messages.

## Tech Stack
- Python
- pandas
- scikit-learn (TF-IDF, Multinomial Naive Bayes, Logistic Regression)
- NLTK
- WordCloud (bonus visualization)
- Jupyter Notebook

## Dataset
**SMS Spam Collection Dataset** — download from [Kaggle](https://www.kaggle.com/) or the [UCI Machine Learning Repository](https://archive.ics.uci.edu/). Place the file in the same folder as the notebook and update the `DATA_PATH` variable if your filename differs from `spam.csv`.

Expected columns after mapping: `label` (ham/spam), `message` (raw text).

## Notebook Contents
1. Class distribution check (ham vs. spam)
2. Text preprocessing pipeline: lowercase, punctuation/number removal, stopword removal, stemming
3. TF-IDF feature extraction (with explanation of what TF-IDF measures)
4. Train/test split (stratified)
5. Training of 2 classifiers: Multinomial Naive Bayes, Logistic Regression
6. Evaluation: accuracy, precision, recall, F1-score, confusion matrix
7. Discussion: why recall is particularly important for spam detection
8. Bonus: WordCloud visualizations for spam vs. ham vocabulary

## Results
*(Fill in after running the notebook)*

- Multinomial Naive Bayes: accuracy = ___, precision = ___, recall = ___, F1 = ___
- Logistic Regression: accuracy = ___, precision = ___, recall = ___, F1 = ___
- **Best model (by recall):** ___

## How to Run
1. Download the SMS Spam Collection dataset (Kaggle or UCI).
2. Place it in the same folder as `Task4_SpamDetection.ipynb` (or upload it to your Colab session), and update `DATA_PATH` if needed.
3. If `wordcloud` isn't installed in your environment, run `pip install wordcloud` first (or add `!pip install wordcloud` as a cell in Colab).
4. Run all cells in order (Run All).

## Folder Structure
```
OIBSIP/DataScience-Task4-SpamDetection/
├── Task4_SpamDetection.ipynb
├── README.md
└── screenshots/ (add screenshots of the visualizations and final results)
```
