# 💰 Financial Data Migration to Azure Synapse

This project demonstrates a financial data migration pipeline from flat files to Azure Synapse Analytics using ADF and Databricks.

---

## 💡 Problem Statement

A banking client needs to migrate transactional data from on-premise systems to Azure Synapse for real-time analytics and reporting.

---

## 🏗️ Architecture Overview

1. ADF copies raw CSVs from Blob Storage to Azure Data Lake Gen2 (Bronze layer)
2. Databricks cleans and prepares the data (Silver layer)
3. Curated data is loaded into Synapse SQL tables (Gold layer)

---

## 🔧 Tech Stack

- Azure Data Factory (ETL orchestration)
- Azure Data Lake Gen2 (storage)
- Azure Databricks (transformations with PySpark)
- Azure Synapse Analytics (data warehouse)

---

## 📁 Project Structure

```
financial-data-migration/
├── source_data/
│   └── transactions.csv
├── scripts/
│   └── databricks_migration_etl.py
├── pipeline_design/
│   └── ADF_synapse_pipeline.json
├── docs/
│   └── architecture.png
└── README.md
```

---

## 🚀 How It Works

- ADF pipeline reads `transactions.csv` and moves it to Data Lake
- Databricks ETL script reads raw data, cleans and joins it with reference data
- Final data is written to Synapse using JDBC connection

---

## 📊 Output

Data is loaded into:
- `dbo.FinancialTransactions`
- `dbo.CustomerDetails`
