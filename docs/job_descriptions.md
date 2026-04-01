# Talend Jobs Detailed Descriptions

## Job Overview

This document provides detailed descriptions of each Talend job in the ETL pipeline.

---

## 1. Database_0.1 - Connection & Initialization

### Purpose
Establish database connections and validate schema/tables before processing.

### Inputs
- Database connection parameters (host, port, database, credentials)
- Schema name for target database

### Processing
```
1. Connect to target database
2. Validate schema exists
3. Check if tables exist:
   - dim_date
   - dim_customer
   - dim_location
   - dim_merchant
   - dim_device
   - dim_account
   - fact_transaction
4. If tables missing → Create tables with proper schema
5. Log connection success/failure
```

### Outputs
- Connection status (Success/Failure)
- Schema validation report
- Table creation log (if applicable)

### Error Handling
- Connection timeout → Retry with backoff
- Schema mismatch → Log warning, continue
- Missing objects → Create and continue

### Talend Components
- `tDBInput` - Test database connection
- `tJava` - Validation logic
- `tLog` - Logging output

### Execution Time
~5-10 seconds

### Notes
- Must run before all other jobs
- Acts as prerequisite validation
- Generates no data output, only status

---

## 2. Load_Date_Dimension_0.1 - Date Hierarchy

### Purpose
Create date dimension with full calendar hierarchy for time-series analysis.

### Inputs
- Start date (earliest transaction date or 2020-01-01)
- End date (latest transaction date or 2030-12-31)
- Optional: Holiday calendar file

### Processing
```
1. Generate date sequence from start to end date
2. Extract calendar attributes:
   - Day of week (1=Monday, 7=Sunday)
   - Week number (ISO 8601)
   - Month number & name
   - Quarter
   - Year
   - Day of month
   - Day of year
   - Is weekend flag (0 or 1)
   - Is holiday flag (if file provided)
3. Calculate fiscal periods (optional)
4. Remove duplicates (should be none)
5. Load to dim_date table
```

### Schema Output
```
dim_date
├── DateKey (PK) - Integer surrogate key
├── FullDate - DATE
├── DayOfWeek - Integer (1-7)
├── DayName - String (Monday, Tuesday, ...)
├── WeekNumber - Integer (1-52)
├── MonthNumber - Integer (1-12)
├── MonthName - String (January, February, ...)
├── Quarter - Integer (1-4)
├── Year - Integer (2020, 2021, ...)
├── IsWeekend - Integer (0 or 1)
├── IsHoliday - Integer (0 or 1)
└── LoadTimestamp - TIMESTAMP
```

### Sample Output Rows
```
DateKey | FullDate  | DayOfWeek | MonthName | Quarter | Year | IsWeekend
1       | 2020-01-01| 3         | January   | 1       | 2020 | 0
2       | 2020-01-02| 4         | January   | 1       | 2020 | 0
3       | 2020-01-03| 5         | January   | 1       | 2020 | 0
...
```

### Talend Components
- `tJavaRow` - Date generation logic
- `tUnique` - Deduplication
- `tDBOutput` - Load to database

### Execution Time
~10-15 seconds

### Row Count
~365-4000 rows (depending on date range)

---

## 3. Load_Location_Dimension_0.1 - Geographic Data

### Purpose
Create location dimension from transaction data for geographic analysis.

### Inputs
- Bank transaction file or `tDBInput` from raw transaction log
- Column mappings: City, Region, Country

### Processing
```
1. Extract from source:
   - City
   - Region/State
   - Country
   - Postal code (optional)
2. Standardize location names:
   - Trim whitespace
   - Convert to title case
   - Resolve aliases (e.g., "USA" → "United States")
3. Lookup geographic reference data (optional):
   - Country code
   - Region code
   - Geographic coordinates
4. Remove nulls → Replace with 'UNKNOWN'
5. Deduplicate by (City, Region, Country)
6. Load to dim_location
```

### Schema Output
```
dim_location
├── LocationKey (PK) - Integer surrogate key
├── City - String (100)
├── Region - String (100)
├── Country - String (100)
├── PostalCode - String (20)
├── CountryCode - String (2)
├── Latitude - Decimal (optional)
├── Longitude - Decimal (optional)
├── LoadTimestamp - TIMESTAMP
└── CreatedDate - DATE
```

### Sample Output Rows
```
LocationKey | City        | Region     | Country        |
1           | New York    | NY         | United States  |
2           | Los Angeles | CA         | United States  |
3           | Toronto     | ON         | Canada         |
4           | London      | England    | United Kingdom |
...
```

### Talend Components
- `tFileInputDelimited` or `tDBInput` - Source data
- `tJavaRow` - Data standardization
- `tFilterRow` - Remove nulls
- `tUnique` - Deduplication
- `tDBOutput` - Load to database

### Execution Time
~20-30 seconds (depends on data volume)

### Row Count
~50-500 unique locations (varies by dataset)

### Data Quality Rules
- City + Region + Country must be unique
- Country must match known country list
- Null cities → Mapped to 'UNKNOWN'

---

## 4. Load_Customer_Dimension_0.1 - Customer Profiles

### Purpose
Create customer dimension with deduplication and enrichment.

### Inputs
- Bank transaction file OR
- Customer master data file
- Contains: CustomerID, Name, Email, Phone, Address, etc.

### Processing
```
1. Extract unique customers from source
2. Data quality checks:
   - Validate email format (if present)
   - Validate phone format
   - Check for outlier names (length > 200 chars)
3. Duplicate detection:
   - Primary: Match by CustomerID (should be unique)
   - Secondary: Fuzzy match by (Name + Email + Phone)
     - If match found with different CustomerID:
       - Keep record with most recent activity
       - Create mapping table for reference
4. Standardize customer attributes:
   - Name: Title case
   - Email: Lowercase
   - Phone: Remove formatting, keep digits only
5. Enrich customer data (optional):
   - Customer segment (VIP, Regular, Low-value)
   - Click activity tier
   - Lifetime value estimate
6. Apply SCD Type 1 (overwrite with current)
7. Load to dim_customer
```

### Schema Output
```
dim_customer
├── CustomerKey (PK) - Integer surrogate key
├── CustomerID (UK) - String (50) - Natural key
├── FirstName - String (100)
├── LastName - String (100)
├── Email - String (100)
├── Phone - String (20)
├── Address - String (255)
├── City - String (100)
├── Country - String (100)
├── CustomerSegment - String (50)
├── CreatedDate - DATE
├── UpdatedDate - DATE
├── IsActive - Integer (0 or 1)
└── LoadTimestamp - TIMESTAMP
```

### Sample Output Rows
```
CustomerKey | CustomerID | FirstName | LastName | Email              | Segment
1           | CUST_001   | John      | Doe      | john@example.com   | Regular
2           | CUST_002   | Jane      | Smith    | jane@example.com   | VIP
3           | CUST_003   | Michael   | Johnson  | michael@example.com| Low-value
...
```

### Talend Components
- `tFileInputDelimited` or `tDBInput` - Source data
- `tJavaRow` - Validation and standardization
- `tJoin` - Fuzzy matching for duplicates
- `tUnique` - Deduplication
- `tDBOutput` - Load to database

### Execution Time
~30-60 seconds (depends on customer count)

### Row Count
~10,000-100,000 unique customers

### Data Quality Metrics
- Deduplication rate: % of records removed as duplicates
- Email validity: % of valid email addresses
- Phone validity: % of valid phone numbers
- Missing critical fields: % of records with null name/ID

---

## 5. Load_Merchant_Dimension_0.1 - Merchant Data

### Purpose
Create merchant dimension with classification and risk scoring.

### Inputs
- Bank transaction file OR
- Merchant master data
- Contains: MerchantID, MerchantName, Category, etc.

### Processing
```
1. Extract unique merchants from source
2. Validate merchant data:
   - Check for null merchant IDs
   - Validate merchant name length
   - Check for obvious duplicates (same ID)
3. Classify merchants:
   - Assign category (Retail, Food, Travel, Services, etc.)
   - Assign subcategory
   - Identify online vs. physical merchants
4. Risk assessment:
   - High-risk categories: Flag as high-risk
   - Cross-reference with fraud history
   - Assign risk score (Low=1, Medium=2, High=3)
5. Remove duplicates
6. Standardize merchant names
7. Load to dim_merchant
```

### Schema Output
```
dim_merchant
├── MerchantKey (PK) - Integer surrogate key
├── MerchantID (UK) - String (50) - Natural key
├── MerchantName - String (200)
├── Category - String (50)
├── Subcategory - String (50)
├── MerchantCountry - String (100)
├── IsOnline - Integer (0 or 1)
├── RiskLevel - String (Low, Medium, High)
├── RiskScore - Integer (1-3)
├── CreatedDate - DATE
├── UpdatedDate - DATE
├── IsActive - Integer (0 or 1)
└── LoadTimestamp - TIMESTAMP
```

### Sample Output Rows
```
MerchantKey | MerchantID | MerchantName      | Category  | RiskLevel | IsOnline
1           | MERCH_001  | Starbucks         | Food      | Low       | 0
2           | MERCH_002  | Amazon.com        | Retail    | Low       | 1
3           | MERCH_003  | Foreign ATM       | Withdrawal| High      | 0
...
```

### Talend Components
- `tFileInputDelimited` or `tDBInput` - Source data
- `tJavaRow` - Categorization and risk scoring logic
- `tUnique` - Deduplication
- `tDBOutput` - Load to database

### Execution Time
~15-25 seconds

### Row Count
~5,000-50,000 unique merchants

### Risk Classification Rules
- ATMs, Money Transfer: High risk
- Casinos, Nightclubs: Medium-High risk
- Groceries, Gas: Low risk
- Online retailers: Low risk

---

## 6. Load_Device_Dimension_0.1 - Device Information

### Purpose
Create device dimension for device fingerprinting and fraud detection.

### Inputs
- Bank transaction file OR
- Device tracking log
- Contains: DeviceType, OS, Browser, IPAddress, etc.

### Processing
```
1. Extract unique device combinations from source:
   - Device Type (Mobile, Desktop, Tablet, Unknown)
   - Operating System (iOS, Android, Windows, macOS, etc.)
   - Browser (Chrome, Safari, Firefox, Edge, etc.)
   - Device Model (optional)
2. Standardize device attributes:
   - Normalize OS names (e.g., "Windows 10" → "Windows")
   - Normalize browser names
   - Handle null values → 'Unknown'
3. Classify device:
   - Device risk level based on type and OS
   - Is jailbroken/rooted flag
   - Is known device flag
4. Deduplicate by (DeviceType, OS, Browser)
5. Load to dim_device
```

### Schema Output
```
dim_device
├── DeviceKey (PK) - Integer surrogate key
├── DeviceType - String (50) - Mobile, Desktop, Tablet
├── OperatingSystem - String (100)
├── Browser - String (100)
├── DeviceModel - String (100)
├── IsKnownDevice - Integer (0 or 1)
├── IsRooted - Integer (0 or 1)
├── RiskLevel - String (Low, Medium, High)
├── CreatedDate - DATE
└── LoadTimestamp - TIMESTAMP
```

### Sample Output Rows
```
DeviceKey | DeviceType | OS        | Browser | RiskLevel
1         | Mobile     | iOS       | Safari  | Low
2         | Mobile     | Android   | Chrome  | Medium
3         | Desktop    | Windows   | Chrome  | Low
4         | Tablet     | iOS       | Safari  | Low
...
```

### Talend Components
- `tFileInputDelimited` or `tDBInput` - Source data
- `tJavaRow` - Device classification logic
- `tUnique` - Deduplication
- `tDBOutput` - Load to database

### Execution Time
~10-15 seconds

### Row Count
~200-2,000 unique device combinations

---

## 7. Load_Account_Dimension_0.1 - Account Details

### Purpose
Create account dimension with account status and risk profiling.

### Inputs
- Bank transaction file OR
- Account master data
- Contains: AccountID, AccountType, Balance, Status, etc.

### Processing
```
1. Extract unique accounts from source
2. Validate account data:
   - AccountID not null
   - AccountType in valid domain (Checking, Savings, Credit)
   - Opening date is valid and in past
3. Account classification:
   - Account type (Checking, Savings, Money Market, Credit)
   - Account age (months since opening)
   - Calculate account risk based on:
     - Type (Credit = higher risk)
     - Age (new accounts = higher risk)
     - Transaction history
4. Status checks:
   - Active, Inactive, Closed, Suspended
5. Deduplicate by AccountID
6. Load to dim_account
```

### Schema Output
```
dim_account
├── AccountKey (PK) - Integer surrogate key
├── AccountID (UK) - String (50) - Natural key
├── CustomerKey (FK) - Integer (reference to dim_customer)
├── AccountType - String (50) - Checking, Savings, Credit
├── AccountStatus - String (50) - Active, Inactive, Closed
├── OpeningDate - DATE
├── ClosingDate - DATE (null if active)
├── AccountNumber - String (50)
├── IsActive - Integer (0 or 1)
├── RiskLevel - String (Low, Medium, High)
├── CreatedDate - DATE
├── UpdatedDate - DATE
└── LoadTimestamp - TIMESTAMP
```

### Sample Output Rows
```
AccountKey | AccountID | AccountType | Status | OpeningDate | RiskLevel
1          | ACC_001   | Checking    | Active | 2020-01-15  | Low
2          | ACC_002   | Savings     | Active | 2022-06-20  | Low
3          | ACC_003   | Credit      | Active | 2025-01-10  | High
...
```

### Talend Components
- `tFileInputDelimited` or `tDBInput` - Source data
- `tJavaRow` - Account classification and risk scoring
- `tUnique` - Deduplication
- `tDBOutput` - Load to database

### Execution Time
~10-15 seconds

### Row Count
~Variable (one per unique account)

---

## 8. Load_Fact_Transaction_Table_0.1 - Central Fact Table

### Purpose
Load the central fact table with full dimension keys and metrics for fraud detection analysis.

### Inputs
- Original bank transaction source data
- Results from all dimension jobs (dim_date, dim_customer, etc.)

### Processing
```
Step 1: Read Transaction Data
  - Source: bank_transactions_data_2.csv
  - Validate schema and data types
  - Filter out already-loaded transactions (optional checkpoint)

Step 2: Dimension Key Lookups (Joins)
  For each transaction:
    ├─ tJoin with dim_date using TransactionDate
    │   → Get DateKey
    ├─ tJoin with dim_customer using CustomerID
    │   → Get CustomerKey
    ├─ tJoin with dim_location using TransactionLocation
    │   → Get LocationKey
    ├─ tJoin with dim_merchant using MerchantID
    │   → Get MerchantKey
    ├─ tJoin with dim_device using Device attributes
    │   → Get DeviceKey
    └─ tJoin with dim_account using AccountID
        → Get AccountKey

Step 3: Enrichment & Feature Engineering
  Calculate new features:
    - TransactionHour: TIME_EXTRACT(TransactionTime)
    - TimeOfDay: CASE WHEN hour < 12 THEN 'Morning'
                      WHEN hour < 18 THEN 'Afternoon'
                      ELSE 'Evening' END
    - DayType: CASE WHEN IsWeekend = 1 THEN 'Weekend'
                    ELSE 'Weekday' END
    - IsHoliday: Lookup from dim_date.IsHoliday
    - AmountAboveLastMonth: Amount > AVG(Amount last 30 days)?
    
Step 4: Fraud Detection Scoring
  Flags:
    ├─ flag_high_amount: Amount > customer_90th_percentile
    ├─ flag_unusual_merchant: !EXISTS(customer_merchant_history)
    ├─ flag_new_location: !EXISTS(customer_location_history)
    ├─ flag_new_device: !EXISTS(customer_device_history)
    ├─ flag_high_velocity: Count > customer_hourly_max
    └─ flag_high_risk_merchant: dim_merchant.RiskLevel = 'High'
  
  Fraud_Probability = (COUNT(true_flags) / total_flags) * 100
  IsFraudIndicator = 1 IF Fraud_Probability > threshold (e.g., 50%)
                     0 OTHERWISE

Step 5: Deduplication & Aggregation (Optional)
  GROUP BY DateKey, CustomerKey, MerchantKey, LocationKey
  AGGREGATE:
    - COUNT(*) as TransactionCount
    - SUM(Amount) as TotalAmount
    - AVG(Amount) as AvgAmount
    - MAX(Amount) as MaxAmount
    - MIN(Amount) as MinAmount
    - MAX(FraudProbability) as MaxFraudRisk

Step 6: Load to Fact Table
  INSERT or MERGE into fact_transaction
  WITH error handling and logging
```

### Schema Output
```
fact_transaction
├── TransactionKey (PK) - Integer surrogate key
├── DateKey (FK) - Reference to dim_date
├── CustomerKey (FK) - Reference to dim_customer
├── MerchantKey (FK) - Reference to dim_merchant
├── LocationKey (FK) - Reference to dim_location
├── DeviceKey (FK) - Reference to dim_device
├── AccountKey (FK) - Reference to dim_account
├── TransactionID - String (natural key component)
├── Amount - Decimal(12,2)
├── TransactionCount - Integer (count of aggregated transactions)
├── TotalAmount - Decimal(12,2)
├── AvgAmount - Decimal(12,2)
├── MaxAmount - Decimal(12,2)
├── MinAmount - Decimal(12,2)
├── CurrencyCode - String (3) - USD, EUR, etc.
├── TimeOfDay - String (Evening, Afternoon, Morning)
├── DayType - String (Weekday, Weekend)
├── IsHoliday - Integer (0 or 1)
├── Hours_Between_Transactions - Integer
├── Is_High_Amount_Flag - Integer (0 or 1)
├── Is_Unusual_Merchant_Flag - Integer (0 or 1)
├── Is_New_Location_Flag - Integer (0 or 1)
├── Is_New_Device_Flag - Integer (0 or 1)
├── Is_Velocity_Flag - Integer (0 or 1)
├── Is_High_Risk_Merchant_Flag - Integer (0 or 1)
├── Fraud_Probability - Decimal(5,2) - 0-100
├── IsFraudIndicator - Integer (0 or 1)
├── CreatedDate - DATE
├── LoadTimestamp - TIMESTAMP
└── UpdatedDate - TIMESTAMP
```

### Sample Output Rows
```
TransactionKey | DateKey | CustomerKey | MerchantKey | Amount | TimeOfDay  | IsFraudIndicator | FraudProbability
1000001        | 45378   | 5001        | 2001        | 99.99  | Afternoon  | 0                | 20.00
1000002        | 45378   | 5002        | 2050        | 500.00 | Evening    | 1                | 75.00
1000003        | 45379   | 5001        | 2001        | 45.50  | Morning    | 0                | 10.00
...
```

### Talend Components
- `tFileInputDelimited` - Read transaction source
- `tJoin` (multiple) - Lookup dimension keys
- `tJavaRow` - Feature engineering and fraud scoring
- `tAggregateRow` - Aggregation (if applicable)
- `tDBOutput` - Load to fact table
- `tLogRow` - Logging for debugging

### Execution Time
~120-300 seconds (depends on record volume)

### Row Count
Original transaction count (may be aggregated to fewer rows)

### Indexes
```
PRIMARY KEY (TransactionKey)
INDEX idx_date (DateKey)
INDEX idx_customer (CustomerKey)
INDEX idx_merchant (MerchantKey)
INDEX idx_fraud (IsFraudIndicator)
INDEX idx_date_customer (DateKey, CustomerKey)
```

### Data Quality Metrics
- Records processed: Total transaction count
- Invalid lookups: Records with missing dimension keys
- Null handling: Null fraud probability records
- Data consistency: % records with all required FK references
- Fraud rate: % of records flagged as potential fraud

---

## Job Execution Sequence

```
┌─────────────────────┐
│ Database_0.1        │ ─ Setup & Validation
└──────────┬──────────┘
           │
           ▼ (After success)
⌊─────────────────────┐
│ Parallel Level 1    │
│ - Load_Date         │
│ - Load_Location     │
│ - Load_Customer     │
└──────────┬──────────┘
           │ (All complete)
           ▼
⌊─────────────────────┐
│ Parallel Level 2    │
│ - Load_Merchant     │
│ - Load_Device       │
│ - Load_Account      │
└──────────┬──────────┘
           │ (All complete)
           ▼
⌊─────────────────────┐
│ Load_Fact_Transaction │ ─ Final Load
└──────────┬──────────┘
           │
           ▼
     ✅ COMPLETE
```

---

## Summary Table

| Job | Type | Input Rows | Output Rows | Time (sec) | Dependencies |
|-----|------|-----------|-----------|-----------|---|
| Database_0.1 | Setup | N/A | N/A | 5-10 | None |
| Load_Date | Dimension | Dynamic | ~365-4000 | 10-15 | Database |
| Load_Location | Dimension | M | ~50-500 | 20-30 | Database |
| Load_Customer | Dimension | M | ~10K-100K | 30-60 | Database |
| Load_Merchant | Dimension | M | ~5K-50K | 15-25 | Database |
| Load_Device | Dimension | M | ~200-2K | 10-15 | Database |
| Load_Account | Dimension | M | ~Variable | 10-15 | Database |
| Load_Fact | Fact | M | M (agg) | 120-300 | All Dims |
| **TOTAL** | **Pipeline** | **M** | **1M + Dims** | **~250-500** | **Sequential** |

