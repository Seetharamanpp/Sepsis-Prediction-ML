# Sepsis Prediction Using Machine Learning

## Project Overview

This project focuses on predicting sepsis using machine learning techniques and clinical patient data.

The project implements an approximate replication of the research paper:

**Chang, Liu & Liu (2025), Applied Sciences, 15, 10562.**

The objective is to analyse clinical data, identify important features and evaluate different machine learning models for sepsis prediction.

## Technologies Used

- Python
- Jupyter Notebook
- NumPy
- Pandas
- SciPy
- Scikit-learn
- XGBoost
- LightGBM
- SHAP
- Matplotlib

## Machine Learning Models

The project evaluates the following algorithms:

1. XGBoost
2. LightGBM
3. Random Forest
4. Support Vector Machine (SVM)

## Project Workflow

1. Dataset loading and extraction
2. Data preprocessing and cleaning
3. Missing-value analysis
4. Feature availability filtering
5. Outlier removal
6. Training, validation and testing split
7. SHAP-based feature importance analysis
8. Backward feature selection
9. Hyperparameter tuning using RandomizedSearchCV
10. Model evaluation and comparison

## Experimental Setup

- Training set: 60%
- Validation set: 20%
- Testing set: 20%
- Cross-validation: 5-fold
- Feature sets: All, Top 10 and Top 5
- Threshold selection: Youden's J statistic

## Evaluation Metrics

The models are evaluated using:

- Accuracy
- ROC-AUC
- PR-AUC
- F1-score
- Precision (PPV)
- Negative Predictive Value (NPV)
- Sensitivity
- Specificity

## Repository Structure

```text
Sepsis-Prediction-ML/
│
├── sepsis_miniproject_final_viva.ipynb
├── README.md
├── requirements.txt
├── .gitignore
│
└── data/  (not included in GitHub)
```

## Installation and Execution

### 1. Clone the repository

```bash
git clone https://github.com/YOUR-USERNAME/Sepsis-Prediction-ML.git
```

### 2. Navigate to the project folder

```bash
cd Sepsis-Prediction-ML
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Prepare the dataset

Obtain the dataset through its authorised source and place the required ZIP file inside the local `data/` directory.

The dataset is not included in this repository.

### 5. Run the notebook

Open `sepsis_miniproject_final_viva.ipynb` using Jupyter Notebook or JupyterLab and execute the cells in order.

## Research Disclaimer

This project is developed for academic and educational purposes. It is an experimental machine learning implementation and is not intended to provide medical diagnoses or replace professional clinical judgement.

## Author

**[Your Name]**

B.Sc. Computer Science

## Reference

Chang, Liu & Liu (2025). *Applied Sciences*, 15, 10562.

