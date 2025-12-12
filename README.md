# Car-Price-Prediction-Analysis-using-Machine-Learning
--------------------------------------------------------

This project predicts the selling price of used cars using machine-learning models.
It includes data cleaning, EDA, feature engineering, model training, and prediction scripts.

 Project Features
--------------------
* Exploratory Data Analysis (EDA)

* Data preprocessing & encoding

* Feature selection

* Machine learning models:

    * Linear Regression

    * Random Forest Regressor

    * XGBoost Regressor

* Model evaluation (R², MAE, MSE)

* Prediction script for new car data

* Fully documented Jupyter Notebook

📂 Folder Structure

├── data/                       # raw dataset

├── notebooks/                  # Jupyter notebook analysis

├── src/                        # ML pipeline scripts

├── models/                     # saved ML model (.pkl)

├── requirements.txt            #_dependencies

└── README.md                   # project guide

Technologies Used
-------------------
Python

Pandas, NumPy

Matplotlib, Seaborn

Scikit-learn

XGBoost

Jupyter Notebook

📊 Steps Performed
-------------------
1️⃣ Data Preprocessing

Handle missing values

Convert categorical features to numeric

Normalize/scale required columns

Train-test split

2️⃣ Exploratory Data Analysis (EDA)

Distribution plots

Correlation heatmap

Price vs. features relationship

3️⃣ Model Building

Models trained:

Linear Regression

Random Forest

XGBoost

Final model is saved as:

models/car_price_model.pkl

4️⃣ Model Evaluation

Metrics:

R² Score

Mean Absolute Error (MAE)

Mean Squared Error (MSE)

5️⃣ Prediction

Use:

python src/prediction.py

▶️ How to Run the Project

✔ Clone the repository

git clone https://github.com/Divya-sree-k31/Car-Price-Prediction.git
cd Car-Price-Prediction

✔ Install dependencies

pip install -r requirements.txt

✔ Open Jupyter Notebook

jupyter notebook notebooks/Car_Price_Analysis.ipynb

✔ To run prediction script

python src/prediction.py

📝 requirements.txt

Use this file:

numpy
pandas
matplotlib
seaborn
scikit-learn
xgboost
jupyter

🔥 Want me to generate all the .py files automatically?

I can create:

✔ data_preprocessing.py
✔ model_training.py
✔ model_evaluation.py
✔ prediction.py

and send them ready to upload.
