# 🫀 CardioPulse — Heart Disease Risk Analysis

An interactive **Streamlit** app that explores a 70,000-patient heart-risk dataset, compares three machine-learning models, and predicts an individual's heart-disease risk from their symptoms and risk factors.

> تطبيق تفاعلي لتحليل بيانات أمراض القلب ومقارنة نماذج التعلم الآلي والتنبؤ بخطر الإصابة.

## ✨ Features

| Page | What it does |
|---|---|
| 📊 **Overview** | Dataset summary, class balance, key KPIs |
| 🔍 **Exploratory Analysis** | Distributions, correlation heatmap, engineered features |
| 🤖 **Model Performance** | Accuracy, classification report, confusion matrix, ROC curve per model |
| 🧬 **PCA Explorer** | 2-D projection of the feature space |
| 🩺 **Risk Predictor** | Enter symptoms, risk factors, age and gender → live risk probability |

A second, lighter app (`app_dark.py`) offers a focused predictor with an **animated beating heart** whose colour and speed follow the predicted risk.

## 🧠 Pipeline

1. Load `heart_disease_risk_dataset_earlymed.csv` (70,000 rows, 19 columns, no missing values)
2. Feature engineering: `Symptom_Count`, `Risk_Factor_Count`, `Age_Group` → 21 features
3. 80/20 train–test split (`random_state=42`), `StandardScaler`
4. Train and compare models:

| Model | Test accuracy |
|---|---|
| Logistic Regression | 99.18% |
| Decision Tree | 98.80% |
| **Random Forest** | **99.29%** |

## 🚀 Run locally

```bash
pip install -r requirements.txt
streamlit run app.py        # full dashboard
streamlit run app_dark.py   # predictor with animated heart
```

## 📁 Structure

```
├── app.py                 # Full multi-page dashboard
├── app_dark.py            # Predictor with animated heart
├── model.py               # Data loading, feature engineering, training (cached)
├── heart.py               # Animated SVG/CSS heart component
├── heart_disease_risk_dataset_earlymed.csv
├── notebooks/             # Original analysis notebooks
├── design/                # UI design reference + handoff spec
└── .streamlit/config.toml # Theme
```

## 🛠️ Tech

Python · pandas · scikit-learn · Streamlit · Plotly · Matplotlib · Seaborn

---

⚠️ Educational project — not a medical diagnostic tool.
