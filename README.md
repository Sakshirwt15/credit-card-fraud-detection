# 💳 Credit Card Fraud Detection

A machine learning project for detecting fraudulent credit card transactions using classification techniques on a highly imbalanced dataset.

## 📌 Project Overview

Credit card fraud detection is a challenging classification problem because fraudulent transactions represent only a very small proportion of all transactions. In such highly imbalanced datasets, traditional evaluation metrics such as **accuracy** can be misleading because a model can achieve high accuracy while performing poorly on the minority fraud class.

This project explores different machine learning and data-resampling techniques for handling class imbalance and focuses on evaluation metrics such as **Precision, Recall, F1-Score, ROC-AUC, and Precision-Recall AUC (PR-AUC)**.

The project follows the complete machine learning workflow from exploratory data analysis to final model evaluation and threshold optimization.

---

## 🎯 Objectives

* Analyze the characteristics of a highly imbalanced fraud detection dataset.
* Perform exploratory data analysis (EDA).
* Apply feature engineering and preprocessing techniques.
* Split the dataset into training, validation, and test sets.
* Handle class imbalance using resampling techniques.
* Train and compare multiple classification models.
* Evaluate models using appropriate metrics for imbalanced classification.
* Optimize the prediction threshold for fraud detection.
* Select the best-performing model.
* Evaluate the final model on unseen test data.
* Develop a foundation for deploying the fraud detection model as a web application.

---

## 🔍 Project Workflow

The project follows these major steps:

1. **Data Loading & Exploration**

   * Load the credit card transaction dataset.
   * Inspect data types, missing values and class distribution.
   * Analyze fraudulent vs. legitimate transactions.

2. **Exploratory Data Analysis**

   * Analyze transaction amount and time.
   * Study feature distributions.
   * Visualize the class imbalance.
   * Explore relationships between features and fraud.

3. **Data Preprocessing**

   * Prepare features and target variable.
   * Perform necessary feature engineering and scaling.
   * Split the dataset into training, validation and test sets.

4. **Baseline Modeling**

   * Train classification models on the original imbalanced dataset.
   * Evaluate their performance on the validation set.

5. **Handling Class Imbalance**

   * Apply resampling techniques to improve minority-class detection.
   * Train models using the resampled training data.
   * Compare performance against the baseline models.

6. **Model Comparison**

   * Compare different classification approaches.
   * Evaluate Precision, Recall, F1-Score, ROC-AUC and PR-AUC.
   * Select the most suitable model for fraud detection.

7. **Threshold Optimization**

   * Analyze model prediction probabilities.
   * Find an optimized classification threshold.
   * Improve the balance between detecting fraud and reducing false positives.

8. **Final Evaluation**

   * Apply the selected model and optimized threshold to the test dataset.
   * Report the final performance.

---

## 📊 Dataset

The project uses the **Credit Card Fraud Detection dataset** available on Kaggle:

🔗 [Credit Card Fraud Detection Dataset – Kaggle](https://www.kaggle.com/datasets/mlg-ulb/creditcardfraud)

The dataset contains transactions made by European cardholders in September 2013.

### Dataset Statistics

* **Total transactions:** 284,807
* **Fraudulent transactions:** 492
* **Legitimate transactions:** 284,315
* **Fraud percentage:** approximately 0.172%

The dataset is therefore **highly imbalanced**, making fraud detection significantly more challenging.

### Features

The dataset contains:

* `Time` – seconds elapsed between the transaction and the first transaction.
* `Amount` – transaction amount.
* `V1` to `V28` – anonymized principal components obtained using PCA.
* `Class` – target variable:

  * `0` → Legitimate transaction
  * `1` → Fraudulent transaction

Due to confidentiality concerns, the original transaction features are not provided.

---

## ⚖️ Why Accuracy Is Not Enough

Because fraudulent transactions represent only around **0.172%** of the dataset, accuracy alone is not an appropriate metric.

For example, a model that predicts almost every transaction as legitimate could achieve very high accuracy while failing to detect actual fraud.

Therefore, this project focuses on:

| Metric        | Purpose                                                         |
| ------------- | --------------------------------------------------------------- |
| **Precision** | How many transactions predicted as fraud were actually fraud    |
| **Recall**    | How many actual fraud transactions were detected                |
| **F1-Score**  | Balance between Precision and Recall                            |
| **ROC-AUC**   | Overall ranking/classification performance                      |
| **PR-AUC**    | More informative performance measure for highly imbalanced data |

For fraud detection, **Recall and PR-AUC are particularly important** because missing fraudulent transactions can be costly.

---

## 🛠️ Technologies Used

* **Python**
* **Pandas**
* **NumPy**
* **Scikit-learn**
* **Matplotlib**
* **Seaborn**
* **Jupyter Notebook**
* **XGBoost** *(if used in the final notebook)*

---

## 📁 Project Structure

```text
Credit-Card-Fraud-Detection/
│
├── Kaggle Credit Fraud Detection-Copy1.ipynb
├── README.md
├── requirements.txt
├── .gitignore
│
├── app.py                  # Added for deployment
└── fraud_model.pkl         # Trained model for deployment
```

> **Note:** The dataset file is kept locally and can be excluded from GitHub using `.gitignore` because of its size. The dataset can be downloaded directly from Kaggle using the link provided above.

---

## 🚀 How to Run the Project

### 1. Clone the repository

```bash
git clone https://github.com/YOUR_USERNAME/credit-card-fraud-detection.git
cd credit-card-fraud-detection
```

### 2. Install dependencies

```bash
pip install -r requirements.txt
```

### 3. Open the Jupyter Notebook

```bash
jupyter notebook
```

Open:

```text
Kaggle Credit Fraud Detection-Copy1.ipynb
```

and run the cells from top to bottom.

---

## 📈 Results

The final model and its performance will be documented here after completing model comparison and threshold optimization.

### Final Model

**Model:** `To be updated after final model selection`

### Performance

| Metric    | Score |
| --------- | ----: |
| Precision |   TBD |
| Recall    |   TBD |
| F1-Score  |   TBD |
| ROC-AUC   |   TBD |
| PR-AUC    |   TBD |

> These values will be updated after the final model is selected and evaluated on the test dataset.

---

## 🌐 Deployment

The project can be extended into an interactive fraud detection application using **Streamlit**.

### Planned Deployment Architecture

```text
Machine Learning Model
        ↓
   Streamlit App
        ↓
      Render
        ↓
 Live Fraud Detection Dashboard
```

**Live Demo:** Coming soon

**Deployment:** Render

---

## 📓 Jupyter Notebook

The complete analysis, preprocessing, model training and evaluation can be found in the project notebook:

**[View Jupyter Notebook](./Kaggle%20Credit%20Fraud%20Detection-Copy1.ipynb)**

---

## 📚 References

* [Credit Card Fraud Detection Dataset – Kaggle](https://www.kaggle.com/datasets/mlg-ulb/creditcardfraud)
* Andrea Dal Pozzolo, Olivier Caelen, Reid A. Johnson and Gianluca Bontempi, *Calibrating Probability with Undersampling for Unbalanced Classification*, IEEE Symposium on Computational Intelligence and Data Mining (CIDM), 2015.

---

## 👩‍💻 Author

**Sakshi Rawat**

GitHub: [@sakshirwt15](https://github.com/sakshirwt15)
