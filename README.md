# Sampling Assignment – Imbalanced Data Analysis

## Objective
The objective of this assignment is to understand the importance of sampling techniques in handling imbalanced datasets and to analyze how different sampling strategies affect the performance of various machine learning models.

Imbalanced datasets often lead to biased models. This assignment demonstrates how different sampling techniques influence model accuracy.

---

## Dataset Description
- Dataset: Credit Card Transaction Dataset
- Target Variable: Class  
  - 0 → Non-Fraud Transaction  
  - 1 → Fraud Transaction
- Dataset Nature: Highly Imbalanced

Initially, the dataset contained a large imbalance between fraud and non-fraud transactions.

---

## Data Balancing
To handle class imbalance, Random Under Sampling was applied to the majority class so that both classes contained an equal number of samples. This ensured fair training for all models.

---

## Sample Creation
From the balanced dataset:
- Five random samples were created
- Each sample used 80% of the balanced data
- Different random seeds were used to ensure variability

---

## Sampling Techniques Used

| Sampling Name | Technique |
|--------------|----------|
| Sampling1 | Random Under Sampling |
| Sampling2 | Random Over Sampling |
| Sampling3 | SMOTE |
| Sampling4 | SMOTE + Tomek Links |
| Sampling5 | No Sampling |

---

## Machine Learning Models Used

| Model ID | Algorithm |
|--------|----------|
| M1 | Logistic Regression |
| M2 | Decision Tree |
| M3 | Random Forest |
| M4 | Support Vector Machine |
| M5 | Naive Bayes |

---

## Experimental Methodology
Each of the five samples was processed using five sampling techniques.  
Each resulting dataset was trained using five different machine learning models.  
Accuracy was calculated on the test dataset.  
Final accuracy values represent the average accuracy across all samples.

---

## Accuracy Results

| Model | Sampling1 | Sampling2 | Sampling3 | Sampling4 | Sampling5 |
|------|-----------|-----------|-----------|-----------|-----------|
| M1 | 53.33 | 46.67 | 46.67 | 40.00 | 46.67 |
| M2 | 46.67 | 40.00 | 40.00 | 26.67 | 46.67 |
| M3 | 53.33 | 46.67 | 33.33 | 26.67 | 40.00 |
| M4 | 33.33 | 33.33 | 40.00 | 33.33 | 33.33 |
| M5 | 46.67 | 46.67 | 46.67 | 40.00 | 46.67 |

---

## Best Sampling Technique per Model

| Model | Best Sampling Technique |
|------|------------------------|
| M1 | Sampling1 |
| M2 | Sampling1 |
| M3 | Sampling1 |
| M4 | Sampling3 |
| M5 | Sampling1 |

---

## Discussion
Random Under Sampling performed best for most models by reducing class imbalance and noise.  
SMOTE performed better for SVM as synthetic samples improved margin-based classification.  
Hybrid sampling techniques did not consistently improve accuracy.  
This shows that the effectiveness of a sampling technique depends on the model used.

---

## Conclusion
Sampling techniques significantly influence the performance of machine learning models on imbalanced datasets. No single sampling method is universally optimal, and the choice of technique should be model-dependent.

---

## Tools and Technologies
- Python
- Pandas, NumPy
- Scikit-learn
- Imbalanced-learn
- VS Code (Jupyter Notebook)
