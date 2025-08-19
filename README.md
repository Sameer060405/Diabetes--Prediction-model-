# Diabetes Prediction using Logistic Regression

This project analyzes the **PIMA Indians Diabetes Dataset** using Logistic Regression to predict whether a patient has diabetes based on medical diagnostic measurements.

---

## 📂 Project Structure



---

## 📊 Dataset
- **File:** `diabetes.csv`
- **Features include:**
  - Pregnancies
  - Glucose
  - Blood Pressure
  - Skin Thickness
  - Insulin
  - BMI
  - Diabetes Pedigree Function
  - Age
- **Target Variable:** Outcome (0 = Non-diabetic, 1 = Diabetic)

---

## 🔑 Steps in the Notebook
1. **Data Exploration**
   - Shape, types, null values
   - Correlation heatmap, distributions, pairplots
2. **Data Cleaning**
   - Replacing 0 values in some columns with mean/median
3. **Data Preprocessing**
   - Standardization & train-test split
   - Handling class imbalance using SMOTE (`imblearn`)
4. **Model Building**
   - Logistic Regression (`scikit-learn`)
5. **Evaluation**
   - Accuracy, Precision, Recall, F1-score
   - Confusion Matrix
   - ROC Curve

---

## 📸 Visualizations

### Correlation Heatmap
![Correlation Heatmap](images/correlation_heatmap.png)

### Feature Distributions
![Distributions](images/distributions.png)

### Confusion Matrix
![Confusion Matrix](images/confusion_matrix.png)

### ROC Curve
![ROC Curve](images/roc_curve.png)

---

## 🚀 How to Run
Clone this repository and install dependencies:

```bash
git clone https://github.com/your-username/diabetes-logistic-regression.git
cd diabetes-logistic-regression
pip install -r requirements.txt
