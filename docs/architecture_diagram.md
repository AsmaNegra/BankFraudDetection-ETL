# System Architecture

## High-Level Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                    DATA SOURCES                              │
│  Bank Transaction Data (CSV Files)                           │
└────────────────┬────────────────────────────────────────────┘
                 │
                 ▼
┌─────────────────────────────────────────────────────────────┐
│              TALEND ETL ORCHESTRATION                         │
│  (Master Orchestrator Job)                                   │
└────────────────┬────────────────────────────────────────────┘
                 │
        ┌────────┴─────────┬──────────────┬──────────────┐
        │                  │              │              │
        ▼                  ▼              ▼              ▼
    ┌────────┐        ┌────────┐    ┌────────┐    ┌────────┐
    │Database│        │Load    │    │Load    │    │Load    │
    │Job     │        │Date    │    │Location│   │Customer│
    │        │        │Dimension   │Dimension   │Dimension
    └────────┘        └────────┘    └────────┘    └────────┘
        │                  │              │              │
        │                  └──────────────┴──────────────┘
        │                           │
        │                           ▼ (Sequential)
        │                  ┌──────────────────┐
        │                  │Load Merchant &   │
        │                  │Load Device &     │
        │                  │Load Account      │
        │                  └────────┬─────────┘
        │                           │
        └───────────────────────────┴─────────────────────┐
                                                           │
                                    ▼ (Final Load)
                        ┌─────────────────────────────┐
                        │ Load Fact Transaction Table │
                        └──────────┬──────────────────┘
                                   │
                        ▼──────────▼──────────▼
    ┌──────────────┬───────────────┬───────────────┐
    │              │               │               │
    ▼              ▼               ▼               ▼
┌─────────┐┌──────────┐┌──────────┐┌────────────┐
│dim_date ││dim_loc   ││dim_cust  ││dim_merchant
└─────────┘└──────────┘└──────────┘└────────────┘
    │          │           │           │
    └──────────┴───────────┴───────────┘
               │
               ▼
        ┌─────────────────┐
        │ fact_transaction│
        └─────────────────┘
               │
               ▼
        ┌────────────────────┐
        │  DATA WAREHOUSE    │
        │ (Dimensional Model)│
        └────────────────────┘
```

---

## Talend Jobs Architecture

### Job Dependency Chain

```
Database_0.1 (Connection Setup)
    ↓
Load_Date_Dimension_0.1
Load_Location_Dimension_0.1
Load_Customer_Dimension_0.1
    ↓ (Wait for completion)
Load_Merchant_Dimension_0.1
Load_Device_Dimension_0.1
Load_Account_Dimension_0.1
    ↓ (All dimensions loaded)
Load_Fact_Transaction_Table_0.1
    ↓
Validation & Quality Checks
    ↓
✅ ETL Complete
```

---

## Data Flow Layers

### 1. **Ingestion Layer**
- **Source**: Bank transaction CSV files
- **Components**: tFileInputDelimited (Talend component)
- **Validation**: Schema validation, null checks

### 2. **Transformation Layer**
- **Dimension Processing**:
  - Customer de-duplication and enrichment
  - Location standardization
  - Merchant classification
  - Device categorization
  - Account validation
  - Date hierarchy generation

- **Fact Processing**:
  - Transaction normalization
  - Dimension key lookup/joining
  - Fraud indicator calculation
  - Amount and count metrics

### 3. **Loading Layer**
- **Target**: Relational database (MySQL/Oracle)
- **Components**: tDBOutput, tDBCommit
- **Mechanism**: Batch insert with transaction handling
- **Validation**: Referential integrity checks

### 4. **Quality Layer**
- **Data Profiling**: Record counts and distributions
- **Duplicate Detection**: Customer and merchant duplicates
- **Missing Values**: Null percentage tracking
- **Audit Trail**: Load timestamps and row counts

---

## Component Interactions

### Talend Component Types Used

| Component Type | Purpose | Example |
|---|---|---|
| **File** | CSV file ingestion | tFileInputDelimited |
| **Database** | Data persistence | tDBInput, tDBOutput |
| **Filter** | Data validation rules | tFilterRow |
| **Join** | Dimension lookups | tJoin |
| **Sort** | Data ordering for upsert | tSort |
| **Aggregate** | Summary metrics | tAggregateRow |
| **Java** | Custom business logic | tJavaRow, tJava |

---

## Parallel Execution Strategy

**Phase 1**: Build all dimensions in parallel (Date, Location, Customer)
- Dependencies: None (can run simultaneously)
- Execution time: Reduced by ~66%

**Phase 2**: Build remaining dimensions (Merchant, Device, Account)
- Dependencies: None (can run simultaneously)
- Execution time: Reduced by ~66%

**Phase 3**: Load Fact Table
- Dependencies: All dimensions must be complete
- Execution time: Sequential, after all dimensions

---

## Error Handling & Routing

```
┌─────────────┐
│Input Records│
└──────┬──────┘
       │
       ▼
   ┌─────────────────┐
   │Validation Logic │
   └──────┬──────────┘
          │
    ┌─────┴─────┐
    │     │     │
  Valid Invalid Error
    │     │     │
    ▼     ▼     ▼
┌────┐┌────┐┌──────────┐
│Load││Reject││Exception │
│    ││File  ││Log      │
└────┘└────┘└──────────┘
```

**Reject Handling**: Invalid records written to reject tables for manual review
**Error Logging**: All errors logged with timestamps and root cause

---

## Database Schema Design

### Star Schema Layout

```
                    ┌─────────────────┐
                    │   dim_date      │
                    │  ┌───────────┐  │
                    │  │DateKey(PK)│  │
                    │  │Date       │  │
                    │  │Month      │  │
                    │  │Quarter    │  │
                    │  │Year       │  │
                    │  └───────────┘  │
                    └────────┬────────┘
                             │
         ┌───────────────────┼───────────────────┐
         │                   │                   │
    ┌────▼──────────┐   ┌────▼────────┐   ┌────▼────────┐
    │  dim_customer │   │dim_location │   │dim_merchant │
    │ ┌──────────┐  │   │┌─────────┐  │   │┌──────────┐ │
    │ │CustKey(PK)│   │ │LocKey(PK) │   │ │MerchKey(PK)
    │ │CustID    │  │   │├─────────┤  │   │├──────────┤ │
    │ │Name      │  │   ││City     │  │   ││Name      │ │
    │ │Email     │  │   ││Country  │  │   ││Category  │ │
    │ │Phone     │  │   │└─────────┘  │   │└──────────┘ │
    │ └──────────┘  │   └────────────┘   └──────────────┘
    └────┬──────────┘                              
         │                       ┌─────────────────┐
         │                       │  dim_device     │
         │                       │ ┌────────────┐  │
         │                       │ │DeviceKey(PK)│  │
         │                       │ │DeviceType  │  │
         │                       │ │OS          │  │
         │                       │ │Browser     │  │
         │                       │ └────────────┘  │
         │                       └────────┬────────┘
         │                                │
         │      ┌──────────────────────────┼──────────────────────────┐
         │      │                          │                          │
    ┌────▼──────┴──────┐           ┌──────▼───────┐         ┌────────▼─────┐
    │ dim_account      │           │fact_transaction       │(Dimension keys)
    │┌──────────────┐  │           │┌──────────────────┐   │ AccountKey(FK)
    ││AccountKey(PK)   │           │ │TransactionKey(PK) │   │
    ││AccountID     │  │           │ │├──────────────┤   │   └────────┬─────┘
    ││AccountType   │  │           │ │DateKey(FK)    │   │
    ││OpeningDate   │  │           │ │CustKey(FK)    │   │
    │└──────────────┘  │           │ │MerchKey(FK)   │   │
    └──────────────────┘           │ │LocKey(FK)     │   │
                                   │ │DeviceKey(FK)  │   │
                                   │ │AccountKey(FK) │   │
                                   │ ├──────────────┤   │
                                   │ │Amount        │   │
                                   │ │TransDate     │   │
                                   │ │IsFraud       │   │
                                   │ │RecordCount   │   │
                                   │ └──────────────┘   │
                                   └───────────────────┘
```

---

## Performance Considerations

- **Indexing**: Primary keys on all dimension tables
- **Partitioning**: Fact table partitioned by date (optional)
- **Bulk Loading**: Batch insert for performance
- **Caching**: Dimension caching in Talend for lookup performance

---

## Monitoring & Logging

- **Execution Logs**: Stored in Talend logs directory
- **Data Lineage**: Job screenshots and documentation
- **Load Statistics**: Record counts per job
- **Error Tracking**: Exception files with detailed messages

