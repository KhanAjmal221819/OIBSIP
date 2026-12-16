# Google Play Store App Analysis

## Project Overview
This project analyzes the Google Play Store dataset to explore app categories, ratings, installations, pricing, and user reviews. The objective is to identify useful trends and insights that can help app developers make data-driven decisions.

## Objectives
- Analyze the distribution of apps across different categories.
- Explore app ratings and average ratings by category.
- Study the relationship between app size and installations.
- Compare free and paid applications.
- Estimate app revenue by category.
- Perform sentiment analysis on user reviews.
- Analyze positive and negative sentiment across categories.
- Create interactive visualizations using Plotly.

## Datasets
The project uses two datasets:
1. Google Play Store Apps Dataset
2. Google Play Store User Reviews Dataset

## Technologies Used
- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- TextBlob
- Plotly

## Project Workflow

1. Loaded the Google Play Store apps and user reviews datasets.
2. Cleaned missing values and removed duplicate records.
3. Corrected data types for numerical and date columns.
4. Analyzed app distribution across categories.
5. Analyzed ratings and average ratings by category.
6. Studied app size and installation relationships.
7. Compared free and paid apps and estimated category-wise revenue.
8. Performed sentiment analysis using TextBlob.
9. Analyzed sentiment distribution across app categories.
10. Created an interactive visualization using Plotly.

## Key Findings

- FAMILY is the largest category, containing 1,943 apps.
- EVENTS has the highest average rating of approximately 4.40.
- The correlation between app size and installations is 0.0501, indicating a very weak positive relationship.
- The dataset contains 9,592 free apps and 765 paid apps.
- FAMILY has the highest estimated revenue of approximately $185.78 million.
- Positive reviews: 19,015.
- Negative reviews: 6,321.
- Neutral reviews: 4,356.
- COMICS has the highest positive sentiment percentage at 90%.
- GAME has the highest negative sentiment percentage at approximately 37.50%.

## Visualizations

The project includes visualizations for:
- App category distribution
- Ratings distribution
- Average ratings by category
- App size vs installations
- Free vs paid apps
- Paid app price distribution
- User review sentiment distribution
- Positive sentiment by category
- Interactive app analysis using Plotly

All visualizations are saved in the `visualizations` folder.

## Project Structure

```text
Google Playstore Analysis/
│
├── dataset/
├── notebook/
│   └── Google_Play_Store_Analysis.ipynb
├── visualizations/
├── README.md
```

## Conclusion

The analysis highlights the importance of app category, user satisfaction, pricing strategy, and app quality. Developers can use these insights to understand market competition, improve user experience, and make informed decisions when developing Android applications.