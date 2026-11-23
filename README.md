# World Bank Global Wealth Data Modeling & PostgreSQL Pipeline

[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-316192?style=for-the-badge&logo=postgresql&logoColor=white)](https://www.postgresql.org/)
[![Python](https://img.shields.io/badge/Python-3.9+-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![ETL](https://img.shields.io/badge/ETL-Data_Pipeline-success?style=for-the-badge)](https://www.python.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=for-the-badge)](https://opensource.org/licenses/MIT)

> An end-to-end relational data modeling and ETL pipeline that normalizes World Bank Wealth Accounts data and loads it into a PostgreSQL relational warehouse for macroeconomic querying.

---

## 🎯 Architecture & Data Modeling Overview

Raw macroeconomic data often arrives in wide, denormalized spreadsheets containing repetitive dimension metadata. This project models and implements a normalized relational database in PostgreSQL to ensure ACID compliance, eliminate data redundancy, and optimize analytical queries.

```mermaid
erDiagram
    COUNTRY ||--o{ WEALTH_DATA : "has"
    SERIES ||--o{ WEALTH_DATA : "describes"

    COUNTRY {
        varchar country_code PK
        varchar short_name
        varchar table_name
        varchar long_name
        varchar region
        varchar income_group
    }

    SERIES {
        varchar series_code PK
        varchar indicator_name
        varchar short_definition
        varchar unit_of_measure
    }

    WEALTH_DATA {
        varchar country_code FK
        varchar series_code FK
        integer year
        numeric value
    }
```

---

## 🛠️ Data Pipeline Stages

1. **Extraction**:
   - Ingests raw multi-dimensional CSV files: `Wealth-AccountData.csv`, `Wealth-AccountsCountry.csv`, and `Wealth-AccountSeries.csv`.
2. **Transformation & Normalization**:
   - Resolves unpivot / melting operations on yearly columns to construct normalized row-level observations.
   - Enforces 3rd Normal Form (3NF) relational constraints, cleaning country ISO codes and indicator metadata.
3. **Automated Loading (PostgreSQL)**:
   - Python pipeline connects via `psycopg2` / `SQLAlchemy`.
   - Automates table creation (`CREATE TABLE IF NOT EXISTS`), primary key assignments, foreign key constraints, and idempotent batch inserts.

---

## 📁 Repository Structure

```text
├── Data Model.ipynb                 # Automated Python ETL pipeline and schema validation
├── Wealth-AccountData.csv           # Raw annual time-series wealth observations
├── Wealth-AccountsCountry.csv       # Country dimension and economic classification
├── Wealth-AccountSeries.csv         # Indicator series definitions and units
├── requirements.txt                 # Python dependencies
├── .gitignore                       # Git ignore file
└── README.md                        # Documentation
```

---

## 🚀 Setup & Execution

### Prerequisites
- PostgreSQL running locally or on cloud instance (Neon, Supabase, RDS)
- Python 3.9+

### Execution Steps
```bash
# Clone the repository
git clone https://github.com/HarshKumarGuptagit/world-bank-data-modeling-etl.git
cd world-bank-data-modeling-etl

# Setup virtual environment
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
pip install -r requirements.txt

# Run the ETL notebook
jupyter notebook "Data Model.ipynb"
```

---

## 👤 Author

**Harsh Kumar Gupta**
- GitHub: [@HarshKumarGuptagit](https://github.com/HarshKumarGuptagit)
- Email: harshkumargupta49@gmail.com
