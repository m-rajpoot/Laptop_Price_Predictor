💻 Laptop Price Predictor

A Machine Learning project that predicts laptop prices using an advanced ensemble stacking model built with scikit-learn and XGBoost.

📌 Project Overview

This project uses multiple regression models combined via Stacking Regressor to improve prediction performance.

The final model integrates:

Random Forest Regressor

Gradient Boosting Regressor

XGBoost Regressor

Ridge Regression (Final Meta Model)

The pipeline handles preprocessing and modeling in a single unified workflow.

🧠 Model Architecture
1️⃣ Feature Engineering

Categorical features are encoded using:

ColumnTransformer

OneHotEncoder (drop='first')

Selected categorical columns:
[0, 1, 7, 10, 11]

All remaining columns are passed through without transformation.

2️⃣ Base Models

RandomForestRegressor

350 estimators

max_depth = 15

max_features = 0.75

max_samples = 0.5

GradientBoostingRegressor

100 estimators

max_features = 0.5

XGBRegressor

25 estimators

learning_rate = 0.3

max_depth = 5

3️⃣ Final Model (Meta Learner)

Ridge Regression

alpha = 100

All base models are combined using:

StackingRegressor

⚙️ Pipeline Structure
pipe = Pipeline([
    ('step1', ColumnTransformer(...)),
    ('step2', StackingRegressor(...))
])


The pipeline ensures:

Clean preprocessing

No data leakage

End-to-end training and prediction

📊 Model Evaluation

Metrics used:

R² Score

Mean Absolute Error (MAE)

print('R2 score', r2_score(y_test,y_pred))
print('MAE', mean_absolute_error(y_test,y_pred))

📂 Technologies Used

Python

Scikit-learn

XGBoost

Pandas

NumPy

🚀 How to Run
1️⃣ Clone Repository
git clone https://github.com/your-username/Laptop_Price_Predictor.git
cd Laptop_Price_Predictor

2️⃣ Install Dependencies
pip install -r requirements.txt

3️⃣ Run Model
python main.py

🎯 Key Highlights

Advanced ensemble stacking model

Clean ML pipeline design

Robust preprocessing

Optimized hyperparameters

Good generalization performance

📈 Future Improvements

Hyperparameter tuning with GridSearchCV

Feature importance analysis

Deployment using Flask / FastAPI

Streamlit frontend

👤 Author

Mohit Singh
