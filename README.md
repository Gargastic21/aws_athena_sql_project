# AWS Athena Reporting & Analytics Project

## Project Overview

This project demonstrates how to integrate AWS Athena and SQL-based querying solutions to support business reporting and analytical workloads.

The solution uses:

- Amazon S3 as a Data Lake
- AWS Glue Crawlers for metadata discovery
- AWS Glue Data Catalog for table management
- Amazon Athena for serverless SQL analytics

This architecture is commonly used in production environments for ad-hoc analytics, reporting, and business intelligence workloads.

---

# Architecture

```text
                    +------------------+
                    |   Source CSVs    |
                    +------------------+
                             |
                             v
                    +------------------+
                    |    Amazon S3     |
                    |    Data Lake     |
                    +------------------+
                             |
                             v
                    +------------------+
                    | AWS Glue Crawler |
                    +------------------+
                             |
                             v
                    +------------------+
                    | Glue Data Catalog|
                    +------------------+
                             |
                             v
                    +------------------+
                    | Amazon Athena    |
                    +------------------+
                             |
                             v
                    +------------------+
                    | Business Reports |
                    +------------------+
```

---

# Technologies Used

- Amazon S3
- AWS Glue
- AWS Athena
- SQL
- IAM
- Parquet
- CloudWatch

---

# Business Use Case

An e-commerce company wants to:

- Analyze sales trends
- Generate revenue reports
- Identify top-selling products
- Analyze customer spending patterns
- Reduce infrastructure costs
- Query data without managing databases

Athena enables direct SQL querying on data stored in S3.

---

# Project Structure

```text
athena-reporting-project/

│
├── data/
│   ├── customers.csv
│   ├── products.csv
│   └── sales.csv
│
├── sql/
│   ├── total_revenue.sql
│   ├── top_products.sql
│   ├── customer_spending.sql
│   ├── category_revenue.sql
│   └── monthly_revenue.sql
│
└── README.md
```

---

# Prerequisites

- AWS Account
- IAM User with sufficient permissions
- Amazon S3 Bucket
- AWS Glue
- Amazon Athena

---

# IAM Permissions

For learning purposes, attach the following managed policies:

```text
AmazonAthenaFullAccess
AmazonS3FullAccess
AWSGlueConsoleFullAccess
CloudWatchLogsFullAccess
```

---

# Create S3 Buckets

Create the following buckets:

```text
company-retail-raw
company-retail-processed
company-athena-results
```

---

# Create Sample Data

## customers.csv

```csv
customer_id,customer_name,city,state
101,Amit Sharma,Delhi,Delhi
102,Priya Verma,Mumbai,Maharashtra
103,Rahul Singh,Bangalore,Karnataka
104,Neha Kapoor,Pune,Maharashtra
105,Karan Mehta,Chandigarh,Punjab
```

## products.csv

```csv
product_id,product_name,category,price
P101,iPhone 15,Mobile,80000
P102,Samsung TV,Electronics,55000
P103,Nike Shoes,Fashion,7000
P104,HP Laptop,Computers,65000
P105,Boat Earbuds,Accessories,2500
```

## sales.csv

```csv
order_id,customer_id,product_id,quantity,order_date
5001,101,P101,1,2025-01-10
5002,102,P103,2,2025-01-11
5003,103,P104,1,2025-01-12
5004,104,P102,1,2025-02-01
5005,105,P105,3,2025-02-03
5006,101,P103,1,2025-02-05
5007,103,P101,1,2025-03-01
5008,104,P104,1,2025-03-04
```

---

# Upload Data to S3

Create the following folder structure:

```text
company-retail-raw/
│
├── customers/
│   └── customers.csv
│
├── products/
│   └── products.csv
│
└── sales/
    └── sales.csv
```

Upload the files to their respective folders.

---

# Create Glue Database

Navigate to AWS Glue.

Create database:

```text
retail_reporting_db
```

---

# Create Glue Crawlers

Create three crawlers.

## Customers Crawler

S3 Path:

```text
s3://company-retail-raw/customers/
```

## Products Crawler

S3 Path:

```text
s3://company-retail-raw/products/
```

## Sales Crawler

S3 Path:

```text
s3://company-retail-raw/sales/
```

Target Database:

```text
retail_reporting_db
```

Run all crawlers.

---

# Verify Tables

Expected tables:

```text
customers
products
sales
```

Navigate to:

```text
AWS Glue → Databases → retail_reporting_db
```

---

# Configure Athena

Open Athena.

Configure query result location:

```text
s3://company-athena-results/
```

---

# Basic Validation Queries

## Customers

```sql
SELECT * FROM customers;
```

## Products

```sql
SELECT * FROM products;
```

## Sales

```sql
SELECT * FROM sales;
```

---

# Business Reporting Queries

## Total Revenue

```sql
SELECT
SUM(s.quantity * p.price) AS total_revenue
FROM sales s
JOIN products p
ON s.product_id = p.product_id;
```

---

## Top Selling Products

```sql
SELECT
p.product_name,
SUM(s.quantity) total_quantity
FROM sales s
JOIN products p
ON s.product_id = p.product_id
GROUP BY p.product_name
ORDER BY total_quantity DESC;
```

---

## Monthly Revenue

```sql
SELECT
date_format(
date_parse(order_date,'%Y-%m-%d'),
'%Y-%m'
) month,
SUM(s.quantity * p.price) revenue
FROM sales s
JOIN products p
ON s.product_id = p.product_id
GROUP BY 1
ORDER BY 1;
```

---

## Customer Spending Analysis

```sql
SELECT
c.customer_name,
SUM(s.quantity * p.price) total_spent
FROM sales s
JOIN customers c
ON s.customer_id = c.customer_id
JOIN products p
ON s.product_id = p.product_id
GROUP BY c.customer_name
ORDER BY total_spent DESC;
```

---

## Category Revenue

```sql
SELECT
p.category,
SUM(s.quantity * p.price) revenue
FROM sales s
JOIN products p
ON s.product_id = p.product_id
GROUP BY p.category
ORDER BY revenue DESC;
```

---

# Athena Optimization Using Parquet

Create optimized Parquet table.

```sql
CREATE TABLE sales_parquet
WITH (
    format = 'PARQUET',
    external_location = 's3://company-retail-processed/sales_parquet/',
    partitioned_by = ARRAY['year','month']
)
AS
SELECT
order_id,
customer_id,
product_id,
quantity,
order_date,
year(date_parse(order_date,'%Y-%m-%d')) year,
month(date_parse(order_date,'%Y-%m-%d')) month
FROM sales;
```

---

# Query Partitioned Data

```sql
SELECT *
FROM sales_parquet
WHERE year = 2025
AND month = 2;
```

Benefits:

- Reduced data scanned
- Faster query execution
- Lower Athena costs

---

# Advanced SQL Analytics

## Rank Customers by Spending

```sql
SELECT
customer_name,
total_spent,
RANK() OVER(ORDER BY total_spent DESC) spending_rank
FROM (
    SELECT
    c.customer_name,
    SUM(s.quantity * p.price) total_spent
    FROM sales s
    JOIN customers c
    ON s.customer_id = c.customer_id
    JOIN products p
    ON s.product_id = p.product_id
    GROUP BY c.customer_name
);
```

---

## Running Revenue

```sql
SELECT
month,
revenue,
SUM(revenue) OVER(ORDER BY month) running_total
FROM (
    SELECT
    date_format(
    date_parse(order_date,'%Y-%m-%d'),
    '%Y-%m'
    ) month,
    SUM(s.quantity * p.price) revenue
    FROM sales s
    JOIN products p
    ON s.product_id = p.product_id
    GROUP BY 1
);
```

---

# Create Reporting View

```sql
CREATE OR REPLACE VIEW vw_sales_report AS
SELECT
s.order_id,
c.customer_name,
p.product_name,
p.category,
s.quantity,
p.price,
(s.quantity * p.price) total_amount,
s.order_date
FROM sales s
JOIN customers c
ON s.customer_id = c.customer_id
JOIN products p
ON s.product_id = p.product_id;
```

Query:

```sql
SELECT *
FROM vw_sales_report;
```

---

# Simulating Incremental Loads

Add new records to sales.csv.

Upload updated file to:

```text
s3://company-retail-raw/sales/
```

Re-run crawler.

Athena automatically recognizes new data.

---

# Production Enhancements

## Storage Optimization

- Parquet
- Snappy Compression

## Partition Strategy

```text
year/month/day
```

## Security

- IAM Roles
- Bucket Policies
- Encryption
- Athena Workgroups

## Monitoring

- CloudWatch Logs
- Athena Query Metrics
- Glue Crawler Logs

---

# Resume Points

- Integrated AWS Athena and SQL-based querying solutions to support reporting and analytical workloads.
- Built a serverless analytics platform using Amazon S3, AWS Glue, and Athena.
- Developed SQL-based business reports for revenue, customer spending, and product analytics.
- Optimized Athena performance using partitioned Parquet datasets.
- Automated metadata discovery using AWS Glue Crawlers.
- Reduced query costs through partition pruning and efficient storage formats.

---

# Key Learnings

- Data Lake Architecture
- Athena Query Engine
- AWS Glue Catalog
- SQL Analytics
- Data Partitioning
- Parquet Optimization
- Serverless Reporting Solutions
- Cloud-Based Business Intelligence
