# Real Estate Price Prediction using Regression Models
### ML Project — 3rd Year

---

## Project Structure

```
real_estate_project/
│
├── real_estate_price_prediction.ipynb   # Main Jupyter Notebook (all phases)
├── app.py                               # Streamlit web demo app
├── requirements.txt                     # Python dependencies
├── Bengaluru_House_Data.csv             # Dataset (download from Kaggle)
│
└── outputs/                             # Generated after running notebook
    ├── eda_overview.png
    ├── correlation_heatmap.png
    ├── model_comparison.png
    ├── actual_vs_predicted.png
    ├── residual_analysis.png
    ├── feature_importance.png
    ├── learning_curves.png
    ├── shap_importance.png              (if SHAP installed)
    └── real_estate_model.pkl           # Saved best model
```

---

## Setup & Run

### 1. Install dependencies
```bash
pip install -r requirements.txt
```

### 2. Download dataset (optional)
- Go to: https://www.kaggle.com/datasets/amitabhajoy/bengaluru-house-price-data
- Download `Bengaluru_House_Data.csv` and place it in the project folder
- If not downloaded, the notebook auto-generates a synthetic dataset

### 3. Run the Jupyter Notebook
```bash
jupyter notebook real_estate_price_prediction.ipynb
```
Run all cells (Cell → Run All)

### 4. Launch the Streamlit App
```bash
streamlit run app.py
```
Open your browser at: http://localhost:8501

---

## Notebook Phases

| Phase | Description |
|-------|-------------|
| 1 | Import libraries and load dataset |
| 2 | Exploratory Data Analysis (EDA) |
| 3 | Preprocessing & Feature Engineering |
| 4 | Train-Test Split & Scaling |
| 5 | Train 7–8 regression models |
| 6 | Evaluate with MAE, RMSE, R², CV |
| 7 | Hyperparameter tuning (GridSearchCV) |
| 8 | Visualization (comparison, actual vs predicted) |
| 9 | Feature Importance analysis |
| 10 | SHAP Explainability (if installed) |
| 11 | Learning Curve (Bias-Variance) |
| 12 | Save best model (.pkl) |
| 13 | Final summary |

---

## Models Compared

1. Linear Regression (baseline)
2. Ridge Regression
3. Lasso Regression
4. ElasticNet
5. Decision Tree
6. Random Forest ← typically best
7. Gradient Boosting
8. XGBoost (optional)

---

## Additional Features (above standard project)

- Log-transformation of target variable
- IQR-based outlier removal per location
- Engineered features: price/sqft, sqft/BHK, bath-BHK ratio, is_ready flag
- 5-fold cross-validation for all models
- GridSearchCV hyperparameter tuning
- Learning curve analysis (bias-variance tradeoff)
- SHAP explainability plots
- Residual distribution analysis
- Interactive Streamlit web app with price sensitivity graph
