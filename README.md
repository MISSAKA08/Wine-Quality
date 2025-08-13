# 🍷 Wine Quality Prediction

A complete machine learning project to predict wine quality using the [Wine Quality Dataset](https://archive.ics.uci.edu/ml/datasets/Wine+Quality).  
The project covers **data analysis**, **model training**, and **deployment** through an interactive **Streamlit** web application.

---

## 📑 Table of Contents
- [Overview](#overview)
- [Features](#features)
- [Repository Structure](#repository-structure)
- [Installation](#installation)
- [Usage](#usage)
- [Data](#data)
- [Model Training](#model-training)
- [Streamlit App](#streamlit-app)
- [Troubleshooting](#troubleshooting)
- [License](#license)

---

## 📜 Overview
This project:
1. Loads and explores the Wine Quality dataset.
2. Performs data preprocessing and feature engineering.
3. Trains and evaluates multiple classification models:
   - Logistic Regression
   - Random Forest
   - (Optional) SVM
4. Selects the best performing model and saves it.
5. Provides a Streamlit app with:
   - Data exploration
   - Visualisations
   - Interactive predictions
   - Model performance reports

---

## ✨ Features
- **EDA** with descriptive statistics, correlation heatmaps, and histograms.
- **Preprocessing**: handling missing values, feature scaling, binary target creation.
- **Model selection** via cross-validation and comparison.
- **Interactive web app** with sidebar navigation.
- **Prediction confidence** display.
- **Confusion matrix** visualisation.

---

## 📂 Repository Structure
wine-quality-project/
├── app.py # Streamlit application
├── scripts/
│ └── train.py # Model training script
├── notebooks/
│ └── 01-eda-and-training.ipynb
├── data/
│ └── WineQT.csv # Dataset file
├── models/
│ └── best_model.pkl # Saved trained model
├── outputs/
│ ├── test_metrics.csv # Evaluation metrics
│ ├── X_test.csv # Test features (optional)
│ └── y_test.csv # Test labels (optional)
├── requirements.txt
└── README.md


---

## ⚙️ Installation

1. **Clone repository**:
```bash
git clone <repo-url>
cd wine-quality-project
