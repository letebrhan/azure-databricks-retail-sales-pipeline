# Azure Databricks Retail Sales Data Engineering Pipeline

## Project Overview

This project demonstrates a real-world Data Engineering pipeline using Azure Databricks, PySpark, SQL, Delta Lake, and Medallion Architecture.

The pipeline processes raw retail customer order data, applies data quality rules, stores the cleaned data in Delta tables, and creates business-ready analytics tables for reporting.

## Business Problem

A retail company receives daily customer order data from different countries. The raw data contains common data quality problems, including duplicate orders, missing customer names, invalid dates, cancelled orders, and invalid quantities.

The business needs a reliable data pipeline that can clean this data and generate useful sales analytics.

## Architecture

This project follows the Medallion Architecture:

```text
Raw CSV Data
   |
   v
Bronze Layer: Raw ingested data
   |
   v
Silver Layer: Cleaned and validated data
   |
   v
Gold Layer: Aggregated business reporting tables