# 🎓 Student Attrition Classifiers

This project aims to **predict student attrition (dropout risk)** using multiple **machine learning algorithms** and **ensemble techniques** to identify key factors that influence student retention.

---

## 📘 Project Overview
Many universities face challenges in predicting which students may not return for their second year.  
This notebook applies **data preprocessing**, **feature engineering**, and **multiple classification models** to identify patterns that can help reduce attrition rates.

---

## 🧠 Machine Learning Models Used
### 🔹 Single Models:
- Logistic Regression  
- K-Nearest Neighbors (KNN)  
- Naive Bayes  
- Support Vector Machine (SVM)  
- Decision Tree  

### 🔹 Ensemble Models:
- Random Forest  
- Extra Trees  
- Bagging Classifier  
- AdaBoost  
- Gradient Boosting  
- XGBoost  

Each model was fine-tuned using **GridSearchCV** and evaluated using **Stratified K-Fold Cross Validation**.

---

## ⚙️ Preprocessing Steps
- Handling missing values with mean/mode imputation  
- Encoding categorical variables using `pd.get_dummies()`  
- Feature scaling for numeric columns  
- Splitting dataset into train/test sets  
- Saving cleaned data as a new Excel file  

---

## 📊 Evaluation Metrics
Models were evaluated using:
- Accuracy Score  
- Classification Report (Precision, Recall, F1-Score)

---

## 🧩 Technologies Used
- Python 🐍  
- Pandas, NumPy  
- Scikit-learn  
- XGBoost  
- Matplotlib  
- Jupyter Notebook  

---

## 🚀 Results & Insights
Ensemble models such as **Random Forest** and **XGBoost** achieved the highest accuracy in predicting student retention.  
Key influencing features included:
- High School GPA  
- Test Scores  
- Distance from Home  
- Family Education Level  

---

## 💾 Dataset
The dataset used in this project contains student demographics, academic performance, and family education information.  
(Data source not publicly shared due to confidentiality.)

---

## 🏁 Conclusion
By using machine learning, educational institutions can identify at-risk students early and provide timely support to improve student success and retention.

> “Every student deserves a chance to succeed — data helps us make that happen.”

---

## 👨‍💻 Author
**Ahmed Hassan Mahmoud**  
🎓 Machine Learning Engineer & Data Scientist  
📧 202121703@o6u.edu.eg  
🔗 [Kaggle Profile](https://www.kaggle.com/ahmedhassan23mahmoud)

---

## 🌟 Future Work
- Add SHAP-based feature importance analysis  
- Deploy best-performing model using Streamlit or FastAPI  
- Integrate MLOps workflow using MLflow

