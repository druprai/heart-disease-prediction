# heart-disease-prediction
# Heart Disease Prediction Using Machine Learning

## Project Overview
Built a machine learning project to analyze patient health data and predict the presence of heart disease using Python, SQL, and Scikit-learn.

The project explores patient demographics, clinical measurements, and patterns associated with heart disease.

## Tools & Technologies
- Python
- Pandas and NumPy
- Matplotlib and Seaborn
- SQL (SQLite)
- Scikit-learn
- Google Colab

## Project Workflow
1. Data cleaning and preprocessing
2. Exploratory data analysis (EDA)
3. SQL queries to analyze patient demographics and disease rates
4. Train/test data splitting
5. Logistic Regression model development
6. Random Forest model development
7. Model evaluation and comparison
8. Feature importance analysis

## Model Performance

| Metric | Logistic Regression | Random Forest |
|---|---:|---:|
| Accuracy | 88.6% | 89.1% |
| Precision | 88.6% | 88.0% |
| Recall | 91.2% | 93.1% |
| F1 Score | 89.9% | 90.5% |
| ROC-AUC | 93.3% | 92.8% |

Random Forest achieved slightly higher accuracy, recall, and F1-score on this test split. Logistic Regression achieved slightly higher precision and ROC-AUC.

## Key Overall Findings
- The dataset contained 918 patient records, including 508 with heart disease and 410 without.
- Heart disease prevalence increased across the age groups analyzed, from 32.5% for patients under 40 to 73.12% for patients aged 60 and above.
- The observed heart disease rate was higher among male patients (63.2%) than female patients (25.9%) in this dataset.
- ST slope, maximum heart rate, Oldpeak, chest pain type, and age were among the features the Random Forest model relied on most.

## Limitations
- The dataset contains 918 patient records and may not represent the general population.
- Model performance was evaluated using a single train/test split.
- Feature importance does not establish causation.
- This project is educational and is not intended for clinical diagnosis or medical decision-making.

## Dataset
Heart Failure Prediction Dataset: https://www.kaggle.com/datasets/fedesoriano/heart-failure-prediction

## How to Run
1. Download the dataset from the Kaggle link above.
2. Open heart_disease_analysis.ipynb in Google Colab or Jupyter Notebook.
3. Upload heart.csv to the notebook environment.
4. Run the notebook cells in order.

## Project Files
heart_disease_analysis.ipynb – Full analysis, SQL queries, visualizations, model development, and evaluation.

## Disclaimer
This project is for educational and portfolio purposes only. It is not a clinically validated diagnostic tool.
