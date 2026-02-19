# carprice
# 🚗 Car Price Prediction using Linear Regression

## 📌 Problem Statement
The objective of this project is to predict the price of a car based on important features such as engine size, car age, and mileage using Machine Learning.

---

## 📊 Dataset Description
This is a manually created dataset containing 20 rows.

### Input Features:
- Engine_Size (cc)
- Car_Age (years)
- Mileage (km/l)

### Target Variable:
- Car_Price (INR)

---

## 📈 Data Exploration
The following steps were performed:
- Displayed first and last 5 rows
- Checked dataset shape
- Checked data types
- Verified missing values
- Visualized data using:
  - Scatter Plot
  - Histogram
  - Boxplot

---

## 🤖 Model Used
Linear Regression (from sklearn)

Steps:
1. Split dataset into training and testing set (80-20 split)
2. Trained Linear Regression model
3. Evaluated using:
   - Mean Absolute Error (MAE)
   - R2 Score

---

## 📊 Results
MAE: 63417.0788630344
R2 Score: 0.9405508919804749

---

## 🔬 Feature Experiment
- Removed Mileage feature and retrained model
- Added new feature "Power_Index" and retrained model
- Compared R2 scores to analyze feature importance

Engine size and car age showed strong influence on car price.

---

## ⚠ Overfitting Check
The model was also trained on the full dataset without train-test split.
This showed higher accuracy, demonstrating the concept of overfitting.
Using a proper split gives more realistic performance.

---

## 🧠 Conclusion
Car price is strongly influenced by engine size and age.
Linear Regression performed well on this dataset.
Feature engineering improved model performance.

---

## 🛠 Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- Jupyter Notebook
