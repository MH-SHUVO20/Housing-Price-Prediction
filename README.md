# California Housing Price Prediction

A machine learning project that builds and compares **Linear Regression**, **Ridge Regression**, and **Lasso Regression** models to predict median housing prices across California districts using the classic California Housing dataset.

---

## Table of Contents

- [Overview](#overview)
- [Dataset](#dataset)
- [Project Structure](#project-structure)
- [Workflow](#workflow)
- [Models & Results](#models--results)
- [Key Findings](#key-findings)
- [Technologies Used](#technologies-used)
- [Getting Started](#getting-started)

---

## Overview

This project is a complete end-to-end regression analysis that:

1. Loads and explores the **California Housing** dataset
2. Preprocesses and scales the features
3. Trains three regression models: Simple Linear Regression, Ridge (L2), and Lasso (L1)
4. Evaluates and compares model performance using standard regression metrics
5. Draws conclusions about regularization and feature importance

---

## Dataset

| Property        | Details                                                         |
|-----------------|-----------------------------------------------------------------|
| **Source**      | `sklearn.datasets.fetch_california_housing`                     |
| **Samples**     | 20,640                                                          |
| **Features**    | 8 numerical features                                            |
| **Target**      | `MedHouseVal` — Median house value (in units of $100,000)       |

### Features

| Feature       | Description                                              |
|---------------|----------------------------------------------------------|
| `MedInc`      | Median income in the block group                         |
| `HouseAge`    | Median age of houses in the block group                  |
| `AveRooms`    | Average number of rooms per household                    |
| `AveBedrms`   | Average number of bedrooms per household                 |
| `Population`  | Block group population                                   |
| `AveOccup`    | Average number of household members                      |
| `Latitude`    | Block group latitude                                     |
| `Longitude`   | Block group longitude                                    |

---

## Project Structure

```
Housing Price Prediction/
│
├── Housing_Price_Prediction.ipynb   # Main Jupyter Notebook
└── README.md                        # Project documentation
```

---

## Workflow

### Part 1 — Data Loading, Preprocessing & Simple Linear Regression
- Load the California Housing dataset from `sklearn`
- Perform exploratory data analysis (shape, dtypes, statistics, null checks)
- Split data: **80% training / 20% testing**
- Standardize features using `StandardScaler` (fit on train, transform both sets)
- Train and evaluate a baseline **Linear Regression** model

### Part 2 — Regularized Linear Models
- **Ridge Regression** (`alpha=1.0`) — L2 regularization
- **Lasso Regression** (`alpha=0.01`) — L1 regularization with automatic feature selection
- Evaluate both models using the same four metrics
- Inspect Lasso coefficients to identify eliminated features

### Part 3 — Analysis & Comparison
- Build a unified summary table comparing all three models
- Identify the best-performing model
- Discuss the role of regularization in preventing overfitting

---

## Models & Results

| Model                     | R² Score | RMSE     | MAE      |
|---------------------------|----------|----------|----------|
| Simple Linear Regression  | 0.5758   | 0.7456   | 0.5332   |
| Ridge Regression          | 0.5758   | 0.7456   | 0.5332   |
| **Lasso Regression**      | **0.5816** | **0.7404** | **0.5353** |

> **Best Model: Lasso Regression** — achieves the highest R² and lowest RMSE.

---

## Key Findings

- **Lasso Regression** outperforms the other two models, achieving the highest R² (~58.2%) and the lowest RMSE (~0.74), making it the most accurate predictor of median house values.
- **Ridge Regression** produced virtually identical results to Simple Linear Regression, indicating that multicollinearity is not a major concern in this dataset at `alpha=1.0`.
- **Lasso set the `Population` coefficient to zero**, effectively removing it as a predictor and demonstrating Lasso's built-in feature selection capability.
- An R² of ~58% indicates a **moderate fit** — the models capture important linear relationships but cannot account for all variance (non-linear patterns, missing factors).
- **Regularization** (both Ridge and Lasso) prevents overfitting by penalizing large coefficients, encouraging simpler and more generalizable models.

### Lasso Coefficients

| Feature      | Coefficient |
|--------------|-------------|
| MedInc       | 0.8009      |
| HouseAge     | 0.1271      |
| AveRooms     | -0.1628     |
| AveBedrms    | 0.2062      |
| Population   | **0.0000**  |
| AveOccup     | -0.0306     |
| Latitude     | -0.7901     |
| Longitude    | -0.7557     |

---

## Technologies Used

| Library        | Purpose                                      |
|----------------|----------------------------------------------|
| `pandas`       | Data manipulation and analysis               |
| `numpy`        | Numerical computations                       |
| `matplotlib`   | Data visualization                           |
| `seaborn`      | Statistical data visualization               |
| `scikit-learn` | ML models, preprocessing, and metrics        |

---

## Getting Started

### Prerequisites

Ensure you have Python 3.8+ installed along with the following packages:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn jupyter
```

### Run the Notebook

```bash
git clone <repository-url>
cd "Housing Price Prediction"
jupyter notebook Housing_Price_Prediction.ipynb
```

Or open the `.ipynb` file directly in **VS Code** with the Jupyter extension.

---

## License

This project is intended for educational purposes as part of a machine learning assignment.
