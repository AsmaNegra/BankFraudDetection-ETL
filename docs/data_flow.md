# Data Flow Documentation

## End-to-End Data Flow Process

### Phase 1: Data Ingestion

**Step 1.1: Read CSV Source File**
```
Input: bank_transactions_data_2.csv
Schema Validation:
  - Column format verification
  - Data type checking
  - Null value detection

Output Rows: M rows with full transaction details
  Columns: [TransactionID, Customer, Merchant, Amount, Location, Device, ...]
```

**Step 1.2: Initial Filtering & Validation**
```
Validation Rules:
  ✓ Amount > 0
  ✓ TransactionDate is valid
  ✓ CustomerID not null
  ✓ MerchantID not null

Output: 
  ✓ Valid records → Continue processing
  ✗ Invalid records → Reject file for manual review
```

---

### Phase 2: Dimension Building

#### **Job 2.1: Load_Date_Dimension**
```
Input: Transaction dates from source file
Processing:
  1. Extract unique dates from transactions
  2. Generate date hierarchy:
     - Calendar date
     - Day of week
     - Week number
     - Month number & name
     - Quarter
     - Year
     - Fiscal period
  3. Remove duplicates
  4. Sort by date

Output: dim_date table
Rows Loaded: ~365 unique dates per year
Indexes: DateKey (Primary Key)
```

---

#### **Job 2.2: Load_Location_Dimension**
```
Input: Location data from transaction source
Processing:
  1. Extract unique locations from source
  2. Standardize location names
  3. Add geographic hierarchy:
     - City
     - Region/State
     - Country
     - Geographic code
  4. Remove duplicates
  5. Handle null locations → 'UNKNOWN'

Output: dim_location table
Rows Loaded: Varies (e.g., 50-500 locations)
Indexes: LocationKey (Primary Key), Country (non-unique index)
```

---

#### **Job 2.3: Load_Customer_Dimension**
```
Input: Customer data from transactions + potential customer master file
Processing:
  1. Extract unique customers
  2. Identify & remove duplicate customers
     - Match by: CustomerID, Email, Phone (fuzzy match)
     - Keep: Most recent record
  3. Standardize customer attributes:
     - Name format
     - Email validation
     - Phone number format
  4. Enrich with SCD Type 1 (current state only)

Output: dim_customer table
Rows Loaded: Unique customer count (e.g., 10,000-100,000)
Indexes: CustomerKey (PK), CustomerID (unique), Email
Slowly Changing Dimension: Type 1 (current only)
```

---

#### **Job 2.4: Load_Merchant_Dimension**
```
Input: Merchant data from transactions
Processing:
  1. Extract unique merchants
  2. Classify merchants:
     - Category (Food, Retail, Travel, etc.)
     - Merchant type (Online, Physical)
     - Risk level (Low, Medium, High)
  3. Remove merchant duplicates
  4. Standardize merchant names

Output: dim_merchant table
Rows Loaded: Unique merchant count (e.g., 5,000-50,000)
Indexes: MerchantKey (PK), MerchantID (unique), Category
```

---

#### **Job 2.5: Load_Device_Dimension**
```
Input: Device info from transaction source
Processing:
  1. Extract unique device combinations:
     - Device Type (Mobile, Desktop, Tablet)
     - Operating System (iOS, Android, Windows, etc.)
     - Browser (Chrome, Safari, Firefox, etc.)
  2. Classify device risk level
  3. Remove duplicates

Output: dim_device table
Rows Loaded: Unique device combinations (e.g., 200-2,000)
Indexes: DeviceKey (PK), DeviceType
```

---

#### **Job 2.6: Load_Account_Dimension**
```
Input: Account data from source
Processing:
  1. Extract unique accounts
  2. Validate account information:
     - Account type (Checking, Savings, Credit)
     - Account status (Active, Inactive, Closed)
     - Opening date validation
  3. Assign account risk score
  4. Remove duplicates

Output: dim_account table
Rows Loaded: Unique account count
Indexes: AccountKey (PK), AccountID (unique), Status
```

---

### Phase 3: Fact Table Loading

#### **Job 3.1: Load_Fact_Transaction_Table**
```
Input: Original transaction data + Dimension tables
Processing:

Step A: Dimension Key Lookup
  For each transaction:
    1. Lookup DateKey from dim_date (using transaction date)
    2. Lookup CustomerKey from dim_customer (using CustomerID)
    3. Lookup MerchantKey from dim_merchant (using MerchantID)
    4. Lookup LocationKey from dim_location (using location)
    5. Lookup DeviceKey from dim_device (using device attributes)
    6. Lookup AccountKey from dim_account (using AccountID)

Step B: Fact Table Enrichment
  1. Calculate derived metrics:
     - Transaction amount in base currency
     - Time of transaction (morning/afternoon/evening)
     - Is weekend flag
     - Is holiday flag
  2. Apply fraud detection logic:
     - Flag unusual amounts for customer
     - Flag unusual merchants
     - Flag unusual geographic location
     - Flag unusual device
     - Combine flags → IsFraudIndicator

Step C: Deduplication & Aggregation
  Group by transaction attributes:
    SELECT
      DateKey, GranularKey, CustomerKey, MerchantKey,
      COUNT(*) as TransactionCount,
      SUM(Amount) as TotalAmount,
      AVG(Amount) as AvgAmount,
      MAX(Amount) as MaxAmount,
      MIN(Amount) as MinAmount,
      CASE WHEN COUNT(*) > threshold THEN 1 ELSE 0 END as IsFraud

Step D: Load to Database
  INSERT INTO fact_transaction (...)
  WITH transaction handling and error logging

Output: fact_transaction table
Rows Loaded: Original transaction count (may be aggregated)
Indexes: 
  - PRIMARY KEY (TransactionKey)
  - INDEX on DateKey (for time series queries)
  - INDEX on CustomerKey (for customer analysis)
  - INDEX on IsFraudIndicator (for fraud queries)
```

---

## Data Quality Checks

### At Each Stage:

**Input Validation**
```
✓ Schema validation: Do all columns exist?
✓ Data type validation: Are data types correct?
✓ Null check: Are required fields populated?
✓ Range check: Are numeric values in expected ranges?
```

**Processing Validation**
```
✓ Referential integrity: All FK values exist in dimension
✓ Domain validation: Values match expected domains
✓ Uniqueness check: Duplicates properly handled
✓ Business rule validation: Data meets business rules
```

**Output Validation**
```
✓ Row count: Expected number of rows loaded
✓ Cardinality: Relationships are correct
✓ Aggregation: Sums and counts are accurate
✓ Completeness: No unexplained null values
```

---

## Sample Data Transformation Example

### Input (Raw Transaction)
```
TransactionID: TXN_001
CustomerID: CUST_123
CustomerName: John Doe
CustomerEmail: john@example.com
CustomerPhone: +1-555-0123
MerchantID: MERCH_456
MerchantName: Online Store
MerchantCategory: Retail
Amount: 99.99
TransactionDate: 2025-03-15
TransactionTime: 14:30:00
LocationCity: New York
LocationCountry: USA
DeviceType: Mobile
DeviceOS: iOS
DeviceBrowser: Safari
AccountID: ACC_789
IsFraudFlag: N
```

### Processing Steps:

**1. Dimension Lookups**
```
dim_date.DateKey = 45378 (2025-03-15)
dim_customer.CustomerKey = 5001 (John Doe)
dim_merchant.MerchantKey = 2001 (Online Store)
dim_location.LocationKey = 1050 (New York, USA)
dim_device.DeviceKey = 3015 (Mobile, iOS, Safari)
dim_account.AccountKey = 7089 (ACC_789)
```

**2. Enrichment & Fraud Detection**
```
TransactionAmount: 99.99 USD
DayOfWeek: 5 (Friday)
IsWeekend: 0
TimeOfDay: 2 (Afternoon: 12-18)
IsUnusualForCustomer: Check if amount is > 2σ from avg
IsUnusualMerchant: Check if customer has shopped here before
IsUnusualLocation: Check if customer normally shops in NY
IsUnusualDevice: Check if device is known for customer
IsHighRiskMerchant: Retail category = Low risk
IsFraudProbability: SUM(flags) / total_checks = X%
```

**3. Fact Table Record**
```
TransactionKey: 1000001
DateKey: 45378
CustomerKey: 5001
MerchantKey: 2001
LocationKey: 1050
DeviceKey: 3015
AccountKey: 7089
Amount: 99.99
TransactionCount: 1
IsFraudIndicator: 0 (if probability < threshold)
FraudProbability: 0.25 (25% suspicious)
LoadTimestamp: 2025-04-01 09:30:00
```

---

## Performance Metrics

| Stage | Input Records | Output Records | Processing Time | Quality Rate |
|-------|---|---|---|---|
| CSV Ingestion | M | M | T1 seconds | 99.5% |
| Date Dimension | M | ~365 | T2 seconds | 100% |
| Location Dimension | M | ~50-500 | T3 seconds | 99.8% |
| Customer Dimension | M | ~10K-100K | T4 seconds | 99.7% |
| Merchant Dimension | M | ~5K-50K | T5 seconds | 99.6% |
| Device Dimension | M | ~200-2K | T6 seconds | 100% |
| Account Dimension | M | ~Customer count | T7 seconds | 99.9% |
| Fact Table Load | M | M (aggregated) | T8 seconds | 99.9% |
| **Total Pipeline** | **M** | **Fact + 6 Dims** | **~T1-T8** | **~99%** |

---

## Error Handling & Recovery

### Error Routing:

```
Invalid/Bad Records → Reject File (reject_JOBNAME.txt)
                   → Manual Review Queue
                   → Data Steward Investigation

Processing Errors → Error Log (error_JOBNAME.log)
                 → Exception handler
                 → Job retry logic
                 → Escalation if persistent

Data Quality Issues → Quality Report
                   → Threshold-based alerting
                   → Manual validation
```

### Retry Strategy:
- Transient errors: Automatic retry (3 attempts, exponential backoff)
- Data quality issues: Manual review and correction
- System errors: Job restart with notification

