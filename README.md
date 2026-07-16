# Heart Disease Prediction: Cardiovascular Risk Detection

## Overview
This project focuses on predicting the presence of heart disease in patients using various machine learning classification models. By analyzing clinical and non-invasive test data, the goal is to accurately classify cardiovascular risk and extract key insights into the risk factors associated with heart disease.

## Project Workflow
The analysis and model development are entirely contained within the 'UCI CVD Prediction.ipynb' notebook. The workflow is structured as follows:

**Exploratory Data Analysis (EDA):** Visualizing feature distributions, including target variable balance, age distribution, chest pain types and maximum heart rate trends.

**Data Preprocessing:** Handling missing values using median imputation, cleaning the target column (converting >0 to 1 for binary classification), and applying standard scaling to features.

**Model Development:** Training multiple classifiers including Logistic Regression, Decision Tree, Random Forest, Gradient Boosting, Support Vector Machines (SVM) and K-Neaest Neighbors (KNN).

**Hyperparameter Tuning:** Optimizing model performance using GridSearchCV.

**Model Evaluation:** Comparing models using robust metrics such as Accuracy, Precision, Recall, F1-Score and ROC-AUC.

**Insights:** Identifying and analyzing key risk factors for cardiovascular disease.

## Dataset
The dataset is directly fetched from the official **UCI Machine Learning Repository** (Dataset ID: 45) using the 'ucimlrepo'.

**Instances:** 303 patients.

**Features:** 13 clinical attributes including age, sex, chest pain type (cp), resting blood pressure (trestbps), cholesterol (chol), fasting blood sugar (fbs), resting electrocardiographic results (restecg), maximum heart rate achieved (thalach), exercise-induced angina (exang), ST depression (oldpeak), the slope of the peak exercise ST segment (slope), number of major vessels (ca) and thalassemia (thal).

**Target:** Binary classification where '0' indicates No Heart Disease and '1' indicates the presence of Heart Disease.

## Requirements
To run this notebook locally, you will need Python installed along with the following libraries:

'pandas'

'numpy'

'matplotlib'

'seaborn'

'scikit-learn'

'ucimlrepo' ( for fetching the dataset directly from UCI servers)

## Results
After training and tuning multiple classification models, the **KNN** performed the best, achieving on overall accuracy of **91%** on the test set.

| Model  |  Accuracy  |  Precision  |  Recall  |  F1-Score  |  ROC-AUC |

| **[ KNN ]** | **[0.91]** | **[0.87]** | **[0.96]** | **[0.91]** | **[0.95]** |

| [ Gradient Boosting ] | [0.88] | [0.86] | [0.89] | [0.87] | [0.93] |

| [ Tuned Random Forest ] | [0.88] | [0.86] | [0.89] | [0.87] | [0.94] |

| [ Random Forest ] | [0.86] | [0.83] | [0.89] | [0.86] | [0.95] |

| [ SVM ] | [0.85] | [0.85] | [0.82] | [0.83] | [0.93] |

| [ Logistic Regression ] | [0.81] | [0.79] | [0.82] | [0.80] | [0.93] |

| [ Decision Tree ] | [0.80] | [0.83] | [0.71] | [0.76] | [0.79] |

## Analysis

**The Accuracy Winner:** The **KNN(K-Nearest Neighbors)** model emerged as the top performer with an F1-Score of **0.915**. It demonstrated the most robust balance in classification, making it the most reliable model for raw prediction accuracy in this specific test.

**The Clinical Interpretability Winner:** While **KNN** performed best on metrics, the **Tuned Random Forest** remains a critical component of this project.Its ability to provide **Feature Importance** rankings allow clinicians to understand the specific risk factors - such as chest pain type or maximum heart rate - driving a patient's risk profile. 

## Key Insights
Analysis of the models highlights the following clinical attributes as the most significant predictors for cardiovascular risk:

1. **'thalach' (Maximum Heart Rate Achieved):** A critical indicator in physical stress tests; variations here are strongly predictive of underlying heart conditions.

2. **'thal_7.0' (Reversible Defect):** The presence of a reversible defect in thallium heart scans is a high-risk indicator for heart disease.

3. **'oldpeak' (ST Depression Induced by Exercise):** Significant ST depression often indicates poor blood flow to the heart muscle, serving as a primary marker for coronary artery disease.

4. **'cp_4' (Asymptomatic Chest Pain):** This specific category of chest pain is a major red flag that models frequently identify as a high-risk symptom, even when the patient is not presenting typical symptoms.

5. **'ca' (Number of Major Vessels Colored by Fluoroscopy):** The number of major vessels blocked is a direct anatomical indicator of coronary health and a key metric for determining disease severity.

## Installation and Usage

1. Clone this repository to your local machine.

2. Ensure you have the required libraries installed. You can install the UCI repository API directly by running: 'pip install ucimlrepo'.

3. Open 'UCI CVD Preciction.ipynb' in Jupyter Notebook, Jupyterlab or VS Code.

4. Run the cells sequentially to fetch the data, view the exploratory visualizations, train the models, and evaluate the results.
