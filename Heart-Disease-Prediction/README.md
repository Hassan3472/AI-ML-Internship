# Heart Disease Prediction Task

This repository contains the implementation and analysis for predicting heart disease risk based on clinical health data, conducted as part of the DevelopersHub AI/ML Engineering Internship.

## Task Objective
The primary objective of this task is to develop a machine learning model capable of predicting whether a patient is at risk of heart disease. The prediction is based on a comprehensive set of clinical health indicators.

## Dataset Used
The project utilizes the **Heart Disease UCI Dataset** (`heart disease uci.csv`). This dataset includes various attributes such as age, sex, chest pain type, resting blood pressure, cholesterol levels, fasting blood sugar, resting electrocardiographic results, maximum heart rate achieved, exercise-induced angina, ST depression, slope of the peak exercise ST segment, number of major vessels colored by fluoroscopy, and thalassemia.

## Models Applied
Two different machine learning models were applied and evaluated for this prediction task:
1.  **Logistic Regression**: A linear probabilistic classifier, known for its interpretability and stability.
2.  **Decision Tree Classifier**: A rule-based non-linear classifier, capable of capturing complex interactions within the data.

## Key Results and Findings

### Model Performance Summary
| Metric                       | Logistic Regression | Decision Tree |
|:-----------------------------|--------------------:|--------------:|
| **Accuracy**                 | 58.70%              | 60.87%        |
| **Precision (Heart Disease)**| 88.89%              | 85.85%        |
| **Recall (Sensitivity)**     | 86.27%              | 89.22%        |
| **F1 Score**                 | 87.56%              | 87.50%        |
| **ROC-AUC Score**            | 0.9183              | 0.9165        |
| **CV ROC-AUC (mean)**        | 0.8933              | 0.8973        |

-   Both models demonstrated strong predictive capabilities with ROC-AUC scores above 0.90, indicating excellent discrimination between healthy and diseased individuals.
-   The Decision Tree slightly outperformed Logistic Regression in overall accuracy and recall for the Heart Disease class, which is crucial in medical contexts to minimize false negatives.

### Top 5 Predictors of Heart Disease
Based on feature importance analysis, the most influential factors for predicting heart disease are:
1.  **`cp` (Chest Pain Type)**: Asymptomatic chest pain showed the highest association with heart disease.
2.  **`thalach` (Max Heart Rate)**: Lower maximum heart rates achieved during exercise were a significant indicator of risk.
3.  **`ca` (Major Vessels Coloured)**: Directly measures arterial blockage, a strong predictor.
4.  **`oldpeak` (ST Depression)**: An ECG biomarker indicating myocardial ischemia (reduced blood flow to the heart).
5.  **`exang` (Exercise Angina)**: Presence of exercise-induced angina is a strong clinical warning sign.

### Clinical Takeaways
-   The dataset exhibits a class imbalance, with a higher prevalence of heart disease patients. This highlights the importance of metrics like ROC-AUC and recall over simple accuracy.
-   Patients with heart disease tend to be older, but age alone is not a definitive predictor; a combination of clinical factors is more indicative.
-   Cholesterol levels, in isolation, were not as strong a predictor as expected, suggesting that more granular lipid panel data (e.g., LDL/HDL ratios) might offer deeper insights.
-   A combined assessment of `cp`, `thalach`, `ca`, `oldpeak`, and `exang` appears to be highly effective in identifying heart disease risk, capturing a significant majority of cases.

**Disclaimer:** These models and findings are for educational and research purposes only and should not be used as a substitute for professional medical advice, diagnosis, or treatment.
