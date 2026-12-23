# Olist E-Commerce | Customer Retention and Business Performance Analysis

**Adhithya M**  
Python · MySQL · Power BI | September 2016 - October 2018

This project analyses historical Brazilian e-commerce transactions from Olist. It combines SQL-based customer retention analysis with a five-page Power BI dashboard, following an end-to-end workflow from data preparation and database loading to business analysis and reporting.

| Total orders | Unique customers | Recorded item value | Repeat purchase rate |
| ---: | ---: | ---: | ---: |
| 99,441 | 96,096 | R$13,591,643.70 | 3.12% |

## 1. Business problem

Only 3.12% of customers placed more than one recorded order during the dataset period. The project investigates the purchasing and service patterns associated with this result and provides an interactive view of overall e-commerce performance to help identify priorities for further investigation.

The two components address different but related business objectives.

### SQL analysis — customer retention diagnosis

Only 3.12% of Olist customers placed more than one order during the period covered by the dataset. I used SQL to examine customer purchasing patterns, the relationship between delivery performance and customer satisfaction, and the customer groups that may benefit from retention initiatives.

### Power BI dashboard — business performance monitoring

I built an interactive dashboard to give stakeholders a single view of e-commerce performance across sales, customer retention, purchasing behaviour, delivery experience, customer segments, products and sellers. The aim is to monitor performance across time and locations, identify areas that may need attention and help stakeholders prioritise further investigation.

## 2. Project deliverables

| Deliverable | Description |
| --- | --- |
| [SQL Analysis Summary](reports/SQL_Analysis_Summary.pdf) | Customer retention findings, recommendations and limitations |
| [Dashboard Summary](reports/Dashboard_Summary.pdf) | Business performance results across five report pages |
| [Data cleaning notebook](notebooks/01data_cleaning.ipynb) | Data quality investigation, transformation and MySQL loading |
| [SQL analysis](sql/01_olist_queries.sql) | 20 documented business queries |
| [Power BI report](dashboard/olist_dashboard.pbix) | Interactive report and data model |
| [Dashboard screenshots](#6-dashboard-preview) | Visual overview of the five report pages |

## 3. Dataset

This project uses the [Brazilian E-Commerce Public Dataset by Olist](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce), downloaded from Kaggle. It contains real, anonymised orders from 2016 to 2018; see the source page for its licensing terms.

Eight of the nine source files were used; geolocation was excluded because the analysis uses state-level rather than address-level geography:

| Table | Rows (raw) | What it holds |
|---|---|---|
| orders | 99,441 | Order status and dates |
| customers | 99,441 | Customer IDs, city and state |
| items | 112,650 | Products, sellers, price and freight in each order |
| payments | 103,886 | Payment type and value |
| reviews | 99,224 | Review scores and comments |
| products | 32,951 | Product category and size |
| sellers | 3,095 | Seller city and state |
| categories | 71 | Category names in English |

## 4. Methodology

I used Python and Jupyter Notebook for data preparation, MySQL for relational analysis and Power BI Desktop for modelling, measures and visual reporting.

```text
Source CSV files
      |
      v
Python: data quality checks, cleaning and validation
      |
      v
Cleaned CSV files and MySQL database
      |
      +-- SQL: diagnostic business analysis
      |
      +-- Power BI: data model, DAX and interactive reporting
```

### 4.1 Data preparation

Notebook: [01data_cleaning.ipynb](notebooks/01data_cleaning.ipynb)

I investigated data quality issues before making changes, preserved the original source files and validated the cleaned tables.

| Area | Cleaning decision |
|---|---|
| Dates | Converted text date and time columns to datetime. |
| Missing delivery dates | Flagged 8 orders marked delivered but missing customer delivery dates; did not impute dates or remove the orders. |
| Reviews | Kept the latest review per order, removing 551 extra review rows; 98,673 rows remain. Missing optional review comments were retained. |
| Products | Assigned the label `unknown` to 610 products without a category; kept records with missing dimensions. |
| Categories | Added two missing English translations and an unknown mapping; 74 category rows remain. |
| Postal codes | Restored leading zeros and stored prefixes as five-character text. |
| Price and freight | Flagged IQR outliers instead of deleting potentially valid transaction values. |
| Zero values | Flagged zero-freight and zero-payment rows without replacing observed values. |

The eight cleaned tables were loaded separately into the MySQL database `olist`. The notebook validates their row counts and prompts for a MySQL password at runtime rather than storing it in source code.

### 4.2 SQL business analysis

I wrote 20 queries, each starting with a business question and including a recorded finding. The queries use joins, common table expressions (CTEs), aggregation, `CASE` expressions, date functions, cohort analysis and window functions (`NTILE`, `RANK` and `ROW_NUMBER`).

<details>
<summary>View the 20 business questions</summary>

| No. | Business question |
|---|---|
| 1 | How many orders and customers does the business have, how much revenue and freight, and what is the average order value? |
| 2 | How do the number of orders and the revenue change month by month? |
| 3 | What share of orders is in each status? |
| 4 | Which payment types do customers use? |
| 5 | What is the average delivery time and the late delivery rate? |
| 6 | Do late orders get lower review scores? |
| 7 | How does the review score change with the delivery delay? |
| 8 | Which states have the highest late delivery rate? |
| 9 | Which sellers have the most late orders? |
| 10 | Where are customers located? |
| 11 | What is the repeat purchase rate? |
| 12 | How many orders does each customer place? |
| 13 | How does the repeat purchase rate change by the month of a customer's first order? |
| 14 | What are the recency, frequency and monetary values of each customer? |
| 15 | What RFM score does each customer get? |
| 16 | How big and how valuable is each customer segment? |
| 17 | Which product categories bring the most revenue? |
| 18 | Which product categories have the lowest review scores? |
| 19 | Who are the top sellers by revenue? |
| 20 | Do customers whose first order was delivered late come back less often? |

</details>

### 4.3 Power BI data model

The report connects the eight cleaned tables using their appropriate keys:

- `orders` connects to `items`, `payments` and `reviews` on `order_id`.
- `customers` connects to `orders` on `customer_id`. Customer-level measures use `customer_unique_id`.
- `products` and `sellers` connect to `items`; `categories` connects to `products`.
- A calendar table connects to the order purchase date. A historical RFM segment table connects to customers by their unique customer identifier.

DAX measures cover recorded item value, orders, customers, average order value, repeat purchasing, delivery performance, review scores, customer segments and seller revenue share. Year and state selectors support interactive comparisons.

## 5. Key findings

### Sales and market performance

- The dataset contains 99,441 orders, 96,096 unique customers and R$13.59 million in recorded item value, excluding freight. Average order value is R$137.75.
- November 2017 had the highest order volume: 7,451 orders with items in SQL and 7,544 total orders in the dashboard.
- Health and beauty, watches and gifts, and bed, bath and table led recorded item value. Credit cards accounted for 78.34% of payment value.

### Customer retention

- 2,997 customers (3.12%) placed more than one recorded order. The remaining 96.88% placed only one; 252 customers placed three or more orders.
- Query 20 compares customers according to the delivery status of their earliest recorded delivered order and whether they placed multiple delivered orders. The recorded finding suggests lower repeat purchasing in the late-delivery group. The analysis does not establish why customers return or fail to return.
- Later first-purchase cohorts had less time to make another purchase, so lower observed repeat rates do not establish a decline in retention.

### Delivery performance and customer satisfaction

- There were 96,470 delivered orders with a recorded delivery date. Average delivery time was 12.50 days.
- The SQL calendar-date definition identifies 6,534 late deliveries (6.77%). Late orders had an average review score of 2.27 out of 5, compared with 4.29 for on-time orders.
- The Power BI timestamp-based definition identifies 7,826 late deliveries (8.11%), with average review scores of 2.57 for late orders and 4.29 for on-time orders.
- AL, MA and SE had the highest calendar-date late rates; RJ had 1,495 late orders. Review scores were substantially lower for longer delivery delays.

### RFM customer segments

Champions and At Risk High Spenders account for approximately 31% of RFM-segmented customers and 60% of item value from eligible delivered orders. The SQL analysis reports 28.88% of this value for At Risk High Spenders; the independently implemented Power BI segmentation reports 28.80%.

The dashboard contains the following historical segments:

| Segment | Customers | Share of eligible delivered item value | Average spend | Average recency |
| --- | ---: | ---: | ---: | ---: |
| Champions | 15,399 | 31.54% | R$270.77 | 140 days |
| At Risk High Spenders | 13,770 | 28.80% | R$276.52 | 443 days |
| Others | 18,060 | 17.84% | R$130.59 | 268 days |
| Lost Customers | 22,581 | 9.52% | R$55.75 | 444 days |
| Recent Customers | 21,670 | 9.09% | R$55.48 | 138 days |
| Loyal Customers | 1,870 | 3.20% | R$226.36 | 334 days |

### Products and sellers

- Office furniture had the lowest average review score (3.64 out of 5) among categories with more than 100 reviewed orders.
- The ten largest sellers accounted for 13.15% of recorded item value.
- Sellers `54965bbe` and `a49928bc` appeared in both the high late-delivery-rate and low review-score lists (minimum 50 eligible orders for each respective measure). These are order-level signals and do not establish individual seller responsibility.

## 6. Dashboard preview

### Executive Overview

Tracks overall sales, orders, unique customers, leading categories, states and payment activity.

![Executive Overview](screenshots/executive_overview.png)

### Customer Retention

Explores repeat purchasing, purchase frequency, geography and customer cohorts.

![Customer Retention](screenshots/customer_retention.png)

### Delivery & Reviews

Examines delivery delays, state and seller performance, and the relationship between delay and review scores.

![Delivery & Reviews](screenshots/delivery_and_reviews.png)

### RFM Segments

Compares historical customer groups by recency, frequency and monetary value.

![RFM Segments](screenshots/rfm_segments.png)

### Products & Sellers

Identifies product and seller performance patterns and areas for further investigation.

![Products & Sellers](screenshots/products_and_sellers.png)

## 7. Recommendations

The following actions are proposed based on the analysis. None has been tested in this project.

| Priority | Proposed action | How to assess it |
| --- | --- | --- |
| Retention | Test a targeted win-back offer for At Risk High Spenders. | Compare repeat purchase rates with a group that does not receive the offer. |
| Customer value | Test a next-purchase incentive for Champions. | Measure repeat purchase rates. |
| Delivery | Investigate high late rates in AL, MA and SE and the high volume of late orders in RJ; use the dashboard to monitor other hotspots. | Track late delivery rates, counts and review scores. |
| Products and sellers | Investigate low-scoring categories and sellers appearing on both service-issue lists. | Review complaint patterns where available and monitor order reviews and delivery performance. |

## 8. Metric definitions and limitations

All monetary amounts are in Brazilian reais (R$). Recorded item value is labelled revenue in the SQL queries and dashboard, but sums item prices across recorded order statuses, excluding freight; it is not net realised revenue.

| Metric | Definition |
| --- | --- |
| Unique customers | Distinct `customer_unique_id`, not the order-specific `customer_id`. |
| Repeat purchase rate | Customers placing more than one recorded order divided by unique customers within the relevant population. |
| Average order value | Recorded item value divided by 98,666 orders with item records. |
| SQL late delivery rate | Actual delivery calendar date after promised date: 6,534 / 96,470 = 6.77%. |
| Power BI late delivery rate | Actual delivery timestamp after promised timestamp: 7,826 / 96,470 = 8.11%. |
| Delay-bucket chart | Uses calendar dates, so delivery on the promised date counts as on time. |
| Review score | Uses the latest review per order after cleaning; the eligible reviewed population varies by measure. |
| RFM segments | Based on eligible delivered orders with item records and historical scoring. The dashboard includes 93,350 segmented customers and uses a fixed reference date of 17 October 2018. |

The SQL and Power BI late-delivery definitions differ: same-day arrivals after the promised timestamp can be classified as late in Power BI. The RFM implementations also produce small differences. These results should not be treated as interchangeable measurements.

- The data is historical and does not describe present-day Olist performance.
- Repeat purchasing is measured within the available observation period, not within a consistent follow-up window for every customer.
- RFM segment names describe custom historical profiles; they are not predictions of churn or proof of loyalty. Dashboard filtering does not reclassify the profiles.
- Missing item, review or delivery records mean that eligible populations vary by metric.
- These are descriptive associations. The analysis does not prove what causes low repeat purchasing, product issues or delivery delays.

## 9. Repository structure

```text
olist-ecommerce-analysis/
├── notebooks/
│   └── 01data_cleaning.ipynb
├── sql/
│   └── 01_olist_queries.sql
├── dashboard/
│   └── olist_dashboard.pbix
├── reports/
│   ├── SQL_Analysis_Summary.pdf
│   └── Dashboard_Summary.pdf
├── screenshots/
│   ├── executive_overview.png
│   ├── customer_retention.png
│   ├── delivery_and_reviews.png
│   ├── rfm_segments.png
│   └── products_and_sellers.png
└── README.md
```

## 10. Reproducing the project

1. Download the [Brazilian E-Commerce Public Dataset by Olist](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce). Place the eight CSV files in `data/raw/` and create the `data/cleaned/` directory at the repository root.
2. Install the Python dependencies in your local environment:

   ```bash
   pip install pandas numpy matplotlib seaborn sqlalchemy pymysql scipy
   ```

3. Start MySQL. Open the notebook from `notebooks/`, configure your own MySQL username, host and port, and enter your password when prompted. Running the notebook creates the `olist` database if needed and replaces the eight named tables. Do not run it against tables you need to preserve.
4. Open the SQL file in MySQL Workbench and execute the queries after the cleaned tables have been loaded.
5. Open the Power BI file in Power BI Desktop. To refresh using your local database, update its data source connection and credentials.

## Attribution

Data source: [Olist — Brazilian E-Commerce Public Dataset](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce). This is an independent portfolio project using historical data. The source dataset is subject to its original licensing terms.

**Author:** Adhithya M
