# Customer Shopping Behavior Analysis

## Project Overview

This project focuses on analyzing customer shopping behavior to identify purchasing patterns, customer preferences, product performance, and business opportunities.

The project follows an end-to-end data analytics workflow, starting with data loading and cleaning in Python, followed by Exploratory Data Analysis (EDA), SQL-based analysis, and interactive dashboard development using Power BI.

The goal is to transform raw customer shopping data into meaningful insights and actionable business recommendations.

## Dataset

**Dataset:** Customer Shopping Behavior

The dataset contains 3,900 customer records and 18 columns covering customer demographics, purchasing habits, product details, payment preferences, discounts, and customer feedback.

Key attributes include:
- Customer ID, Age, Gender and Location
- Item Purchased and Product Category
- Purchase Amount and Previous Purchases
- Review Rating and Subscription Status
- Shipping Type and Payment Method
- Discount Applied and Promo Code Used
- Season and Frequency of Purchases

## Tools and Technologies

| Tool | Purpose |
|---|---|
| Python | Data analysis and preprocessing |
| Pandas, NumPy | Data cleaning and manipulation |
| Matplotlib, Seaborn | Exploratory data visualization |
| PostgreSQL | Database management and SQL analysis |
| MySQL | SQL querying and analysis |
| SQL Server | SQL querying and analysis |
| Power BI | Interactive dashboard development |
| DAX | KPI calculations and measures |
| Gamma | Presentation creation |
| Jupyter Notebook | Python development environment |

## Project Workflow

### 1. Data Loading
- Imported the customer shopping dataset into Python using Pandas.
- Examined the dataset structure, dimensions, and data types.

### 2. Data Cleaning and Preprocessing
- Checked for missing and duplicate records.
- Identified and handled data inconsistencies.
- Standardized column names and data formats.
- Prepared the dataset for further analysis.

### 3. Exploratory Data Analysis (EDA)
- Analyzed customer demographics and purchasing patterns.
- Examined product categories and purchase preferences.
- Explored customer ratings and subscription behavior.
- Identified trends across seasons and purchasing frequencies.

### 4. SQL Analysis
- Loaded the processed dataset into a relational database.
- Used SQL queries to answer business-related questions.
- Applied aggregate functions, GROUP BY, HAVING, joins, subqueries, CTEs, and window functions.
- Analyzed customer spending, product performance, and purchasing behavior.

### 5. Power BI Dashboard
- Connected the analyzed dataset to Power BI.
- Created calculated measures using DAX.
- Designed interactive visualizations to track important business KPIs.
- Presented customer trends and product insights through dashboard visuals.

### 6. Reporting and Presentation
- Summarized the analysis and key findings in a business report.
- Created a project presentation using Gamma.
- Highlighted business insights and recommendations for decision-making.

## Dashboard

The Power BI dashboard provides an interactive view of customer shopping behavior.

Key analysis areas include:
- Customer purchase patterns
- Product category performance
- Sales and spending trends
- Customer demographics
- Subscription and discount behavior
- Customer ratings and preferences

**Dashboard File:** `customer_behavior_dashboard.pbix`

## Key Results and Business Insights

The analysis aims to help businesses:

- Understand customer purchasing preferences.
- Identify popular product categories.
- Evaluate the relationship between discounts and purchasing behavior.
- Understand subscription and customer loyalty patterns.
- Identify opportunities to improve customer engagement.
- Support data-driven marketing and business decisions.

## How to Run the Project

### Prerequisites
Install the following tools:
- Python
- Jupyter Notebook
- PostgreSQL / MySQL / SQL Server
- Power BI Desktop

### Steps

**1. Clone the repository**

```bash
git clone YOUR_REPOSITORY_URL
```

**2. Navigate to the project folder**

```bash
cd Customer-Shopping-Behavior-Analysis
```

**3. Install Python libraries**

```bash
pip install pandas numpy matplotlib seaborn sqlalchemy psycopg2-binary
```

**4. Open the Jupyter Notebook**

```bash
jupyter notebook
```

Open `Customer_Shopping_Behavior_Analysis.ipynb` and execute the notebook cells.

**5. Database Analysis**

- Set up your preferred SQL database.
- Import the cleaned dataset.
- Execute the SQL queries available in `customer_behavior_sql_queries.sql`.

Note: Configure the appropriate database connection and driver for your selected database engine.

**6. Open the Power BI Dashboard**

Open `customer_behavior_dashboard.pbix` in Power BI Desktop and configure the data source if required.

## Project Files

| File | Description |
|---|---|
| `customer_shopping_behavior.csv` | Customer shopping dataset |
| `Customer_Shopping_Behavior_Analysis.ipynb` | Python analysis notebook |
| `customer_behavior_sql_queries.sql` | SQL analysis queries |
| `customer_behavior_dashboard.pbix` | Power BI dashboard |
| `Business Problem Document.pdf` | Business problem definition |
| `Customer Shopping Behavior Analysis.pdf` | Analysis report |
| `Customer-Shopping-Behavior-Analysis.pptx` | Project presentation |
| `README.md` | Project documentation |

## Conclusion

This project demonstrates an end-to-end data analytics workflow, combining Python, SQL, and Power BI to analyze customer shopping behavior and derive meaningful business insights.

It showcases practical applications of data cleaning, exploratory analysis, database querying, data visualization, and business reporting.

