# Customer Shopping Behavior Analysis

## Project Overview
An end-to-end data analysis project exploring **3,900 customer transactions** across different product categories. The objective was to understand customer spending patterns, product preferences, customer segments, discount usage, and subscription behavior, then turn the findings into business recommendations.

## Project Gist
The project follows a complete analytics workflow:

**Python data preparation → PostgreSQL analysis → Power BI dashboard → Business recommendations**

## What I Did
- **Explored the dataset:** Reviewed its structure and summary statistics using Pandas.
- **Cleaned the data:** Handled 37 missing review ratings by imputing the median rating within each product category.
- **Prepared features:** Standardized column names to `snake_case`, created age groups and purchase-frequency features, and removed the redundant `promo_code_used` column after checking it against `discount_applied`.
- **Integrated the database:** Loaded the cleaned DataFrame from Python into PostgreSQL.
- **Answered business questions with SQL:** Analysed revenue by gender and age group, discount usage, product ratings, shipping types, subscription behaviour, repeat buyers, and customer segments.
- **Built a Power BI dashboard:** Presented key metrics and trends with interactive filters and visualisations.
- **Suggested business actions:** Recommended ways to improve subscriptions, customer loyalty, discount policies, product positioning, and targeted marketing.

## Tools & Technologies
- **Python** – Data preparation and exploratory data analysis
- **Pandas** – Data loading, exploration, cleaning, imputation, and feature engineering
- **PostgreSQL** – Data storage and SQL-based business analysis
- **SQL** – Aggregation, filtering, comparisons, ranking, and customer segmentation
- **Power BI** – Interactive dashboard and data visualisation

## Dataset at a Glance
- **Records:** 3,900
- **Columns:** 18
- **Missing values:** 37 in `review_rating`
- **Data includes:** Customer demographics, purchase details, product categories, discounts, shipping, reviews, and subscription status.

## Key Analysis Areas
1. Revenue comparison by gender and age group
2. High-spending customers who used discounts
3. Top-rated products and best-selling products by category
4. Average purchase amount by shipping type
5. Subscriber vs. non-subscriber spending and revenue
6. Products with the highest discount rates
7. New, returning, and loyal customer segmentation
8. Relationship between repeat purchases and subscriptions

## Dashboard
The Power BI dashboard provides an overview of customer behaviour, including customer count, average purchase amount, average review rating, subscription split, revenue by category, and sales/revenue by age group. It also includes filters for dimensions such as gender, category, subscription status, and shipping type.

## How to Load / Run the Project
1. Clone or download this repository.
   ```bash
   git clone <repository-url>
   cd <project-folder>
   ```
2. Install the Python dependencies used by the project.
   ```bash
   pip install pandas sqlalchemy psycopg2-binary
   ```
3. Place the dataset in the project folder and update the dataset path in the Python notebook/script.
4. Configure your PostgreSQL connection details securely in your local environment or project configuration. Do not commit passwords or credentials.
5. Run the Python data-cleaning and database-loading workflow.
6. Execute the SQL analysis queries in PostgreSQL.
7. Open the `.pbix` dashboard file in Power BI Desktop and refresh the data connection if required.

> **Note:** Update the repository, dataset, notebook/script, SQL-file, and Power BI-file names/paths above to match the actual files in your repository. The project report specifies the workflow and tools, but does not provide the exact repository file structure or filenames.

## Skills Demonstrated
- Exploratory Data Analysis (EDA)
- Data cleaning and missing-value treatment
- Feature engineering and data standardisation
- Python and Pandas
- PostgreSQL database integration
- SQL querying and business analysis
- Data visualisation and dashboard development
- Translating analytical findings into business recommendations

---
*An end-to-end project demonstrating how raw customer transaction data can be transformed into structured analysis, clear visual insights, and actionable business decisions.*
