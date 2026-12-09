# Water Quality Prediction and Analysis

**VOIS AICTE Batch 2 (2026–2027) — Major Project**  
- **Student Name:** Ashish Kumar  
- **AICTE Student ID:** `STU6a032e63c83291778593379`  
- **Institution:** Jai Narain College of Technology (JNCT), Bhopal  

---

## Project Overview
This project builds an end-to-end machine learning classification workflow to predict drinking water potability (`0` = Non-Potable, `1` = Potable) using 9 physicochemical measurements from `water_potability.csv` (3,276 samples).

### Key Workflow Highlights
- **Data Inspection & Cleaning:** Verified 0 duplicate rows and identified missing values in `Sulfate` (23.8%), `ph` (15.0%), and `Trihalomethanes` (4.9%).
- **Leakage-Free Preprocessing:** Encapsulated `SimpleImputer(strategy='median')` and `StandardScaler()` inside `scikit-learn` `Pipeline` objects fitted strictly on the 80% stratified training split.
- **Exploratory Data Analysis (EDA):** Visualized target class balance (61.0% Non-Potable vs. 39.0% Potable), pairwise correlation heatmap, feature distributions, and potability-grouped boxplots.
- **Model Evaluation:** Compared **Logistic Regression**, **Decision Tree**, and **Random Forest** using Accuracy, Precision, Recall, F1-Score, confusion matrices, and feature importance rankings.

---

## Model Performance Summary (Test Set, n = 656)

| Model | Accuracy | Precision | Recall | F1-Score |
| :--- | :---: | :---: | :---: | :---: |
| **Logistic Regression** (`balanced`) | 0.5244 | 0.4146 | 0.5312 | 0.4658 |
| **Decision Tree** (`max_depth=8`, `balanced`) | 0.6479 | 0.6033 | 0.2852 | 0.3873 |
| **Random Forest** (`n_estimators=200`, `balanced`) | **0.6707** | **0.6786** | 0.2969 | 0.4130 |

---

## Repository Structure

```text
├── Water_Quality_Prediction.ipynb     # Executed Jupyter Notebook with EDA, pipelines, charts & analysis
├── water_potability.csv               # Official internship dataset (3,276 samples)
├── water_potability_rf_model.joblib   # Trained Random Forest pipeline saved via joblib
├── requirements.txt                   # Python dependencies
└── README.md                          # Project documentation
```

---

## How to Run Locally

1. Clone this repository:
   ```bash
   git clone <your-repo-url>
   cd <your-repo-folder>
   ```
2. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
3. Launch Jupyter Notebook and open `Water_Quality_Prediction.ipynb`:
   ```bash
   jupyter notebook Water_Quality_Prediction.ipynb
   ```

---

## Disclaimer & Limitations
This dataset contains only physicochemical indicators and lacks microbiological (e.g., *E. coli*, coliform bacteria) and heavy metal measurements. Model predictions are intended strictly for early-stage analytical screening and **cannot replace certified laboratory water testing**.
