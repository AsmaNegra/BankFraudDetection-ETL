# Bank Fraud Detection ETL System

**Talend ETL Project | BIAT IT Internship 2025**

## 📋 Project Overview

This project implements a comprehensive **Extract, Transform, Load (ETL)** pipeline for bank fraud detection analytics. The system processes raw banking transaction data and loads it into a dimensional data warehouse designed for fraud analysis.

### Key Objectives
- ✅ Extract transaction data from CSV sources
- ✅ Transform and cleanse data through multiple transformation stages
- ✅ Build a dimensional data model for analytical queries
- ✅ Load data into target database with quality validation

---

## 🏗️ Architecture

```
Raw Transaction Data (CSV)
        ↓
    [Talend ETL Jobs]
        ↓
    [Data Transformation & Validation]
        ↓
    [Dimension Tables] → [Fact Table]
        ↓
    [Data Warehouse]
        ↓
    [Analytics & Fraud Detection]
```

---

## 🔄 Data Flow

### Source Layer
- **Input**: Bank transaction CSV files
- **Format**: CSV (comma-delimited)
- **Records**: Multiple transaction records with customer, merchant, and device information

### Processing Layer
Seven Talend jobs orchestrate the data pipeline:

1. **Database_0.1** - Initialize and validate database connections
2. **Load_Date_Dimension** - Create time hierarchy dimension
3. **Load_Location_Dimension** - Load geographic locations
4. **Load_Customer_Dimension** - Load customer profiles
5. **Load_Merchant_Dimension** - Load merchant information
6. **Load_Device_Dimension** - Load device specifications
7. **Load_Account_Dimension** - Load account details
8. **Load_Transaction_Fact** - Load transaction fact table with surrounding dimension keys

### Target Layer
- **Data Warehouse**: Normalized dimensional schema
- **Design Pattern**: Star schema with central fact table

---

## 📊 Database Schema

### Dimension Tables
| Table | Purpose | Key Attributes |
|-------|---------|-----------------|
| **dim_customer** | Customer profiles | Customer ID, Name, Email, Phone, Address |
| **dim_location** | Geographic data | Location ID, City, Country, Region |
| **dim_merchant** | Merchant information | Merchant ID, Name, Category, Country |
| **dim_device** | Device specs | Device ID, Device Type, OS, Browser |
| **dim_account** | Account details | Account ID, Account Type, Opening Date |
| **dim_date** | Time hierarchy | Date ID, Day, Month, Year, Quarter |

### Fact Table
| Table | Purpose |
|-------|---------|
| **fact_transaction** | Central fact table with transaction metrics and dimension foreign keys |

---

## 🛠️ Technologies & Tools

| Category | Technology |
|----------|-----------|
| **ETL Tool** | Talend Open Studio |
| **Database** | MySQL / Oracle |
| **Programming Languages** | Java, SQL |
| **Data Formats** | CSV, Excel |
| **Build Tool** | Maven (pom.xml) |

---

## 📁 Project Structure

```
BankFraudDetection-ETL/
├── README.md                          # This file
├── docs/
│   ├── architecture_diagram.md        # System architecture
│   ├── data_flow.md                   # Detailed data flow
│   ├── job_descriptions.md            # Individual job documentation
│   └── INTERNSHIP_INFO.md             # Internship details
├── data/
│   └── sample/
│       └── bank_transactions_sample.csv   # Sample transaction data
├── talend_jobs/
│   └── screenshots/                   # Job design screenshots
├── src/
│   ├── routines/                      # Custom Java routines
│   └── beans/                         # Java bean classes
└── .gitignore                         # Git ignore rules
```

---

## 🚀 Getting Started

### Requirements
- Talend Open Studio (6.0+)
- MySQL Server / Oracle Database
- Java JDK 8+
- Maven 3.6+

### Setup Steps

1. **Clone the Repository**
   ```bash
   git clone https://github.com/AsmaNegra/BankFraudDetection-ETL.git
   cd BankFraudDetection-ETL
   ```

2. **Review Documentation**
   - Check `docs/architecture_diagram.md` for system overview
   - Review `docs/job_descriptions.md` for job details

3. **Prepare Data**
   - Place your bank transaction CSV in `data/sample/`
   - Ensure data format matches schema requirements

4. **Configure Database**
   - Create target database and tables
   - Update connection parameters in Talend context

5. **Run ETL Jobs**
   - Open jobs in Talend Open Studio
   - Execute jobs in order (Database → Dimensions → Fact Table)

---

## 💾 Data Quality Measures

- ✅ **Input Validation**: Duplicate detection and removal
- ✅ **Data Cleansing**: Null value handling and format standardization
- ✅ **Referential Integrity**: Foreign key constraints enforcement
- ✅ **Audit Trail**: Metadata tracking for all loaded records

---

## 📈 Key Features

- **Multi-stage Transformation**: Complex business logic across 8 jobs
- **Dimensional Modeling**: Star schema optimized for analytics
- **Error Handling**: Comprehensive error routing and logging
- **Scalability**: Designed to handle large transaction volumes
- **Auditability**: Complete data lineage and row counts

---

## 📚 Documentation

For detailed information, see:
- [Architecture Diagram](docs/architecture_diagram.md)
- [Data Flow Details](docs/data_flow.md)
- [Job Descriptions](docs/job_descriptions.md)
- [Internship Information](docs/INTERNSHIP_INFO.md)

---

## 👤 Author

**Asma Negra**  
Data Engineering Intern | BIAT IT  
April 2025

---

## 📄 License

This project is provided as-is for educational and portfolio purposes.

---

## 🤝 Contributing

This is an internship project portfolio. For inquiries or feedback, please reach out via GitHub.

---

**Last Updated**: April 2025
