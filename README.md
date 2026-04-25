Customer Churn Prediction System

## Overview

This project predicts whether a customer will **churn (leave the service)** or **stay**, using Machine Learning.
It helps businesses identify high-risk customers and take preventive actions.

---

# Objective

* Build a model to predict customer churn
* Analyze customer behavior
* Provide a user-friendly interface for predictions

---

## Dataset

The project uses a **Telecom Customer Churn Dataset** containing:

* Customer demographics (gender, senior citizen, etc.)
* Account information (tenure, contract type)
* Services (internet, tech support, etc.)
* Billing details (monthly charges, total charges)

---

## Technologies Used

* Python
* Pandas & NumPy
* Scikit-learn
* Gradio (for UI)

---

##  Project Workflow

1. **Data Collection**
2. **Data Cleaning & Preprocessing**
3. **Feature Encoding**
4. **Feature Selection**
5. **Train-Test Split**
6. **Feature Scaling**
7. **Model Training (Logistic Regression)**
8. **Prediction & Evaluation**
9. **User Interface (Gradio Dashboard)**

---

##  Machine Learning Model

* **Algorithm Used:** Logistic Regression

* Performs binary classification:

  * `1 → Customer will churn`
  * `0 → Customer will stay`

* Also provides **probability of churn (%)**

---

##  Model Performance

* Accuracy: ~80% (approx)
* Evaluated using test dataset

---

## User Interface

A **Gradio-based dashboard** is used where users can:

* Enter customer details
* Click “Predict”
* Get churn prediction with probability


## Example Output

* ⚠ HIGH RISK: 82% chance of churn
* ✅ LOW RISK: 15% chance of churn


## How to Run the Project

### 1. Clone the repository

git clone https://github.com/your-username/customer-churn-prediction.git

### 2. Navigate to project folder

cd customer-churn-prediction

### 3. Install dependencies

pip install -r requirements.txt

### 4. Train the model

python main.py

### 5. Run the application

python app.py

### 6. Open in browser

http://127.0.0.1:7860

##  Project Structure

customer-churn-prediction/
│
├── telecom_churn.csv
├── main.py
├── app.py
├── churn_model.pkl
├── scaler.pkl
├── requirements.txt
└── README.md

##  Future Improvements

* Improve model accuracy using advanced algorithms
* Add more features for prediction
* Deploy the project online
* Add interactive charts and dashboards


##  Conclusion

This project demonstrates how Machine Learning can be used to **predict customer churn** and support **data-driven business decisions**.


## 📌 Author

Bindu S
