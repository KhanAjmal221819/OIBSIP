# House Price Prediction using Linear Regression

## Project Overview
This project focuses on predicting house prices using Machine Learning techniques. Linear Regression is used as the primary model, and Ridge Regression is used for performance comparison.

## Dataset
- Dataset: Ames Housing Dataset
- Source: Kaggle
- Training Records: 1460
- Target Variable: SalePrice

## Technologies Used
- Python
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Seaborn
- Jupyter Notebook

## Project Steps
1. Dataset Loading and Exploratory Data Analysis
2. Feature Selection
3. Missing Value Handling and One-Hot Encoding
4. Correlation Heatmap
5. Train-Test Split (80:20)
6. Linear Regression Model Training
7. Model Evaluation
8. Actual vs Predicted Price Visualization
9. Residual Plot
10. Coefficient Analysis
11. Ridge Regression Comparison

## Model Performance

| Metric | Linear Regression | Ridge Regression |
|---|---:|---:|
| MSE | 2641205374.23 | 2292242000 |
| RMSE | 51392.66 | 47877.37 |
| R² Score | 0.6557 | 0.7012 |

## Conclusion
Ridge Regression performed better than Linear Regression on the test dataset, achieving an R² score of 0.7012.

## Project Structure
```text
House Price Prediction/
│
├── dataset/
├── notebook/
├── visualization/
└── README.md
```

## Author
OIBSIP Data Analytics Internship Project