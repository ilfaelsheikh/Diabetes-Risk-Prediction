Diabetes Risk Prediction Using Machine Learning

A Machine Learning Project Exploring Factors Associated with Diabetes Using NHANES Data

About the Project

This project aims to explore the relationship between demographic, lifestyle, and health-related factors and diabetes status using Machine Learning techniques.

The project uses data from the National Health and Nutrition Examination Survey (NHANES) 2021–2023 cycle, provided by the U.S. Centers for Disease Control and Prevention (CDC).

The main objective is to develop and evaluate machine learning models that can identify patterns associated with self-reported diabetes diagnosis and investigate the importance of different health-related features.

Project Objectives

- Explore and analyze diabetes-related health data.
- Identify important factors associated with diabetes status.
- Perform data cleaning and preprocessing.
- Develop and compare multiple Machine Learning models.
- Evaluate model performance using appropriate classification metrics.
- Apply Explainable AI techniques to interpret model predictions.

Dataset

Source: "NHANES – CDC" (https://www.cdc.gov/nchs/nhanes/)

The project uses NHANES 2021–2023 data.

Planned datasets include:

- Demographics (DEMO_L)
- Diabetes Questionnaire (DIQ_L)
- Body Measurements (BMX_L)
- Blood Pressure Questionnaire (BPQ_L)
- Physical Activity (PAQ_L)
- Smoking Questionnaire (SMQ_L)

Machine Learning Models

The following models are planned for comparison:

- Logistic Regression
- Random Forest
- XGBoost

Evaluation Metrics

Model performance will be evaluated using:

- Accuracy
- Precision
- Recall
- F1-score
- ROC-AUC
- Confusion Matrix

Additional techniques will be explored to address class imbalance and improve model interpretability.

Technologies & Tools

- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- XGBoost
- SHAP

Project Structure

Diabetes-Risk-Prediction/
│
├── data/
├── notebooks/
├── src/
├── results/
│   └── figures/
│
├── README.md
├── requirements.txt
└── .gitignore

Current Progress

Project Status: In Progress

Completed:

- Initial dataset collection.
- Initial data exploration.
- Diabetes target variable creation.
- Demographic and diabetes dataset integration.

In Progress:

- Additional health-related data collection.
- Data cleaning and exploratory analysis.

Upcoming:

- Feature engineering.
- Machine learning model development.
- Model evaluation.
- Explainable AI analysis.
- Final documentation.

Important Note

This project is developed for educational and research purposes. It is not intended to provide medical diagnoses or replace professional medical advice.

The current target variable represents self-reported diabetes diagnosis, not future diabetes onset.

Author

A Biomedical Engineering student interested in Machine Learning, Biomedical Data Analysis, and Artificial Intelligence in Healthcare.
