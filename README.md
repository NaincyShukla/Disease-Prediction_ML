# Disease Prediction Using Machine Learning

A Machine Learning project that predicts the presence of diseases using multiple classification algorithms. This project compares the performance of Logistic Regression, Support Vector Machine (SVM), Random Forest, and XGBoost on three publicly available medical datasets.

---

## Project Overview

This project aims to build accurate disease prediction models using machine learning techniques. Three different healthcare datasets are analyzed, preprocessed, and used to train multiple classification models. Their performance is then compared using various evaluation metrics.

Diseases covered:

- Heart Disease
- Diabetes
- Breast Cancer

---

## Features

- Data preprocessing and cleaning
- Exploratory Data Analysis (EDA)
- Feature scaling using StandardScaler
- Multiple ML model comparison
- Performance evaluation using various metrics
- Feature importance visualization
- Easy-to-understand notebook implementation

---

## Technologies Used

- Python
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- XGBoost
- Jupyter Notebook

---

## Project Structure

```
Disease-Prediction-ML
│
├── images/
├── notebook/
│   └── Disease_Prediction.ipynb
│
├── README.md
├── requirements.txt
└── .gitignore
```

---

## Datasets

The project uses publicly available datasets:

- Breast Cancer Wisconsin Dataset (Scikit-learn)
- Heart Disease Dataset (UCI Machine Learning Repository)
- Pima Indians Diabetes Dataset

The datasets are loaded directly from online sources or Scikit-learn, so no local dataset files are required.

---

## Exploratory Data Analysis (EDA)

The following analyses were performed before model training:

- Dataset overview (`info()`)
- Statistical summary (`describe()`)
- Missing value analysis
- Duplicate record check
- Class distribution visualization
- Correlation heatmaps
- Feature distribution plots
- Boxplots for outlier visualization

---

## Data Preprocessing

- Removed missing values from the Heart Disease dataset
- Converted Heart Disease target into binary classes
- Feature and target separation
- Stratified Train-Test Split (80:20)
- Feature standardization using `StandardScaler`

---

## Machine Learning Models

The following classification models were trained and compared:

- Logistic Regression
- Support Vector Machine (SVM)
- Random Forest
- XGBoost

---

## Evaluation Metrics

Models were evaluated using:

- Accuracy
- Precision
- Recall
- F1 Score
- ROC-AUC Score

Performance comparison graphs were generated to identify the best-performing model.

---

## Visualizations

The notebook includes visualizations such as:

- Class Distribution
- Correlation Heatmaps
- Feature Distribution
- Boxplots
- Accuracy Comparison
- F1 Score Comparison
- ROC-AUC Comparison
- Feature Importance

---

##  How to Run

### Clone the repository

```bash
git clone https://github.com/NaincyShukla/Disease-Prediction-ML.git 
```

### Navigate to the project

```bash
cd Disease-Prediction-ML
```

### Install dependencies

```bash
pip install -r requirements.txt
```

### Open the notebook

```bash
jupyter notebook notebook/Disease_Prediction.ipynb
```

Run all cells to reproduce the results.

---

##  Future Improvements

- Build a web application using Flask or Streamlit
- Hyperparameter optimization
- Cross-validation
- Model deployment
- Support additional disease datasets

---

##  Author

**Naincy Shukla**


---

## ⭐ If you found this project useful, consider giving it a star!