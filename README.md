# Statistical Performance Analysis of Email Spam Classification

This project was developed as part of the **Statistics for Data Science** course at **Kocaeli University (KOÜ)**. It focuses on evaluating a machine learning model's performance through rigorous statistical methods, moving beyond simple accuracy metrics to validate reliability using probability distributions and hypothesis testing.

## 📌 Project Overview
The core objective is to classify emails as "Spam" or "Normal" using the **Spambase Dataset** and to statistically prove that the model's results are not due to chance.

### Key Features
* **Logistic Regression Modeling:** Binary classification of emails based on word and character frequencies.
* **Binomial Distribution Analysis:** Modeling correct predictions as Bernoulli trials to calculate 95% Confidence Intervals.
* **CLT Verification:** Using 30-Fold Cross-Validation to demonstrate the Central Limit Theorem in model performance.
* **Normality Testing:** Applying the Shapiro-Wilk test to mathematically verify the distribution of accuracy scores.

## 📊 Dataset
The dataset used is the **UCI Spambase Dataset**, which contains 4,601 email instances with 57 features:
* 48 word frequency features.
* 6 character frequency features.
* 3 capital run-length features.
* Target: `is_spam` (1 for spam, 0 for normal).

## 🛠️ Installation & Requirements
Ensure you have Python 3.8+ installed. You can install the required libraries using the provided `requirements.txt` file:

```bash
pip install -r requirements.txt