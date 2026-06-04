# Hybrid Machine Learning Model for Fake News Detection Using Text Feature Optimization

## Overview

Fake news has become a major challenge in the digital era, influencing public opinion and spreading misinformation. This project presents a Hybrid Machine Learning Model for Fake News Detection using advanced text preprocessing, TF-IDF feature extraction, and multiple machine learning algorithms.

The system classifies news articles as Fake or Real based on their textual content and compares the performance of different machine learning models.

---

## Objectives

* Detect fake and real news articles automatically.
* Apply text preprocessing and feature optimization techniques.
* Compare the performance of multiple machine learning algorithms.
* Develop a hybrid model for improved classification performance.
* Evaluate models using standard performance metrics.

---

## Dataset

Dataset Used: Fake and Real News Dataset

Total Records: 44,898

Classes:

* Fake News (Label = 0)
* Real News (Label = 1)

Dataset Features:

* Title
* Text
* Subject
* Date

---

## Methodology

### 1. Data Collection

The Fake and Real News Dataset was collected and loaded into the system.

### 2. Data Preprocessing

The following preprocessing techniques were applied:

* Lowercase conversion
* URL removal
* Special character removal
* Stopword removal
* Text normalization

### 3. Feature Extraction

TF-IDF (Term Frequency–Inverse Document Frequency) was used to convert textual data into numerical vectors.

Parameters:

* Max Features: 5000
* N-Gram Range: (1,2)

### 4. Machine Learning Models

The following models were trained and evaluated:

1. Logistic Regression
2. Random Forest Classifier
3. Multinomial Naive Bayes
4. Hybrid Voting Classifier

### 5. Model Evaluation

Performance was evaluated using:

* Accuracy
* Precision
* Recall
* F1-Score
* Confusion Matrix

---

## Results

| Model                    | Accuracy |
| ------------------------ | -------- |
| Logistic Regression      | 99.01%   |
| Random Forest            | 99.80%   |
| Naive Bayes              | 95.37%   |
| Hybrid Voting Classifier | 99.13%   |

Best Performing Model:
Random Forest Classifier (99.80%)

---

## Technologies Used

* Python
* Pandas
* NumPy
* Scikit-Learn
* NLTK
* Matplotlib
* Joblib

---



## Future Scope

* Deep Learning based classification
* BERT and Transformer models
* Real-time news verification system
* Web application deployment
* Multilingual fake news detection

---

## Conclusion

A machine learning based fake news detection system was successfully developed using TF-IDF feature extraction and multiple classification algorithms. Among all evaluated models, Random Forest achieved the highest accuracy of 99.80%, demonstrating excellent capability in distinguishing fake and real news articles.

The developed system can serve as a reliable foundation for automated misinformation detection and future AI-driven news verification platforms.

---

## Author

Project Title:
Hybrid Machine Learning Model for Fake News Detection Using Text Feature Optimization

Developed using Python and Machine Learning.

