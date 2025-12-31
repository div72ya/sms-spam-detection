# SMS Spam Detection — NLP Classification

## Overview
This project implements a supervised machine learning system to classify SMS messages as spam or ham (non-spam). It uses Natural Language Processing (NLP) techniques to clean and transform text data and applies classification algorithms to detect unwanted messages automatically.

This system can help reduce spam communication and improve user experience in messaging platforms.

## Problem Statement
Given a dataset of labeled SMS messages, the objective is to build a model that can accurately classify new, unseen messages as spam or non-spam.

The main challenges include handling noisy text data, extracting meaningful features, and selecting an appropriate classification model.

## Dataset
The dataset consists of SMS messages labeled as either:
- Spam
- Ham (legitimate messages)

Each record contains the message text and its corresponding label.

## Methodology

### Data Preprocessing
- Converted text to lowercase
- Removed punctuation, numbers, and special characters
- Tokenized messages into words
- Removed stopwords
- Applied stemming to reduce words to their base form

### Feature Engineering
- Transformed cleaned text into numerical form using TF-IDF vectorization

### Model Building
- Trained supervised classification models including:
  - Naive Bayes
  - Logistic Regression

### Evaluation
- Evaluated models using accuracy, precision, recall, and F1-score
- Compared performance to select the best model

## Results
The trained models achieved high accuracy and balanced precision and recall, effectively distinguishing spam from legitimate messages.

## Technologies Used
- Python
- Pandas
- NumPy
- Scikit-learn
- NLTK
- Matplotlib

## How to Run

1. Clone the repository:
git clone https://github.com/div72ya/sms-spam-detection.git

2. Navigate to the project directory:
cd sms-spam-detection

3. Install dependencies:
pip install pandas numpy scikit-learn nltk matplotlib

4. Open and run the notebook:
SMS.ipynb

## Future Improvements
- Use word embeddings such as Word2Vec or BERT
- Add deep learning models like LSTM for sequence classification
- Deploy the model as a web application or API

## Acknowledgements
This project was developed as part of an academic data science mini project to practice NLP and supervised learning techniques.

## Contact
GitHub: https://github.com/div72ya  
LinkedIn: https://linkedin.com/in/divya-sharma-student
