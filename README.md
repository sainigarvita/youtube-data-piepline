# YouTube Data Engineering Pipeline on AWS (S3 + Lambda + Glue + Athena + Step Functions)

---

## Overview

This project is a **fully serverless data engineering pipeline on AWS** that ingests, processes, and analyzes YouTube trending data using a **Medallion Architecture (Bronze → Silver → Gold)**.

It demonstrates how real-world data platforms are built using modern AWS services for scalable ingestion, transformation, orchestration, and analytics.

The pipeline automatically:

- Fetches YouTube trending data via API
- Stores raw data in Amazon S3 (Bronze layer)
- Cleans and transforms data using AWS Lambda & AWS Glue (Silver layer)
- Builds analytics-ready datasets (Gold layer)
- Enables querying using Amazon Athena
- Orchestrates the entire workflow using AWS Step Functions
- Sends success/failure notifications via Amazon SNS

---

##  Architecture

The pipeline follows the **Medallion Architecture** pattern with three data layers:

```
Data Sources          Bronze              Silver            Quality Gate          Gold              Analytics
┌──────────┐     ┌──────────────┐    ┌──────────────┐    ┌────────────┐    ┌──────────────┐    ┌──────────┐
│ YouTube  │     │              │    │              │    │            │    │  trending_   │    │          │
│ API v3   │────>│  Raw JSON    │───>│  Cleansed    │───>│  DQ Lambda │───>│  analytics   │───>│  Athena  │
│          │     │  (S3)        │    │  Parquet     │    │  Validates │    │              │    │          │
├──────────┤     │              │    │  (S3)        │    │  row count │    │  channel_    │    ├──────────┤
│ Kaggle   │     │  Raw CSV     │    │              │    │  nulls     │    │  analytics   │    │  Quick-  │
│ Dataset  │────>│  (S3)        │    │  Reference   │    │  schema    │    │              │    │  Sight   │
│          │     │              │    │  Parquet     │    │  freshness │    │  category_   │    │          │
└──────────┘     └──────────────┘    └──────────────┘    └────────────┘    │  analytics   │    └──────────┘
                                                              │           └──────────────┘
                                                         fail │
                                                              ▼
                                                        ┌────────────┐
                                                        │  SNS Alert │
                                                        └────────────┘


```

##  Pipeline Flow 
### Bronze Layer 
- Fetches trending videos from the YouTube Data API
- Stores raw JSON data in Amazon S3
- Maintains original source data for traceability
  
### Silver Layer 
- Cleans and standardizes raw data
- Removes duplicates
- Converts JSON to Parquet
- Creates derived metrics such as engagement rate
  
### Data Quality 
- Validates row counts
- Checks for null values
- Performs schema validation
- Stops the pipeline if validation fails 
### Gold Layer 
Creates analytics-ready datasets including: 
- Trending Analytics
- Channel Analytics
- Category Analytics

These datasets can be queried directly using Amazon Athena or visualized in QuickSight.

## Tech Stack

| Component           | Technology                          |
|---------------------|-------------------------------------|
| **Compute**         | AWS Lambda, AWS Glue (PySpark)      |
| **Storage**         | Amazon S3 (Parquet, Snappy)         |
| **Orchestration**   | AWS Step Functions                  |
| **Scheduling**      | Amazon EventBridge                  |
| **Metadata**        | AWS Glue Data Catalog               |
| **Query Engine**    | Amazon Athena                       |
| **Alerting**        | Amazon SNS                          |
| **Monitoring**      | Amazon CloudWatch                   |
| **Security**        | AWS IAM                             |
| **Languages**       | Python 3, PySpark, SQL              |
| **Libraries**       | Pandas, AWS Wrangler, Boto3         |
| **Data Format**     | Parquet (Snappy compression)        |

## Output 
The pipeline generates business ready datasets that answer questions such as: 
- Which videos are trending across regions?
- Which channels have the highest engagement?
- Which categories generate the most views?
- Daily trending statistics by country

## Key Features 
- Fully serverless architecture
- Automated orchestration
- Medallion Architecture
- Data quality validation
- Incremental data processing
- Analytics-ready Parquet datasets
- Event-driven execution
- Failure notifications using SNS
