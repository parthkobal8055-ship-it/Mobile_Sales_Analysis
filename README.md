# Mobile Sales Analysis

## Project Overview

This project focuses on analyzing mobile phone product listings using Python. The analysis explores different mobile brands, product availability, selling prices, original prices, discounts, customer ratings, storage capacities, and other product features.

The main objective is to understand pricing patterns, compare mobile brands, identify highly rated products, and explore value-for-money mobile phones through data analysis and visualization.

## Why I Made This Project

I created this project to improve my practical data analysis skills using Python. It helped me understand how to clean real-world product data, handle missing values, remove duplicate records, create new features, and perform Exploratory Data Analysis (EDA).

## Key Questions This Project Answers

1. Which mobile brands have the highest number of product listings?
2. How are mobile phones distributed across different colors?
3. What is the distribution of mobile phone selling prices?
4. How do average selling prices compare with original prices across brands?
5. How do discount percentages vary across different brands?
6. Which brands have higher average customer ratings?
7. Which mobile phones offer better value for money based on ratings and selling prices?
8. Which mobile phone models have the highest average ratings?
9. How do average ratings vary across brands and storage capacities?

## About the Dataset

The dataset contains mobile phone product listing information, including brand, model, color, memory, storage, customer ratings, selling price, and original price.

| Details | Information |
|---|---|
| Initial Records | 3,114 |
| Final Records | 2,995 |
| Original Columns | 8 |
| Final Columns | 10 |
| Missing Values | 144 (Rating) |
| Duplicate Records Removed | 118 |

**Dataset Columns:**

- Brand
- Model
- Color
- Memory
- Storage
- Rating
- Selling Price
- Original Price
- Discount Price
- Discount Percent

## Steps I Followed

### 1. Data Upload and Understanding

- Imported the required Python libraries.
- Loaded the dataset using Pandas.
- Checked the first few records using `head()`.
- Examined dataset structure using `info()`.
- Used `describe()` to understand numerical columns.
- Checked dataset shape and column names.

**Why:** To understand the dataset structure, identify available features, and examine the data before cleaning.

### 2. Data Cleaning

- Checked missing values using `isnull().sum()`.
- Filled missing Memory and Storage values using their respective modes.
- Kept missing Rating values unchanged to avoid introducing artificial values.
- Checked and removed 118 duplicate records.
- Identified and removed one inconsistent record where Selling Price was higher than Original Price.
- Verified the data types and missing values after cleaning.

**Why:** To improve data quality and make the dataset suitable for further analysis.

### 3. Feature Engineering

- Created a new column called `Discount Price` by subtracting Selling Price from Original Price.
- Created `Discount Percent` to calculate the percentage discount on each product.
- Used these new columns to analyze discount patterns.

**Why:** To create additional features that provide useful information about product pricing and discounts.

### 4. Exploratory Data Analysis (EDA)

Performed exploratory data analysis using Matplotlib and Seaborn to understand different patterns in the dataset.

#### 1. Top 10 Brands by Number of Products

- Used a bar chart to display the top 10 mobile brands based on product listings.
- Compared the number of products available across different brands.

#### 2. Mobile Phones Color Distribution

- Used a pie chart to show the distribution of mobile phone colors.
- Displayed the top 10 colors and grouped the remaining colors into Others.

#### 3. Distribution of Selling Prices

- Used a histogram to understand the distribution of mobile phone selling prices.
- Examined how products are distributed across different price ranges.

#### 4. Average Selling Price vs Original Price

- Compared the average selling price and original price across the top 10 brands.
- Analyzed pricing differences between mobile brands.

#### 5. Discount Percentage by Brand

- Used a scatter plot to compare discount percentages across different brands.
- Examined variations in discounts among individual product listings.

#### 6. Average Customer Rating by Brand

- Used a line chart to compare average customer ratings across different brands.
- Identified differences in average ratings between brands.

#### 7. Top 10 Best Value-for-Money Mobile Phones

- Calculated a value score using customer ratings and selling prices.
- Identified the top 10 mobile phones based on their rating-to-price ratio.

#### 8. Top 10 Highest-Rated Mobile Phones

- Calculated average ratings for mobile phone models.
- Displayed the top 10 models based on their average customer ratings.

#### 9. Brand vs Storage vs Average Rating

- Used a heatmap to compare average customer ratings across different brands and storage capacities.
- Identified rating variations across brand and storage combinations.

## Key Insights

- Samsung has the highest number of product listings in the dataset, with 704 products.
- Apple and realme follow with 324 and 312 product listings, respectively.
- The average discount percentage across the cleaned dataset is approximately 6.17%.
- The median discount percentage is 0%, indicating that at least half of the listed products have no discount.
- The highest recorded discount percentage is approximately 70.61%.
- The average customer rating varies across different mobile brands.
- The analysis identifies mobile phones with relatively higher ratings compared to their selling prices.
- Average ratings also vary across different brand and storage combinations.

## Summary of Findings

This Mobile Sales Analysis project provides useful insights into mobile phone product listings, brand distribution, pricing patterns, discounts, customer ratings, and storage options.

Through data cleaning, feature engineering, exploratory data analysis, and visualization, we identified:

- Differences in product availability across mobile brands.
- Distribution of mobile phone colors.
- Selling price patterns across different products.
- Pricing differences between original and selling prices.
- Discount patterns across mobile brands.
- Average customer ratings across brands.
- Mobile phones offering better value based on ratings and selling prices.
- Top 10 highest-rated mobile phone models.
- Rating variations across brands and storage capacities.

Overall, this project demonstrates how Python, Pandas, Matplotlib, and Seaborn can be used to analyze product listing data and convert it into meaningful insights for comparing mobile phones.

## Limitations

- The dataset contains product listing information rather than actual sales transactions.
- Actual sales quantity, revenue, and customer purchase history are not available.
- Missing customer ratings were retained without filling them.
- The value-for-money score is based only on the ratio of customer rating to selling price.

## Project Files

- `mobile_sales_analysis.ipynb` – Jupyter Notebook containing data cleaning, feature engineering, analysis, visualizations, and insights.
- `Mobiles_sales.csv` – Original mobile phone dataset.

## Tools and Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

## How to Run This Project

1. Download the project files from this repository.
2. Install the required Python libraries.
3. Open the Jupyter Notebook.
4. Make sure the CSV file is in the same folder as the notebook.
5. Run the notebook cells sequentially to reproduce the analysis and visualizations.
