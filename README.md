<img width="1536" height="1024" alt="image" src="https://github.com/user-attachments/assets/608d3fb7-e11f-496b-bf60-9ca90b2280c6" /># Python & MySQL – Full Stack ETL Data Integration

**An End-to-End ETL Automation Project using Python, Pandas and MySQL**

## 1. Project Overview

This project implements an end-to-end ETL (Extract, Transform, Load) data integration pipeline using Python, Pandas and MySQL.

The solution automates the extraction of multiple CSV files from different operational data sources, performs data transformation and duplicate identification, and incrementally loads clean records into centralized MySQL database tables.

A reusable object-oriented Python architecture is implemented using a custom ETL class, enabling multiple business datasets to be processed through a common framework.

## 2. Business Problem

Handling multiple operational CSV exports manually creates several challenges:

- Repetitive data collection from multiple folders.
- Duplicate records across overlapping CSV exports.
- Manual data consolidation.
- Inconsistent data loading into centralized databases.
- Difficulty maintaining multiple operational datasets.

This project addresses these challenges through a reusable Python-based ETL automation framework.

## 3. Project Objectives

- Automate CSV data extraction from multiple directories.
- Consolidate multiple CSV files using Pandas.
- Perform data transformation and missing-value handling.
- Identify duplicate records using business-defined composite keys.
- Implement temporary staging tables in MySQL.
- Load only new records into destination tables.
- Maintain centralized datasets for reporting and analytics.

## 4. Technology Stack

| Technology | Purpose |
|---|---|
| Python | ETL development and automation |
| Pandas | Data manipulation and transformation |
| MySQL | Relational database management |
| MySQL Connector | Database connectivity |
| OS Module | File and directory operations |
| SQL | Staging, duplicate validation and incremental loading |

## 5. ETL Architecture

The project follows a three-stage ETL architecture.

### Extract
- Identify CSV files from configured source directories.
- Read multiple CSV files using Pandas.
- Consolidate the extracted datasets into a single DataFrame.

### Transform
- Handle missing values.
- Convert missing values into database-compatible NULL values.
- Remove duplicate records using predefined business keys.
- Prepare the transformed dataset for database insertion.

### Load
- Establish a connection to MySQL.
- Create temporary staging tables based on destination table structures.
- Insert transformed records into temporary tables.
- Compare staging records against existing destination records.
- Use NOT EXISTS and MySQL null-safe equality operators (`<=>`) for duplicate validation.
- Insert only records that do not already exist in the destination tables.
- Commit database transactions.

### ETL Workflow

```text
       CSV SOURCE FILES
              |
              v
      PYTHON - PANDAS
              |
              v
       DATA EXTRACTION
              |
              v
      DATA TRANSFORMATION
              |
              v
     DUPLICATE IDENTIFICATION
              |
              v
       MYSQL CONNECTION
              |
              v
      TEMPORARY STAGING TABLE
              |
              v
      DUPLICATE VALIDATION
              |
              v
       INCREMENTAL LOADING
              |
              v
       MYSQL MAIN TABLES
              |
              v
       POWER BI / ANALYTICS
```

## 6. Data Processing Modules

The ETL framework supports six operational datasets.

| Module | Destination Table | Description |
|---|---|---|
| Sales | outlet_sales | Sales transaction data |
| Sales Return | outlet_salesreturn | Sales return transactions |
| Stock Summary | OUTLET_SUMMARY | Stock summary and activity data |
| Physical Stock Audit | OUTLET_AUDIT | Physical inventory audit records |
| Stock Transfer | OUTLET_TRANSFERS | Inter-store stock transfer records |
| Closing Inventory | CLOSING_INVENTORY | Closing stock information |

Each module uses the same reusable ETL class with its own source directory, staging table, destination table and duplicate identification keys.

## 7. Key Features

- Object-oriented ETL development.
- Reusable Python class-based architecture.
- Multiple CSV file ingestion.
- Pandas-based data transformation.
- Composite-key-based duplicate identification.
- MySQL temporary staging tables.
- Incremental database loading.
- Null-safe duplicate comparison.
- Centralized storage of operational datasets.
- Reduced repetitive manual data processing.

## 8. Project Structure

```text
Python-MySQL-ETL/
│
├── ETL_Dev.py
│
├── Sec_credentials.py
│
├── requirements.txt
│
├── .gitignore
│
├── README.md
│
└── Data/
    ├── SALES/
    ├── SALES_RETURN/
    ├── STOCK_SUMMARY/
    ├── PHYSICAL_STOCK/
    ├── TRANSFERS/
    └── CLOSING_INVENTORY/
```

**Note:** The actual credentials file and business data are excluded from the public repository. The folder structure above illustrates the logical source-data organization.

## 9. Installation & Dependencies

### Prerequisites

- Python 3.x
- MySQL Server 8.x
- MySQL database and destination tables
- Required Python libraries

### Install dependencies

```bash
pip install pandas mysql-connector-python
```

Alternatively:

```bash
pip install -r requirements.txt
```

## 10. Database Configuration

Configure the MySQL connection details locally.

The application uses the following configuration parameters:

- Database Host
- Database Port
- Database Username
- Database Password
- Database Name

Database credentials are maintained separately from the main ETL script.

**Security:** Never upload actual database credentials or sensitive connection details to GitHub.

## 11. Execution Instructions

1. Clone the repository.

```bash
git clone https://github.com/dataengineeravmb-art/Python---MySQL-Full-Stack-ETL-Data-Integration
```

2. Install the required dependencies.

```bash
pip install -r requirements.txt
```

3. Configure your MySQL database connection.

4. Configure the source CSV directory paths.

5. Ensure the destination MySQL tables exist with compatible schemas.

6. Execute the ETL script.

```bash
python ETL_Dev.py
```

## 12. Data Quality & Deduplication

The project implements duplicate identification using composite business keys.

Examples:

**Sales Dataset:**
- Branch Name
- Business Date
- Invoice Number
- Item Name
- Net Amount

**Sales Return Dataset:**
- Branch Name
- Business Date
- Invoice Number
- Item Name
- Net Amount

The same approach is configured separately for the remaining datasets.

Duplicate handling takes place at two levels:

1. Source-level duplicate removal using Pandas.
2. Destination-level duplicate validation using MySQL.

This supports incremental loading when processing overlapping CSV exports.

## 13. Expected Output

The final output is a collection of centralized MySQL tables containing processed operational datasets.

The integrated data can subsequently be used for:

- Sales performance analysis.
- Sales return analysis.
- Inventory monitoring.
- Physical stock reconciliation.
- Stock transfer analysis.
- Business intelligence reporting.

## 14. Future Enhancements

- Automated scheduling and execution monitoring.
- Structured logging and exception handling.
- Data validation and reconciliation reports.
- API-based data extraction.
- Cloud database integration.
- Power BI dashboard integration.
- Advanced ETL performance optimization.

## 15. Author

**Azhar Basha**

Data Engineer | Python | SQL | Power BI | ETL Automation

**Project:** Python & MySQL – End-to-End ETL Data Integration

---

*This project demonstrates practical implementation of Python-based ETL development, relational database integration, data transformation and incremental data loading.*
