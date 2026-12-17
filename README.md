# Heart Disease Prediction Using Machine Learning

## Project Overview

This project explores machine learning techniques
to predict heart disease by comparing six
classification models and evaluating their performance.

## Project Objectives

- Perform data cleaning and preprocessing.
- Explore patterns and correlations in the dataset.
- Train and compare machine learning models.
- Evaluate model performance.
- Identify the most suitable prediction model.

## Technologies Used

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Seaborn

## Evaluation Metrics

- Accuracy
- Precision
- Recall
- F1-Score
- Confusion Matrix
- ROC-AUC
## Model Performance Comparison

| Model | Accuracy | Precision | Recall | F1-Score |
|---|---:|---:|---:|---:|
| Logistic Regression | 90% | 86% | 97% | 91% |
| KNN | 82% | 79% | 91% | 85% |
| SVM | 80% | 76% | 94% | 84% |
| Random Forest | 82% | 79% | 91% | 85% |
| Homogeneous Voting | 84% | 81% | 91% | 86% |
| Heterogeneous Voting | 84% | 79% | 94% | 86% |

Results are based on 61 held-out test records.
Precision, recall and F1-score refer to class 1.

## Key Findings

- Logistic Regression achieved the highest test accuracy of 90%.
- Logistic Regression achieved 97% recall and 91% F1-score.
- Both ensemble models achieved 84% accuracy.

## Future Improvements

- Validate using a larger independent dataset.
- Explore additional feature engineering techniques.
- Build an interactive educational prediction application.
## Project Files

- heart_disease_project.ipynb:
  Machine learning implementation and analysis.

## Key Skills Demonstrated

- Data Analysis
- Machine Learning
- Data Visualization
- Classification
- Model Evaluation
- Problem Solving
## How to Run This Project

1. Clone or download this repository.
2. Install Python and Jupyter Notebook.
3. Install the required libraries:

   pip install -r requirements.txt

4. Obtain the authorized heart disease dataset
   and place it in the project folder.
5. Open heart_disease_project.ipynb.
6. Run all notebook cells to reproduce the analysis.
## Dataset

The heart disease dataset was provided by the
course instructor at Durham College for academic
purposes.

The original dataset is not included in this
repository because redistribution permission
has not been confirmed.
## Disclaimer

This project is for educational purposes only
and is not intended for medical diagnosis.

## Author

Ebilin Mariyam Alexander

Honours Bachelor of Artificial Intelligence
Durham College, Ontario, Canada
