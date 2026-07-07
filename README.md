# Email-Spam-Detection
Email spam detection using NLP and Naive Bayes classifier with Python, NLTK and Scikit-learn.
# Email Spam Detection

## Overview
This project classifies emails as spam or not spam using
Natural Language Processing and Machine Learning techniques.
The dataset contains email messages labelled as spam or ham.
Built with Python in Google Colab.

## Dataset
- Source: emails.csv
- Target: spam (1 = Spam, 0 = Ham/Not Spam)
- Type: Binary Classification problem

## Key Columns
| Column | Description |
|--------|-------------|
| text | Email message content |
| spam | 1 = Spam, 0 = Not Spam |

## Steps
1. Data Loading and Exploration
2. Text Preprocessing (cleaning, stopwords removal)
3. Feature Extraction (CountVectorizer / TF-IDF)
4. Train Test Split (80/20)
5. Naive Bayes Classifier
6. Evaluation (Accuracy, Confusion Matrix)

## Technologies
- Python, Pandas, NumPy
- NLTK, Scikit-learn
- Matplotlib, Google Colab

## Results
- Model: Naive Bayes Classifier
- Accuracy: ~94%

## Author
Abinaya Anbazhagan
