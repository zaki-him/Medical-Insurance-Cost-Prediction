# Insurance Cost Prediction 🧠📊

This project focuses on building and evaluating a **machine learning regression model** to predict **insurance charges** based on customer demographic and lifestyle information. It covers the full pipeline: data exploration, preprocessing, feature engineering, model training, and evaluation.

---

## Project Structure

```
.
├── insurance.csv      # Original dataset
├── main.ipynb         # Data analysis, preprocessing, modeling
└── README.md          # Project documentation
```

---

## Dataset Overview

The dataset contains insurance-related information for individuals, including:

- `age` – Age of the individual
- `sex` – Gender
- `bmi` – Body Mass Index
- `children` – Number of dependents
- `smoker` – Smoking status
- `region` – Residential region (4 unique values)
- `charges` – Medical insurance cost (**target variable**)

> The dataset used is a commonly known insurance dataset and is suitable for regression tasks.
> Source: https://www.kaggle.com/datasets/mirichoi0218/insurance

---


##  Model Training

A regression model was trained to predict insurance charges. The focus of this project is:

- Correct preprocessing
- Proper evaluation
- Understanding model behavior rather than hyper-optimization

(You can easily swap in different regression models for experimentation.)

---

##  Model Evaluation

The model was evaluated using:

- **Mean Squared Error (MSE)**
- **R² Score**

### Results

| Metric | Train | Test |
|------|-------|------|
| MSE | ~36.6M | ~32.2M |
| R² | ~0.75 | ~0.87 |

### Interpretation
- The model explains **~87% of the variance** on unseen data.
- No signs of overfitting.
- Slightly better test performance suggests good generalization and possible noise in the training set.

---

## 🚀 Possible Improvements

- Cross-validation for more robust evaluation
- Residual analysis and diagnostic plots
- Feature scaling and regularization comparison
- Trying tree-based models (Random Forest, XGBoost)
- Using `Pipeline` and `ColumnTransformer` for production readiness

---

## 🛠️ Tech Stack

- Python
- Pandas
- NumPy
- Scikit-learn
- Jupyter Notebook
- UV

---


## 📬 Notes

This project is intended for **learning and experimentation** in data preprocessing and regression modeling. It can serve as a solid base for more advanced ML workflows.

Happy modeling 🚀

