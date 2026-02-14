

## Model Comparison & Best Model Selection

### Overview

This project compares multiple machine learning classification models using the Breast Cancer dataset and selects the best model based on performance metrics.

---

###  Tools Used

* Python
* Pandas
* Scikit-learn
* Matplotlib
* Joblib

---

### Models Compared

* Logistic Regression
* Decision Tree
* Random Forest
* Support Vector Machine (SVM)

---

###  Process

1. Loaded dataset from sklearn
2. Performed train-test split (80-20)
3. Applied feature scaling
4. Trained multiple models
5. Evaluated using:

   * Accuracy
   * Precision
   * Recall
   * F1-Score
6. Compared performance using a bar chart
7. Selected and saved the best model

---

###  Evaluation

Best model selected based on:

* High Test Accuracy
* High F1-Score
* Good generalization (low train-test gap)

---

###  Output

* Model comparison table
* Comparison plot
* `best_model.pkl` file


