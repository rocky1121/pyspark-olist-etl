# Olist E-commerce ETL Project with PySpark & Delta Lake

## Overview
This project demonstrates an **end-to-end ETL pipeline** using PySpark and Databricks:

- **Bronze Layer:** Raw CSV ingestion into Delta tables  
- **Silver Layer:** Data cleaning and transformation (remove duplicates, handle nulls, convert data types)  
- **Gold Layer:** Analytics-ready tables with business metrics (daily revenue, top products, total orders)  

This project is targeted for a **Data Engineering role** and is ideal for showcasing your ETL and data engineering skills.

---

## Dataset

**Source:** [Olist Brazilian E-commerce Dataset on Kaggle](https://www.kaggle.com/olistbr/brazilian-ecommerce)

**Files used for this project:**

1. `olist_orders_dataset.csv` – Orders table (order_id, purchase timestamp, customer_id, etc.)  
2. `olist_order_items_dataset.csv` – Order items table (order_id, product_id, price, quantity, etc.)  
3. `olist_customers_dataset.csv` – Customers table (customer_id, city, state, etc.)  
4. `olist_products_dataset.csv` – Products table (product_id, product category, weight, price, etc.)  

> Other files in the dataset (like `olist_sellers_dataset.csv`, `olist_order_reviews_dataset.csv`) were **not used** in this project.

---

## Technology Stack

- Python 3  
- PySpark  
- Databricks  
- Delta Lake  

---

## Notebooks

1. **01_bronze_ingestion.ipynb**  
   - Reads the CSV files  
   - Saves them as Delta tables in Bronze layer  

2. **02_silver_transformation.ipynb**  
   - Cleans data (removes duplicates, handles nulls, converts timestamps)  
   - Saves cleaned tables in Silver layer  

3. **03_gold_analytics.ipynb**  
   - Joins tables from Silver layer  
   - Calculates key metrics:
     - Daily orders  
     - Daily revenue  
     - Top-selling products  
   - Saves analytics-ready tables in Gold layer  

---

## ETL Pipeline Diagram

![ETL Pipeline](images/etl_pipeline.png)

---

## How to Run

1. Upload the notebooks to **Databricks**.  
2. Set the paths for your environment:

```python
raw_path = "/dbfs/FileStore/tables/olist_dataset/"
bronze_path = "/dbfs/FileStore/tables/olist_bronze/"
silver_path = "/dbfs/FileStore/tables/olist_silver/"
gold_path = "/dbfs/FileStore/tables/olist_gold/"
