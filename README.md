# 📊 Customer Churn Prediction (SPSS Modeler)

### 🏫 Babu Banarasi Das University  
**Submitted To:** Mr. Ayushman Bhardwaj  
**Submitted By:** Anagh Singh  

---

## 🧠 Project Overview

This project focuses on **predicting customer churn** using **IBM SPSS Modeler**.  
The analysis is based on the dataset **`telco x modeling data`**, containing customer demographics, service usage, and churn information.  

The objective is to **identify customers who are most likely to leave (churn)** and help organizations take proactive steps to retain them.

---

## 🧩 Tools & Technologies

- **IBM SPSS Modeler**  
- **Excel (Data Source)**  
- **CHAID Decision Tree Algorithm**

---

## ⚙️ Project Workflow

### 1. **Excel Node (Data Import)**
Imported the dataset `telco x modeling data` containing customer details, usage info, and churn status.

### 2. **Filter Node**
Filtered records where `DATA KNOW = YES` to ensure only complete and valid entries are used.

### 3. **Type Node**
Defined variable roles and measurement levels:  
- **Target Field:** `churn`  
- **Input Fields:** Customer attributes and service data  

### 4. **CHAID Model Node**
Built a **CHAID Decision Tree** model to predict churn based on customer data.

### 5. **Table Node**
Displayed model predictions including churn probabilities.

### 6. **Excel Source Node (Deployment Data)**
Imported `telco x deployment data` for applying the trained model on unseen data.

### 7. **Filter Node (Deployment)**
Filtered deployment data (`DATA KNOW = YES`) before scoring.

### 8. **Table Node (Deployment Preview)**
Verified the structure and consistency of deployment data.

### 9. **CHAID Model Applied**
Applied the trained model to predict churn probabilities for each customer.

### 10. **Filter Node (Churn > 94%)**
Filtered customers with churn probability greater than 94%, identifying **high-risk churners**.

### 11. **Filter Node (Churn %)**
Refined and organized churn probabilities for analysis.

### 12. **Final Filter & Output Table**
Generated the final list of churned customers for business insights and reporting.

---

## 🧾 Results

- Successfully predicted customer churn using CHAID Decision Tree.
- Identified customers with **>94% probability of churn**.
- Created a complete predictive pipeline — from data preparation to deployment.

---

## 💡 Conclusion

Using **IBM SPSS Modeler**, this project demonstrates an end-to-end churn prediction process.  
The model enables organizations to:
- Detect customers likely to leave.
- Understand churn-driving factors.
- Develop targeted retention strategies.


---


## 📈 Model Used

**CHAID (Chi-squared Automatic Interaction Detector):**
- A decision tree algorithm that splits data based on statistical significance.
- Ideal for categorical predictors and interpretable results.

---

## 🧑‍💻 Author

**Anagh Singh**  
📍 Babu Banarasi Das University  
📧 anaghsingh12345@gmail.com

---

⭐ *If you find this project helpful, don’t forget to give it a star on GitHub!*


