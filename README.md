
# 📊 Customer Churn Prediction | Machine Learning Project

An end-to-end Machine Learning project designed to predict customer churn using customer demographics, subscription details, usage patterns, payment behaviour, and customer interaction data.

This project applies Exploratory Data Analysis (EDA), data preprocessing, and multiple Machine Learning classification algorithms to identify customers who are likely to discontinue a company's services.

The best-performing model, LightGBM Classifier, is integrated into an interactive Streamlit web application to generate real-time customer churn predictions.

---

## 🚀 Project Overview

Customer churn is a major challenge for businesses because losing existing customers can directly impact revenue and business growth.

The objective of this project is to develop a predictive system that helps businesses identify customers who are likely to leave their services.

Using historical customer data, the system analyzes customer behaviour and predicts whether a customer will:

- **Churn (1):** The customer is likely to leave the company.
- **Not Churn (0):** The customer is likely to continue using the company's services.

---

## 🎯 Project Objectives

- Analyze customer behaviour and churn patterns.
- Perform data cleaning and preprocessing.
- Conduct Exploratory Data Analysis (EDA).
- Identify important factors influencing customer churn.
- Train and compare multiple classification algorithms.
- Evaluate models using standard classification metrics.
- Select the best-performing Machine Learning model.
- Develop an interactive prediction application using Streamlit.

---

## ✨ Key Features

- **Customer Churn Prediction:** Predicts whether a customer is likely to leave a company.
- **Exploratory Data Analysis:** Analyzes customer behaviour and identifies churn patterns.
- **Data Preprocessing:** Handles data preparation and transformation.
- **Multiple Model Comparison:** Evaluates 13 Machine Learning classification algorithms.
- **LightGBM Classification:** Uses the best-performing model for final predictions.
- **High Recall:** Achieves 99.84% recall on the reported evaluation results.
- **Interactive Web Application:** Provides a user-friendly Streamlit interface.
- **Prediction Probability:** Supports probability-based predictions when available from the model.

---

## 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| Python | Core programming language |
| Pandas | Data manipulation and analysis |
| NumPy | Numerical computations |
| Matplotlib | Data visualization |
| Seaborn | Statistical data visualization |
| Scikit-learn | Machine Learning and model evaluation |
| LightGBM | Gradient boosting classification |
| Streamlit | Interactive web application |
| Jupyter Notebook | Data analysis and model development |
| Pickle | Model serialization |

---

## 📂 Project Structure

```text
Customer-Churn-Prediction/
│
├── Customer_Churn.ipynb
│
├── app.py
│
├── customer_churn_LGBMC.pkl
│
├── customer_churn_dataset-training-master.csv
│
├── customer_churn_dataset-testing-master.csv
│
├── requirements.txt
│
├── LICENSE
│
└── README.md
```

### 📄 File Descriptions

| File | Description |
|---|---|
| `Customer_Churn.ipynb` | Data analysis, preprocessing, visualization, model training, and evaluation |
| `app.py` | Streamlit frontend and prediction backend |
| `customer_churn_LGBMC.pkl` | Saved trained LightGBM classification model |
| `customer_churn_dataset-training-master.csv` | Training dataset |
| `customer_churn_dataset-testing-master.csv` | Testing dataset |
| `requirements.txt` | Required Python libraries |
| `LICENSE` | Project license |
| `README.md` | Project documentation |

---

## 📊 Dataset Information

This project uses two datasets:

1. `customer_churn_dataset-training-master.csv`
2. `customer_churn_dataset-testing-master.csv`

### 📋 Dataset Features

| Feature | Description |
|---|---|
| CustomerID | Unique customer identifier |
| Age | Customer's age |
| Gender | Customer's gender |
| Tenure | Duration of the customer relationship |
| Usage Frequency | Frequency of service usage |
| Support Calls | Number of customer support calls |
| Payment Delay | Number of days of payment delay |
| Subscription Type | Customer's subscription category |
| Contract Length | Duration of the customer contract |
| Total Spend | Total amount spent by the customer |
| Last Interaction | Time since the last customer interaction |
| Churn | Target variable (0 or 1) |

### 🎯 Target Variable

- `0` – Customer will stay (Not Churn).
- `1` – Customer will leave (Churn).

---

## 🧠 Machine Learning Algorithms

A total of 13 classification algorithms are explored and compared to identify the best-performing model.

1. Logistic Regression
2. Gaussian Naive Bayes
3. Bernoulli Naive Bayes
4. Decision Tree Classifier
5. Random Forest Classifier
6. Extra Trees Classifier
7. Gradient Boosting Classifier
8. Bagging Classifier
9. AdaBoost Classifier
10. K-Nearest Neighbors (KNN)
11. Multi-Layer Perceptron (MLP)
12. XGBoost Classifier
13. LightGBM Classifier

---

## 🏆 Best Performing Model – LightGBM

After comparing multiple classification algorithms, the LightGBM Classifier was selected as the best-performing model based on the reported evaluation results.

LightGBM is a gradient boosting framework that uses tree-based learning algorithms to deliver efficient and effective classification performance.

### 📈 Model Performance

**Reported evaluation results:**

| Evaluation Metric | Score |
|---|---:|
| Accuracy | 93.63% |
| Precision | 89.83% |
| Recall | 99.84% |
| F1-Score | 94.57% |

### 📊 Performance Analysis

- **Accuracy (93.63%):** Correctly classifies approximately 93.63% of evaluated samples.
- **Precision (89.83%):** Approximately 89.83% of predicted churn cases are actual churn cases.
- **Recall (99.84%):** Identifies approximately 99.84% of actual churn cases.
- **F1-Score (94.57%):** Provides a combined measure of precision and recall.

These results indicate strong churn detection performance on the reported evaluation data.

---

## ⚙️ Installation and Setup

Follow the steps below to run the project locally.

### 📋 Prerequisites

Ensure the following software is installed:

- Python 3.x
- Git
- Visual Studio Code or another Python IDE
- pip package manager

### 1️⃣ Clone the Repository

```bash
git clone https://github.com/aasifkhancse/Customer-Churn-Prediction.git
```

### 2️⃣ Navigate to the Project Directory

```bash
cd Customer-Churn-Prediction
```

### 3️⃣ Create a Virtual Environment (Recommended)

```bash
python -m venv venv
```

**Activate the environment:**

Windows:

```bash
venv\Scripts\activate
```

Linux / macOS:

```bash
source venv/bin/activate
```

### 4️⃣ Install Dependencies

```bash
pip install -r requirements.txt
```

### 5️⃣ Run the Streamlit Application

```bash
streamlit run app.py
```

### 6️⃣ Open the Application

Visit the following URL in your browser:

```text
http://localhost:8501
```

---

## 💻 Web Application

The project includes an interactive web application developed using Streamlit.

Users can enter customer information, submit the details, and receive a churn prediction generated by the trained LightGBM model.

### ✨ Application Capabilities

- Enter customer demographic information.
- Provide subscription and contract details.
- Enter customer usage and payment behaviour.
- Generate customer churn predictions.
- View customer retention predictions.
- Display prediction probability when supported by the application.

---

## 🔄 Machine Learning Workflow

The complete project follows this Machine Learning pipeline:

```text
             Customer Dataset
                    |
                    ▼
              Data Collection
                    |
                    ▼
       Data Cleaning & Preprocessing
                    |
                    ▼
     Exploratory Data Analysis (EDA)
                    |
                    ▼
       Feature Analysis & Preparation
                    |
                    ▼
       Training Multiple ML Algorithms
                    |
                    ▼
        Model Evaluation & Comparison
                    |
                    ▼
          LightGBM Model Selection
                    |
                    ▼
         Model Serialization (Pickle)
                    |
                    ▼
         Streamlit Web Application
                    |
                    ▼
         Customer Churn Prediction
```

---

## 💾 Model Serialization

The trained LightGBM model is saved using Python's Pickle module.

### 📝 Example

```python
import pickle

with open("customer_churn_LGBMC.pkl", "wb") as file:
    pickle.dump(model, file)
```

The saved model is loaded into the Streamlit application to make predictions without retraining the model every time.

**🔒 Security Note:** Only load Pickle files from trusted sources because loading untrusted serialized files can execute malicious code.

---

## 🔮 Future Enhancements

- Perform hyperparameter optimization using GridSearchCV or RandomizedSearchCV.
- Add feature importance visualization.
- Implement SHAP for model explainability.
- Add interactive churn analytics dashboards.
- Implement customer risk segmentation.
- Develop customer retention recommendations.
- Deploy the application on Streamlit Community Cloud.
- Integrate a database for storing customer information and prediction history.

---

## 👨‍💻 Author

**Aasif Khan**

Python Developer | Machine Learning Enthusiast | Data Science

- **GitHub Profile:** [@aasifkhancse](https://github.com/aasifkhancse)
- **Project Repository:** [Customer Churn Prediction](https://github.com/aasifkhancse/Customer-Churn-Prediction)

---

## 📄 License

This project is licensed under the MIT License. You are free to use, modify, and distribute this project according to the license terms.

See the [LICENSE](LICENSE) file for details.

---

## ⭐ Support

If you find this project useful, please consider giving the repository a ⭐ star!

**Developed with Python, Machine Learning, LightGBM, and Streamlit.**
```

