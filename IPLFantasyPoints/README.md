# Fantasy IPL Prediction Hackathon 🏏  

This repository contains our work for the **AI Club IPL Fantasy Prediction Hackathon (June 2024)**.  
We built machine learning models for **two tasks**:  

1. **Regression** – Predict the `total_FP` (fantasy points) for a player.  
2. **Classification** – Predict whether a player should be chosen as **Captain**.  

---

## 🚀 Best Performing Models
- **Regression**:  
  - **XGBoost Regressor (XGBRegressor)**  
  - Optimized using **feature selection (SelectKBest)**.  

- **Classification**:  
  - **Random Forest Classifier**  
  - Hyperparameters tuned with **Optuna**.  

**Results**:  
- Public score: **0.15189**  
- Private score: **0.15872**

---

## 📊 Dataset & Preprocessing
Steps we performed on the given dataset:
- Removed null values in all columns.  
- Dropped `match_name` (non-informative).  
- Label encoded categorical variables:  
  - `player_name`, `prev_Overs_Bowled`, `venue`.  
- Mapped `home_team`, `away_team`, `Captain_Vice_Captain` to integers.  

**Exploratory Data Analysis (EDA)**:  
- Heatmap of correlations.  
- Scatterplots vs `total_FP`.  
- Barplots of correlations for both regression & classification targets.  

Feature engineering experiments (like `player_name + venue`) were tested but not useful.  

---

## 🧮 Methods

### 🔹 Regression
1. **Linear Regression**  
   - Baseline model, reciprocal RMSE ≈ **0.0319**.  

2. **Feature Selection + XGBoost**  
   - Used `SelectKBest` with `mutual_info_regression`.  
   - Tuned `k` (number of features) by looping across 1–23 features.  
   - Reciprocal RMSE ≈ **0.0330**.  

---

### 🔹 Classification
1. **Neural Network**  
   - 3 fully connected layers + softmax output.  
   - Validation accuracy ≈ **0.923**.  

2. **Random Forest Classifier**  
   - Used `RandomOverSampler` for class balancing.  
   - Validation accuracy ≈ **0.930**.  

3. **Random Forest + Optuna (Hyperparameter Tuning)**  
   - Achieved validation accuracy ≈ **0.997**.  
   - To prevent overfitting, we chose a configuration with ~**0.98 accuracy**, which generalized better on test data.  

---

## 🛠️ Tech Stack
- **Python**  
- **Libraries**:  
  - `scikit-learn`  
  - `xgboost`  
  - `optuna`  
  - `imbalanced-learn`  
  - `numpy`, `pandas`, `matplotlib`, `seaborn`  

---

## 👨‍💻 Authors
- **Prajwal Vijay (EE23B057)**  
- **Vignesh N (EE23B087)**  

📧 Contact: `ee23b057@smail.iitm.ac.in`
