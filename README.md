# Car-Price-Prediction-
An end-to-end machine learning project that predicts used car selling prices using Linear Regression, Linear SVR, and Random Forest Regressor on a dataset of 15,411 vehicles. Includes exploratory data analysis (EDA), preprocessing pipelines, and model evaluation.  
# 🚗 Car Price Prediction

A machine learning project to predict the selling price of used cars based on features like vehicle age, kilometers driven, fuel type, transmission, mileage, engine size, and max power.

## 📊 Dataset Overview
The dataset (`Car price prediction datasets.csv`) contains **15,411 records** and **14 columns** with no missing values or duplicate rows[cite: 2].

* **Target Variable:** `selling_price`
* **Numerical Features:** `vehicle_age`, `km_driven`, `mileage`, `engine`, `max_power`, `seats`
* **Categorical Features:** `brand`, `model`, `seller_type`, `fuel_type`, `transmission_type`
* **Dropped Column:** `Sl.no` (index/identifier column)[cite: 2]

## 🔍 Exploratory Data Analysis (EDA)
The notebook explores key relationships in the data using Matplotlib[cite: 2]:
* Distribution of car selling prices (Histogram)
* Vehicle age vs. Selling price (Scatter Plot)
* Kilometers driven vs. Selling price (Scatter Plot)
* Average selling price by fuel type (Bar Chart)
* Transmission type analysis[cite: 2]

## 🛠️ Tech Stack & Libraries
* **Python**
* **Pandas & NumPy** (Data manipulation and analysis)
* **Matplotlib** (Data visualization)
* **Scikit-learn** (Preprocessing, Pipelines, Modeling, and Evaluation)[cite: 2]

## ⚙️ Workflow & Modeling
1. **Data Cleaning:** Removed unnecessary index column (`Sl.no`) and verified there are no null values or duplicates.
2. **Preprocessing Pipeline:** Built using `ColumnTransformer` and `Pipeline` with:
   * `SimpleImputer` for handling missing values
   * `StandardScaler` for numerical features
   * `OneHotEncoder` for categorical features
3. **Train-Test Split:** Split the dataset into training and testing sets using `train_test_split`.
4. **Models Implemented:**
   * Linear Regression
   * Linear Support Vector Regressor (`LinearSVR`)
   * Random Forest Regressor
5. **Evaluation Metrics:**
   * Mean Absolute Error (MAE)
   * Mean Squared Error (MSE)
   * R² Score (`r2_score`)[cite: 2]

## 🚀 How to Run the Project
1. Clone this repository:
   ```bash
   git clone <your-repo-url>
   cd <your-repo-folder>
