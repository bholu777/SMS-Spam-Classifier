# SMS Spam Classifier

A Machine Learning project that classifies SMS messages as **Spam** or **Ham (Not Spam)** using Natural Language Processing (NLP) techniques and multiple supervised learning algorithms.

---

## Overview

Spam messages are a major nuisance in digital communication. This project builds an end-to-end machine learning pipeline to automatically detect spam messages from text data.

The project covers:

- Data cleaning
- Exploratory Data Analysis (EDA)
- Text preprocessing
- Feature extraction using TF-IDF
- Training and evaluating multiple machine learning models
- Ensemble learning
- Model serialization for deployment

---

## Dataset:

The project uses the popular **SMS Spam Collection Dataset**, containing thousands of labeled SMS messages classified as either:

- **Ham** (Legitimate message)
- **Spam**

---

## Technologies Used:

- Python
- NumPy
- Pandas
- Matplotlib
- Seaborn
- NLTK
- Scikit-learn
- XGBoost
- WordCloud
- Pickle

---

## Project Workflow:

### 1. Data Cleaning

- Removed unnecessary columns
- Renamed features
- Label encoded target variable
- Removed duplicate records
- Checked for missing values

---

### 2. Exploratory Data Analysis

Performed visualizations including:

- Class distribution
- Character count analysis
- Word count analysis
- Sentence count analysis
- Pair plots
- Spam vs Ham word clouds
- Most frequent words

---

### 3. Text Preprocessing

Each SMS is processed through:

- Lowercasing
- Tokenization
- Removing punctuation
- Removing stopwords
- Stemming using Porter Stemmer

---

### 4. Feature Engineering

Converted processed text into numerical features using:

- **TF-IDF Vectorization**
- Maximum features = **3000**

---

### 5. Machine Learning Models Evaluated

- Gaussian Naive Bayes
- Multinomial Naive Bayes
- Bernoulli Naive Bayes
- Logistic Regression
- Support Vector Machine (SVM)
- Decision Tree
- K-Nearest Neighbors
- Random Forest
- AdaBoost
- Bagging Classifier
- Gradient Boosting
- XGBoost

---

### 6. Ensemble Learning

To further improve performance, the project also explores:

- Voting Classifier
- Stacking Classifier

---

## Evaluation Metrics

Models were compared using:

- Accuracy
- Precision
- Confusion Matrix

Since spam detection prioritizes minimizing false positives, **Precision** was one of the primary evaluation metrics.

---

## Model Export

The trained artifacts are saved using Pickle:

- `model.pkl`
- `vectorizer.pkl`

These files can be directly used for deployment in a web application.

---

## Repository Structure

```
Email-Spam-Classifier/
│
├── Email Spam Classifier.ipynb
├── README.md
├── model.pkl              (optional)
├── vectorizer.pkl         (optional)
└── spam.csv               (dataset if included)
```

---

## Future Improvements

- Deploy using Streamlit or Flask
- Hyperparameter tuning
- Deep Learning models (LSTM/BERT)
- Support for multilingual spam detection
- Real-time web interface

---

## Learning Outcomes

Through this project I gained practical experience in:

- Natural Language Processing (NLP)
- Text preprocessing
- Feature extraction using TF-IDF
- Machine Learning model comparison
- Ensemble learning
- Model evaluation
- Model serialization for deployment

---

## Author

**Souptik Chattaraj**

Chemical Engineering Undergraduate  
Indian Institute of Technology Kharagpur

Interested in Machine Learning, Data Science, and AI applications.