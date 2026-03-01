# Data Warehouse & Business Analytics Project

## Overview

This repository presents a **Data Warehouse and Analytics solution** designed to transform raw operational data into clear, actionable business insights.

The project demonstrates how organizations can centralize data from multiple systems, ensure data quality, and generate reliable reports to support strategic decision-making. It is structured to reflect practical, real-world data engineering and analytics workflows.

---

## Business Purpose

The main objective of this project is to:

* Consolidate sales data from multiple systems
* Improve data quality and consistency
* Provide reliable reporting for business stakeholders
* Enable data-driven decision-making

This solution is suitable for companies that need structured reporting on **customers, products, and sales performance**.

---

## Data Architecture

The project uses a structured approach commonly known as the **Medallion Architecture**, consisting of three layers:

### 1. Bronze Layer – Raw Data

* Stores original data exactly as received from source systems
* Data is imported from CSV files into SQL Server
* No transformations are applied at this stage

### 2. Silver Layer – Cleaned & Standardized Data

* Data is cleaned and validated
* Inconsistent formats are standardized
* Data is prepared for business use

### 3. Gold Layer – Business-Ready Data

* Data is modeled into a structured format (star schema)
* Optimized for reporting and analytics
* Ready for dashboards and executive reporting

This layered design ensures data reliability, transparency, and scalability.

---

## Project Scope

### Data Engineering

**Objective:**
Build a centralized data warehouse using SQL Server to support business reporting.

**Key Activities:**

* Import data from two systems (ERP and CRM)
* Clean and validate data before analysis
* Integrate data into a unified analytical model
* Document the data model for business and technical users
* Focus on the latest dataset (no historical tracking required)

---

### Analytics & Reporting

**Objective:**
Deliver SQL-based insights that answer key business questions related to:

* Customer behavior
* Product performance
* Sales trends

These reports help stakeholders monitor performance, identify opportunities, and support strategic planning.

---

## Technology Stack

The following tools are used in this project:

* **SQL Server Express** – Database engine
* **SQL Server Management Studio (SSMS)** – Database management interface
* **GitHub** – Version control and collaboration
* **Draw.io** – Architecture and data modeling diagrams
* **Notion** – Project documentation and tracking

All tools used are free and publicly available.

---

## Target Audience

This project is relevant for:

* Business stakeholders seeking structured reporting solutions
* Data analysts building reporting models
* Data engineers implementing ETL processes
* Students and professionals building a data portfolio

---

## Value Delivered

By implementing this solution, organizations can:

* Improve data accuracy and consistency
* Reduce manual reporting efforts
* Gain visibility into sales performance
* Make informed, data-driven decisions
 

For more details, refer to [docs/requirements.md](docs/requirements.md).

## 📂 Repository Structure
```
data-warehouse-project/
│
├── datasets/                           # Raw datasets used for the project (ERP and CRM data)
│
├── docs/                               # Project documentation and architecture details
│   ├── etl.drawio                      # Draw.io file shows all different techniquies and methods of ETL
│   ├── data_architecture.drawio        # Draw.io file shows the project's architecture
│   ├── data_catalog.md                 # Catalog of datasets, including field descriptions and metadata
│   ├── data_flow.drawio                # Draw.io file for the data flow diagram
│   ├── data_models.drawio              # Draw.io file for data models (star schema)
│   ├── naming-conventions.md           # Consistent naming guidelines for tables, columns, and files
│
├── scripts/                            # SQL scripts for ETL and transformations
│   ├── bronze/                         # Scripts for extracting and loading raw data
│   ├── silver/                         # Scripts for cleaning and transforming data
│   ├── gold/                           # Scripts for creating analytical models
│
├── tests/                              # Test scripts and quality files
│
├── README.md                           # Project overview and instructions
├── LICENSE                             # License information for the repository
├── .gitignore                          # Files and directories to be ignored by Git
└── requirements.txt                    # Dependencies and requirements for the project
```
---

## ☕ Stay Connected

Let's stay in touch! Feel free to connect with me on the following platforms:


[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/nathania-santa-ns/)
[![Website](https://img.shields.io/badge/Website-000000?style=for-the-badge&logo=google-chrome&logoColor=white)](https://nathaniasan.wixstudio.com/mysite)

