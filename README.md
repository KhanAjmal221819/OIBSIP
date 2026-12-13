# OIBSIP – Retail Sales Data Analysis (EDA)

## Project Overview
This project focuses on Exploratory Data Analysis (EDA) of retail sales data as part of the Oasis Infobyte Internship Program (OIBSIP).

The objective is to analyze retail transactions, identify sales trends, understand customer demographics, and generate useful business insights.

## Dataset
- **Dataset Name:** OIBSIP Retail Sales Dataset
- **Data Type:** Synthetic retail sales data
- **Total Records:** 10,000
- **Total Columns:** 11

### Dataset Columns
- Transaction ID
- Date
- Customer ID
- Gender
- Age
- Product ID
- Product Name
- Product Category
- Quantity
- Price per Unit
- Total Amount

## Tools and Technologies
- Python
- Pandas
- Matplotlib
- Seaborn
- Jupyter Notebook

## Analysis Performed

1. **Data Loading and Inspection**
   - Loaded the dataset using Pandas.
   - Checked dataset shape, data types, and missing values.

2. **Descriptive Statistics**
   - Calculated mean, median, mode, and standard deviation for numerical columns.

3. **Monthly and Quarterly Sales Trends**
   - Analyzed monthly and quarterly sales.
   - Created line charts to visualize sales patterns.

4. **Customer Demographics**
   - Analyzed customer age groups.
   - Examined gender distribution.

5. **Product Analysis**
   - Identified the top 10 best-selling products.
   - Analyzed revenue by product category.

6. **Correlation Analysis**
   - Created a correlation heatmap for numerical variables.

7. **Additional Visualization**
   - Analyzed sales distribution across customer age groups.

## Key Insights
- Monthly and quarterly sales show variations over time.
- Customer age groups have different levels of representation.
- Gender distribution provides insights into the customer base.
- Product sales and category revenue help identify important business areas.
- Correlation analysis highlights relationships between numerical variables.

## Business Recommendations
1. Maintain sufficient inventory for best-selling products.
2. Use targeted marketing campaigns for different customer age groups.
3. Focus on product categories generating higher revenue.
4. Plan promotional campaigns around seasonal sales patterns.
5. Introduce customer loyalty programs to encourage repeat purchases.

## Project Structure

```text
OIBSIP/
└── Level 1/
    └── Task 1 - EDA Retal  Sales/
        ├── dataset/
        │   └── OIBSIP_Retail_Sales_Dataset.csv
        ├── notebook/
        │   └── Task_1_EDA_Retail_Sales.ipynb
        ├── visualizations/
        └── README.md
```

## Conclusion
The project demonstrates how Python-based exploratory data analysis can help understand retail sales performance, customer behavior, and product trends. The findings provide useful insights that can support better business decisions.

## Internship Details
- **Organization:** Oasis Infobyte
- **Program:** Data Analytics Internship
- **Level:** Level 1
- **Task:** Task 1 – EDA Retail Sales
