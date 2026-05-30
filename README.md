AWS Athena + AWS Glue + S3 Analytics Project
Project Objective

Build a serverless analytics solution using AWS S3, AWS Glue, and AWS Athena to support business reporting and analytical workloads.

This project demonstrates how organizations query large datasets stored in S3 using SQL without loading data into traditional databases.

Architecture
                Source CSV Files
                        |
                        v
                +---------------+
                |    AWS S3     |
                |  Raw Storage  |
                +---------------+
                        |
                        v
                +---------------+
                | AWS Glue      |
                | Crawler       |
                +---------------+
                        |
                        v
                +---------------+
                | Glue Catalog  |
                +---------------+
                        |
                        v
                +---------------+
                | AWS Athena    |
                | SQL Queries   |
                +---------------+
                        |
                        v
                Business Reports
Services Used
Amazon S3
AWS Glue
AWS Athena
IAM
CloudWatch (Optional)
Prerequisites

AWS Account with permissions for:

S3
Glue
Athena
IAM
Step 1: Create S3 Buckets

Create the following buckets:

company-retail-raw
company-retail-processed
company-athena-results

Purpose:

Bucket	Purpose
company-retail-raw	Raw source data
company-retail-processed	Parquet output
company-athena-results	Athena query results
Step 2: Create Sample Data
customers.csv
customer_id,customer_name,city,state
101,Amit Sharma,Delhi,Delhi
102,Priya Verma,Mumbai,Maharashtra
103,Rahul Singh,Bangalore,Karnataka
104,Neha Kapoor,Pune,Maharashtra
105,Karan Mehta,Chandigarh,Punjab
products.csv
product_id,product_name,category,price
P101,iPhone 15,Mobile,80000
P102,Samsung TV,Electronics,55000
P103,Nike Shoes,Fashion,7000
P104,HP Laptop,Computers,65000
P105,Boat Earbuds,Accessories,2500
sales.csv
order_id,customer_id,product_id,quantity,order_date
5001,101,P101,1,2025-01-10
5002,102,P103,2,2025-01-11
5003,103,P104,1,2025-01-12
5004,104,P102,1,2025-02-01
5005,105,P105,3,2025-02-03
5006,101,P103,1,2025-02-05
5007,103,P101,1,2025-03-01
5008,104,P104,1,2025-03-04
Step 3: Create Folder Structure in S3

Inside bucket:

company-retail-raw

Create folders:

customers/
products/
sales/

Upload files as:

s3://company-retail-raw/customers/customers.csv

s3://company-retail-raw/products/products.csv

s3://company-retail-raw/sales/sales.csv

Important:

❌ Do NOT upload files directly to bucket root.

Wrong:

s3://company-retail-raw/customers.csv

Correct:

s3://company-retail-raw/customers/customers.csv
Step 4: Create IAM Role for Glue

Create role:

GlueCrawlerRole

Attach managed policy:

AWSGlueServiceRole

Add inline S3 policy:

{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "S3Access",
      "Effect": "Allow",
      "Action": [
        "s3:GetObject",
        "s3:PutObject",
        "s3:ListBucket"
      ],
      "Resource": [
        "arn:aws:s3:::company-retail-raw",
        "arn:aws:s3:::company-retail-raw/*",
        "arn:aws:s3:::company-retail-processed",
        "arn:aws:s3:::company-retail-processed/*",
        "arn:aws:s3:::company-athena-results",
        "arn:aws:s3:::company-athena-results/*"
      ]
    }
  ]
}
Step 5: Create Glue Database

Navigate to:

AWS Glue → Databases

Create database:

retail_reporting_db
Step 6: Create Glue Crawlers

Create 3 crawlers.

Customers Crawler

Name:

customers_crawler

S3 Path:

s3://company-retail-raw/customers/

Database:

retail_reporting_db

Role:

GlueCrawlerRole

Run crawler.

Products Crawler

Name:

products_crawler

Path:

s3://company-retail-raw/products/

Run crawler.

Sales Crawler

Name:

sales_crawler

Path:

s3://company-retail-raw/sales/

Run crawler.

Step 7: Verify Tables

Navigate to:

Glue → Tables

Expected tables:

customers
products
sales

Verify:

Schema detected
Row count not required
Table location correct
Step 8: Configure Athena

Open Athena.

Set Query Result Location:

s3://company-athena-results/

Save settings.

Step 9: Verify Tables in Athena

Run:

SHOW TABLES;

Expected:

customers
products
sales
Step 10: Basic Queries
Customers
SELECT * FROM customers;
Products
SELECT * FROM products;
Sales
SELECT * FROM sales;
Step 11: Business Reporting Queries
Total Revenue
SELECT
SUM(s.quantity * p.price) AS total_revenue
FROM sales s
JOIN products p
ON s.product_id = p.product_id;
Top Selling Products
SELECT
p.product_name,
SUM(s.quantity) total_quantity
FROM sales s
JOIN products p
ON s.product_id = p.product_id
GROUP BY p.product_name
ORDER BY total_quantity DESC;
Customer Spending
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
Category Revenue
SELECT
p.category,
SUM(s.quantity * p.price) revenue
FROM sales s
JOIN products p
ON s.product_id = p.product_id
GROUP BY p.category
ORDER BY revenue DESC;
Step 12: Create Reporting View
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

Query:

SELECT * FROM vw_sales_report;
Step 13: Optimize Using Parquet

Create optimized table:

CREATE TABLE sales_parquet
WITH (
   format='PARQUET',
   external_location='s3://company-retail-processed/sales_parquet/'
)
AS
SELECT *
FROM sales;

Benefits:

Faster queries
Lower Athena costs
Columnar storage
Compression
Common Issues
Table Created But No Data

Cause:

Files uploaded directly to bucket root

Wrong:

s3://company-retail-raw/customers.csv

Correct:

s3://company-retail-raw/customers/customers.csv
Access Denied

Verify:

AWSGlueServiceRole

and S3 permissions.

Athena Query Fails

Verify query output location:

s3://company-athena-results/

exists and is writable.

Resume Points
Integrated AWS Athena and SQL-based querying solutions to support business reporting and analytical workloads.
Built serverless analytics architecture using AWS S3, Glue Crawlers, and Athena.
Developed analytical SQL queries for customer, sales, and revenue reporting.
Optimized query performance using Parquet-based datasets.
Automated metadata discovery using AWS Glue Data Catalog.
Enabled self-service reporting directly on data lake storage.
Skills Demonstrated
AWS Athena
AWS Glue
AWS S3
Data Catalog
SQL Analytics
Serverless Data Lake
Reporting Pipelines
Data Engineering Fundamentals
Query Optimization
Business Intelligence Support

This project closely mirrors how many organizations implement ad-hoc analytics and reporting on data stored in AWS data lakes.
