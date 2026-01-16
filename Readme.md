# Phishing Websites Detection Using Machine Learning 🛡️

**Created by:** Siddharth Shinde

**Technologies:** Python, Scikit-learn, CatBoost, XGBoost, Gradient Boosting, Pandas, NumPy

---

## Project Overview

Phishing attacks are one of the most common cybersecurity threats. Attackers create **fake websites or use social engineering** to steal sensitive information like usernames, passwords, and account details.

This project implements a **machine learning-based phishing detection system** that analyzes website features to classify URLs as **safe or malicious**. Multiple ML models are trained and compared to find the most accurate solution.

---

## Key Features

- Detects phishing websites using **ML classification algorithms**  
- Explores **multiple models** for evaluation:
    - Gradient Boosting Classifier  
    - CatBoost Classifier  
    - XGBoost  
    - Random Forest  
    - Support Vector Machine (**SVM**)  
    - Decision Tree, **KNN**, Logistic Regression, Multi-layer Perceptron  
- Performs **Exploratory Data Analysis (**EDA**)** to understand which features are most important  
- Achieved **high accuracy (up to 97.4%)** using Gradient Boosting

---

## Dataset & Features

Key features used for classification:

- **HTTPS** – Whether the website uses **HTTPS**  
- **AnchorURL** – Characteristics of anchor tags  
- **WebsiteTraffic** – Popularity metrics  
- Additional features that affect phishing likelihood

> Features like **HTTPS**, AnchorURL, and WebsiteTraffic have the **highest impact** on model performance.

---

## Model Performance

| ML Model                     | Accuracy | F1 Score | Recall | Precision |
|-------------------------------|---------|----------|--------|-----------|
| Gradient Boosting Classifier   | 0.974   | 0.977    | 0.994  | 0.986     |
| CatBoost Classifier            | 0.972   | 0.975    | 0.994  | 0.989     |
| XGBoost Classifier             | 0.969   | 0.973    | 0.993  | 0.984     |
| Multi-layer Perceptron         | 0.969   | 0.973    | 0.995  | 0.981     |
| Random Forest                  | 0.967   | 0.971    | 0.993  | 0.990     |
| Support Vector Machine         | 0.964   | 0.968    | 0.980  | 0.965     |
| Decision Tree                  | 0.960   | 0.964    | 0.991  | 0.993     |
| K-Nearest Neighbors            | 0.956   | 0.961    | 0.991  | 0.989     |
| Logistic Regression            | 0.934   | 0.941    | 0.943  | 0.927     |
| Naive Bayes Classifier         | 0.605   | 0.454    | 0.292  | 0.997     |

> **Gradient Boosting Classifier** achieved the highest performance with **97.4% accuracy**.

---

## Installation & Setup

1. Make sure **Python 3.6+** is installed.  
2. Clone the repository:  
git clone [https://github.com/<your-username>/phishing-ml-detection.git](https://github.com/<your-username>/phishing-ml-detection.git)
3. Install required packages:
pip install -r requirements.txt --user
4. Run the Jupyter notebook or Python scripts to explore **EDA** and model predictions.

---
## How It Works
1. Extract features from the **URL** (**HTTPS**, anchor links, traffic metrics, etc.)
2. Perform **EDA** to understand feature importance
3. Train multiple ML models and evaluate their performance
4. Use the best-performing model (Gradient Boosting) for phishing **URL** prediction

---

## Conclusion

1. The project demonstrates how ML can detect phishing websites with high accuracy.
2. Feature analysis revealed that **HTTPS**, AnchorURL, and WebsiteTraffic are critical indicators.
3. Gradient Boosting Classifier reduces risk of malicious URLs by 97.4%, making it a practical cybersecurity tool.
4. Provides hands-on experience with feature engineering, model evaluation, and cybersecurity applications.

---

## Skills & Concepts Learned

1. Python programming and data manipulation (NumPy, Pandas)
2. Machine Learning models (Gradient Boosting, CatBoost, XGBoost, Random Forest, **SVM**)
3. Model evaluation metrics (Accuracy, Precision, Recall, F1-score)
4. Feature engineering and analysis
5. Practical application of ML in cybersecurity

---