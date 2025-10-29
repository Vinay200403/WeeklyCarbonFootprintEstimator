 🌱 Carbon Footprint Estimator

A machine learning model built to estimate an individual's weekly carbon footprint based on lifestyle and behavioral features such as diet, transport mode, electricity usage, vehicle type, and more.

### 🎓 AI/ML Entry-Level Assessment Project by K Vinay Kumar  
*B.Tech Computer Science & Engineering (CSE)*  
*Focused on full-stack ML workflows, API deployment, and real-world impact*

---

## 📂 Dataset Overview

- **Name:** Carbon Footprint.csv  
- **Source:** Publicly available web dataset  
- **Target Variable:** Weekly Carbon Footprint (kg CO₂ equivalent)  
- **Key Features:**
  - Diet (Categorical)
  - Transport Mode (Categorical)
  - Electricity Usage (kWh)
  - Vehicle Type (Categorical)
  - Vehicle Monthly Distance (Km)
  - Heating Energy Source (Categorical)
  - ...and more

---

## 🔧 Project Summary

- ✅ Cleaned and preprocessed the dataset with robust handling of missing values and categorical encoding  
- ⚙️ Built a modular ML pipeline for scaling, encoding, and imputation using scikit-learn  
- 🌲 Trained a Decision Tree Regressor to capture nonlinear relationships  
- 🛠️ Tuned hyperparameters using RandomizedSearchCV for optimal performance  
- 📊 Evaluated model using R² and RMSE metrics before and after tuning  
- 📉 Performed residual analysis to assess bias and variance  
- 🧩 Developed a Streamlit-based web app for real-time prediction and user interaction

---

## 🔄 Workflow Overview

The following flowchart summarizes the end-to-end ML pipeline:

![Workflow](flowchart.png)

---

## 💡 Why Decision Tree Regressor?

- Captures **nonlinear patterns** without manual feature engineering  
- Handles **categorical variables** natively  
- Makes **fewer assumptions** about data distribution  
- Offers **interpretability** through feature importance analysis

---

## 🧠 Stepwise Approach

### 1. Data Cleaning & Preprocessing

- Identified and imputed missing values using `SimpleImputer(strategy="median")`  
- Encoded categorical features using `OneHotEncoder`  
- Scaled numerical features using `StandardScaler` (for linear models)  
- Wrapped all steps into a reusable pipeline for consistency across training and inference

### 2. Model Building

- Trained a `DecisionTreeRegressor`  
- Tuned using `RandomizedSearchCV` with:
  - `criterion`: ['squared_error', 'friedman_mse']
  - `splitter`: ['best', 'random']
  - `max_depth`: range(3, 20)
  - `max_features`: ['sqrt', 'log2', None]

### 3. Evaluation

| Phase                     | R² Score | RMSE (kg CO₂) |
|--------------------------|----------|----------------|
| Preprocessing (Raw Data) | 0.72     | ~687           |
| Post-Tuning              | 0.74     | 611            |

- Residual plots showed minimal bias and acceptable variance  
- Feature importance revealed transport habits as dominant contributors

### 4. App Development

- Built a user-friendly web app using **Streamlit**  
- Integrated trained model (`carbon_model.pkl`) and pipeline (`carbon_pipeline.pkl`) using **joblib**  
- Users input lifestyle data via form fields  
- App returns real-time carbon footprint predictions  
- Ready for deployment on **Streamlit Cloud**, **Render**, or **Hugging Face Spaces**

---

## 📈 Results Summary

- Model explains ~74% of the variance in carbon footprint  
- RMSE of 611 kg CO₂ indicates strong predictive accuracy  
- Transport-related features (e.g., driving distance, flight frequency) dominate predictions  
- Diet and electricity usage have smaller but measurable impact

---

## 📊 Bonus Highlights

- 📌 **Predicted vs Actual Plot**: Shows tight clustering around the ideal prediction line  
- 📉 **Residual Plot**: Random scatter around zero confirms low bias  
- 🔍 **Feature Importance**: Transport habits > Diet > Electricity  
- 🧩 **Modular Codebase**: Clean, reusable blocks for preprocessing, training, evaluation, and visualization

---

## ⚙️ Dependencies

Install required packages:
```bash
pip install pandas numpy matplotlib seaborn scikit-learn joblib
```

Or use:
```bash
pip install -r requirements.txt
```

---

## 👨‍💻 About the Author

**K Vinay Kumar**  
*B.Tech Computer Science & Engineering (CSE)*  
*Driven by real-world ML applications, modular pipelines, and product-ready deployment*  
*Specialized in full-stack ML workflows, annotated logic, and presentation design*

---