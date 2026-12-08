# E-Commerce Funnel Analysis – View to Purchase

## Project Overview

This project analyzes customer behavior on an e-commerce platform,
focusing on conversion rates, customer purchasing patterns,
and potential business improvement opportunities.

## Dataset

- Period: January – February 2020
- Total records: 8,421,434
- Columns: 9
- Unique users: 737,093
- Unique products: 50,924
- Unique sessions: 1,891,452

**Dataset Source:** [Kaggle – E-Commerce Events History in Cosmetics Shop](https://www.kaggle.com/datasets/mkechinov/ecommerce-events-history-in-cosmetics-shop)

## Tools & Technologies

- Python
- Pandas
- Matplotlib
- Jupyter Notebook

## Analysis Process

- Data preparation and exploratory data analysis
- Missing value and duplicate detection
- Event distribution analysis
- Customer funnel construction
- Conversion rate analysis
- Category performance analysis
- Monthly performance comparison
- Brand performance analysis
- Price outlier detection using IQR
- Time-to-purchase analysis
- High-view, low-purchase product identification

## Key Findings

- Overall view-to-purchase ratio was 6.90%.
- View-to-cart ratio was 22.60%.
- Cart-to-purchase ratio was 30.53%.
- Overall conversion decreased from 7.09% in January
  to 6.79% in February.
- apparel.glove recorded the highest conversion rate
  among the analyzed categories.
- Approximately 6.91% of purchase price records
  were identified as outliers.

## Visualizations

### E-Commerce User Funnel

![E-Commerce User Funnel](images/user_funnel.png.png)

### View-to-Purchase Rate by Category

![Category Conversion](images/category_conversion.png.png)

### Monthly Funnel Conversion Comparison

![Monthly Conversion Comparison](images/monthly_conversion.png.png)

### Top 10 Brands by Purchase Count

![Top 10 Brands](images/top10_brands.png.png)

## Business Recommendations

- Investigate potential issues in the purchasing process.
- Prioritize high-view, low-conversion products and categories.
- Evaluate purchasing patterns across brands.
- Investigate negative price records.
- Test customer engagement strategies based on
  time-to-purchase patterns.

## Analysis Limitations

- 98.2% of category_code values were missing.
- Category analysis covered only 1.8% of the dataset.
- Funnel ratios were calculated using independent unique
  user counts rather than sequential user journeys.
- Potential causes of low conversion require further investigation.

## Project Files

- [Jupyter Notebook](ecommerce_funnel_analysis.ipynb)
- [Methodology and Business Insights](note.md)
- [Visualizations](images/)

## Conclusion

This project demonstrates how e-commerce event data can be
used to evaluate customer behavior, measure conversion
performance, identify business opportunities, and support
data-driven decision-making.
