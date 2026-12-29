# Data Science & Machine Learning with Python

**A progressive set of notebooks covering the core data science workflow, from Python fundamentals to preprocessing, regression, classification and model evaluation.**

![Python](https://img.shields.io/badge/Python-3-3776AB?logo=python&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-data-150458?logo=pandas&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-ML-F7931E?logo=scikitlearn&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-notebooks-F37626?logo=jupyter&logoColor=white)

---

## Overview

This repository collects the practical work from a Data Science and Machine Learning course. Each notebook focuses on one stage of a typical ML project, and together they cover the full journey:

**data loading → exploration and visualisation → preprocessing → modelling → evaluation**

## Notebooks

| # | Notebook | Topic | Dataset | Key techniques | Result |
|---|---|---|---|---|---|
| 1 | `basic python.ipynb` | Python fundamentals | – | Variables, input/output, conditionals, loops | – |
| 2 | `Basic Python-2.ipynb` | Python data structures | – | Lists, indexing, slicing and list methods | – |
| 3 | `Assignment-04.ipynb` | Simple linear regression | Height–weight data | EDA, scatter plots, train/test split, `LinearRegression`, MAE / MSE | R² 0.73 on test data |
| 4 | `Assignment-05 my task.ipynb` | Feature scaling | Supershop sales | `MinMaxScaler`, `StandardScaler`, `RobustScaler`, `MaxAbsScaler` compared side by side | – |
| 5 | `Assignment-06.ipynb` | Categorical encoding | Medical insurance | `LabelEncoder`, `OrdinalEncoder`, one-hot encoding with `pd.get_dummies` | – |
| 6 | `Assignment-08.ipynb` | Decision tree classification | Heart failure clinical records | 70/30 split, `DecisionTreeClassifier`, confusion matrix, precision, recall, F1, specificity, CSI, FDR computed by hand, ROC curve | 68.9% accuracy |
| 7 | `Assignment-09.ipynb` | Regression vs. KNN | Weight–height | Label encoding, `LinearRegression`, `KNeighborsRegressor`, `KNeighborsClassifier`, MinMax scaling, custom metrics table | R² 0.895 (regression) · 90.4% accuracy (KNN gender classification) |

## Highlights

- **End-to-end evaluation:** beyond library scores, the classification notebooks compute TP / TN / FP / FN by hand. From these they derive precision, recall, specificity, F1, critical success index and false discovery rate.
- **Comparing techniques:** the scaling and encoding notebooks apply several methods to copies of the same data, so their effects can be compared directly.
- **Visual exploration:** Seaborn count plots, heatmaps and Matplotlib scatter plots to understand the data before modelling.

## Tech stack

Python · pandas · NumPy · scikit-learn · Matplotlib · Seaborn · Jupyter Notebook

## How to run

```bash
git clone https://github.com/Saikat428/Data-Science-and-Machine-learning-with-Python.git
cd Data-Science-and-Machine-learning-with-Python
pip install pandas numpy scikit-learn matplotlib seaborn jupyter
jupyter notebook
```

> The CSV datasets used by the notebooks are not included. Place each CSV, named as in the notebook's `read_csv` call, next to the notebook before running it.

## Author

**Saikat Sarkar** · B.Sc. in Computer Science & Engineering, Daffodil International University

[Portfolio](https://saikat428.github.io) · [LinkedIn](https://www.linkedin.com/in/saikat28/) · [GitHub](https://github.com/Saikat428)
