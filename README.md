# 🤖 Smart AutoML

### Automated Machine Learning Platform

An end-to-end **Automated Machine Learning (AutoML) web application** built with Python, Streamlit, Scikit-learn, and SHAP.

Smart AutoML simplifies the machine learning workflow by allowing users to upload datasets, automatically preprocess data, train and evaluate machine learning models, interpret predictions, and download trained models through an intuitive web interface.

**Upload Dataset → Preprocess → Train Models → Explain Predictions → Download Model**

---

## ✨ Features

| Feature | Description |
|---|---|
| 📂 Smart Data Loading | Supports CSV, Excel (`.xlsx`, `.xls`), and JSON files. |
| 🔍 Auto Problem Detection | Identifies classification and regression tasks. |
| 🤖 Intelligent Model Selection | Selects suitable algorithms based on dataset characteristics. |
| 🧹 Data Preprocessing | Handles missing values, duplicates, and categorical encoding. |
| ⚖️ Imbalance Handling | Supports balanced class weights for classification. |
| 🎯 Hyperparameter Tuning | Uses GridSearchCV with cross-validation. |
| 📊 Feature Selection | Implements SelectKBest with statistical scoring methods. |
| 📈 Data Visualization | Generates histograms, correlation heatmaps, and target distribution plots. |
| 🧠 SHAP Explainability | Explains model predictions using SHAP bar and summary plots. |
| 🔮 Interactive Predictions | Provides a dynamic prediction interface based on dataset features. |
| 💾 Model Export | Downloads trained models in `.pkl` format. |
| 🐳 Docker Support | Supports containerized application deployment. |

---

## 🛠️ Tech Stack

- **Python** – Core programming language
- **Streamlit** – Interactive web application
- **Scikit-learn** – Machine learning algorithms and preprocessing
- **Pandas** – Data manipulation and analysis
- **NumPy** – Numerical computations
- **SHAP** – Model explainability
- **Matplotlib** – Data visualization
- **Seaborn** – Statistical visualization
- **Joblib** – Model serialization
- **Docker** – Containerization

---

## 📁 Project Structure

```text
smart_automl/
│
├── app/
│   └── webapp.py
│
├── src/
│   ├── data_loader.py
│   ├── preprocessing.py
│   ├── feature_selection.py
│   ├── model_trainer.py
│   ├── explainability.py
│   └── utils.py
│
├── models/
│   └── model.pkl
│
├── Dockerfile
├── requirements.txt
├── README.md
└── .gitignore
```

### Module Description

| File | Description |
|---|---|
| `webapp.py` | Main Streamlit application and user interface. |
| `data_loader.py` | Loads CSV, Excel, and JSON datasets. |
| `preprocessing.py` | Handles data cleaning and preprocessing. |
| `feature_selection.py` | Performs feature selection using SelectKBest. |
| `model_trainer.py` | Handles model training, tuning, and evaluation. |
| `explainability.py` | Generates SHAP-based explanations. |
| `utils.py` | Contains reusable utilities for visualization and evaluation. |

---

## ⚙️ Installation and Setup

### Prerequisites

- Python 3.9 or higher
- pip package manager
- Git (optional)
- Docker (optional)

### 1. Clone the Repository

```bash
git clone https://github.com/your-username/smart-automl.git
cd smart-automl
```

### 2. Create a Virtual Environment

**Windows:**

```bash
python -m venv venv
venv\Scripts\activate
```

**Linux / macOS:**

```bash
python3 -m venv venv
source venv/bin/activate
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Run the Application

```bash
streamlit run app/webapp.py
```

Open your browser and navigate to:

**http://localhost:8501**

---

## 🚀 How It Works

### Step 1: Upload Dataset

Upload your dataset using the Streamlit file uploader.

Supported formats:

- CSV
- Excel (`.xlsx`, `.xls`)
- JSON

### Step 2: Select Target Column

Choose the column you want the machine learning model to predict.

### Step 3: Run AutoML

Click the **Run AutoML** button to start the automated machine learning pipeline.

The application performs:

1. Dataset analysis and inspection.
2. Automatic problem-type identification.
3. Data cleaning and preprocessing.
4. Missing-value handling and categorical encoding.
5. Statistical feature selection.
6. Training multiple machine learning algorithms.
7. Hyperparameter optimization using GridSearchCV.
8. Model evaluation using cross-validation.
9. Selection of the best-performing model.
10. Saving the trained model.

### Step 4: Analyze Results

Explore model performance through:

- Evaluation metrics.
- Feature importance.
- SHAP explainability plots.
- Correlation heatmaps.
- Target distribution.
- Data visualization.

### Step 5: Make Predictions

Enter custom feature values using the dynamically generated prediction form and obtain predictions from the trained model.

### Step 6: Download Trained Model

Download the trained model as a `.pkl` file for future use.

---

## 🧠 Model Selection Strategy

Smart AutoML evaluates suitable machine learning algorithms based on the dataset and problem type.

| Problem Type | Dataset Size | Candidate Models |
|---|---|---|
| Classification | Small | Logistic Regression, Random Forest |
| Classification | Large | Random Forest, Logistic Regression |
| Regression | Small | Linear Regression, Random Forest |
| Regression | Large | Random Forest, Linear Regression |

### Evaluation Metrics

**Classification:**

- Accuracy
- Precision
- Recall
- F1-Score
- Confusion Matrix

**Regression:**

- R² Score
- Mean Absolute Error (MAE)
- Mean Squared Error (MSE)
- Root Mean Squared Error (RMSE)

The best model is selected based on cross-validation performance, using F1-score for classification and R² score for regression.

---

## 🐳 Docker Deployment

Smart AutoML supports Docker for easy deployment and execution.

### 1. Build Docker Image

```bash
docker build -t smart-automl .
```

### 2. Run Docker Container

```bash
docker run -p 8501:8501 smart-automl
```

### 3. Open Application

Navigate to:

**http://localhost:8501**

### 4. Persist Trained Models

To preserve trained models outside the Docker container:

**Linux / macOS:**

```bash
docker run -p 8501:8501 \
-v "$(pwd)/models:/app/models" \
smart-automl
```

**Windows PowerShell:**

```powershell
docker run -p 8501:8501 `
-v "${PWD}/models:/app/models" `
smart-automl
```

---

## 🔮 Future Enhancements

-  Support for additional machine learning algorithms.
-  Automated feature engineering.
-  Advanced hyperparameter optimization using Optuna.
-  Support for unsupervised learning and clustering.
-  Automated outlier detection.
-  Interactive model comparison dashboard.
-  Model performance monitoring.
-  Experiment tracking and prediction history.
-  Cloud-based model deployment.
-  User authentication and dataset management.

---

## 🤝 Contributing

Contributions, suggestions, and improvements are always welcome!

To contribute:

1. Fork this repository.
2. Create a new branch.
3. Make your changes.
4. Commit and push your changes.
5. Submit a Pull Request.

For major changes, please open an issue first to discuss your ideas.

---

## 📄 License

This project is licensed under the **MIT License**.

---

## 👨‍💻 Author

**Adil Raj**

- GitHub: [@adilraj786](https://github.com/adilraj786)

---

<p align="center">
  ⭐ If you find this project useful, consider giving it a star!
</p>

<p align="center">
  <b>Smart AutoML — Making Machine Learning Accessible, Automated, and Explainable.</b>
</p>
