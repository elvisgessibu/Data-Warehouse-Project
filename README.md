# Data-Warehouse-Project

## Project Overview
This project allows you to:
  1.  Design the architecture, a modern data warehouse with three layers;
      bronze, silver and gold.
  2.  Build the ETL pipelines, loading the source files and moving the data
      through the layers.  
  3.  Model the data: using facts and dimensions for reports
  4.  Analyze it: answering business question with SQL

## Data Architecture
This project follows the Medallion Architecture Bronze, Silver and Gold layers

<img width="811" height="515" alt="Data Ware house Architecture" src="https://github.com/user-attachments/assets/d7b26c1b-eb81-4e23-aef0-07a072f96a6a" />

1. **Bronze Layer**: Stores raw data from csv files in datasets folder injected into the SQL Server database.
2. **Silver Layer**: This layer involves the processes to prepare the data for analysis,
   which include, data standardization, data cleansing, data normalization and data filtering.
3. **Gold Layer**: Holds business ready data modelled into a star schema required for reporting and analysis

## Project Requirements
Building the Data Ware house (Data Engineering)

### Objective
Develop a modern data warehouse using SQL Server to consolidate sales data, 
enabling analytical reporting and informed decision-making.

### Specifications
- **Data Sources**: Import Data from two source systems (ERP and CRM) 
provided as CSV Files.
- **Data Quality**: Cleanse and resolve data quality issues prior to analysis.
- **Integration**: Combine both sources into a single, user-friendly data model 
designed for analytical queries.
- **Scope**: Focus on the latest datasets only; Historization of data is not required.
- **Documentation**: Provide clear documentation of the data model to support 
both business stakeholders and analytic teams

## BI: Analytics & Reporting (Data Analysis)

### Objective
Develop SQL-based analytics to deliver detailed insights into:
- **Customer Behavior**
- **Product Performance**
- **Sales Trends**
These insights empowers stakeholders with key business metrics, enabling strategic 
decision-making.

