# vortextech-aiml-week4.
# Sentiment Analysis using TF-IDF and Logistic Regression

## Project Overview

This project is the final capstone task for the AI & ML Internship Track.

The objective is to build a Natural Language Processing (NLP) model that classifies movie reviews as Positive or Negative.

The project demonstrates the complete NLP pipeline including:

- Data loading
- Text preprocessing
- Feature extraction using TF-IDF
- Model training
- Model evaluation
- Predicting custom reviews

---

## Dataset

Dataset:
IMDb Dataset of 50K Movie Reviews

Source:
https://www.kaggle.com/datasets/lakshmi25npathi/imdb-dataset-of-50k-movie-reviews

Columns:

- review
- sentiment

---

## Technologies Used

- Python
- Pandas
- NumPy
- Scikit-learn
- NLTK
- Regular Expressions
- Jupyter Notebook

---

## Workflow

### 1. Load Dataset

Load the IMDb movie review dataset using Pandas.

### 2. Explore Dataset

- Display first rows
- Check missing values
- Check class balance

### 3. Text Cleaning

The reviews are cleaned by:

- Converting to lowercase
- Removing punctuation
- Removing numbers
- Removing special characters
- Removing extra spaces

### 4. Feature Extraction

Convert cleaned text into numerical vectors using TF-IDF.

```python
TfidfVectorizer(max_features=5000)
```

### 5. Train/Test Split

Split dataset into:

- 80% Training
- 20% Testing

### 6. Model Training

Train a Logistic Regression classifier.

### 7. Model Evaluation

Metrics used:

- Accuracy
- F1 Score
- Confusion Matrix
- Classification Report

### 8. Custom Predictions

The trained model predicts sentiment for custom sentences.

Example:

- "This movie was amazing!"
- "Worst film I have ever watched."
- "The acting was okay but the story was boring."

---

## Results

Example Performance

Accuracy:
95%

F1 Score:
95%

(The exact values may vary.)

---

## Model Limitation

The model performs well on normal reviews but may struggle with:

- Sarcasm
- Irony
- Complex emotional expressions
- Mixed sentiments

---

## Conclusion

This project demonstrates an end-to-end NLP workflow using TF-IDF and Logistic Regression for sentiment classification. It successfully predicts whether a review expresses positive or negative sentiment with high accuracy.
