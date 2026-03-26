# 🌸 Iris Classification – Machine Learning Project

## 📌 Project Overview

This project demonstrates a complete **machine learning workflow** for a classification problem using the Iris dataset. The objective is to build models that can accurately predict the species of an iris flower based on its physical features.

The project covers:

* Data preprocessing
* Exploratory Data Analysis (EDA)
* Feature visualization
* Model training and comparison
* Model evaluation
* Model saving and inference

---

## 🎯 Objective

To build and compare multiple classification models that predict iris species using:

* Sepal Length
* Sepal Width
* Petal Length
* Petal Width

---

## 📂 Dataset

* Source: Kaggle Iris Classification Dataset
* Format: CSV
* Target Variable: `species`

### Classes:

* Iris-setosa
* Iris-versicolor
* Iris-virginica

---

## 🛠️ Tools & Technologies

* **Python**
* **Pandas & NumPy** – Data manipulation
* **Matplotlib & Seaborn** – Data visualization
* **Scikit-learn** – Machine learning models
* **Joblib / Pickle** – Model saving
* **Jupyter Notebook / Google Colab**

---

## 🔍 Exploratory Data Analysis (EDA)

The following steps were performed:

* Displayed dataset using `head()`
* Checked structure using `info()`
* Generated statistical summary using `describe()`
* Verified missing values
* Visualized data using:

  * Scatter Plot
  * Histogram
  * Boxplot
  * Pairplot

### Key Insights:

* Petal length and width are strong predictors.
* Clear separability exists between classes.

---

## ⚙️ Machine Learning Models Used

The following models were trained and compared:

1. **Logistic Regression**
2. **K-Nearest Neighbors (KNN)**
3. **Decision Tree Classifier**

---

## 🔄 Workflow

1. Load dataset
2. Perform EDA
3. Split data (Train/Test)
4. Apply feature scaling
5. Train models
6. Evaluate performance
7. Compare results
8. Save best model

---

## 📊 Model Evaluation

Models were evaluated using:

* **Accuracy Score**
* **Confusion Matrix**
* **Precision, Recall, F1-score**

### Sample Results:

| Model               | Accuracy |
| ------------------- | -------- |
| Logistic Regression | ~96%     |
| KNN                 | ~97%     |
| Decision Tree       | ~94%     |

**Best Model:** K-Nearest Neighbors (KNN)

---

## 💾 Model Saving

The best-performing model is saved using Joblib:

```bash
iris_model.pkl
```

---

## 🚀 How to Run the Project

### 1. Clone the Repository

```bash
git clone <your-repo-link>
cd iris-classification-ml
```

### 2. Install Dependencies

```bash
pip install -r requirements.txt
```

### 3. Run the Notebook

Open Jupyter Notebook or Colab:

```bash
jupyter notebook
```

Then run:

```
notebook/iris_classification.ipynb
```

---

## 🧪 Example Inference

```python
import joblib
import numpy as np

model = joblib.load("model/iris_model.pkl")

sample = np.array([[5.1, 3.5, 1.4, 0.2]])

prediction = model.predict(sample)

print("Predicted Species:", prediction)
```

---

## 📁 Project Structure

```
iris-classification-ml/
│
├── data/
│   └── IRIS.csv
│
├── notebook/
│   └── iris_classification.ipynb
│
├── model/
│   └── iris_model.pkl
│
├── README.md
│
└── requirements.txt
```

---

## 📌 Key Learnings

* Understanding of ML workflow
* Importance of EDA and visualization
* Model comparison techniques
* Evaluation metrics interpretation
* Saving and loading models for reuse

---

## 🔮 Future Improvements

* Hyperparameter tuning (GridSearchCV)
* Cross-validation
* Deployment using Flask / FastAPI
* Adding more datasets for generalization

---

## 👤 Author

Angiraka Vamshi

---

## 📜 License

This project is for educational purposes.
