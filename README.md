# NovaMart Retail Analysis

## Project Overview

NovaMart Retail Analysis is an exploratory data analysis project based on a synthetic retail dataset containing order transactions, customer information, and product details.

The objective is to assess data quality, investigate sales performance, understand customer and product behaviour, and identify patterns that may support business decision-making.

The project uses Python for data cleaning, exploratory data analysis, statistical analysis, and data visualization. Power BI was used to develop an interactive, four-page dashboard presenting sales performance, customer analysis, product performance, and operational insights. Git and GitHub were used for version control and project documentation.

## Dataset Description

The original dataset consists of three CSV files:

- **Orders:** 2,508 rows and 16 columns.
- **Customers:** 350 rows and 8 columns.
- **Products:** 60 rows and 6 columns.

The datasets are related through customer and product identifiers. `CustomerID` and `ProductID` identify records in the customer and product datasets and are used to link those records to the orders dataset.

## Tools and Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- SciPy
- Jupyter Notebook
- Power BI
- Git and GitHub

## Project Workflow

The project was completed through the following stages:

1. Data quality assessment
2. Data cleaning and preparation
3. Exploratory data analysis (EDA)
4. Statistical analysis
5. Data visualization using Python
6. Interactive dashboard development using Power BI
7. Documentation and reporting

---

## 1. Data Quality Assessment

The initial investigation examined the structure of the datasets and identified missing values, duplicate records, invalid values, and inconsistencies.

### Dataset Structure and Duplicates

The original orders dataset contained 2,508 records, including 8 exact duplicate rows. The customers and products datasets contained no duplicate records.

The eight duplicate order rows were removed during cleaning, leaving 2,500 order records.

### Missing Values

The initial assessment identified missing values in six columns:

- `orders.CustomerID`: 18 missing records.
- `orders.DiscountPct`: 15 missing records.
- `orders.ShippingDays`: 35 missing records.
- `orders.SalesChannel`: 22 missing records.
- `customers.City`: 8 missing records.
- `products.Subcategory`: 4 missing records.

### Invalid and Inconsistent Values

The investigation identified several issues requiring further examination:

- Six order records had a quantity of zero despite having positive sales amounts.
- Five order records had a negative unit price of -1.
- Nine records had a shipping duration of 45 days.
- The `SalesChannel` column contained inconsistent formatting, including values with leading or trailing spaces.
- Some records had missing customer identifiers and other incomplete fields.

These issues were investigated before deciding which values to retain, standardise, reconstruct, or flag.

### Sales Amount Validation

The recorded `SalesAmount` was compared against an independently calculated expected sales amount:

`Quantity × UnitPrice × (1 - DiscountPct)`

Eleven records initially had absolute differences greater than 10. Further investigation established that six involved zero quantities and five involved negative unit prices. The remaining records had differences within a few cents, consistent with rounding.

### Missing Discount Investigation

Fifteen records had missing discount percentages.

The implied discounts were calculated using the recorded sales amount, quantity, and unit price. The results indicated:

- 8 records with an implied discount of 0%.
- 1 record with an implied discount of 5%.
- 3 records with an implied discount of 10%.
- 3 records with an implied discount of 25%.

The inferred values matched the discount categories used in the dataset. They were reconstructed and retained with a separate traceability indicator.

### OrderID Consistency

An investigation identified 277 repeated OrderIDs among 2,202 distinct OrderID values.

Further examination showed that repeated identifiers could be associated with different customers and different dates. This suggested that `OrderID` was not a reliable globally unique transaction identifier in the supplied dataset.

The issue was documented rather than assuming that every repeated OrderID represented a duplicate transaction.

---

## 2. Data Cleaning and Preparation

Data cleaning was completed using separate working copies of the original datasets. The raw files were preserved.

### Orders

The orders dataset was cleaned and reduced from 2,508 to 2,500 records after removing eight exact duplicate rows.

The cleaning process included:

- Removing unnecessary spreadsheet helper columns.
- Converting `OrderDate` to a datetime format.
- Converting `ShippingDays` to a nullable integer type.
- Standardising `SalesChannel` formatting.
- Reconstructing 15 missing discount percentages.
- Adding a `DiscountPct_Inferred` indicator to identify reconstructed values.
- Retaining missing `CustomerID`, `ShippingDays`, and `SalesChannel` values where reliable reconstruction was not possible.

The final cleaned orders dataset contains **2,500 rows and 17 columns**.

### Customers

The customers dataset was checked for missing values, duplicate identifiers, inconsistent entries, and unusual age values.

The cleaning process included converting `SignupDate` to datetime format and retaining the eight missing city values because there was insufficient evidence to reconstruct them reliably.

The final cleaned customers dataset contains **350 rows and 8 columns**.

### Products

Four missing product subcategories were reconstructed using product names and the existing category/subcategory relationships.

A `Subcategory_Inferred` indicator was added to identify the reconstructed values.

The product dataset was also examined for duplicate identifiers, inconsistent category relationships, and unusual pricing values.

Gross profit and gross profit margin were derived for product-level analysis.

The final cleaned products dataset contains **60 rows and 9 columns**.

### Cleaned Data Files

The cleaned datasets were exported to:

- `data/clean/orders_clean.csv`
- `data/clean/customers_clean.csv`
- `data/clean/products_clean.csv`

All three cleaned files were reloaded and checked to confirm their expected dimensions.

---

## 3. Exploratory Data Analysis

Exploratory data analysis was conducted using the cleaned datasets to investigate sales performance, customer behaviour, product performance, shipping operations, and relationships between key business variables.

### 3.1 Sales Performance and Trends

The sales investigation examined annual revenue, order-line volume, average sales per order line, monthly trends, quarterly performance, and annual growth.

#### Key Findings

- 2025 recorded the highest annual sales, at approximately 112.12 million.
- Recorded order-line volume declined from 653 in 2022 to 599 in 2025.
- Average sales per order line increased every year, from approximately 162,281 in 2022 to 187,171 in 2025.
- Overall annual revenue increased by approximately 5.80% between 2022 and 2025.
- Annual revenue growth was positive in 2023, declined in 2024, and recovered in 2025.
- Monthly sales fluctuated across the four years, with no clear recurring seasonal pattern.
- Average quarterly revenue was relatively balanced, with Q1 recording the highest average and Q2 the lowest.

These findings indicate that revenue increased despite a decline in recorded order-line volume. The consistent increase in average sales per order line contributed to the overall revenue growth.

### 3.2 Customer Analysis

The customer investigation examined customer segments, gender, age, geographical distribution, signup patterns, and recorded sales contributions.

Key findings:

- Consumer customers represented 56% of the customer base, followed by Corporate customers at 26.3% and Small Business customers at 17.7%.
- The gender distribution was relatively balanced.
- Customer ages ranged from 18 to 75, with an average age of approximately 47.
- Rift Valley had the highest customer count, while Nyanza had the lowest.
- The top three regions by customer count were Rift Valley, Eastern, and Central.
- Customer age distributions were broadly similar across the three customer segments.
- November recorded the highest combined number of customer signups across the available years.

Consumer customers contributed the largest share of recorded sales, approximately 57.14%.

Average total recorded sales per customer were relatively similar across the three customer segments, although Consumer customers had the highest average.

Regional analysis also showed that the regions with the largest customer populations generally contributed the most sales. However, average sales per customer varied across regions.

### 3.3 Product Analysis

The product investigation examined category-level sales, quantities, revenue contributions, gross profit, gross profit margins, top-performing products, and returns.

Key findings:

- Home & Kitchen generated the highest category revenue, contributing approximately 23.72% of total sales.
- Electronics recorded the highest total gross profit.
- Furniture recorded the highest category-level gross profit margin, at approximately 42.67%.
- Sports recorded the highest quantity sold.
- Office Supplies generated the lowest category revenue.
- Eight products appeared in both the top ten products by revenue and the top ten by gross profit.

The analysis also examined returned order lines:

- 170 order lines were marked as returned, representing 6.8% of all order lines.
- Sports and Home & Kitchen recorded the highest category-level return rates.
- Electronics recorded the lowest category-level return rate.
- Marketplace recorded the highest return rate among sales channels.

The revenue associated with returned order lines was approximately 31.56 million. This represents sales associated with returned records, not necessarily the actual financial loss, since refund and recovery information is not available in the dataset.

The `Returned` indicator was also found to align completely with the `OrderStatus` value of `Returned`.

### 3.4 Shipping Performance

The shipping investigation examined shipping duration, shipping cost, outliers, and differences across sales channels, return status, and product categories.

#### Shipping Duration

- The average shipping duration was approximately 9.61 days.
- The median was 9 days.
- The middle 50% of shipping durations ranged from 5 to 14 days.
- Nine records had shipping durations of 45 days and were identified as IQR outliers.
- These nine records were retained pending further validation.

Average shipping duration was relatively stable across the four years, although 2025 recorded a slightly higher average.

Average shipping durations across sales channels were also very similar.

#### Shipping Cost

- The average shipping cost was approximately 940.49.
- The median was approximately 953.39.
- The standard deviation was approximately 494.22.
- No IQR outliers were identified in shipping costs.

Average shipping costs were relatively similar across sales channels, with Online recording the highest average and Marketplace the lowest.

The correlation between shipping duration and shipping cost was approximately 0.0055, indicating a negligible linear relationship.

#### Shipping and Returns

Returned order lines had a slightly higher average shipping duration than non-returned lines:

- Returned: approximately 9.96 days.
- Non-returned: approximately 9.58 days.

The difference was small and does not establish that shipping duration causes returns.

#### Shipping by Product Category

Furniture recorded the longest average shipping duration, at approximately 10.13 days, while Electronics recorded the shortest, at approximately 9.04 days.

Furniture also recorded the highest average shipping cost, while Electronics recorded the lowest.

A Kruskal-Wallis test was conducted to compare shipping-cost distributions across the five product categories. The test returned a statistic of approximately 2.9271 and a p-value of 0.5701.

At a 5% significance level, there was insufficient statistical evidence of differences in shipping-cost distributions across product categories.





## 4. Python Data Visualization

Following the exploratory data analysis and statistical investigations, 25 visualizations were created using Matplotlib and Seaborn.

The visualizations were used to communicate patterns and findings across several areas:

- **Sales Performance:** Annual and monthly sales trends, quarterly performance, and revenue growth.
- **Customer Analysis:** Customer distribution, segmentation, geographical patterns, and sales contributions.
- **Product Performance:** Category-level revenue, quantities sold, gross profit, and gross profit margins.
- **Returns Analysis:** Return rates across product categories, sales channels, and discount levels.
- **Shipping Operations:** Shipping duration, shipping costs, and comparisons across different categories.
- **Discount Analysis:** Relationships between discount levels, sales, and gross profitability.

The visualizations complemented the statistical analysis by making patterns, differences, and relationships easier to interpret.

## 5. Power BI Dashboard

An interactive, four-page Power BI dashboard was developed to present the key findings from the NovaMart retail analysis.

The dashboard contains the following pages:

1. **Sales Overview:** Presents total sales, gross profit, order-line volume, return rate, annual sales trends, and sales performance by product category and channel.
2. **Customer Analysis:** Examines customer distribution by segment and region, sales contributions, and average sales per customer.
3. **Product Performance:** Compares product categories using sales, gross profit, gross profit margin, and return rates.
4. **Operations:** Presents average shipping duration, shipping costs, order status distribution, and return rates across sales channels.

The dashboard provides an interactive way to explore sales performance, customer characteristics, product profitability, and operational patterns.

## Power BI Dashboard Screenshots

### 1. Sales Overview
![Sales Overview](screenshots/salesOverview.png)

### 2. Customer Analysis
![Customer Analysis](screenshots/customerAnalysis.png)

### 3. Product Performance
![Product Performance](screenshots/productPerformance.png)

### 4. Operations
![Operations](screenshots/operations.png)

## 6. Business Recommendations and Data Considerations
1. Before increasing discounts, NovaMart should evaluate product demand, unit costs and expected profitability. Products with strong demand may not require substantial discounts, while products with lower demand could be considered for targeted promotions. Management should also assess how each discount level affects gross profit and gross margin to avoid reducing profitability unnecessarily.

2. NovaMart should evaluate product categories using both revenue and gross profit. High revenue does not necessarily translate into high profitability because product costs and shipping expenses affect the amount retained as gross profit. Management should therefore consider both measures when making inventory, pricing and product investment decisions.

3. The analysis identified a declining trend in gross profit and gross margin as discount levels increased. However, this relationship does not establish causation. Differences in product costs, quantities sold, product categories and product mix may also influence profitability. Therefore, the results should be interpreted as associations rather than evidence that higher discounts directly cause lower gross margins.

4. The average shipping duration of 9.61 days should be interpreted with caution because 35 order records (1.4% of the dataset) had missing ShippingDays values. These records were excluded from the calculation. If their shipping durations differ systematically from the observed records, the calculated average may not accurately represent the overall shipping performance.

5. The dataset contains reused OrderID values across different customers and dates. This limits the reliability of order frequency calculations because OrderID cannot be treated as a globally unique identifier. Consequently, the actual number of orders may be difficult to establish accurately. NovaMart should review its order identification system and consider introducing unique identifiers for every transaction.

## 7. Project Structure

```text

novamart-retail-analysis/
│
├── data/
│   ├── raw/
│   │   ├── orders.csv
│   │   ├── customers.csv
│   │   └── products.csv
│   │
│   └── clean/
│       ├── orders_clean.csv
│       ├── customers_clean.csv
│       └── products_clean.csv
│
├── notebook/
│   ├── novaretail.ipynb
│   ├── 02_data_quality_findings.ipynb
│   ├── 03_data_cleaning.ipynb
│   └── 04_exploratory_data_analysis.ipynb
│
├── README.md
└── .gitignore
```
```
